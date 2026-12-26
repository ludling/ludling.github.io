# IPA Discard — Developer Notes

These notes exist so a fresh chat can pick up work on this project without re-deriving the architecture, the established testing workflow, or the reasoning behind decisions already made. Upload this file alongside `index.html` (and `ipa-discard-rules.pdf` / `ipa-discard-cards.pdf` if print-and-play reference material is needed) at the start of a new conversation.

## What this is

IPA Discard is an Uno-like card game where the deck is built from IPA (International Phonetic Alphabet) consonant symbols instead of colors/numbers. A card matches the active card if it shares place of articulation or manner of articulation (or is a wild). It's a single-player-vs-computer-opponents game: one human plus 1–3 computer players.

The entire game — markup, styling, and logic — lives in **one self-contained file, `index.html`**. No build step, no external JS/CSS dependencies except same-folder links to `ipa-discard-rules.pdf` and `ipa-discard-cards.pdf` (a "Rules" button and presumably a cards reference). Open it directly in a browser; nothing to install.

## Architecture at a glance

- `<style>` block: all CSS, using a small set of CSS custom properties (`--bg`, `--panel`, `--accent`, `--good`, `--bad`, `--text`, `--muted`, `--ipa-font`) defined on `:root`.
- `<body>`: static HTML skeleton (header, play area with top/left/right opponent zones, center pile area, hand row, New Game overlay, About overlay).
- `<script>` at the bottom: one big IIFE `(() => { ... })();` containing all game state and logic. **Everything — including any debug/test export — must live inside this IIFE**, since `startGame`, `runBotTurn`, etc. are declared with `function`/`const` scoped to it and are not visible outside. (This bit a stats-harness regeneration mid-session — see Testing Infrastructure below.)

### Data model

- A card is `{ id, isWild: false, sym, place, manner }` for regular cards, or `{ id, isWild: true, options: [{sym,place,manner}, {sym,place,manner}] }` for wilds. 90 cards total (78 symbol cards + 12 wilds), built once per game/reshuffle by the deck-construction function.
- `discard` is an array of `{ card, sym, place, manner }` — the resolved state of whatever was played, i.e. `resolveEntry(card, optIdx)` merged with the source `card`. The **last** element is the active card. For a resolved wild, `entry.place`/`entry.manner` come from whichever option was chosen (`resolveEntry` handles both branches) — this matters for anything that wants to show a wild's description (see below).
- The deck is a genuine deck: cards are drawn without replacement and only return to the draw pile via an actual reshuffle-the-discard-minus-active-card step, not via probability weighting. This was explicitly verified with a conservation-invariant test (deck + all hands + discard == all 90 IDs, exactly once, at every turn) — don't reintroduce probability-based card generation.
- `players` is `[{ idx, name, isHuman, position, color, hand, lastAction, intelligence? }]`. Index 0 is always the human ("You", position "bottom", color "cyan"). Bots are pushed after, in `POSITIONS_BY_COUNT[numBots]` order (`{1:["top"], 2:["left","right"], 3:["left","top","right"]}`), each getting a random name from `BOT_NAMES` (deduped) and a color derived from position.

### Turn flow

`scheduleNextTurn()` advances `currentTurnPos` through `turnOrder`, then either waits for human input or `setTimeout`s a call to `runBotTurn(idx)` after a randomized delay (650–1200ms) — this delay is what makes bot turns feel like "thinking" rather than instant. `isBusy` blocks concurrent action during animations/bot delays. `isHumanTurn()` = `gameStarted && !gameOver && !isBusy && !wildPending && currentPlayer().isHuman`.

### Animation system

