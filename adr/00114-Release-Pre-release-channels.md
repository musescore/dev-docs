# 00114 Release: Side-by-side pre-release builds and update channels

Date: 2026-12-17   
Tags: release, update, packaging, installer, settings, preview, prerelease   
Maintainers: Elnur Ismailzada   

## Status: Proposed

## Context

MuseScore Studio ships three kinds of pre-release builds: daily development builds (`nightly`), early previews (`alpha`), and stabilization builds before a release (`beta`, `rc`). Until now, `alpha`, `beta`, and `rc` have been built in the `testing` build mode.

Inspection of the current `testing` mode reveals a broken hybrid that has the drawbacks of both side-by-side installation and in-place upgrades, with the benefits of neither:

* `SetupConfigure.cmake` sets `MUSE_APP_UNSTABLE` to `OFF` in `testing`. As a result, `src/app/main.cpp` sets `QCoreApplication::applicationName` to `MuseScore4` — the exact same name as `stable`.
* Consequently, `testing` shares `QSettings` (`MuseScore4.ini` on Windows/Linux, `org.musescore.MuseScore.plist` on macOS), `userAppDataPath()`, `userDataPath()`, and the multi-window IPC socket (`musescore-app-ipc-4`) with `stable`.
* On Windows, `SetupWindowsPackaging.cmake` installs `testing` into the same `C:\Program Files\MuseScore 4` directory, with the same `MuseScore4.exe`, the same shortcuts, and the same Task Scheduler update task (`\Muse\MuseScore4 Update`), **while CI assigns a different MSI `UpgradeCode`** (`WIN_MSI_TESTING_MU4_GUID` vs `WIN_MSI_STABLE_MU4_GUID`). Windows therefore treats `testing` and `stable` as two separate installed products occupying the same directory: uninstalling one breaks the other, and `museupdater.exe` refuses to upgrade from `testing` to `stable` because it checks `UpgradeCode` (`muse/framework/update/helper/updatetask_win.cpp`).
* On macOS, `testing` packages the bundle as `MuseScore <version> Testing.app`, but keeps the same `CFBundleIdentifier` (`org.musescore.MuseScore`) and shared settings/AppData. If updated in place, `MacUpdateInstaller` swaps the new bundle into the existing `... Testing.app` path.
* In addition, `muse/framework/update/internal/updateconfiguration.cpp` checks `#ifdef MUSESCORE_ALLOW_UPDATE_ON_PRERELEASE`, which is defined only in `src/app/app_config.h` and is never included by `muse_update`. The compile-time default for pre-release updates is therefore always `false` in MuseScore.

Two clean directions exist to replace this broken hybrid:

1. **Single product with opt-in pre-release updates** (`stable -> beta/rc -> stable` in place).
2. **True side-by-side products** (`MuseScore Studio 4` for stable releases, `MuseScore Studio 4 Preview` for `alpha`/`beta`/`rc`, and `MuseScore Studio 4 Development` for `dev`/`nightly`).

MuseScore Studio is production creative software with local project files, third-party audio plugins, and strict forward-only compatibility boundaries:

* **Irreversible project format upgrades:** scores saved in `4.8` carry `MSC_VERSION = 480`. Opening them in `4.7` fails with `Err::FileTooNew` (`MscLoader::makeReader()`). Replacing the user's working `4.7` installation with `4.8` pre-release and taking over `.mscz` file associations risks locking a musician's active work out of `4.7` during a deadline.
* **Painful rollbacks on Windows:** `WIX.template.in` configures `<MajorUpgrade DowngradeErrorMessage="..." />`, so MSI rejects installing `4.7` over `4.8` pre-release. Rolling back requires manually uninstalling `4.8` first.
* **Breaking configuration and workspace formats on rollback (`4.8 -> 4.7`):** `4.8` originated as `5.0` before being renamed to `4.8` under `MuseScore4`. Running `4.8` against a shared `MuseScore4` data directory immediately mutates files that `4.7` cannot read back cleanly:
  * `workspaces/*.mws`: `WS_UiStates` is overwritten with KDDockWidgets 2.4 layout JSON (incompatible with KDDockWidgets v1 `serializationVersion = 3` in `4.7`); `WS_UiToolConfigs` is overwritten with `command://` URIs instead of `4.7` action codes by `UiState::updateToolConfig()`; `WS_Palettes` is automatically migrated on startup to `version="4.80"` by `PaletteWorkspaceSetup::setup()`.
  * `known_audio_plugins.json`: migrated in place from a bare JSON array (`4.7`) to a versioned object `{"version": 2, "plugins": [...]}` (`4.8`), causing `4.7` to read an empty list and drop all registered audio plugins until rescanned.
