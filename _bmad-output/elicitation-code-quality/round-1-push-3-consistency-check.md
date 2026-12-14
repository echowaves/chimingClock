# Round 1 — Push 3: Consistency Check

Method: "Restate the draft's claims and find where it contradicts itself or its own numbers." The claims here are what the repo asserts about itself — AGENTS.md's stated conventions, the module headers' own promises, and what comments and tests assert about the code beneath them. Read fresh from: App.js, the four root modules, the four test files, AGENTS.md, jest.config.js, package.json, app.json, eas.json.

## The pairs

**Pair 1 — "Pure logic lives in import-free root modules" vs. what actually lives in App.js.**
AGENTS.md ("chimingclock" intro; "Conventions that differ from defaults") states: pure logic lives in import-free root modules, and "new pure logic goes in a root-level module with a matching `__tests__/<name>.test.js`." The code contradicts it: `hourLabel` (App.js:93–96), `fontMetricsDiffer` (App.js:296–304), the quarter/grace chime decision (App.js:256–261, 953–982), the fit/chip geometry (App.js:601–668) and the scrollbar thumb math (App.js:1021–1039) are all pure, all intricate, all in the shell, none tested.
**Keep:** the convention — the four existing modules prove it produces testable code, and the contradiction is the code not following the repo's own stated rule, not the rule being wrong. **Change:** extract the stranded pure logic into tested root modules (see revision), or amend AGENTS.md if the maintainer truly intends the shell to keep some of it — but then the next reader is told a rule the code doesn't follow.

**Pair 2 — "Tested on their own" vs. a test that re-parses the shell.**
fontSelection.js:1–4 promises its rules are "kept free of React, React Native and SecureStore so they can be tested on their own (see __tests__)"; jest.config.js:1–2 repeats it ("`fontSelection.js` imports nothing and runs in plain node"). But `__tests__/fontSelection.test.js:21–29` recovers the shipped font ids by reading App.js's source text and regex-matching `const FONTS = {` … `/^\s{2}(\w+): \{/gm` — indentation-sensitive, so reindenting the table silently changes what the tests believe the catalog is. The module is import-free; its test is not independent of the shell.
**Keep:** the module's independence claim — the violation is in the test's fixture, which should not depend on a component file's text. **Change:** extract the platform-independent catalog (ids/labels/weights) into a `fontCatalog.js`; the test imports the ids.

**Pair 3 — "The bounce and the placement that draws it cannot disagree" vs. two clamps.**
clockMotion.js:1–5 states the module's whole purpose: "so the bounce and the placement that draws it cannot disagree." App.js:693–694 then re-implements the wall clamp inline (`Math.max(-xRange, Math.min(xRange, motion.x))`) instead of using the module's `clampToWall` (clockMotion.js:51, unexported). Two copies of the same rule, free to drift apart — exactly the disagreement the header says is impossible.
**Keep:** the module's ownership. **Change:** export `clampToWall` from clockMotion.js and use it at App.js:693–694.

**Pair 4 — Comments that contradict the code beneath them.**
jest.config.js:8 says "Two files to discover"; `__tests__/` holds four test files (stale since prefDefaults and soundGating were extracted). App.js:1054 carries `// Change width to '100%'` above an already-'100%' width; App.js:1212 carries the same instruction above `width: '90%'` — comment and code disagree about what the column width should be; App.js:1350 keeps a leftover `// console.log({ width })`.
**Keep:** the code in each case — but 1212 needs an explicit resolution (apply the note or delete it) so no instruction in the file contradicts the line beneath it. **Change:** delete the dead notes and the leftover log; fix the "Two files" count; decide 1212.

**Pair 5 — The chime's documented promise vs. the ref's ordering.**
App.js:254–255 promises "the first tick after any gap still reports the quarter it crossed," and App.js:963–965 promises "at most one chime follows a long gap (the newest quarter), never a burst of missed ones." The code breaks both for one gap: `lastChimedQuarter.current = quarter` (App.js:975) is set *before* the `if (!minutesSounds || …) return` guard (App.js:978), so a boundary crossed while the init chain is still loading sounds is consumed without a chime and never retried.
**Keep:** the promise — it is the product's core (a bedside clock that silently misses a chime is broken). **Change:** advance the ref only on a final outcome (played or late); while sounds are still loading and within grace, let the next tick retry.