Card plays and draws are animated by cloning a "flying card" div, positioning it (via `getBoundingClientRect()`) over the source element, then transitioning it to the destination, with a CSS flip for cards a bot reveals. This is why the jsdom test harnesses all need to stub `Element.prototype.getBoundingClientRect` (real dimensions don't exist in jsdom) and patch `window.setTimeout` to control animation timing deterministically.

## Key CSS/JS patterns worth knowing before touching the UI

- **Tooltip + absolute-position dual-use**: an element can carry `.tooltip` (sets `position: relative`, enables the `::after` hover tooltip) *and* a later CSS rule that sets `position: absolute` on it. Because the later rule has equal specificity and comes later in source order, it wins — so one element can be both a positioned overlay control and use the tooltip mechanism. Used for `.wild-cancel-btn` and `.brain-badge`.
- **"Cover an area without shifting layout"**: wrap a reserved-size element in a `position: relative` wrapper, then give the overlay `position: absolute; inset: 0;` as a sibling. Toggling the overlay's visibility never resizes/shifts anything else. Used for the wild-choice box over the top zone, and for `.intel-picker` over a bot's whole zone.
- **1:2:1 flex-spacer proportional layout**: for the two-option wild card's symbols (`xAxxBx` spacing — the gap between symbols is exactly twice the edge buffer), three flex spacers with `flex: 1 1 0` / `flex: 2 1 0` / `flex: 1 1 0` sandwich two `flex: none` content spans. Scales with container width automatically.
- **Two-column alignment without CSS grid**: the intelligence picker's brain-emoji/adjective columns line up across separate `<button>` rows by giving each button the *same* internal flex layout (`.intel-brain { flex: 0 0 34px; text-align: right }`, `.intel-label { flex: 1; text-align: left }`), rather than trying to make sibling buttons participate in one grid.
- **Per-player coloring**: each bot's zone gets a `region-<color>` class (`region-yellow` / `region-red` / `region-cyan` / `region-purple`); name text, active-turn glow, and (since the intelligence-picker color-matching change) the picker's border/hover/current-option border all key off this same class rather than a single fixed `--accent`.
- **`metaButtonsEnabled()`**: gates New Game / About / Show-Descriptions / bot-count buttons so they're inert during bot turns (`!gameStarted || gameOver || isHumanTurn()`). No visual disabled state by design — clicks during a bot turn are just silently ignored.

## Computer opponent intelligence

Three levels, `INTELLIGENCE_LEVELS = ["remarkable", "clever", "decent"]`, each bot defaulting to `"remarkable"`:

- **remarkable** (🧠🧠🧠): never plays a wild if a non-wild valid card exists; otherwise picks randomly among whatever's valid. Always plays if it validly can.
- **clever** (🧠🧠): same wild-avoidance as remarkable, but has a `DRAW_INSTEAD_CHANCE.clever` chance to draw instead even when it has a valid play.
- **decent** (🧠): picks randomly among *all* valid cards, wilds included on equal footing (the original, pre-difficulty-feature behavior), plus a `DRAW_INSTEAD_CHANCE.decent` chance to draw instead.

Both chances currently sit at **5.5%** (`const DRAW_INSTEAD_CHANCE = { clever: 0.055, decent: 0.055 };`, around line 1350). This value was tuned by running 360-game simulations (see below) across 5%, 6%, 7%, and a 6%/5% split before landing on a flat 5.5%/5.5% as the best three-tier separation. **Don't casually change this without re-running the simulation** — small changes visibly shift the balance (a difference of 1–2 percentage points moved win rates by several points in testing).

UI: a `.brain-badge` button (top-right of each bot's zone) shows the current level's emoji and a tooltip ("A remarkable/clever/decent opponent! Click to change their thinking."). Clicking opens `.intel-picker`, an absolutely-positioned overlay covering that bot's whole zone with the three options. Gated by `isHumanTurn()` like other interactive controls; auto-closes on turn change (checked at the top of `render()`) and on outside-click. Changing a bot's intelligence takes effect immediately and can be changed repeatedly. On a same-bot-count restart, intelligence (like names) is read *live* off the current `players` array — not a stale snapshot — so it survives a restart but resets to `"remarkable"` if the bot count changes.

## Testing infrastructure

There's no formal test framework — everything is ad hoc Node scripts using `jsdom` to load and execute the actual page script, then drive it via synthetic DOM events. `package.json`/`node_modules` in the working folder already has `jsdom` installed.

### Regression suite (run after *any* change, before considering it done)

1. **Syntax check**: extract the `<script>` contents to a `.js` file and `node --check` it (`node --check` doesn't understand `.html` directly).
2. **Div-balance check**: `html.count('<div')` should equal `html.count('</div>')` — cheap sanity check for HTML mistakes.
3. **`test_harness.js`**: plays 61 full games via real click events (including a wild-card mid-game and a reuse/restart-vs-different-count bot-name test), asserting each reaches game-over cleanly.
4. **`check_animation.js`** / **`check_draw_animation.js`**: structural checks on the play/draw flying-card animation DOM.
5. **`check_animation_stress.js`**: 30-game stress test of the animation path.

### The `stats_index.html` pattern

Several scripts (and any new statistical test) need programmatic access to internals (`startGame`, `runBotTurn`, `currentPlayer`, `players`, `discard`, `gameOver`, `winnerIdx`, `turnOrder`, `currentTurnPos`, `round`, `openIntelPickerIdx`) that the shipped page doesn't expose. The pattern: take `index.html`, and insert

```js
window.__game__ = {
  startGame, runBotTurn, currentPlayer, toggleNewGameOverlay,
  get players() { return players; },
  get discard() { return discard; },
  get gameOver() { return gameOver; },
  get winnerIdx() { return winnerIdx; },
  get turnOrder() { return turnOrder; },
  get currentTurnPos() { return currentTurnPos; },
  get round() { return round; },
  get openIntelPickerIdx() { return openIntelPickerIdx; }
};
```

**immediately before `updateScore(); render();` at the very end of the IIFE — i.e. before the closing `})();`, not after it.** Inserting it after the IIFE closes causes `ReferenceError: startGame is not defined`, because those names are IIFE-scoped and don't leak to `window` on their own. (This tripped up a regeneration mid-session; worth remembering.)

Regenerate `stats_index.html` from the current `index.html` after every change, using this exact marker-replace approach (Python, since it's reliable for exact-string matching):

```python
html = open('index.html').read()
marker = '  updateScore();\n  render(); // idle state — nothing is dealt until "New Game" is clicked\n})();'
new_html = html.replace(marker, inject_string_ending_in_marker, 1)
open('stats_index.html','w').write(new_html)
```

(Verify the marker text matches current source before relying on this — comments/wording can drift.)

### Driving a game programmatically without the cascade bug

Do **not** call `game.runBotTurn(someIdx)` directly on an out-of-turn player while `setTimeout` is stubbed to fire immediately — `scheduleNextTurn()`'s own recursively-queued timer will fire in the same call stack and cause that bot to take two turns for one external call, corrupting hand state and any statistics gathered.

The correct pattern (used throughout, e.g. in `_sim_intel.js`-style scripts):

```js
const timers = [];
window.setTimeout = (fn) => { timers.push(fn); return timers.length; };
const pendingTimers = () => timers.length;
const flushOne = () => { const fn = timers.shift(); if (fn) fn(); return !!fn; };

while (!game.gameOver && steps < LIMIT) {
  steps++;
  if (pendingTimers() === 0) {
    const cp = game.currentPlayer();
    game.runBotTurn(cp.idx);   // only ever called when it's genuinely that player's turn
  } else {
    flushOne();
  }
}
```

### Verifying statistical/probabilistic behavior

Black-box detection of bot decisions (hand-size deltas, or even `player.lastAction` string matching) proved unreliable for measuring the ~5% draw-instead mechanic — it consistently read several times higher than the true rate, for reasons never fully root-caused (suspected: play commits are deferred to a second `setTimeout` — the animation-completion callback — while draws mutate synchronously, confounding step-by-step external tracking). **The reliable method is direct source instrumentation**: take a throwaway copy of the script, insert explicit counters at the real decision point (e.g. `window.__intelDebug = {opportunities, hits}` right at the `Math.random() < DRAW_INSTEAD_CHANCE[...]` check), and read those counters after driving a game. Trust that over any external inference method.

### Simulating win rates by difficulty level

The established approach for "how often does each intelligence type win": use `numBots = 2` (so `players` has exactly 3 entries: human at seat 0, two bots at seats 1–2), assign an intelligence level to **all three seats including the human** (drive the human's turns via `runBotTurn` too — it doesn't check `isHuman`), and cycle through all 3! = 6 permutations of `{remarkable, clever, decent}` across the three seats, one game per permutation-slot, to cancel out any seat/turn-order bias. Aggregate wins by intelligence level (not by seat) across many games.

Each jsdom game takes roughly 150–250ms; batch calls to stay under the sandbox's 45-second-per-command ceiling (background/`nohup` processes do **not** persist between separate bash tool calls — each call is an isolated environment — so long simulations must be split into multiple sequential ~60-game batches with results aggregated afterward, not run in the background). 360 games (60 full cycles of the 6 permutations) has been the standard sample size for these comparisons; it reliably separates a 5–8 percentage-point gap between levels via a chi-square test but has enough run-to-run noise that a 1–2pp difference between two settings shouldn't be over-interpreted without a larger sample.

## Current game-balance history (for context, not necessarily final)

| clever / decent draw-instead rate | remarkable win% | clever win% | decent win% |
|---|---|---|---|
| 5% / 5% | 38.6% | 34.2% | 27.2% |
| **5.5% / 5.5% (current)** | 40.8% | 33.6% | 25.6% |
| 6% / 6% | 39.4% | 38.6% | 21.9% |
| 6% / 5% | 43.9% | 28.9% | 27.2% |
| 7% / 7% | 46.9% | 30.0% | 23.1% |

(All from 360-game simulations as described above.) 5.5%/5.5% was chosen as the best three-way separation — 6%/6% put remarkable and clever too close together, 6%/5% put clever and decent too close together.

## Files in this folder

- **`index.html`** — the shipped deliverable. Everything else is scratch/test infrastructure.
- **`ipa-discard-rules.pdf`**, **`ipa-discard-cards.pdf`** — print-and-play reference material the game links to (Rules button, etc.). Keep alongside `index.html` if serving it from a folder rather than opening the file directly, since it references them by relative same-folder path.
- **`test_harness.js`, `check_animation.js`, `check_draw_animation.js`, `check_animation_stress.js`** — the standing regression suite; re-run all four after any change.
- **`stats_index.html`** — regenerated (not hand-edited) test copy of `index.html` with `window.__game__` exposed; regenerate it fresh from the current `index.html` before trusting any test result against it.
- Everything else in the working folder from past sessions (`_sim*.js`, `_extracted*.js`, `stats_index_instrumented.html`, `check_round*.js`, `results_*.json`, image files, etc.) is throwaway scratch work from prior debugging/verification passes and isn't needed going forward — safe to ignore or clean up.