* **User and QA behavior:** composers, educators, and QA engineers are significantly more willing to test pre-releases when doing so cannot break their working stable installation and when both versions can be opened side by side to compare layout and playback. This matches established practice across creative and developer desktop software (Affinity Beta, Blender, VS Code Insiders, JetBrains EAP, Chrome/Firefox Beta).

## Decision

We drop the broken `testing` hybrid and split distribution into **three fully isolated tracks**:

1. **Stable (`release`):**
   * The single production product (`MuseScore Studio 4`).
   * Receives only stable releases (`4.7.0`, `4.7.1`, `4.8.0`, …) from the `latest` / `all` feed.
   * Owns OS file and URL associations (`.mscz`, `.mscx`, `.mscs`, `.mscz~`, `musescore://`).
   * Never replaces itself with an `alpha`, `beta`, or `rc` build.

2. **Preview (`preview` — covers `alpha`, `beta`, and `rc`):**
   * A **fully isolated side-by-side product** (`MuseScore Studio 4 Preview`) that coexists cleanly with `Stable` on all platforms.
   * Covers all public pre-release stages (`alpha`, `beta`, `rc`) produced by `deploy.yml` with real translations (`tx pull`, no placeholder strings), `MUSE_APP_UNSTABLE=OFF`, and signed installers/bundles.
   * Has its own distinct product identity everywhere:
     * **Windows:** dedicated `UpgradeCode` (`WIN_MSI_PREVIEW_MU4_GUID`), dedicated install directory (`Program Files\MuseScore 4 Preview`), dedicated executable (`MuseScore4Preview.exe`), dedicated Start Menu / Desktop shortcuts (`MuseScore Studio 4 Preview`), dedicated Task Scheduler update task (`\Muse\MuseScore4Preview Update`), and **no takeover** of `.mscz` default file associations (only registered in "Open With" / `SupportedTypes`).
     * **macOS:** dedicated app bundle name (`MuseScore 4 Preview.app`), dedicated `CFBundleIdentifier` (`org.musescore.MuseScorePreview`, plus matching QuickLook extension identifier), and distinct Preview app icon/badge.
     * **Linux:** dedicated install suffix (`preview` — without a hyphen, as required by `SetupAppImagePackaging.cmake` for AppStream `<id>`), desktop entry (`org.musescore.MuseScorepreview.desktop`), launcher name (`MuseScore Studio 4 Preview`), and `WM_CLASS` (`MuseScore4Preview`).
     * **Runtime & storage (all platforms):** dedicated `QCoreApplication::applicationName` (`MuseScore4Preview`), resulting in isolated `QSettings`, isolated `userAppDataPath()`, isolated `userDataPath()` (`Documents/MuseScore4Preview`), and isolated multi-window IPC socket (`musescore-app-ipc-4-preview`).
   * Updates itself in place via `museupdater` from a dedicated pre-release feed (`latest.prerelease` / `all.prerelease`) across the full pre-release progression (`alpha.1 -> alpha.2 -> beta.1 -> beta.2 -> rc.1 -> ...`). Because feed publication remains behind the manual `production` approval gate in CI, an early alpha can still be withheld from auto-update if desired.
   * **Transition to Stable:** `Preview` does not overwrite `Stable`. Instead:
     * Users who already have `MuseScore Studio 4` installed receive the stable `4.8.0` update normally through `MuseScore Studio 4`.
     * When the stable release ships, `Preview` is notified (either by updating to the final `4.8.0` build on the preview channel or by showing a release-available notice) with a clear prompt: *"MuseScore Studio 4.8.0 is now available — switch to MuseScore Studio 4 for regular work"* and a link to open/download Stable. Afterwards, `Preview` remains idle until the next `alpha`/`beta`/`rc` cycle (`4.8.1-beta.1` or `4.9.0-alpha.1`), or can simply be uninstalled by the user.
   * **Optional settings import (future enhancement, non-mutating):** on first launch of `Preview`, the app may offer a one-time copy of user preferences/workspaces/shortcuts from `MuseScore4` into `MuseScore4Preview` without modifying the `Stable` profile.

3. **Dev / Nightly (`dev` — covers PR builds and `nightly`):**
   * Isolated development build (`MuseScore Studio 4 Development`, `MUSE_APP_UNSTABLE=ON`, `MuseScore4Development` AppData/IPC, `org.musescore.MuseScoreDevelopment`).
   * Distributed as `.7z` archives / AppImage / DMG with placeholder translations and developer tools enabled; no MSI installer, no GitHub Release, and no automatic push to `Stable` or `Preview` users.

## Consequences

### Positive