**Pair 6 — "This read runs first in the launch chain" vs. what actually runs first.**
App.js:699–700 says of `initChimingTime`: "This read runs first in the launch chain, so an uncaught throw here used to take the tick and the font prefs down with it." The chain (App.js:803–810) actually begins with an unguarded `await setAudioModeAsync(...)` (App.js:805) *before* it. If that rejects, nothing after runs: `initSounds()` never executes (all players stay null — no chimes, no tick, all session), `fontPrefsLoaded` never flips (font controls inert forever), and the rejection is unhandled. The comment's premise — that the hardened read is first — is already false; the hardening stopped one step too late.
**Keep:** the hazard the comment names. **Change:** wrap `setAudioModeAsync` (or the whole IIFE) in try/catch so a failed audio-mode set is best-effort and cannot gate sound creation.

**Pair 7 — "Reads must never poison the ones beside them" vs. one shared try.**
prefDefaults.js:15–17 states the design principle: reads "have to land on On instead of poisoning the pref they were read for (and, through an aborted init, the ones beside it)." The sibling inits follow it (each has its own try/catch — App.js:697–707, 711–719, and the comment at 698–700 says they were split apart for exactly this reason). `initDigitFontPrefs` (App.js:722–771) does not: four sequential reads plus two legacy deletes share one try/catch, so one corrupt value or rejected read skips every pref after it for the whole session — and the legacy cleanup is hostage to an earlier parse.
**Keep:** the stated principle. **Change:** per-read isolation (each read its own try/catch or `allSettled`); legacy deletes in their own guarded step.

**Pair 8 — One shape, one decoding home vs. one shape, two validators.**
prefDefaults.js:4–7 says the font-set and daily-pick shapes "are decoded by `resolveSelectedFonts` in fontSelection.js and by their reader instead — which is why those two, and only those, can still throw" — i.e., each shape has one home. The daily-pick record is in fact validated twice with divergent rules: the inline init check (App.js:745–749: `typeof savedPick.date === 'string' && FONTS[savedPick.id]`) and `isTodayPick` (fontSelection.js:40–44: requires `typeof pick.id === 'string'`, checks no catalog membership). The inline check indexes a plain object with a stored string, so prototype keys (`'toString'`, `'constructor'`) pass validation, get persisted (App.js:932–934), and are re-accepted every launch.
**Keep:** a single validator — `isTodayPick`'s shape strictness plus catalog membership via `ALL_FONT_IDS.includes(...)`; never index `FONTS` with a stored string. **Change:** one shared validator, used by the init and the draw path; one `resolveDailyPick` composition so the "which face draws today" decision stops living in three places (App.js:489, 500–502, 844–854).

## Considered and set aside

- AGENTS.md "built in plain JavaScript" vs. `typescript` in package.json devDependencies — not a contradiction: no `.ts` files exist; the devDependency is tooling residue. One line, rescuable if the maintainer wants dependency hygiene as a target.

## Findings

1. AGENTS.md convention vs. App.js:93–96, 256–261/953–982, 296–304, 601–668, 1021–1039 — pure logic stranded in the shell against the repo's own stated rule. Keep the convention; extract into tested root modules.
2. fontSelection.js:1–4 + jest.config.js:1–2 vs. fontSelection.test.js:21–29 — "tested on their own" undermined by a fixture that regex-scrapes App.js source (indentation-sensitive). Extract fontCatalog.js; test imports ids.
3. clockMotion.js:1–5 vs. App.js:693–694 — "bounce and placement cannot disagree" undermined by a duplicated unexported clamp. Export clampToWall; use it.
4. jest.config.js:8 ("Two files") vs. four test files; App.js:1054/1212 width notes vs. the code beneath; App.js:1350 leftover console.log. Delete the dead notes; fix the count; decide 1212 explicitly.
5. App.js:254–255/963–965 promises vs. 975-before-978 ordering — a boundary crossed during init is consumed with no chime, never retried. Advance the ref only on a final outcome; retry within grace.
6. App.js:699–700 comment vs. 803–810 chain — the "hardened first read" is no longer first; the unguarded `setAudioModeAsync` before it can take down all audio and the font UI for the session. Wrap it.
7. prefDefaults.js:15–17 principle vs. App.js:722–771 — one shared try/catch across five reads re-introduces the exact coupling the sibling inits were split to avoid. Per-read isolation.
8. prefDefaults.js:4–7 "one decoding home" vs. App.js:745–749 + fontSelection.js:40–44 — two divergent validators for the daily-pick shape; the inline one admits prototype keys. One shared validator; one resolveDailyPick composition.