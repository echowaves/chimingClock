---
title: 'Silence the two EAS production-build config warnings'
type: 'chore'
ticket: ''
created: '2026-11-28'
status: 'built'
baseline_revision: 'ea85459273b78f1ab317312c5c7fe0dd623d1e19'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: []
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Every `eas build --profile production` run prints three warning lines that are pure noise for this project: one "Detected that your app uses Expo Go for development" notice and two copies of `The field "cli.appVersionSource" is not set, but it will be required in the future.` (one per platform). Neither reflects a real defect — the app intentionally keeps hand-managed build numbers and intentionally develops with Expo Go — so the noise hides genuine build output.

**Approach:** Declare the version source explicitly as `local` in `eas.json`, which is exactly what an unset field already resolves to, so pinned `ios.buildNumber "31"` / `android.versionCode 31` stay authoritative and git-committed. Silence the Expo Go notice with `EAS_BUILD_NO_EXPO_GO_WARNING=true` carried in git-tracked npm scripts, because the CLI reads it from the invoking process environment only. No app-config (`app.json`) change, no dependency change, no migration.

</frozen-after-approval>

## Implementation Notes

Oneshot route: estimated change is ~4 lines across two JSON config files, no code and no test surface, so implementation happens in this session without a coding subagent.

Verified against the locally installed `eas-cli/18.5.0` (`~/.nvm/versions/node/v24.14.0/lib/node_modules/eas-cli`):
- `build/project/remoteVersionSource.js:49-53` and `build/build/runBuildAndSubmit.js:288-291` warn only when `cli.appVersionSource === undefined && profile.autoIncrement !== 'version'`; the second call site sits inside the per-platform loop, which is why the line prints twice. Setting the field removes both.
- `@expo/eas-json/build/types.js:10-13` accepts exactly `local` | `remote`; a value outside that enum fails eas.json schema validation. Chosen: `local` (human decision) — unset already behaves as `local`, so behavior is unchanged and the pinned numbers stay in git.
- `build/project/discourageExpoGoForProdAsync.js:12,30-35`: suppression is read via `getenv.boolish(process.env.EAS_BUILD_NO_EXPO_GO_WARNING)` (accepts `true`/`1`, case-insensitive), and the warning fires only when a profile is named exactly `production`, `expo-dev-client` is not resolvable, and both platforms are MANAGED workflow — all three hold here.
- Call order in `runBuildAndSubmit.js`: the Expo Go check runs at line 68, profile `env` blocks are only materialized at line 108 for the build job, so an `env` entry inside the production profile cannot suppress it. `.env` and `expo.extra` are likewise never consulted. It must be a real shell env var — hence npm scripts (`human decision`: prefix the existing `build` script and add a prod script).
- Repo shape: no `.github/workflows/`, no README, no CI, global eas-cli (not a devDependency), so npm scripts are the only git-tracked place that can carry the variable.

## Verification

**Commands:**
- `node -e "const a=require('/Users/dmitry/.nvm/versions/node/v24.14.0/lib/node_modules/eas-cli/node_modules/@expo/eas-json');(async()=>{const acc=a.EasJsonAccessor.fromProjectPath(process.cwd());console.log(await a.EasJsonUtils.getCliConfigAsync(acc))})()"` -- expected: `{ version: '>= 7.7.0', promptToConfigurePushNotifications: false, appVersionSource: 'local' }`, i.e. eas.json still schema-validates and the field resolves.
- `EAS=/Users/dmitry/.nvm/versions/node/v24.14.0/lib/node_modules/eas-cli/build/project/discourageExpoGoForProdAsync.js; node -e "const m=require('$EAS');const v={isPathIgnoredByVcsAsync:async()=>false};(async()=>{console.log('unset',await m.detectExpoGoProdBuildAsync([{profileName:'production'}],process.cwd(),v));process.env.EAS_BUILD_NO_EXPO_GO_WARNING='true';console.log('set  ',await m.detectExpoGoProdBuildAsync([{profileName:'production'}],process.cwd(),v))})()"` -- expected: `unset true` then `set   false`, proving the flag suppresses the notice on the installed CLI.
- `npm test` -- expected: existing jest suite still passes (no source touched; guards against an accidental package.json break).

**Manual checks:**
- `package.json` scripts: `build` and the new prod script both begin with `EAS_BUILD_NO_EXPO_GO_WARNING=true`, and every pre-existing script is otherwise unchanged.
- Next real `eas build --profile production` (human-run, needs EAS auth) should print neither warning line; not reproducible offline without credentials.

## Review Triage Log

Pass 1 (`quick` lens, context-free subagent): 0 high, 0 medium, 0 patched. Findings: 2.

- **false** — "A direct `eas build --profile production` outside npm still prints the Expo Go notice." Checked: true as a fact (`discourageExpoGoForProdAsync.js:12,30` reads only the invoking process env), but not a defect of this change — carrying the flag in npm scripts is the recorded human decision, and with no CI and no README it is the only git-tracked carrier. Verified default profile is `production` (`@expo/eas-json/build/build/resolver.js:9`), so bare `npm run build` is covered too.
- **rejected low** — "Inline `VAR=value cmd` prefixes break `build`/`build:prod` under Windows `cmd.exe`." Real shell-syntax constraint, but rarely hit here (repo already requires macOS tooling: `reset:simulator` runs `xcrun`, all profiles use `m1-medium`), and the fix needs a new devDependency (`cross-env`) — more than a simple correction. Kept as-is.

## Plan Change Log