* **Zero risk to production setups:** installing or updating `Preview` cannot break `Stable`'s binaries, `UpgradeCode`, update task, `.mscz` file associations, workspaces, audio plugin cache, or preferences.
* **No rollback problem:** users who hit a blocker in `4.8 Preview` simply launch their existing `4.7 Stable` installation — no MSI uninstall, no `4.8 -> 4.7` config/workspace corruption, and no need for per-minor-version settings folders (`4.7/`, `4.8/`).
* **Continuous pre-release progression:** `alpha`, `beta`, and `rc` live in one side-by-side product with signed installers, real translations, and seamless in-place updates from `alpha` through `beta` to `rc`.
* **True side-by-side comparison:** composers and QA can run `4.7 Stable` and `4.8 Preview` concurrently on the same machine to compare engraving layout, playback, and plugins.
* **Clean `museupdater` behavior:** `Stable` and `Preview` each have a consistent `appId`, `UpgradeCode`, and bundle path across all updates within their own channel, eliminating cross-channel MSI/bundle mismatches.

### Trade-offs and limitations

* **No one-click in-place `Preview -> Stable` conversion:** `Preview` never turns into `Stable` in place. A user who installed *only* `Preview` on a clean machine must install `MuseScore Studio 4` separately (guided by the in-app release notification) and optionally uninstall `Preview`.
* **No in-Stable "Receive pre-release updates" toggle:** `Stable` cannot switch itself onto `Preview` via a checkbox; at most it can link to the Preview download page.
* **Settings edited in `Preview` stay in `Preview`:** customizations made to workspaces, palettes, or preferences while testing `Preview` do not automatically carry back into `Stable` unless the user exports/imports them.
* **Packaging and branding overhead:** `Preview` requires its own CI/packaging identity on Windows, macOS, and Linux, plus a visually distinct app icon/badge so users can tell `Stable` and `Preview` apart in the dock/taskbar.
* **Disk space:** users keeping both `Stable` and `Preview` installed pay for two application installs and two separate AppData directories.

## Alternatives

### 1. Keep the existing `testing` mode

Rejected. As verified in the codebase, `testing` used a separate Windows `UpgradeCode` while sharing `Program Files\MuseScore 4`, `MuseScore4.exe`, the update scheduled task, `CFBundleIdentifier`, `QSettings`, and `userAppDataPath()` with `Stable`. It broke side-by-side installs and blocked upgrades to `Stable` at the same time.

### 2. Single product with an opt-in pre-release channel (`stable <-> alpha/beta/rc -> stable`)

Considered (prototyped in the `update_channels` branch). In this model, `alpha`, `beta`, and `rc` share the exact same product identity as `stable` (`UpgradeCode`, install directory, `CFBundleIdentifier`, settings), and a checkbox in Preferences lets a `Stable` user opt into pre-releases and later receive the `Stable` release in place.

Rejected for MuseScore Studio because:

* Replacing the user's working editor with a pre-release and claiming `.mscz` associations exposes everyday work to regressions and irreversible `4.80` score format upgrades (`Err::FileTooNew` in `4.7`).
* Rolling back on Windows requires manually uninstalling the newer MSI because of `<MajorUpgrade DowngradeErrorMessage="..." />`.
* Rolling back `4.8 -> 4.7` breaks `Default.mws` (`WS_UiStates`, `WS_UiToolConfigs`, auto-migrated `4.80` `WS_Palettes`) and `known_audio_plugins.json`.
* With `application/autoUpdate` defaulting to `true`, any user who opts in for a single `rc` and forgets to turn the toggle off is automatically moved onto future pre-release cycles (including early `alpha` builds) on top of their production installation.

### 3. Single product + per-minor-version settings folders (`MuseScore/4.7/`, `MuseScore/4.8/` copied on first launch)

Considered as a mitigation for Alternative 2 so that rolling back from `4.8` pre-release to `4.7` leaves `4.7`'s settings intact.

Rejected based on the actual storage architecture:

* **Not a single `< 1 MB` folder:** `QSettings` on macOS uses `QSettings::NativeFormat` (`~/Library/Preferences/org.musescore.MuseScore.plist` via `cfprefsd`), not a subfolder of `userAppDataPath()`. Meanwhile `userAppDataPath()` mixes small user configs with hundreds of megabytes of caches and transient files (`update/` up to 500 MB, `cloud_scores/`, `locale/`, `logs/dumps/`), OAuth tokens (`*_cred.dat`), `recent_files.json`, and `update_request_history.json`. Blind copying is unsafe; selective copying requires splitting config/state/cache and migrating macOS off `NativeFormat`.
* **Stale-folder bug after rollback:** if a user tries `4.8` pre-release (creating `4.8/` from `4.7/`), rolls back to `4.7` for two months, and later upgrades to `4.8.0` stable, `4.8/` already exists with two-month-old pre-release state, so `4.8.0` does not pick up the newer `4.7` changes unless extra timestamp/re-migration logic is added.
* **Wrong granularity:** most minor releases (`4.1`–`4.7`) do not break config schemas; `4.8` is exceptional because it absorbed `5.0` changes. And per-minor folders still do not solve `.mscz` `4.80` incompatibility or MSI downgrade friction.
* *(Note: if future single-track upgrades ever need backward-safe format changes inside `MuseScore4`, schema-versioned files/keys — following `shortcuts_v2`'s `shortcuts/*.json` leaving `shortcuts.xml` untouched, e.g. `known_audio_plugins_v2.json` or versioned entries inside `.mws` — are cleaner than copying whole folders per minor version.)*

## Implementation

### Build modes and product identity

Replace `dev` / `testing` / `release` with three explicit modes (`MUSE_APP_BUILD_MODE`): `dev`, `preview`, and `release`.

| Aspect | `release` (Stable) | `preview` (Alpha / Beta / RC) | `dev` (Devel / Nightly) |
| --- | --- | --- | --- |
| `MUSE_APP_UNSTABLE` | `OFF` | `OFF` | `ON` |
| `MUSE_APP_IS_PRERELEASE` | `OFF` | `ON` | `ON` |
| `QCoreApplication::applicationName` | `MuseScore4` | `MuseScore4Preview` | `MuseScore4Development` |
| IPC server name (`ipc.h`) | `musescore-app-ipc-4` | `musescore-app-ipc-4-preview` | `musescore-app-ipc-4-development` |
| Windows `UpgradeCode` | `WIN_MSI_STABLE_MU4_GUID` | `WIN_MSI_PREVIEW_MU4_GUID` | n/a (`7z`) |
| Windows install dir | `MuseScore 4` | `MuseScore 4 Preview` | n/a (`7z`) |
| Windows executable & updater `appId` | `MuseScore4.exe` / `MuseScore4` | `MuseScore4Preview.exe` / `MuseScore4Preview` | `MuseScore4.exe` (no MSI task) |
| Windows `.mscz` default association | Yes | No (`SupportedTypes` only) | No |
| macOS `.app` bundle name | `MuseScore 4.app` | `MuseScore 4 Preview.app` | `MuseScore <ver> Nightly.app` |
| macOS `CFBundleIdentifier` | `org.musescore.MuseScore` | `org.musescore.MuseScorePreview` | `org.musescore.MuseScoreDevelopment` |
| Linux install suffix / `WM_CLASS` | `""` / `MuseScore4` | `preview` / `MuseScore4Preview` | `dev`/`nightly` / `MuseScore4Development` |
| Update feed | `latest` / `all` | `latest.prerelease` / `all.prerelease` | none (AppImage zsync for nightly) |

### Required fixes in the update module and CI

Independent of the packaging split, the following defects found during investigation should be fixed as part of this work:

1. **Remove the broken `MUSESCORE_ALLOW_UPDATE_ON_PRERELEASE` macro check** in `muse/framework/update/internal/updateconfiguration.cpp` (which never sees `app_config.h` and is app-specific inside the shared `muse` framework). Drive channel selection from `muse_framework_config.h` / build mode (e.g. `MUSE_APP_UPDATE_CHANNEL` or `application()->fullVersion().preRelease()`).
2. **Prevent feed downgrade on patch releases:** when publishing to `latest.prerelease`, compare semantic versions first so a patch release on an older branch (e.g. `4.7.2`) never overwrites a newer pre-release (`4.8.0-beta.1`) in the pre-release feed.
3. **Do not push `Stable`-GUID MSIs to legacy `latest.test.xml`:** older `4.7 testing` builds use `WIN_MSI_TESTING_MU4_GUID` and cannot cleanly install `WIN_MSI_STABLE_MU4_GUID` packages.
4. **Fix exact version matching in `buildscripts/ci/release/append_release_to_previous_releases.py`:** replace substring check `if release["version"] in version:` with exact equality `==` so `4.8.0-beta.2` does not overwrite `4.8.0-beta`.
5. **Handle hyphenated pre-release suffixes in `muse/framework/global/types/version.cpp`:** `parseVersionSuffix` splits only on `.`, which breaks comparison for tags like `4.1.0-beta-2` used by sibling Muse Framework apps.
6. **App-level Preview UX:** add a distinct Preview icon/badge and a "Stable release is available" prompt in `Preview` when the corresponding stable version ships.
