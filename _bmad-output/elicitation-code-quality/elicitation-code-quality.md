# Elicitation report — chimingClock code quality

Session folder: `_bmad-output/elicitation-code-quality/`
Target (file target, used in place): `App.js`, `clockMotion.js`, `fontSelection.js`, `prefDefaults.js`, `soundGating.js`, `__tests__/*.test.js`, with `AGENTS.md`, `jest.config.js`, `package.json`, `app.json`, `eas.json` read as sources of claims.
Focus named by the caller: clean architecture principles, pure functions, module structure, cyclomatic complexity.

## Round 1

### Pushes

| Push | Method | Reader | File |
|---|---|---|---|
| 1 | Problem Decomposition | subagent | `round-1-push-1-problem-decomposition.md` |
| 2 | Code Review Gauntlet (purity architect voice) | subagent | `round-1-push-2a-code-review-gauntlet-purity.md` |
| 2 | Code Review Gauntlet (pragmatic shipper voice) | subagent | `round-1-push-2b-code-review-gauntlet-pragmatic.md` |
| 3 | Consistency Check | facilitator, after the subagent returned empty twice — run per the no-subagents rule, reading the target fresh; the brief is available as a prompt for a fresh session | `round-1-push-3-consistency-check.md` |

### Proposed revision

Nothing in the target changes until the user accepts. Each change: location, before → after, driving push, status.

**R1. Guard the launch chain.** `App.js:803–818`.
Before: `await setAudioModeAsync(...)` is the chain's first await with no try/catch; a rejection skips `initSounds()` and every pref load — no chimes, no tick, inert font controls for the whole session — and the rejection is unhandled.
After: wrap `setAudioModeAsync` in its own try/catch (best-effort: a failed mode set must not gate sound creation), or wrap the whole IIFE body with a `.catch`.
Pushes: pragmatic #1, consistency #6. Status: pending.

**R2. Extract a pure chime-scheduling module.** New `chime.js` + `__tests__/chime.test.js`; rewire `App.js:953–982`.
Before: quarter index, grace window, readiness check and ref advance live inline in the effect; `lastChimedQuarter.current = quarter` (975) is set before the `!minutesSounds` guard (978), so a boundary crossed during init is consumed with no chime and never retried — breaking the promise at `App.js:254–255`; nothing is testable by `npm test`.
After: pure `nextChime({ nowMs, lastQuarter, soundsReady, graceMs })` returning an outcome (chime / late / retry), and `chimeAssetKey(hour, minute)` for the `hour % 12` / minute mapping; the ref advances only on a final outcome (played or late — lateness is terminal); while sounds load and within grace, the next tick retries; the effect becomes compute-then-play. Tests pin the grace edge, the 12/0 wrap, and the init-window retry.
Pushes: decomposition #2, purity #2, pragmatic #4+#7, consistency #5. Status: pending.

**R3. Make `play` honest about silence and ordering.** `App.js:953–961`.
Before: quiet-hour bells play at `volume = 0` — the audio session activated to play silence, contradicting the tick path's own stop-don't-mute rationale (`App.js:893–894`); `player.seekTo(0)` and `player.play()` are unawaited and uncaught, so a play landing before the seek starts at EOF — silence with no log line.
After: early-return when `!isSoundEnabled()` (see decision D2 for skip-vs-mute); `await player.seekTo(0)` before `play()`; `.catch` on both so a missed chime is debuggable in the field.
Pushes: pragmatic #5+#6, decomposition #2, purity #2. Status: pending.

**R4. Isolate preference reads.** `App.js:722–771`.
Before: `initDigitFontPrefs` wraps four sequential reads plus two legacy deletes in one try/catch — one corrupt value or rejected read skips every pref after it for the whole session (toggles render On against a stored Off), and the legacy cleanup is hostage to an earlier parse. This re-introduces the exact coupling the sibling inits were split apart to avoid (`App.js:698–700`, `prefDefaults.js:15–17`).
After: per-read isolation (each read its own try/catch or `Promise.allSettled`) so one bad key degrades only itself; legacy deletes in their own guarded step; optionally a pure `decodeFontPrefs({ saved, legacyFontId, savedPick }, allIds)` in `fontSelection.js` so the shell only reads, sets state, and deletes.
Pushes: decomposition #3, purity #5, pragmatic #2, consistency #7. Status: pending.

