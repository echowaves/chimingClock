<!-- bmad:context -->
<!-- Verified 2026-12-12 against 13dc5e8. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## chimingclock

Analog bedside clock app with chimes, built with Expo SDK 58 / React Native 0.88 in plain JavaScript. The app shell is `App.js`; pure logic lives in import-free root modules. Planning artifacts — plans, walkthroughs, the deferred-work ledger — live in `_bmad-output/`.

## Where things are

- Verified open findings and deferred work: `_bmad-output/deferred-work.md`.

## Running and verifying

- `npm test` covers only the pure-logic suites (node environment, no jest-expo); component rendering is untested — verify UI changes on a device or simulator.
- `npm run publish:prod` ships an OTA update that swaps only the JS bundle; a change adding native code must first ship in a fresh EAS binary (`npm run build:prod`), or it throws at launch in already-shipped builds.
- `ios.buildNumber` and `android.versionCode` in `app.json` are pinned by hand (`appVersionSource: local` in `eas.json`); version bumps go in separate release commits, never folded into feature commits.

## Conventions that differ from defaults

- New pure logic goes in a root-level module with a matching `__tests__/<name>.test.js` — all four existing modules import nothing so node can test them; rendering stays in `App.js`.

## Known pitfalls

- Digits running under the notch and home indicator is deliberate (flush-edge fit, an intentional revert) — do not reintroduce inset subtraction into `motionBox`; see the comment at its definition in `App.js`.
- Plans in `_bmad-output/` are point-in-time records and several assert since-retired facts (e.g. a landscape lock `app.json` no longer has). Read `app.json` and code for current state; consult only the plan your task names.

<!-- /bmad:context -->
