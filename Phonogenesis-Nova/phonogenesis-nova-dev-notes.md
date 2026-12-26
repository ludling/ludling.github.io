# Phonogenesis Nova — Developer Notes

Paste this document into a new chat along with `index.html`, `about.html`, and current
copies of `segments.csv` / `rules-dist.csv` / `rules-alt.csv` / `glosses.csv` when you
want to keep working on the app. It describes the current architecture and behavior —
not the history of how it got here — plus what's intentionally out of scope for now.

## What this is

Phonogenesis Nova generates novel, self-consistent sets of constructed-language data
that illustrate a single phonological rule (allophonic distribution) or a morphological
paradigm (morphophonological alternation — real paradigm structure and real phonemes
throughout, but no alternation rule applied across morpheme boundaries yet — see
"Morphophonological alternation" below).
It's meant for phonology students to practice solving problems, and for instructors to
generate fresh homework/test problems on demand. It's an upgrade/rewrite of an older
app called **Phonogenesis** — the "Nova" name marks this generation of the project.
(There's more on the project's history and how to cite it on the "About" page — see
"The About page (`about.html`)" below.)

The app itself is **one self-contained HTML file**, `index.html`, with embedded CSS and
JS. No build step, no server, no dependencies except a Google Fonts `<link>` (Spectral /
IBM Plex Sans / IBM Plex Mono for UI chrome; data tables/lists use Times New Roman
because it renders combining IPA diacritics correctly, which many webfonts don't). Open
it directly in a browser or host it anywhere static. It has a sibling, `about.html`
(see below), also self-contained and stylistically matched.

## Current scope (intentional limits)

- **Allophonic distribution is the only problem type with a phonological RULE.**
  Morphophonological alternation (the other `ptXxx` button) generates real paradigm
  tables with every affix/root slot filled by real phonemes (drawn from a fixed base
  inventory, not yet a per-problem rolled one), but no alternation rule is applied
  across the morpheme boundaries yet — see "Morphophonological alternation" below for
  the full writeup, and "Immediate next steps for alternations" for what's planned
  next.
- **Single rule only** — no rule interaction/ordering yet.
- **Monomorphemic words only** — no prefix/suffix morphology yet.
- **Data-driven, no built-in fallback.** Segments live in `data/segments.csv`,
  allophonic distribution's rules in `data/rules-dist.csv` (morphophonemic's rules live
  in `data/rules-alt.csv`, which exists on disk but has no loader wired up yet, since
  that problem type isn't implemented), glosses in `data/glosses.csv`. The app has zero
  embedded data and won't generate anything until segments/rules-dist/glosses all load
  (via server fetch or manual file pick — see "Data loading").
- **Nothing is shown until the person clicks "Generate problem."** The seed is still
  rolled and shown on load (so it can be seen/copied/fixed before generating), but no
  problem is auto-generated.
- **The Data Source panel is hidden** (`display:none` on the panel, intentionally) but
  fully wired up underneath — auto-fetch still runs on load, and the manual
  load-CSV buttons still work if un-hidden.

## The generation algorithm is a fixed external spec

Word generation follows a detailed numbered spec (phonemic inventory rules 3a–3u, word
template rules 4–6, tagging/quota rules 7, gloss rules 8) that was handed down as
requirements rather than designed in-app. **If you need to change generation behavior,
go find the relevant lettered/numbered step and ask whether the spec changed before
touching the code** — the implementation is a fairly literal transcription of that
spec, and drifting from it silently is worse than asking. The spec itself isn't
persisted anywhere in the repo/file; if you don't have it, ask the user to re-paste it
before making generation changes.

## Architecture (inside the one file)

1. **Segment inventory** (`SEGMENTS`, `let`) — loaded from `data/segments.csv`. Columns:
   `ipa,ref,CV,sonorant,manner,continuant,nasal,lateral,voicing,aspiration,
   glottalization,strident,majorplace,place,LABrounding,CORanteriority,CORapicality,
   DORheight,DORbackness,tense`. **Every non-blank cell value IS the name of a natural
   class** (e.g. `manner=plosive`, `voicing=voiced`) rather than a boolean flag — this
   is the whole trick that lets a rules CSV name classes directly (`"voiceless"`,
   `"nasal stop"`, `"obstruent stop"`) with zero hardcoded vocabulary in the JS. Blank
   means "inherit via `ref`" (chains supported, circular/dangling refs throw a clear
   error). `majorplace` is the one pipe-separated multi-value column (`/w/` =
   `labial|dorsal`). Palatal-region segments (`/c/`, `/ʎ/`, `/j/`, `/i/`) are analyzed
   as purely `dorsal` rather than `coronal|dorsal` — a deliberate correctness choice,
   currently inert (no rule cell references `majorplace`'s `coronal`/`dorsal` values
   directly), but worth knowing if a future rule ever does. 165 rows currently loaded, including full aspirated/ejective/
   dental/retroflex series and explicit voiceless sonorant/vowel rows (`m̥`, `i̥`, etc.),
   so devoicing never needs to synthesize a ring-below diacritic on the fly.
   `SEG` (ipa→segment lookup), `CONSONANTS`, `ORAL_VOWELS`, `OBSTRUENTS`,
   `SONORANT_CONS`, and `VALUE_DICT` (see next point) are recomputed by
   `rebuildSegmentDerived()` any time `SEGMENTS` reloads.

2. **Natural-class resolution** (`VALUE_DICT`, `resolveClassPredicate`,
   `tokenizeClassPhrase`) — `VALUE_DICT` is built fresh from whatever's actually in the
   loaded `SEGMENTS` (every non-blank cell value → the column it came from), so the
   vocabulary a rules CSV cell can use is *whatever segments.csv currently defines*,
   nothing hardcoded. Lookups use **greedy longest word-sequence match** (most values
   are one word; a few, like `"nasal stop"`, are two). These two functions aren't used
   for rules CSV cells directly (see point 3) — they only back a handful of hardcoded
   internal lookups in `buildInventory` (`'voiced'`, `'aspirated'`, `'ejective'`,
   `'nasal'`).

3. **Feature-phrase grammar** (`compileFeatureAst`, `astPredicate`, `flattenAstAtoms`,
   `compileChangeSpec`, `applyChange`) — compiles `target`/`change`/non-blank
   `left`/`right` cells. A small recursive-descent parser turns a cell into an AST of
   `and`/`or`/`class`/`ipa`/`any` nodes: space-separated terms are **AND'd** (all
   required at once, regardless of feature column — `"voiced stop alveolar"` targets
   /d/ only, not /b/), `|`-separated terms are **OR'd** (`"C|V"` = any segment), AND
   binds tighter than OR by default (`"A B|C"` = `"{A B}|C"`), and `{...}` overrides
   that to force the other grouping (`"A {B|C}"`). Term order never matters either
   way. Each bare term first tries the natural-class lookup above (greedy up to 3
   words); if that fails, it's tried as a **literal IPA symbol** against `SEG` — this
   is what lets a cell name one specific phoneme directly (e.g. a "lateral raising"
   rule: target `l`, change `d`) instead of only ever naming classes.
   `astPredicate(ast)` turns the AST into a `seg => bool` predicate — used directly for
   `target` and for `left`/`right`. `compileChangeSpec(ast)` instead reduces a `change`
   AST to one of `{type:'literal', ipa}` (an IPA term was used — the output is that
   exact segment, no nearest-neighbor search) or `{type:'columns', columns}`
   (natural-class terms only — `{column: [values]}` shape, consumed by
   `findChangedSegment` via the `applyChange` wrapper, point 5). If a `change` cell has
   genuine top-level OR structure, only the first alternative is used (no shipped rule
   needs more than one change outcome). `flattenAstAtoms(ast)` ignores AND/OR structure
   and just lists the leaf class/ipa terms — used where a caller only needs "does this
   phrase mention column X anywhere" (e.g. `buildInventory`'s check for whether the
   selected rule already derives nasal vowels).