**R5. Extract the font catalog.** New `fontCatalog.js` (id → `{ label, weight }`, pure); `App.js:105–193` keeps only the `Platform.select` style mapping built from it; `__tests__/fontSelection.test.js:21–29` imports the ids instead of regex-scraping App.js source (`src.indexOf('const FONTS = {')`, `/^\s{2}(\w+): \{/gm` — indentation-sensitive, so reindenting the table silently changes what the tests believe the catalog is).
Pushes: decomposition #1, purity #4, consistency #2. Status: pending.

**R6. Close the prototype-key validation hole.** `App.js:745–749`.
Before: a stored pick is validated with `FONTS[savedPick.id]`; `FONTS` is a plain object, so `'toString'`/`'constructor'` are truthy via the prototype chain — a corrupt stored id passes validation, gets persisted (`App.js:932–934`), and is re-accepted every launch. The inline check also diverges from `isTodayPick` (`fontSelection.js:40–44`, which requires `typeof pick.id === 'string'`) — two validators, one shape, different rules.
After: validate stored ids with `ALL_FONT_IDS.includes(...)`; one shared validator for the pick shape, used by the init and the draw path.
Pushes: purity #4, consistency #8. Status: pending.

**R7. Inject the randomness in `drawDailyFont`.** `fontSelection.js:29–34`, `App.js:851`, `__tests__/fontSelection.test.js:173–198`.
Before: the one impure function in the pure modules calls `Math.random()` internally; the tests pay with 200–500-iteration statistical loops where one stub would give exact answers.
After: `drawDailyFont(pool, previousId, rand = Math.random)` — the pattern `clockMotion.advanceMotion` already establishes; `App.js:851` passes `Math.random` explicitly; tests pass stubs.
Push: purity #1. Status: pending.

**R8. One composition for "which face draws today".** `fontSelection.js` + `App.js:489, 500–502, 844–854`.
Before: the decision lives in three places — `activePool` derivation, the render-time fallback chain, and the effect's recomputation of `rotationPool` — while `fontSelection.js` tests only the pieces, not the composition where the actual rule ("one face per local day, never yesterday's, redraw if the pool changed") lives.
After: pure `resolveDailyPick({ pick, pool, now, draw })` with `draw` injected the way `advanceMotion` injects `rand`; the effect calls it once, the render reads its result; the composition gets pinned tests.
Pushes: decomposition #6, consistency #8. Status: pending.

**R9. Restore updater purity at the motion call site.** `App.js:828–830`.
Before: `setMotion((prev) => advanceMotion(prev, walls, Math.random))` — a state updater consuming a random draw; React may re-invoke updaters (StrictMode double-invoke, concurrent re-renders), and each invocation would draw a different angle, silently diverging the path the whole `clockMotion` suite exists to make deterministic.
After: draw once outside — `const roll = Math.random(); setMotion((prev) => advanceMotion(prev, walls, () => roll))`.
Push: purity #3. Status: pending.

**R10. Derive the clock text instead of latching it.** `App.js:385–387, 820–837`.
Before: `currentText`/`currentMinute` are pure functions of `currentTime` latched into state by an effect that reads `currentMinute` without declaring it in deps (`[currentTime]`) — it works only because the 1s tick re-runs with a fresh closure; the first render paints an empty clock until the first effect fires.
After: derive `currentText` (and the minute) during render; drop the latch; the minute-boundary work (`resetTicking` at `986–988`) keys off the derived minute. Rendering is untested by design — verify on device.
Push: purity #6. Status: pending.

**R11. Unify the measured-line acceptance rule.** `App.js:327–361, 528–549, 559–575, 583–593`.
Before: "take the first layout line, reject degenerate, dedupe by key" written four times with three guard variants; `onMeasureSeconds` checks only finiteness, so a 0×0 line passes and sticks per font via its key dedupe — a sliver chip for the life of the font. FontProbe's own comment (330–333) explains why zero-sized lines must be rejected; the same hazard applies.
After: one pure `acceptMeasuredLine(previous, key, line)` helper in a root module (tested per variant) that all handlers delegate to; one shared invisible-`Text` probe component (props: style, content, `onLine`); the zero-size rule unified.
Pushes: decomposition #4, purity #7. Status: pending.

