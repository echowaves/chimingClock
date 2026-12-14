# Round 1 — Push 1: Problem Decomposition

# Decomposition of chimingClock

## The whole, split

Read as a set of responsibilities, the app decomposes into thirteen parts, each of which can be solved, tested and maintained alone:

1. **Motion simulation** — where the clock sits after each tick, wall bounces, degenerate axes. Pure, RN-free, injected randomness. *Done: `clockMotion.js`, tested.*
2. **Daily font-selection rules** — pool narrowing, legacy migration, "never repeat yesterday", last-face-taps-off rule. *Done: `fontSelection.js`, tested.*
3. **Quiet-hours gating** — the hour-window rule and its ticking overlay. *Done: `soundGating.js`, tested.*
4. **Preference value parsing** — the on-by-default rule, range repair. *Done: `prefDefaults.js`, tested.*
5. **Preference storage orchestration** — keys, per-key load with failure isolation, legacy-key cleanup, save. *In App.js (lines 49–57, 415, 696–801, 918–949); no module, no tests.*
6. **Chime scheduling** — which quarter boundary was crossed, first-tick silence, the 2-minute grace, hour→bell and minute→bell mapping. Pure decision logic. *In App.js (256–261, 773–801, 953–982), inside an effect that also mutates refs and audio players; untested.*
7. **Font catalog and availability** — the FONTS table (id → label/weight/family), probe-metric comparison, availability resolution. Pure apart from `Platform.select`. *In App.js (105–322); the selection module's own test has to scrape the catalog out of App.js source text (see Finding 1).*
8. **Clock-face geometry** — fitted size from probe metrics, seconds-chip geometry, drawn extent, display-side wall clamp. Pure derivations of (metrics, box, slack) → numbers; the motion half was extracted, this half was not. *Inline in App.js's render body (595–694).*
9. **Text-measurement protocol** — "extract the first layout line, reject zero/NaN, dedupe by key". *Written three times in App.js (327–361, 528–549, 583–593) with divergent guards.*
10. **Time-of-day formatting** — `hourLabel` (93–96) and the `h:mm`/`ss` formatting. Pure; untested; in App.js.
11. **Settings scrollbar geometry** — track/thumb/thumb-translate math from viewport+content heights. Pure arithmetic (1021–1029); in App.js.
12. **The two screens** — settings (pills, slider, font picker, scrollbar, probes) and clock face (digits, seconds chip, motion placement). Presentational; currently ~380 lines of inline JSX inside one component.
13. **Composition root** — state, effects, persistence wiring, audio-player lifecycle. The only part that belongs in `App.js` and must stay impure.

## Order of reassembly

Parts 1–4 are leaves and already sit at the bottom. Parts 5–11 are the same kind of leaf — pure or near-pure, testable with the same injected-input style the four existing modules prove out — and none depends on another except: catalog (7) before availability resolution and before `fontSelection`'s test can import it; scheduling (6) beside `soundGating` since both answer "when may sound happen". Only after those land should parts 9 (probe component) and 12 (screens) be assembled, consuming plain props; part 13 last, as a thin wiring layer. Dependencies point one way: leaves → components → shell.

## Where the current split differs

The extraction boundary was drawn around **the math that needed proof**, not around responsibility: motion, selection, gating and pref-parsing each earned a module and a test suite. The four neighbouring responsibility sets that are equally pure — scheduling decisions, catalog/availability, storage orchestration, geometry derivation, measurement parsing, formatting — stayed in App.js, so the shell is simultaneously the composition root and the home of everything else: ~20 pieces of state, 13 effects, both screens' JSX, three probe implementations, and a dozen constants. The test suite's coverage stops exactly at the old boundary: `npm test` proves the leaves, and every rule sitting beside them in App.js rides unverified. One seam is rough because of it: `fontSelection.js` is tested against the font catalog by reading App.js's source text with a regex, because the catalog has no module of its own to import.

## Findings

1. **`__tests__/fontSelection.test.js:21–29` — the suite scrapes the font catalog out of App.js source.**
   `fontsSource()` slices App.js from `const FONTS = {` to the first `\n}` and `SHIPPED` is regex-matched as `^\s{2}(\w+): \{`. Reindenting the table (entries no longer at exactly two spaces of indent), or nesting any object at that indent inside the literal, silently changes what the tests believe the catalog is — assertions like `SHIPPED.length > 5` can keep passing against a catalog that no longer matches the app. **Change:** extract the platform-independent catalog (id → label, weight, family names) into a `fonts.js` module that App.js imports and builds `Platform.select` styles from (or a `fontCatalog(os)` factory); the test imports the ids directly. This also gives `fontMetricsDiffer` and the availability rules a module home.