4. **`left`/`right` environment resolution** (`resolveSide`, `sideMatchesAt`) — no
   fixed environment enum. A cell is blank (no constraint, always satisfied), `"#"`
   (word edge — satisfied iff there's no segment on that side), or a feature phrase
   (point 3) compiled to a predicate. **Adjacency depends on the rule's category.**
   For every category whose name doesn't contain "harmony", `sideMatchesAt` only ever
   checks the *immediate* neighbor. For a matching category (flagged on the compiled
   rule as `longDistance: true` — see point 7 for detection), it instead scans outward
   from the target — skipping any number of intervening segments in that direction —
   until it finds a segment the predicate accepts, or runs off the edge of the word
   (fail); `"#"` is unaffected either way, since it names a position, not a class. The
   scan runs against the original UR array (not a progressively-updated SR) — this is
   sufficient even for multi-step spreading (e.g. `/kolãmitu/` → `[kolãmĩtũ]` under
   `left = "V nasal"`), since the scan simply keeps going past any non-matching
   segment until it reaches one that already qualifies or hits the start/end of the
   word. Any left/right context is expressible from the CSV with zero code changes.

5. **Applying a `change`** (`findChangedSegment`, wrapped by `applyChange`) — for the
   `{type:'columns', columns}` case (natural-class terms), one mechanism handles every
   transformation: given a segment and the change's `{column: [values]}` map, find the
   inventory segment satisfying those column values that best matches the source
   segment's *other* columns (place, manner, etc. — highest matching-column count
   wins). This single function correctly derives devoicing, voicing, spirantization
   (`"voiced continuant"` on a plosive finds the same-place fricative and voices it),
   nasalization, aspiration, and ejectivization, all from the same code path, entirely
   driven by `segments.csv`. If no segment in the loaded inventory satisfies the
   override, it returns the input unchanged (vacuous — e.g. an already-voiceless
   aspirated stop correctly produces no visible change under a devoicing rule). For the
   `{type:'literal', ipa}` case, `applyChange` skips `findChangedSegment` entirely and
   just returns `SEG[ipa]` directly — the literal symbol already fully specifies the
   output, no nearest-neighbor search needed.