**R12. Move the stranded pure logic into tested leaf modules.** `App.js:93–96` (`hourLabel`), `601–668` (fit/chip geometry), `1021–1039` (scrollbar thumb math), `296–304` (`fontMetricsDiffer`); `clockMotion.js:51`.
Before: the app's most intricate arithmetic — pure derivations of measured numbers — sits in the component body where `npm test` cannot reach it; `App.js:693–694` re-implements `clampToWall` (unexported at `clockMotion.js:51`), two copies that can drift, against the module header's promise that "the bounce and the placement that draws it cannot disagree" (`clockMotion.js:1–5`).
After: `hourLabel`, the fit/chip geometry and the scrollbar math into a pure `clockLayout.js`-style module with tests; `fontMetricsDiffer` and the availability rules into the catalog module (R5); export `clampToWall` from `clockMotion` and use it at `693–694`. AGENTS.md's convention ("new pure logic goes in a root-level module with a matching test") is kept, not amended — it is the rule the code was breaking.
Pushes: decomposition #5, purity #8, consistency #1+#3. Status: pending.

**R13. Reconcile the tick with the player, not with intent.** `App.js:898–913, 924–926, 986–988`.
Before: `tickingRunning` tracks intent, set before `play()`/`pause()`; an iOS interruption or a rejected `play()` leaves the ref lying, so the per-minute `resetTicking` no-ops and the tick stays silent until a pref toggle or restart; `play`/`pause` promises are uncaught (only `seekTo` gets a `.catch`).
After: reconcile against the player's own reported state in the minute-boundary effect (expo-audio's `playing` / `playbackStatusUpdate` — verify the API surface at apply time) instead of trusting the ref; `.catch` the play/pause promises so a dead tick leaves a trace.
Push: pragmatic #3. Status: pending.

**R14. Gate the chime-range slider on its read.** `App.js:1209–1245`.
Before: the only control not gated on `fontPrefsLoaded` (the toggles at 1141 and font buttons at 1248 are); `onValuesChange` spreads `...chimingTimeRange`, which is `null` until `initChimingTime` resolves — the settings screen is first, so a drag during the read window is overwritten when the stored value lands: the slider snaps back under the user's finger.
After: gate the slider container on `fontPrefsLoaded` exactly like the toggles; `fontPrefsLoaded` flips in `initDigitFontPrefs`'s `finally` (after `initChimingTime`), so a failed range read correctly leaves the slider live with nothing to overwrite.
Push: pragmatic #8. Status: pending.

**R15. Delete the dead and self-contradicting notes.** `App.js:1054–1057, 1212–1213, 1350`; `jest.config.js:8`.
Before: `// Change width to '100%'` above an already-'100%' width (1054) and above `width: '90%'` (1212 — comment and code disagree about the intended width); leftover `// console.log({ width })` (1350); jest.config claims "Two files to discover" with four test files present.
After: delete the dead comments and the leftover log; resolve 1212 explicitly — apply the change or remove the note (see decision D3); fix the file count.
Pushes: decomposition #8, consistency #4. Status: pending.

### Decisions for the user

- **D1 — Split `App()` into screens, now or never.** Decomposition #7: `App()` (App.js:363–1466) is simultaneously the composition root and everything else — ~20 state, 13 effects, three probe handlers, both screens' JSX (~380 lines); split into `ClockFace` + `SettingsScreen` taking plain props, *after* R1–R15 land the pure modules so the screens hold wiring only. Pragmatic #7 explicitly refuses: "not proposing extracting components or a store, which would add indirection without removing risk." The two Gauntlet voices disagree; the user chooses. If deferred, R1–R15 stand alone and the shell simply gets thinner.
- **D2 — Quiet-hours bells: skip or mute.** R3 proposes early-return (skip), matching the tick path's stated rationale; the alternative is keeping `volume = 0` playback. A behavior choice the codebase has not made consistently; record the choice wherever it lands.
- **D3 — The width at `App.js:1212`.** The note says change to '100%', the code says '90%'. Apply or remove — a visual call only the maintainer can make.

### Set aside

- AGENTS.md "built in plain JavaScript" vs. `typescript` in package.json devDependencies — not a contradiction: no `.ts` files exist; tooling residue. Rescuable as a dependency-hygiene target if wanted.

### Status log

All changes pending the user's choice. Applied/rejected recorded here by origin: file targets edited in place, changed passages shown.