2. **App.js:256–261, 773–801, 953–982 — chime scheduling is pure, untested logic stranded in an effect.**
   The quarter index (`Math.floor(nowMs / QUARTER_MS)`), first-tick silence, the 2-minute grace, and the `hour % 12` / minute → bell mapping in `play` are decision rules with real edge cases (hour 0 and 12 both → bell 0; a boundary crossed during a gap; the grace cutoff), and they have no test while their sibling rule in `soundGating.js` does. Two inconsistencies ride along: `play` plays quiet-hour bells at `volume = 0` while the tick path explicitly chose stop-over-mute with the stated rationale "a muted loop keeps decoding all day" (892–896), and `play`'s `player.seekTo(0)` (958) lacks the `.catch(() => {})` the tick's seek has (911). **Change:** extract a pure `nextChime(nowMs, lastChimedQuarter)` plus a bell-key mapping table into a module beside `soundGating.js`, with tests pinning the grace edge and the 12/0 wrap; the effect becomes compute-then-play; decide skip-vs-mute for quiet hours once and record the choice.

3. **App.js:696–771, 918–949, 415 — preference persistence is scattered, and one init has uneven failure isolation.**
   Storage lives in six key constants (plus `CHIMING_TIME_RANGE`, declared inside the component at 415 while its siblings are top-level), three init functions, and six near-identical save effects. Worse, `initDigitFontPrefs` wraps four sequential reads (digit fonts, daily pick, showSeconds, pulseSeparator) plus two legacy deletes in a *single* try/catch: one corrupt value or one rejected `getItemAsync` skips every pref after it for the whole session — exactly the coupling the sibling inits' own comments (698–700) say they were split apart to avoid. **Change:** a `prefs.js` module owning the keys with per-key load (each read isolated so one bad key costs one pref) and a save helper; App keeps only the state wiring.

4. **App.js:327–361, 528–549, 583–593 — the measurement protocol is implemented three times with divergent guards.**
   `FontProbe`, `onMeasureDigits` and `onMeasureSeconds` each re-derive "take the first layout line, reject it if degenerate, dedupe against the last kept measurement", with subtly different checks (FontProbe tests positivity in two steps then finiteness; `onMeasureSeconds` tests finiteness first) and three separate pieces of keying state. **Change:** one shared invisible-`Text` probe component (props: style, content, `onLine`) and a pure keyed reducer — `acceptMeasurement(previous, key, line)` — exported for tests; call sites keep only their key choice (`fontId|timeText` vs `fontId`).

5. **App.js:93–96, 296–319, 693–694, 1021–1029 — pure logic stranded in the shell, including a duplicated clamp.**
   `hourLabel` is a pure formatting rule (0→"12am", 13→"1pm", negative wrap) with no test; `fontMetricsDiffer` plus the default-family availability rules are pure given the catalog; the scrollbar thumb math (`trackHeight`/`hiddenHeight`/`visibleShare`/`thumbHeight`) is pure geometry; and lines 693–694 re-implement `clampToWall`, which exists unexported at `clockMotion.js:51` — two copies of the display/simulation clamp that can drift apart. **Change:** move `hourLabel` and the scrollbar math into small tested leaf modules; move the metric comparison and availability rules into the catalog module from Finding 1; export `clampToWall` from `clockMotion` and use it at 693–694.

6. **App.js:489, 500–502, 844–854 — the "which face draws today" decision lives in three places.**
   The pool is derived at 489 (`activePool`), the render-time fallback chain re-derives the current face at 500–502, and the effect at 844–854 recomputes `rotationPool(digitFonts, offeredFontIds)` a second time before redrawing. `fontSelection.js` tests the pieces (`rotationPool`, `isTodayPick`, `drawDailyFont`) but not their composition — which is where the actual rule ("one face per local day, never yesterday's, redraw if the pool changed") lives. **Change:** a pure `resolveDailyPick({ pick, pool, now, draw })` in `fontSelection.js` with `draw` injected the way `advanceMotion` injects `rand`; the effect calls it once, the render reads its result; the composition gets the same kind of pinned tests the pieces already have.

7. **App.js:363–1466 — `App()` is simultaneously the composition root and everything else.**
   One function holds ~20 pieces of state, 13 effects, the measurement cluster (`digitMetrics`, `rowExtent`, `secondsMetrics` plus three probe handlers), the scrollbar geometry, and both screens' JSX (settings 1090–1349, clock face 1351–1465). Nothing inside it can be reasoned about or tested without the whole app. **Change:** a JS-only split — `ClockFace` (digits, seconds chip, probes, motion placement, measurement state) and `SettingsScreen` (pills, slider, font picker, scrollbar), each taking plain props and callbacks; App keeps state, effects and persistence. The pure modules from Findings 1–6 are the prerequisite: once they exist, the screens hold wiring only, and the ~20-state shell finally looks like what it should be.

8. **App.js:1054–1057, 1212–1213, 1350 — dead and self-contradicting inline instructions in the settings JSX.**
   Lines 1054–1055 carry `// Change width to '100%'` comments already satisfied (and commented-out padding at 1056–1057); at 1212 the same instruction sits above `width: '90%'`, so the code and its comment disagree about what the chime-range column width should be; line 1350 is a leftover `// console.log({ width })`. **Change:** delete the dead comments, and resolve 1212 explicitly — either apply the change or remove the note — so no instruction in the file contradicts the code beneath it.