6. **Inventory removal** (`compileRemovalPredicate`, `rule.removalPredicate`, applied
   in `generateDataset` — see point 8's retry loop) — `rules-dist.csv`'s
   `inventory removal` column (absent from `rules-alt.csv`) compiles through the exact
   same feature-phrase grammar as `target`/`left`/`right` (point 3: natural-class terms
   and/or literal IPA, AND/OR/braces), but with the **opposite blank default**: an
   empty cell means "remove nothing" (`() => false`), not "matches anything" — most
   rows leave it blank, so blank has to be a no-op, not "wipe the inventory." After a
   problem's phonemic inventory is rolled, every segment matching this predicate is
   filtered out before word generation uses it. This exists to keep a rule honestly
   allophonic despite `buildInventory` plausibly rolling in a near-neighbor segment
   that would otherwise let the rule's surface variant sneak in as an independently
   *contrastive* phoneme too — e.g. a final-devoicing rule's row can remove
   `voiced obstruent`, so a voiced stop can't exist in the underlying inventory purely
   by chance alongside the voiceless stop the rule itself devoices word-finally.
   Removed segments can still surface as **output** of a change (`applyChange`/
   `findChangedSegment` search the full global `SEGMENTS`, not the reduced per-problem
   inventory) — removal only ever affects what a UR can be *built from*, never what a
   rule can derive.

7. **Rules** (`RULES`, `RULES_BY_ID`, `RULE_CATEGORIES`, `RULE_ROWS`) — loaded from
   `data/rules-dist.csv`. Columns: `rule type,target,change,left,right,
   inventory removal,description` (`rules-alt.csv` is the same minus the
   `inventory removal` column). Neither file has a `rule` (name) column or an `id`
   column — a row's `id` is just its position in the file, assigned as `String(idx)`
   when `compileRuleRow(row, idx)` runs over `RULE_ROWS.map(...)`; nothing outside
   `RULES_BY_ID`/`state.ruleId` ever needs it, and no id is shown to a person.
   `loadRulesFromCSVText`'s "is this a real row, not a trailing blank line" check is
   `row.target && row.target.trim()`. `compileRuleRow` compiles `target`/`change` via
   `compileFeatureAst`/`astPredicate`/`compileChangeSpec`, `left`/`right` via
   `resolveSide`, and `inventory removal` via `compileRemovalPredicate` (point 6) into
   a `{id, category, description, targetPredicate, changeAst, changeSpec, left, right,
   removalPredicate, longDistance, targetStr, changeStr, leftStr, rightStr}` object.
   `longDistance` is `category.toLowerCase().includes('harmony')` (point 4 — note
   *includes*, not an exact `'vowel harmony'` match, so e.g. `"consonant harmony"`
   also qualifies). **Rule compilation depends on `VALUE_DICT`/`SEG`, which depend on
   `SEGMENTS`**, so rules are recompiled (`recompileRules()`) any time either
   `segments.csv` or `rules-dist.csv` (re)loads; `RULE_ROWS` holds the raw parsed rows
   so this is cheap.
   **A malformed row is skipped, not fatal.** `recompileRules()` compiles each
   `RULE_ROWS` entry inside its own `try`/`catch`; a row whose `target`/`change`/
   `left`/`right`/`inventory removal` cell contains an unrecognized term is logged to
   the console and skipped, while every other row still compiles normally (ids are not
   guaranteed contiguous when a row's been skipped — nothing depends on contiguity).
   If anything was skipped, module-level `rulesLoadWarning` is set to a short message
   naming `rulesFileLabel` (`'rules-dist.csv'` today — passed as
   `loadRulesFromCSVText`'s third argument by every current loader; a future
   `rules-alt.csv` loader would pass that instead), and `renderRulesLoadWarning()`
   displays it next to the "Generate problem" button. A clean reload clears the
   warning automatically (`recompileRules()` resets it to `null` at the top of every
   run).

8. **Phonemic inventory generation** (`buildInventory`, spec steps 3a–3u) — every
   generated *problem* gets its own random phonemic inventory, built by a long sequence
   of weighted coin-flips starting from `/p t k s m n r l j w i a u/`, several
   conditioned on which rule was selected (e.g. voiced obstruents are guaranteed to
   exist if a final-devoicing rule was picked; ejectives and aspirated plosives are
   mutually exclusive; nasalized vowels are suppressed if the selected rule *itself*
   derives nasalization by local assimilation — but not for a harmony-type rule, which
   legitimately needs a pre-existing nasal/oral contrast to spread from, so that
   suppression is gated on `!selectedRule.longDistance`). Every addition goes through
   `tryAdd`, which no-ops silently if that ipa isn't in the loaded `segments.csv` (one
   known gap: the spec calls for /ɨ/ at one point, which isn't in the shipped
   `segments.csv`, so that step is a silent no-op).
   **`generateDataset` wraps this in a retry loop** (`inventorySatisfiesRule`,
   `INVENTORY_ATTEMPT_CAP = 1000`): a raw `buildInventory()` roll, with inventory
   removal (point 6) applied on top, is rejected and re-rolled (consuming further
   draws from the same seeded `rng`, so still fully deterministic) unless it has at
   least one segment matching the rule's target and, for each of `left`/`right` that's
   a real class constraint, at least one segment matching that too — otherwise the
   rule could never visibly apply to any generated word no matter how many are
   sampled. This is rule-agnostic (not special-cased to any one rule/category), so it
   also protects against target/environment combinations nobody's written a rule for
   yet. Throws (naming the rule, suggesting a refresh or a different rule choice)
   rather than silently proceeding with a broken inventory if the cap is hit; both
   `generateBtn` and `addMoreBtn` catch that and `alert()` it (`addMoreBtn` also
   reverts `state.count` so a failed "add more" doesn't desync the shown count).
   A rule with an always-present target/environment (the large majority) resolves on
   attempt 1, so the loop is a no-op in the common case.
   `buildInventory`'s per-rule conditionals (`targetsObstruentStop`, `isLenition`,
   `isFinalDevoicing`, `ruleTargetsVtoNasal`) key off literal string comparisons
   against `rule.targetStr`/`rule.category`/`rule.changeStr` rather than anything more
   structural — fine for the current rule set, but if `rules-dist.csv` grows new
   categories, or the "obstruent stop"/"V→nasal" special cases need to generalize,
   these are the spots to revisit.

9. **Word templates + filling** (`buildBlankTemplate`, `fillTemplate`, spec steps 4–6)
   — a word template is a flat sequence of slots (`onset`, `V`, `medialCC`, `coda`),
   built maximal (`CVCCVCCVCCVC`-style) and then probabilistically deleted/reduced per
   rule-derived `onsetsOptional`/`codasAllowed` config (derived from the *selected
   rule's* `left`/`right` cells, spec 4a/4b). `medialCC` slots that survive reduction
   fill as sonorant+obstruent (spec 6b); everything else fills as one random consonant
   (6c) or vowel (6a). The syllable count decided at template-build time is preserved
   (`syllableCount`) even if later reduction changes what actually surfaces — this is
   what step 8a checks to decide short-column-only glosses.
   Filling draws from a **shuffle bag** (`makeShuffleBag(rng, arr)`) per fill role —
   one each for `ORAL_VOWELS`, `CONSONANTS`, `SONORANT_CONS`, `OBSTRUENTS` — built once
   per `generateDataset()` call and shared across every word in that problem's
   candidate pool (not reset per-word), rather than sampling with independent
   replacement. A shuffle bag shuffles the pool, hands out items front-to-back without
   replacement, and reshuffles/refills once about 75% of the current bag has been
   drawn, so no segment can come up a second time until nearly the whole inventory has
   had a turn — this keeps low-frequency segments (e.g. the sole `/w/` in a large
   consonant inventory) from clumping into the same word or several words in a row.
   **`ORAL_VOWELS`, despite the name, is every `CV==='V'` segment in the per-problem
   inventory `INV` — nasalized vowels included, not just oral ones** (`generateDataset`
   reassigns it from `INV` right before the fill bags are built; the module-level
   `rebuildSegmentDerived()` version is kept in sync the same way, though it's never
   itself consumed — it's always overwritten before any word gets filled). This matters
   for `vowel harmony`-category rules: `buildInventory` (point 8, spec 3u) deliberately
   keeps nasalized vowels in a harmony rule's inventory on the premise that one can
   appear underlyingly and spread nasality to neighboring vowels (point 4's long-distance
   environment scan). If the vowel-fill pool were oral-only, that nasalized vowel could
   sit in the inventory (and satisfy `inventorySatisfiesRule`'s gate, point 8) but could
   never actually land in a generated UR — so a harmony rule's `"V nasal"` environment
   could never be satisfied by any word, no matter the seed or how many words were
   sampled (every harmony problem would silently come back 0% valid). Drawing the
   nucleus pool from all of `INV`'s vowels, not just the oral subset, is what makes a
   nasalized vowel reachable as an underlying segment and lets harmony rules actually work.

10. **Profanity filter** (`wordMatchesProfanity`, spec 6d) — patterns like `nVɡ` are
    tokenized against the *loaded segment inventory* (not raw characters) so
    multi-codepoint segments like affricates match as one unit; `V` is a vowel
    wildcard.

11. **Rule application + tagging** (`applyRule`, `tagWord`, `demonstratedTargets`, spec
    7a–7c) — `applyRule` returns both the SR and which indices actually changed.
    `tagWord` uses that `changed` list (not just "did target+environment match") to
    decide `valid` — this matters for vacuous applications (point 5). If not `valid`,
    `tagWord` returns flags: `{ valid: false, negLeft, negRight, negOther,
    irrelevant }`. At every position where the target class matches: `negLeft` is set
    if the left side matches but the right doesn't; `negRight` if the right side
    matches but the left doesn't. `negOther` covers what's left: a target position
    where neither side matches, or — independent of any target match — a position
    elsewhere in the word where the full left+right environment holds but the segment
    there isn't a valid target (a valid environment holding an invalid target, per the
    spec's own `/palso/`/`/laso/` examples). A word can carry more than one flag (a
    multi-syllable word can be `negLeft` at one target position and `negRight` at
    another) — the flags aren't mutually exclusive. `irrelevant` is true only when none
    of the three neg flags are set.

12. **Quota selection** (spec 7d–7g, inline in `generateDataset`) — coverage-guarantee
    words (ones that between them demonstrate every distinct target segment the rule
    can produce, up to a cap) are selected first and are never sacrificed to hit the
    60/20/20 valid/negative/irrelevant split exactly (the coverage guarantee is a hard
    "at least," the split is a soft "about"). The bucket sizes are computed *around*
    however many coverage words that took, so the final total lands exactly on the
    requested `count` without a truncating shuffle at the end that could randomly cut
    a guaranteed example. The coverage pass itself stops once `selected.length >=
    count`, even mid-requirement — at very small counts (the UI floor is 6) with a
    rule that has many distinct targets, full coverage may not fit the budget, and
    honoring the literal requested count wins that tradeoff. Coverage is essentially
    always achievable at the default count (14) and above.
    **Negative-slot selection** checks `bothSidesSpecified = rule.left.kind !== 'any'
    && rule.right.kind !== 'any'`. When true, it splits the negative quota roughly
    evenly between `negLeftPool` and `negRightPool` (via a `takeUpTo(pool, wanted)`
    helper that skips words already claimed by another pool), backfilling shortfalls
    from the other side, then `negOtherPool`, then the general `negativePool` — this
    exists because, left undifferentiated, negative words skew hard toward whichever
    side of the environment is easiest for a random word to fail (e.g. a word-final
    right context is trivially "failed on the right" by nearly every word-medial
    target occurrence), so without the split one whole negative flavor could go
    almost entirely unrepresented. When a rule leaves either side blank (or leaves
    both blank), selection instead draws the full negative quota from
    `[...negLeftPool, ...negRightPool]` first — the "target matches, [specified] side
    doesn't" flavor, the more pedagogically informative one — falling back to
    `negOtherPool` and then `negativePool` only if that combined pool can't fill the
    quota alone; this exists because a blank side always trivially matches, so
    `negOtherPool` for a single-sided rule tends to be dominated by the
    less-informative "environment present, wrong target" flavor rather than "right
    target, wrong environment."

13. **Glosses** (`GLOSS_TABLE`, spec 8) — loaded from `data/glosses.csv`. Columns:
    `noun,adjective,verb,short`; each cell is `option1|option2|...`. One-syllable words
    draw only from `short`; everything else draws from `noun`/`adjective`/`verb`.
    `makeGlossPicker(rng)` tracks used **cells** (not options) per dataset generation,
    so a cell never repeats within one problem — this state is local to each
    `generateDataset()` call.

## Data loading (CSV files, no built-in fallback)

Two-path mechanism, for **four** files: `data/segments.csv`, `data/rules-dist.csv`,
`data/glosses.csv`, `data/morphemes.csv` (`data/rules-alt.csv` also exists on disk but
nothing fetches or loads it yet — see "Current scope"). The manual-pick UI for this
lives in the hidden Data Source panel (see "Current scope") but both paths still
function. Allophonic distribution needs segments+rules-dist+glosses; morphophonological
alternation needs morphemes+glosses+segments (segments.csv only for its base C/V
classification, to fill in affix/root syllables — see "Morphophonological alternation"
below) — `renderData()`/the Generate button check whichever set is relevant to
`state.problemType` rather than always requiring all four.

1. **Auto-fetch** (`tryAutoFetch()`) — tries all four relative to the page with
   `cache: 'no-store'` and a cache-busting `?v=` param; expected to fail under
   `file://`, logs each attempt to the console. Runs automatically on page load even
   with the panel hidden.
2. **Manual file picker** — "Load segments CSV" / "Load distribution rules CSV" /
   "Load glosses CSV" / "Load morphemes CSV" buttons, each independent. Currently
   unreachable by the person since the panel is hidden; only relevant if you un-hide it
   or wire up some other trigger.

`afterDataChange()` calls `recompileRules()` first (covers the segments-reloaded-
after-rules-already-loaded case), always invalidates the current problem (clears
`state.dataset`/`hints`/`phonesShown` and the test-your-own-word box) rather than
auto-generating, and gates the Generate button's own error-alert on **all three** of
`SEGMENTS.length && RULES.length && GLOSS_TABLE` being truthy.

### CSV schemas (current)

**`segments.csv`**: `ipa,ref,CV,sonorant,manner,continuant,nasal,lateral,voicing,
aspiration,glottalization,strident,majorplace,place,LABrounding,CORanteriority,
CORapicality,DORheight,DORbackness,tense`. Every non-blank cell is a natural-class
name (architecture point 1). `majorplace` is pipe-separated for multi-place segments
(`/w/` = `labial|dorsal`; oral vowels also carry `labial|dorsal`) — see architecture
point 1 for the palatal-region segments (`/c/`, `/ʎ/`, `/j/`, `/i/`) that are
single-value `dorsal` rather than multi-place. `ref` inheritance: chains supported,
circular/dangling refs throw. Unicode-escape notations (`ʃ`, `\u{0283}`, `U+0283`) work
in any cell via `decodeUnicodeEscapes`.

**`rules-dist.csv`** (allophonic distribution's rule file): `rule type,target,change,
left,right,inventory removal,description`. **`rules-alt.csv`** (morphophonemic
alternation's rule file, not yet loaded by anything) is the same *except it has no
`inventory removal` column*: `rule type,target,change,left,right,description`.
Neither file has a `rule` (name) or `id` column — a row's id is just its position in
the file. `rule type` is the category (`final devoicing`/`fortition`/`lenition`/
`assimilation`/`vowel harmony`/`special` currently in `rules-dist.csv` — `longDistance` environment
matching, architecture point 4, triggers for any category whose name contains
"harmony", not just an exact `"vowel harmony"` match). `target`/`change` are feature
phrases (point 3 — natural-class terms and/or literal IPA symbols, combined with
AND/OR/braces). `left`/`right` are blank / `#` / a feature phrase (point 4).
`inventory removal` (`rules-dist.csv` only) is also a feature phrase, but blank means
"remove nothing" rather than "matches anything" — see architecture point 6.
`description` is shown by the "Show full rule" hint.

**`glosses.csv`**: `noun,adjective,verb,short`. Each cell is `option1|option2|...`;
blank cells are skipped. See architecture point 13 for the selection algorithm.

**`morphemes.csv`**: `category,morpheme type,glosses,,,,` — only the first two columns
are named; the rest are a variable-length run of gloss cells (so this file is parsed by
a raw row tokenizer, `parseCSVRowsRaw`, rather than the header-keyed `parseCSV` —
see "Morphophonological alternation" below). Each row is one candidate paradigm for a
given `category`/`morpheme type` pair (e.g. noun/number has three rows offering
singular/plural/paucal, singular/plural, or singular/plural/dual). A gloss cell may
carry a leading `*` (this value may realize as a null affix — a bare-form candidate) or
`**` alone (the "plain"/no-derivation option — contributes no affix at all, always).
Parenthesized text after a gloss is tooltip material, shown on hover over the
corresponding column header in the rendered table (`morphoHeaderTooltip`).

### Extending via CSV vs. requiring code changes

- **CSV-only, no code changes needed:** adding/removing/editing segments (existing
  feature dimensions only); adding a new rule with any `target`/`change`/`left`/`right`
  expressible as natural-class phrases over the *currently loaded* `segments.csv`
  vocabulary; adding new gloss rows/options.
- **Requires a code change:** a genuinely new segment *feature dimension* (a new
  column beyond the current 18) — `SEGMENT_COLUMNS` and the various `s.CV`/`s.sonorant`
  spot-checks inside `buildInventory` would need updating; changes to the phonemic-
  inventory-generation spec itself (3a–3u) or the word-template spec (4–6); a new
  *kind* of gloss-selection rule beyond "short for 1-syllable, other columns otherwise."

## UI state (`state` object) and toggles

- `seed`, `ruleId` (concrete rule id actually used for the current dataset —
  dropdowns just pick what to use on the *next* generation), `count`, `dataset`,
  `format` (`table`/`list`/`latex`)
- `hints`: `ur`, `type`, `rule`, `highlightChanged`, `inventory` — all off by default.
- `phonesShown` — separate from `hints`, controls the "phones of interest" reveal box,
  scoped to `state.dataset.inventory` (this problem's own phonemic inventory).
- `showNumbers` (off), `bracketSR` (on), `quoteGloss` (on).
- `swapUrGloss` (off) — reverses the content-column order in every output format; see
  "Output formats" below.
- `useOfficialG` (on) — when off, every rendered IPA string gets ɡ (U+0261, official
  IPA script-g) swapped for the plainer g (U+0067) via the `dispIpa()` helper. Purely a
  display transform, applied at render time only — never touches `SEG` lookup keys,
  `tokenizeWord` matching, or anything else that identifies a segment internally, so
  toggling it can't affect generation or "test your own word" parsing (see "Test your
  own word" below).

Both `afterDataChange()` and the Generate button's click handler reset `state.hints`
to all-`false` and also clear the test-your-own-word input/result
(`el('tryWordInput').value = ''`, `el('tryWordResult').innerHTML = ''`) — formatting
toggles (`showNumbers`/`bracketSR`/`quoteGloss`/`swapUrGloss`/`useOfficialG`) are
deliberately left untouched by both, since those are presentation preferences, not
part of "the puzzle."

### Rule selection

There is only one rule-selection control: the "Rule type" dropdown, headed by
"Random," resolved at Generate-click time. `RULE_CATEGORIES` comes from the
`rule type` column of the loaded `rules-dist.csv` (currently `final devoicing` /
`fortition` / `lenition` / `assimilation` / `vowel harmony` / `special`).

**The actual specific rule is always picked pseudo-randomly, seeded** (not
`Math.random()`), from the type-filtered pool — `generateBtn`'s click handler does
`pool[Math.floor(makeRng(state.seed)() * pool.length)]`, where `pool` is `RULES`
filtered to the selected category (or the full `RULES` if the dropdown is on
"Random"). Same seed + same category selection always lands on the same specific
rule — a different category selection changes `pool` and so may legitimately land on
a different rule, but is itself just as reproducible for that seed+category pair.
This seeded pick is a separate `makeRng` instance from the one `generateDataset`
creates internally from the same seed value, so the one extra `rng()` call it
consumes doesn't shift or interact with the inventory/template/word/gloss draw
sequence at all.

### Seed panel

The seed input + roll (🎲) + copy (⧉) buttons live in the seed field of the single
"Problem setup" panel, alongside Problem type, Rule type, and Data set size. Rolling
picks a fresh random 7-digit seed; typing lets you pin an exact one. Same seed + same
rule type + same data set size always reproduces the same data set. This field has no
`.flabel` block-label above it (removed — it was a redundant second "Seed" sitting on
its own line, duplicating the inline lowercase `.seed-tag` "seed" already next to the
input); every other field in the panel keeps its `.flabel`. The field itself is shared
between both problem types (never toggled by `setProblemType`), so this applies equally
to allophonic and morpho generation.

### Hints panel

Six hint controls, in a 2-column CSS grid (`grid-template-columns: repeat(2, 1fr)`)
that fills **row-major** (item 1 → row 1 col 1, item 2 → row 1 col 2, item 3 → row 2
col 1, etc.) — DOM order directly determines the visual left/right column assignment.
Current DOM order and resulting layout:

| left column | right column |
|---|---|
| Show phones of interest (`showPhonesBtn`) | Show phoneme inventory (`hintInventoryBtn`) |
| Show rule type (`hintTypeBtn`) | Highlight unfaithful allophones (`highlightChangedBtn`) |
| Show full rule (`hintRuleBtn`) | Show URs (`hintUrBtn`) |

**If asked to reorder these, remember the row-major fill** — interleave the desired
left/right sequence as left1, right1, left2, right2, left3, right3 in the DOM, don't
just list left-column items followed by right-column items.

"Show phoneme inventory" (`hintInventoryBtn` / `state.hints.inventory`) reveals this
problem's full generated phonemic inventory in `/…/`-wrapped, space-separated order
(matching `segments.csv` file order, e.g. `/p t k q m n f s x h r l i e a o u/`),
respecting the `useOfficialG` display toggle like everything else. Rendered in
`renderHints()` right after the "phones of interest" box, gated on `state.dataset`
existing (like all the other hints).

### Test your own word

Label text: "Test your own word! Type a UR, then apply the hidden rule". Built on
`tokenizeWord` + `applyRuleToWord`. Input and result box are cleared on every new
"Generate problem" click.

**`tokenizeWord` silently normalizes typed "g" (U+0067) to IPA "ɡ" (U+0261) before
matching, independent of the "Use IPA [ɡ]" checkbox.** The very first thing
`tokenizeWord(str)` does is `str.replace(/g/g, 'ɡ')` — before the `{}`-vs-greedy-match
logic runs, so it covers both `g` and `{g}`. This is a safe unconditional substitution
because no segment's `ipa` string in `segments.csv` ever contains a literal ASCII "g"
for any other purpose. Deliberately independent of `state.useOfficialG`/`dispIpa()`
(see "Output formats") — that toggle only ever controls how an already-resolved `ɡ`
segment gets *rendered* back out (both the UR echo via `ipaStr`→`segsToMarked` and the
SR route through `dispIpa`). The net effect: a person can type either shape of the
letter without checking the toggle first, and the result always comes back in
whichever shape the toggle currently calls for.

## Output formats

All three formats (`renderTable`, `renderList`, `renderLatex`) share a
`contentColumns(showUr)` helper: builds `['ur','sr','gloss']` (or `['sr','gloss']` if
the UR hint is off), then reverses it if `state.swapUrGloss` is checked. The row-number
column, if shown, is never part of this list — it's a row index, not word content, and
always stays leftmost.

- **Table**: headers are **"UR"**, **"SR"**, **"gloss"** (lowercase). Column order
  follows `contentColumns()`. Gloss cells use curly single quotes ‘…’ (not straight
  `'…'`) when "Quote glosses" is checked. Times New Roman throughout.
  **`renderTable()` splits into two side-by-side `<table>`s once there are more than 4
  words** (`ds.words.length <= 4` stays a single table — never actually reachable from
  the UI, whose count floor is 6, but kept as a guard). Words are divided "snake"-style,
  not interleaved — `words[0..mid)` (`mid = Math.ceil(n/2)`) go in the left table
  numbered `1..mid`, `words[mid..n)` go in the right table continuing the numbering from
  `mid+1`, so reading order stays top-to-bottom-then-next-column like a printed word
  list. Both tables are built by a shared `buildTable(words, startNum)` closure over the
  same `cellFor`/`headerFor` used for the single-table case, so every existing toggle
  (numbering, UR hint, bracket/quote/swap, highlight-changed) applies identically to
  both halves. The two tables are wrapped in `<div class="wordset-columns">`, a CSS grid
  (`grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`) that shows two columns
  once the data card is wide enough for both at their 300px minimum, and collapses to a
  single column (second table wraps below the first) otherwise — purely intrinsic to
  available width, no JS resize-listener. List and LaTeX are untouched (single
  contiguous block each, since both are meant to be copy-pasted as one piece).
- **List**: plain-text lines built by walking `contentColumns()` and inserting a
  connector between adjacent parts: a `→` between UR and SR when UR comes first, a `←`
  when swap has put UR *after* SR (so the arrow always points from UR to SR regardless
  of which side it's displayed on), otherwise a single space. Gloss also gets curly
  quotes here.
- **LaTeX**: same `contentColumns()` order drives the column spec, header cells, and
  row cells alike. The UR header is always `\multicolumn{1}{c}{UR}`-wrapped, since its
  column is always specially formatted with `/…/`. SR/gloss headers are
  multicolumn-wrapped only when their respective bracket/quote toggle is active.
  LaTeX uses its own `` `…' `` quote convention for glosses.

`srHtmlFor()` and `ipaStr()`/`segsToMarked()` both route every displayed ipa character
through `dispIpa()`, so the `useOfficialG` toggle affects every format uniformly
without each renderer needing its own logic. The "test your own word" result builder
(a separate small block of code, not going through `srHtmlFor`) calls `dispIpa()`
directly for the same reason.

## Internal segment marking, and the tokenizer (for "test your own word")

`segsToMarked`/`stripMarks`/`ipaStr` implement the canonical `{ipa}{ipa}...` internal
string form; `tokenizeWord` parses free-typed input (explicit `{ipa}` groups plus
greedy longest-match fallback, with the g/ɡ normalization described under "Test your
own word"). `segsToMarked` applies `dispIpa()` per segment (see "Output formats") — a
display-time concern only, layered on top of the `{…}`-marking/stripping logic.
`applyRuleToWord` is a thin alias for `applyRule`.

## Morphophonological alternation

**Status.** Paradigm structure is fully real (category, morpheme types, cross-product
combos, agglutinating/fusional, bare-form selection), and every affix/root slot is
filled with real phonemes — but always from a fixed base inventory, and no alternation
rule is applied across the morpheme boundaries yet. See "Immediate next steps for
alternations" below for the planned rule → inventory → word-building sequence.

**UI integration.** `ptMorpho`/`ptAllophonic` toggle `state.problemType` via
`setProblemType(type)`. Controls not wired up for the CURRENT problem type are greyed
out (`.disabled`), never hidden — the panel layout never shifts when you switch:
disabled for morpho are "Rule type", "Show phones of interest", "Show phoneme
inventory", "Show rule type", "Highlight unfaithful allophones", "Show full rule", and
"test your own word" (all allophonic-only — no rule/inventory exists for morpho yet).
"Show URs", "Data set size", and "+ Add more data" are NOT disabled for morpho — both
pipelines use them (see below). The one exception to "greyed, not hidden" is the
reverse pair, "Show morphemes"/"Highlight roots" (morpho-only hint buttons, at the
3rd/4th position in the Hints grid, right after "Show phones of interest"/"Show
phoneme inventory") — these are fully `display:none`d for allophonic, since there's no
morpheme/root structure there for them to act on.

The formatting toolbar (Table/List/LaTeX, Number data, Bracket SRs, Quote glosses, Swap
SR & gloss, Use IPA [ɡ]) is fully shared between both pipelines — same `state` fields,
same event handlers, nothing duplicated. "Use IPA [ɡ]" has no visible effect on morpho
yet since morpho syllables are built from `BASE_PHONEME_IPAS`, which never contains ɡ.

**Data sources.** `morphemes.csv` (category → morpheme type → candidate gloss rows —
see "CSV schemas"), `glosses.csv` (root glosses, reusing `GLOSS_TABLE`), and
`segments.csv` (just for its `CV` classification, to fill affix/root syllables — no
per-problem rolled inventory or rule yet). `renderData()`/the Generate button gate on
`MORPHEME_ROWS_BY_CAT_TYPE.size && GLOSS_TABLE && SEGMENTS.length`.

**Pipeline** (`generateMorphoProblem(seed, rowCount)`, seeded via `makeRng(seed)`):

1. Category — noun/verb/adjective, equal probability.
2. Two of that category's morpheme types (`pickTwoMorphemeTypes`), in canonical
   (morphemes.csv file-order) sequence regardless of draw order — this also decides
   column order (first-picked type varies slower/outer) and which affix ends up
   adjacent to the root when both land on the same side.
3. One candidate row per type → full cross-product of the two rows' gloss cells. 5 or
   fewer: every combo becomes a column. More than 5: keep 5 at random (forcing the
   bare form, if any, into the kept set) in original paradigm order, not shuffled
   (`shownCombos`, resolved after bare-form selection but before `buildMorphoShape`).
4. **Agglutinating vs. fusional**, 50/50, except a run involving "derivation" is
   always forced agglutinating (fused derivation+inflection isn't modeled).
   Agglutinating rolls prefix/suffix independently per type (`languageInfo.affixes`) —
   opposite sides and same-side-either-way are all legitimate, no forced separation.
   Fusional rolls one side for the whole fused morph (`languageInfo.fusedSide`).
5. **Bare-form selection**: a combo is eligible only if both gloss cells carry a
   leading `*` (`**` always counts). 50/50 chance one exists; picked uniformly from
   eligible combos. At most one per generated table.
6. `buildMorphoShape(languageInfo, combo, isBare)` builds an ordered array of TOKENS,
   not a finished string: `{kind:'affix', text}` per overt slot (`**` contributes no
   token at all; bare combos get `text:'Ø'`) plus exactly one `{kind:'root'}` marking
   where the lexical root goes. `morphoRenderWord` (see "Rendering") turns tokens +
   one row's actual root into the displayed word, per ROW rather than per combo,
   since the root differs row to row while the affix tokens don't.
7. Root glosses via `makeRootGlossPicker(rng, category)` — like `makeGlossPicker`'s
   `otherGloss()` but scoped to one `GLOSS_TABLE` column, with its own "used cell"
   tracking local to one `generateMorphoProblem()` call.
8. Row count is the caller-supplied `rowCount`, backed by `state.morphoCount` (see
   "Data counts" below).

**Real phonemes.** `BASE_PHONEME_IPAS` (`['p','t','k','s','m','n','r','l','j','w','i',
'a','u']`) is the same literal array `buildInventory` seeds every allophonic problem
from — one shared source of truth instead of two copies. `buildMorphoCvPool()` filters
it against `segments.csv`'s `CV` classification into `{C:[...], V:[...]}` (throwing if
either side comes up empty), kept as its own function — not inlined into
`generateMorphoProblem` — specifically so swapping in a real rule-dependent rolled
inventory later (see "Immediate next steps") only touches this one function.
`randomCV()` is `choice(rng,cvPool.C) + choice(rng,cvPool.V)`; `randomRoot()` is
`randomCV() + randomCV()` (a fixed CVCV root).
- **Agglutinating**: each DISTINCT non-empty cell gets one `randomCV()`, reused
  everywhere that cell's text appears (`rowPairWithForms` builds fresh cell copies so
  nothing mutates the cached rows in `MORPHEME_ROWS_BY_CAT_TYPE`, which are shared
  across every future call).
- **Fusional**: each COMBO gets its own independent `combo.fusedForm` — no sharing
  even between combos with a gloss in common, since a fused morph is one indivisible
  piece, not a sum of independently-meaningful ones.
- Each row also gets its own `root: randomRoot()` (see pipeline step 6/7), so every
  column for that row shows the same root — only affixes vary column to column.
- Bare combos always get an affix token with `text:"Ø"` regardless of what form was
  actually assigned to that cell/combo — `morphoRenderWord` decides how `"Ø"` displays.

**Rendering.** `morphoRenderWord(tokens, rootText, opts)` substitutes one row's root
into one combo's tokens: `opts.showMorphemes` false (default) concatenates with no
separator and drops a `'Ø'` affix token silently (a null morpheme has no phonetic
content); true hyphen-joins instead and shows `"Ø"` literally. `opts.highlightRoot`
wraps the root in `<span class="root-highlight">`; `opts.escapeHtml` runs each piece
through `escHtml` first — both only meaningful with table format. `morphoCellRaw(col,
row)` (plain text — List/LaTeX and the Table format's gloss column) and
`morphoCellHtml(col, row)` (HTML, table-only, the only one that passes
`highlightRoot: state.morphoHints.highlightRoots`) both wrap `morphoRenderWord` this
way, then apply "Bracket SRs" around the result identically either way.

Three format renderers (`renderMorphoTableFormat`/`renderMorphoList`/
`renderMorphoLatex`) mirror the allophonic Table/List/LaTeX toggle exactly
(`state.format`, dispatched in `renderData()`), sharing `morphoContentColumns(p)` for
column order (see below). A caption line names the category, the two morpheme types,
and `describeMorphoLanguage`'s human-readable language description ("agglutinating,
opposite sides" / "agglutinating, same side (left/right)" / "fusional, same side
(left/right)"). Table format's word-shape cells (`.morpho-shape`) now match `.ipa`'s
font treatment exactly (inherited Times New Roman, `font-size:19px;
letter-spacing:.02em;`, plus `white-space:nowrap`) instead of an earlier monospace
override, since morpho word data is real phonemic content now — distribution and
alternation data should read as the same kind of thing. Table format never splits into
side-by-side sub-tables (that's for long word lists, not many grammatical columns);
List is one line per root; LaTeX reuses the allophonic export's `tabular`/`multicolumn`
conventions.

**Column order** (`morphoContentColumns(p)`): `[rootUr?, combo1, ..., comboN, gloss]`
normally (`rootUr` only exists while "Show URs" is on — see below); "Swap SR & gloss"
relocates ONLY the gloss/rootUr columns to the opposite ends
(`[gloss, combo1, ..., comboN, rootUr]`) rather than reversing the whole array, since a
full reverse would also scramble the combo columns' own paradigm order, which must stay
stable regardless of the swap toggle.

**Header tooltips** (`morphoHeaderTooltip`/`morphoColHeaderHtml`): a `<th>` with
parenthesized tooltip text on either gloss cell gets the standard
`.tooltip-host`/`.custom-tooltip` treatment, but opens DOWNWARD (`.tooltip-below`)
rather than the app's usual upward — `.morpho-scroll`'s `overflow-x:auto` forces
`overflow-y:auto` too (a CSS quirk: an element can't have one axis `visible` and the
other not), which would otherwise clip a tooltip opening above the header row. The
shared `.custom-tooltip` rule also resets `text-transform`/`letter-spacing`/
`font-weight`, since living inside a `<th>` would otherwise leak that element's
uppercase/bold styling into the tooltip text.

**Layout** (table format only): `.morpho-shape`/`.gloss` cells are `white-space:nowrap`
(never break mid-word); header cells are the opposite (`white-space:normal;
max-width:140px`, so long combined labels wrap instead of forcing the column wider).
`table.wordset.morpho-table` is `width:auto; min-width:100%` (not the allophonic
table's forced `100%`), wrapped in a scrolling `<div class="morpho-scroll">` so the
panel scrolls horizontally rather than squeezing the data.

**Show URs for alternations.** `hintUrBtn`/`state.hints.ur` is shared with the
allophonic pipeline and now does two things for morpho: adds a `rootUr` column (each
row's `root`, slash-wrapped, unconditionally — like the allophonic UR column, not tied
to "Bracket SRs") via `morphoContentColumns`; and, table format only, adds a
`.morpho-header-ur` line under each combo header via `morphoHeaderUrHtml(languageInfo,
combo)`. That function reuses `combo.shape` (so a bare combo's line automatically
shows `"Ø"` too, no separate logic) to show the combo's own affix content as an
underlying form: fusional shows just the one affix with a directional hyphen (`-ja`
suffix / `mo-` prefix, no root placeholder — a fused morph isn't a linear
root+affix sequence); agglutinating shows every token hyphen-joined with the root slot
as small-caps `ROOT` (`.smallcaps`, `font-variant-caps:all-small-caps`, since the real
root differs row to row and a header can't show one row's value) — e.g. `mo-ROOT-la`
or `tu-ko-ROOT`. `morphoColHeaderHtml` takes a third `languageInfo` argument purely for
this (List/LaTeX never call it). `state.hints.ur` resets to `false` on every new
morpho problem and every data reload, same as allophonic.

**Hints: Show morphemes / Highlight roots.** `state.morphoHints = { showMorphemes,
highlightRoots }`, both off by default, reset on every new problem/data reload exactly
like `state.hints`. "Show morphemes" (tooltip: "Reveal morpheme boundaries") toggles
the hyphenated-vs-concatenated rendering above, across all 3 formats — it's structural,
not a highlight, and always shows the SR side (whatever "Show URs" is doing is
separate). "Highlight roots" (tooltip: "Highlight root morphemes in each word") wraps
the root in `.root-highlight` (`background: rgba(var(--gold-rgb),0.3)` — a background,
deliberately not a text-color change like `.changed`, so the two can eventually layer
without clashing once alternation-rule highlighting exists) — table format only, same
precedent as "Highlight unfaithful allophones". Both buttons' `active` class is kept in
sync by `renderHints()` (now also called from the morpho generate-button branch).

**Data counts.** `state.morphoCount` (default `6`) is the morpho counterpart to
`state.count` (default `14`), sharing the SAME `#wordCountInput`/`#addMoreCount`/
`#addMoreBtn` controls rather than duplicating them (`clampInt`, `6–30` for generate,
`1–20` for add-more, same as allophonic) — `setProblemType` swaps which count
`#wordCountInput` displays. "+ Add more data" for morpho just calls
`generateMorphoProblem(seed, morphoCount + addN)`: every `rng()` draw before the row
loop (category/types/rows/combos/language/bare-form/per-morpheme forms) happens before
`rowCount` is ever consulted, so the first N rows of any regeneration are always
byte-identical to a smaller run's — "adding more" is regenerate-bigger-and-keep-
what's-showing, exactly like the allophonic pipeline already works, not a separate
append-only code path.

**`morphemes.csv` loading**: parsed by `parseCSVRowsRaw` (a raw row tokenizer), not the
header-keyed `parseCSV` the other three files use — its gloss columns are unlabeled and
variable-count row to row, so a header-object mapping would collide multiple
blank-named columns into one key. Feeds `MORPHEME_ROWS_BY_CAT_TYPE` (`"category||type"`
→ candidate rows) and `MORPHEME_TYPES_BY_CATEGORY` (each category's types in
first-seen file order).

## Immediate next steps for alternations

Three sequential steps, each a hard prerequisite for the next — mirror the allophonic
pipeline's existing rule → inventory → word pattern rather than inventing a new one:

1. **Rule selection.** Load `rules-alt.csv` (exists on disk, unused — currently a
   duplicate of `rules-dist.csv` minus the `inventory removal` column) via a loader
   parallel to `loadRulesFromCSVText`, and pick one rule per problem the same way
   allophonic does: seeded off `state.seed`, optionally narrowed by category. The
   "Rule type" dropdown is currently disabled for morpho and reads from
   `RULES`/`RULE_CATEGORIES` (allophonic-only) — it needs its own morpho-side rule
   pool, or `state.problemType`-awareness the way `renderData()`/Generate already have.
2. **Phoneme inventory building, depending on the rule.** Once a rule is picked, roll
   a real per-problem inventory it can actually demonstrate — the job
   `buildInventory`+`inventorySatisfiesRule` already do for allophonic (retry against
   `INVENTORY_ATTEMPT_CAP` until the roll has a segment matching the rule's target and,
   for each specified side, its environment). This replaces `buildMorphoCvPool()`'s
   current fixed `BASE_PHONEME_IPAS` filter — deliberately its own function (see "Real
   phonemes" above) so this swap stays localized rather than requiring surgery inside
   `generateMorphoProblem`.
3. **Word building, depending on the inventory.** With a real inventory, affix/root
   syllables should draw from IT rather than the fixed base set, and the selected rule
   needs to actually apply across the morpheme boundaries `buildMorphoShape` already
   lays out (concatenate the UR-level tokens, run something like
   `applyRule`/`applyRuleToWord` over the result, keep both the UR and the resulting
   SR). This is where "Show URs"'s existing UR/SR plumbing (root-UR column, header UR
   annotation) stops being cosmetic — right now a word's UR and SR are identical
   because nothing between them changes anything; once a rule applies, they'll
   genuinely differ, and the display machinery for showing both is already built.

## Tooltips

Every tooltip in `index.html` and `about.html` uses the same custom CSS hover/focus
tooltip — the native `title="..."` attribute isn't used anywhere in either file.
Necessary in at least one spot (the "Use IPA [ɡ]" checkbox tooltip needs to render a
double-storey `g` in a serif font inline with normal text, which a native OS tooltip
can't do), and used everywhere else for visual consistency.

**The mechanism**, defined once per file (`index.html`'s copy also has the
`.glyph-serif` helper class the g-toggle tooltip needs; `about.html`'s copy doesn't):
- `.tooltip-host{ position:relative; }` — applied to whatever element should trigger
  the tooltip on hover.
- `.tooltip-host .custom-tooltip{...}` — the tooltip itself: `position:absolute;
  bottom:calc(100% + 9px); left:0;`, invisible by default (`opacity:0;
  visibility:hidden;` plus a small `translateY` offset), `pointer-events:none` so it
  never intercepts clicks meant for the control underneath/behind it.
- `.tooltip-host:hover .custom-tooltip, .tooltip-host:focus-visible .custom-tooltip,
  .tooltip-host:has(:focus-visible) .custom-tooltip{...}` — fades and slides into
  view. **Uses `:focus-visible`/`:has(:focus-visible)`, not `:focus-within`** —
  `:focus-within` matches on *any* focus in the subtree, including the focus a
  `<button>`/`<a>`/checkbox retains after being clicked, which would leave a tooltip
  stuck open after a click until focus moved elsewhere entirely. `:focus-visible`
  matches keyboard-navigation focus (Tab) but not ordinary mouse-click focus, so hover
  alone controls visibility for mouse users (closes the instant the cursor leaves,
  clicked or not) while Tab-focus still shows the tooltip for keyboard users.
  `:has(:focus-visible)` covers tooltip-hosts that wrap a focusable descendant (an
  `<input>`/`<select>`) rather than being focusable themselves. Requires `:has()`
  support (all evergreen browsers) — if that ever needs to change, the fallback is
  reintroducing `:focus-within` just for the wrapper-host cases while keeping
  `:focus-visible` for the directly-focusable ones.
- Each tooltip element also carries `role="tooltip"` and a unique `id`, and the
  triggering control has a matching `aria-describedby` pointing at that id.
- `.tooltip-host.tooltip-left .custom-tooltip{ left:auto; right:0; }` — an optional
  modifier, defined right after the base mechanism in both files. The default
  `left:0` anchor grows the tooltip rightward from the host's left edge, which is fine
  for most controls but pushes the tooltip off the edge of the panel/viewport for a
  host that itself sits at the *right* edge of its row. Adding `tooltip-left` flips the
  anchor to the host's right edge instead, growing the tooltip leftward. Currently used
  by the theme switch (top-right of `.hero`, both files) and, in `index.html` only, the
  "Apply rule" button (right end of the test-your-own-word row). Any other tooltip host
  that turns out to sit at a right edge should get the same class rather than a
  one-off fix.

**Two different markup shapes, depending on what kind of element needs the tooltip:**
- **`<button>` and `<a>`** can hold children, so `tooltip-host` goes directly on the
  element itself, and the `.custom-tooltip` is added as a literal child (a `<span>` for
  buttons, since a `<button>`'s content model is phrasing content only; `<a>` is
  "transparent" and can take a `<div>` or `<span>` either way).
- **`<input>` and `<select>`** are replaced elements — they can't contain child nodes
  at all — so they need a small wrapping element instead. Where the control already
  sat alone inside its own container (every checkbox's `.checkline` div), `tooltip-host`
  goes on that existing container and the tooltip `<div>` is a third child. Where a
  control shares its row with siblings (the seed input alongside its 🎲/⧉ buttons; the
  rule-type/word-count/add-more number inputs; the "test your own word" text input
  alongside its "Apply rule" button), a minimal `<span class="tooltip-host">` wraps
  *just that one input*, with an inline `display` chosen to preserve the original
  flex/width behavior — never the whole shared row, since that would make hovering
  anywhere in the row show one specific control's tooltip.

Any future control that needs a tooltip should follow the same `tooltip-host`/
`custom-tooltip` shape rather than reaching for `title="..."`.

## Theming (dark/light)

Both `index.html` and `about.html` support a dark ("chalkboard") and a light ("paper")
theme, toggled by a slider control (`Dark Theme` / `Light Theme` labels flank it) in
the top-right of `.hero`. Dark is the default and starting palette. The two files
implement this identically but independently — each is fully self-contained, no shared
assets.

**Mechanism:** everything routes through CSS custom properties in `:root` (dark
values) and an `html[data-theme="light"]{...}` override block right after it (same hex
values in both files, so the two pages look identical in either theme). `--bg`,
`--panel`, `--chalk`, `--gold`, `--sage`, `--red-pen(-bright)`, `--shadow`, etc. all
get re-tuned per theme. `--gold`/`--sage` are used two different ways — as *text*
color (against the page/panel background) and as a *button background* under fixed
near-black text — and those two roles want opposite lightness in light theme, so
they're split into theme-tuned tokens (`--gold`, `--sage` — for text) and
theme-*invariant* tokens (`--gold-btn`, `--sage-btn`, `--gold-hover` — always the
original dark-theme values, since near-black text on those values already has
excellent contrast regardless of the surrounding page). `applyTheme(theme)` sets
`data-theme="dark"`/`"light"` on `<html>`, which is all the CSS needs — no per-element
JS styling.

**Persistence** uses two mechanisms together, because `localStorage` alone can't
guarantee `index.html` and `about.html` agree: pages opened via `file://` (which this
app is designed to support, with no server) are sometimes partitioned by the browser
into separate storage per file — notably in Safari — so the two pages can't always
assume they share a `localStorage` bucket even though they're one app.
1. `localStorage` (key `phonogenesisNovaTheme`, read/write wrapped in try/catch — same
   defensive posture as the rest of the app around storage/fetch APIs that can throw
   under unusual browser/security settings) — ordinary "remember it for next time"
   persistence.
2. A `#theme=light`/`#theme=dark` URL hash — read on load via `themeFromHash()`
   (`location.hash.match(/theme=(light|dark)/)`) and treated as **authoritative over
   `localStorage`** when present. `setThemeLinkHashes(theme)` rewrites every element
   matching `[data-theme-link]` — the "About" button in `index.html`; the "← Back to
   app" link and "Launch Phonogenesis Nova" button in `about.html`, all pointing at the
   other page — so that following a link always carries the current theme along,
   regardless of whether `localStorage` is actually shared. Every toggle also calls
   `history.replaceState(null, '', '#theme=' + theme)` to keep the *current* page's own
   URL in sync (reload-safe, shareable/bookmarkable) — wrapped in try/catch since this
   isn't load-bearing for the cross-page handoff itself (that works purely through
   `setThemeLinkHashes` rewriting `href` attributes, independent of the History API).

Both cross-page links use `target="_blank"`, so the handoff is "open a new tab whose
URL already has the right `#theme=...`" — the new tab's own `loadInitialTheme()` picks
it up on load, the same as if the URL had been typed or bookmarked directly.

## The About page (`about.html`)

A separate, self-contained HTML file living alongside `index.html` (same directory) —
not a panel or modal inside the app, a genuinely different page. The app's "About"
button (top of `index.html`, next to the `<h1>`) links to it with
`target="_blank" rel="noopener"`, so it opens in a new tab rather than navigating away
from an in-progress problem.

Content is adapted from the project's public description page
(`sanders.phonologist.org/Phonogenesis-Nova/`): what the tool is and who it's for, the
bullet list of what's new versus classic Phonogenesis, a "Launch" button, how to cite
Phonogenesis Nova, and background/citation info for the classic version it replaces
(funding, original dev team, and a link to where the classic version still lives).

Styling reuses `index.html`'s theme rather than inventing a new one — same CSS custom
properties (`--bg`, `--panel`, `--gold`, `--sage`, etc., including the full dark/light
theme system — see "Theming" above), same Google Fonts `<link>` (Spectral for the
`<h1>`, IBM Plex Mono for the small-caps section labels, IBM Plex Sans for body text),
same `.panel`/`.btn`/`.footnote` conventions — just a narrower single-column `.shell`
(820px vs. the app's 1180px) since this is a reading page, not a workbench, plus a
couple of about-page-only pieces: a `.citation` block style (dashed border, monospace,
for the two citation strings) and a `.cta-row` for the "Launch" button.

Internal links between the two pages: the About button in `index.html` points to
`about.html`; the "← Back to app" button and the "Launch Phonogenesis Nova" button in
`about.html` both point to `index.html`, all three with `target="_blank" rel="noopener"`
and all three participating in the theme handoff (`data-theme-link`, see "Theming").
`about.html`'s footer is the same "©2026 Nathan Sanders" line `index.html` has, with
the homepage link living on the "Nathan Sanders" name inside the copyright line.

## Known limitations / caveats

- The `/ɨ/` gap (spec step 3r references it; `segments.csv` doesn't have it) —
  harmless (silently skipped via `tryAdd`) but worth flagging if the CSV is revised
  again.
- Coverage-vs-count tension at small counts — coverage is capped at `count`, which
  means the *pedagogical* guarantee can degrade right at the UI's count floor (6) for
  rules with many distinct targets. Not surfaced to the user in any way if coverage
  came up short.
- `buildInventory`'s per-rule conditionals key off literal string comparisons against
  `rule.targetStr`/`rule.category`/`rule.changeStr` (see architecture point 8) — fine
  for the current rule set, but worth revisiting if new rule categories or target
  patterns are added.
- No deletion/epenthesis rules yet, so the "Ø" case from the original spec (for "show
  phones of interest") isn't exercised anywhere.
- "Add more data" doesn't guarantee the first N words stay identical when the count
  grows — the quota/coverage/shuffle-based selection depends on `count` itself. Same
  seed + same rule + same count is still fully deterministic; it's specifically the
  *incremental growth* property that doesn't hold.
- The Data Source panel is hidden via inline `display:none` rather than removed or
  conditionally rendered — trivially reversible, but if the app ever needs the panel
  gone *and* the auto-fetch behavior gone too (e.g. a fully offline/embedded build),
  that'd need actual code removal, not just un-hiding.
- `.icon-btn:hover` pairs `--chalk` text over `--gold-dim` background at fairly low
  contrast (~2.5:1 dark theme, ~1.9:1 light theme) — a brief hover state on small
  icon-only buttons (🎲/⧉), not persistent UI, so left alone, but worth a proper fix
  if this area gets touched again.

## Not yet built (still on the roadmap)

- Rule-driven morphophonological alternation: rule selection from `rules-alt.csv`,
  a rule-dependent rolled phoneme inventory, and applying the rule across morpheme
  boundaries — see "Immediate next steps for alternations" for the full three-step
  plan. Also still no syllable-STRUCTURE variety (every root is exactly CVCV, every
  affix exactly CV, regardless of category/type).
- Multiple simultaneous/ordered rules in one problem
- A "why did this word get this tag" debug/explain view (would help verify 7a–7c by
  eye without opening devtools)
- Surfacing coverage shortfalls (see "Known limitations") to the user somehow
- Some way back into the Data Source panel for people who actually want to load custom
  CSVs, now that it's hidden by default (a settings/gear icon toggle, maybe)

## Style/product notes

- Visual theme: dark "chalkboard" palette by default (deep slate background,
  chalk-white text, gold accent, sage-green secondary, dusty red-pen accent for
  corrections/highlights), with a "paper" light theme available (see "Theming").
  Headings in Spectral (serif, italic), UI chrome in IBM Plex Sans/Mono, phonetic data
  in Times New Roman for correct diacritic rendering.
- Tagline (the `.eyebrow` line above the title): "A revised application for
  generating novel phonological data."
- **"About" link**: a small button-styled `<a>` next to the `<h1>` title
  (`target="_blank" rel="noopener"`), pointing to the local `about.html`. Sits inside a
  flex row with the `<h1>` (`align-items:baseline`) so it reads as attached to the
  title rather than floating elsewhere in the header.
- **Footer copyright**: a `.footnote` paragraph reading "Phonogenesis Nova is ©2026
  Nathan Sanders. All rights reserved," alongside the "synthetically generated..."
  disclaimer footnote — both share the same centered, small, faint-text styling.
- Keep the red, pulsing-glow convention for "this differs from the input" (not a
  static underline) if asked to touch styling again — it's the app's signature, is
  table-view-only, and is user-controllable via the highlight hint rather than a fixed
  default.
- Data source panel has three independent load buttons/status lines (segments, rules,
  glosses) and is currently hidden (see "Current scope" and "Known limitations") —
  keep them visually identical/parallel if you add a fourth data file some day, and
  remember it's hidden, not gone.
- **The setup column (`.setup-col`, wrapping the Data source + Problem setup panels)
  uses `display:flex; flex-direction:column; gap:18px` instead of the general
  `.panel + .panel{ margin-top:18px }` sibling rule.** That general rule matches on DOM
  adjacency regardless of `display:none`, so with the Data source panel hidden, Problem
  setup was still inheriting an 18px top margin from a "previous panel" that was taking
  up zero visible space — pushing it out of alignment with the Hints panel at the top of
  the workbench column. `gap` only ever applies between panels that are actually
  rendered, so Problem setup now sits flush at the top of `.setup-col` (matching Hints)
  while the Data source panel is hidden, and the 18px gap will reappear automatically,
  with no code change needed, if that panel is ever un-hidden. (`.setup-col > .panel +
  .panel{ margin-top:0 }` neutralizes the general rule specifically inside this column,
  since `gap` already owns the spacing there.)
- Toolbar layout (below the data card): row 1 is the format toggle (Table/List/LaTeX)
  and "+ Add more data" sharing a flex row with `justify-content:space-between`; row 2
  is the five formatting checkboxes (Number data / Bracket SRs / Quote glosses / Swap
  UR & gloss / Use IPA [ɡ]) alone on their own row. The outer `.toolbar` div has its
  CSS class's default `flex-direction:row` overridden inline to `column` for this
  two-row stack — if you add a new toolbar control, decide up front which row it
  belongs on rather than letting it fall wherever `.toolbar`'s default flex flow would
  put it.
