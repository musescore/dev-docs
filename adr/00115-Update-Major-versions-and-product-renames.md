# 00115 Update: Major versions, product renames, and in-place updates

Date: 2026-12-17   
Tags: update, release, packaging, installer, major-version, rename   
Maintainers: Elnur Ismailzada   

## Status: Proposed

## Context

`muse/framework/update` implements in-place application updates across three desktop platforms, followed by an automatic relaunch:

* **macOS:** `MacUpdateInstaller` unpacks the downloaded `.dmg` and hands the staged `.app` to `museupdater`, which swaps it into the running bundle path (`renamex_np(..., RENAME_SWAP)` in `helper/swap.cpp`) and relaunches that path via `open`.
* **Linux:** `LinuxUpdateInstaller` validates the downloaded AppImage and lets `museupdater` swap it into `$APPIMAGE`, then relaunches `$APPIMAGE`.
* **Windows:** `WinUpdateInstaller` signals a per-machine scheduled task (`\Muse\<appId> Update`, running `museupdater.exe` as `SYSTEM`), which verifies the Authenticode signature, MSI `UpgradeCode`, and version, runs `MsiInstallProductW` with `INSTALL_ROOT=<installDir>`, and relaunches the registered `AppPath`.

This mechanism works reliably for minor and patch updates inside an unchanged product line, where the bundle/executable name, install path, and OS identifiers stay constant. However, when a **major version boundary** (`4.x -> 5.0`) or a **product rename** (`MuseScore` -> `MuseScore Studio`) is crossed, the current design produces broken and inconsistent behavior across platforms:

* **macOS:**
  * `MacUpdateInstaller` swaps the new bundle into `currentBundlePath()` regardless of the bundle's name inside the `.dmg`, leaving `MuseScore 5` or `MuseScore Studio` installed under `/Applications/MuseScore 4.app`.
  * `helper/platform_mac.cpp` pins only `TeamIdentifier` (`subject.OU`) and does not check `CFBundleIdentifier`. Swapping a bundle with a different `CFBundleIdentifier` (`org.musescore.MuseScore` -> `org.musescore.MuseScoreStudio5` in `version.cmake`) into the same `.app` path silently changes the app's identity in place, invalidating TCC permissions (microphone/MIDI/files), `NSUserDefaults`/`QSettings` plist lookup, QuickLook extension registration (`MuseScoreQuickLookPreviewExtension.appex`), and Dock references.
  * `renamex_np` preserves timestamps and does not notify LaunchServices, so Finder, Spotlight, and the Dock can keep showing a stale icon or stale metadata from IconServices/LaunchServices caches even when the icon changes within the same major version.
* **Linux:**
  * `LinuxUpdateInstaller` overwrites `$APPIMAGE` under its existing filename (which currently includes the full version, e.g. `MuseScore-Studio-4.6.4-x86_64.AppImage`), so the on-disk filename drifts from the actual version and product name.
  * For users who integrated the AppImage via `portable-utils install`, extracted `.desktop` entries, icons, and symlinks (`mscore`, `musescore`) are not refreshed on in-place swap. Moreover, `SetupAppImagePackaging.cmake` and `src/app/main.cpp` do not version `.desktop`, AppStream `<id>`, or icon names by major version (`org.musescore.MuseScore.desktop`), so side-by-side 4.x and 5.x integrations overwrite each other.
  * `buildscripts/ci/linux/package.sh` embeds `UPDATE_INFORMATION` pointing at `latest|MuseScore-Studio-*<arch>.AppImage.zsync`, allowing `AppImageUpdate` to jump across major versions as well.
* **Windows:**
  * `.github/workflows/build_windows.yml` still passes `WIN_MSI_STABLE_MU4_GUID` even on the `5.0.0` branch. Because 4.x and 5.x share one MSI `UpgradeCode`, `<MajorUpgrade>` makes 5.x uninstall 4.x even during a **manual** install.
  * `WinUpdateInstaller::appId()` derives the update task ID from the executable basename (`MuseScore4` -> `MuseScoreStudio5`). During an in-place upgrade that changes the executable name under a shared `UpgradeCode`:
    1. `\Muse\MuseScore4 Update` runs the new MSI with `INSTALL_ROOT="C:\Program Files\MuseScore 4"`, installing the new product into the old directory.
    2. `<MajorUpgrade>` removes 4.x with `UPGRADINGPRODUCTCODE` set, so `WIX.template.in`'s `UnregisterUpdateTask` (`REMOVE="ALL" AND NOT UPGRADINGPRODUCTCODE`) does not run, leaving `\Muse\MuseScore4 Update`, `HKLM\SOFTWARE\Muse\Update\MuseScore4`, and `%ProgramData%\Muse\Update\MuseScore4` orphaned.
    3. The new MSI registers a second task `\Muse\MuseScoreStudio5 Update`.
    4. `applyRun()` in `helper/updatetask_win.cpp` attempts to relaunch `appPath` read **before** `MsiInstallProductW` (`...\bin\MuseScore4.exe`), which no longer exists, so relaunch fails.
  * `WIX.template.in` uses a hardcoded `Component` GUID (`76707452-ee26-4f9a-9650-2cf2c70a6448`) for `RegisterTypes`, which would violate MSI Component Rules if 4.x and 5.x were installed side by side with different `UpgradeCode`s.
* **Update feed and client logic:**
  * `AppUpdateService::checkForUpdate()` only compares `update <= current` and never checks the major version boundary or installer identity compatibility.
  * `src/app/main.cpp` already isolates `QCoreApplication::applicationName` by major version (`MuseScore4` vs `MuseScoreStudio5`), so `QSettings`, `userAppDataPath()`, and `Documents/<AppName>` are already separate across major versions — even `AppUpdateScenario::delayedInit()` cannot read `installingVersion` across that boundary.

Historically, MuseScore major versions (`2.x`, `3.x`, `4.x`) install side by side. This matches established practice in production creative software where major versions change engraving/layout algorithms, project file schemas, plugins, and audio engines (Steinberg Dorico, Blender, JetBrains IDEs, Adobe Creative Cloud, Ableton Live), as well as the platform updater invariants of Sparkle, Squirrel/Velopack, `electron-updater`, and Windows Installer (MSI).

This ADR complements [00114 Release: Side-by-side pre-release builds and update channels](00114-Release-Pre-release-channels.md): `00114` isolates release tracks (`release`, `preview`, `dev`) within a major version, while this document defines the contract across **major versions** and **product renames**.

## Decision

We adopt a **hybrid update model**: **in-place updates within a single major version line**, and **side-by-side installation across major versions**.

### 1. In-place updates stay strictly within one major version line

* Within a major version (`4.6.x -> 4.7.0`, `5.0.0 -> 5.1.0`), `muse/framework/update` performs automated in-place replacement and relaunch.
* Every platform's technical product identity is **immutable for the lifetime of a major version line**:
  * Windows: MSI `UpgradeCode`, default install directory, executable name, and update task `appId`.
  * macOS: `CFBundleIdentifier` and on-disk `.app` bundle name.
  * Linux: `.desktop` / AppStream ID, `WM_CLASS`, and on-disk `$APPIMAGE` path during swap.
  * Runtime: `QCoreApplication::applicationName` and IPC socket name.
* Platform updaters enforce identity pinning unconditionally:
  * **Windows:** `UpgradeCode` match (already enforced by `updatetask_win.cpp`).
  * **macOS:** both `TeamIdentifier` and `CFBundleIdentifier` must match between the running bundle and the staged update bundle.
  * **Linux:** major version / product line check before swapping.
* Because `muse/framework/update` is shared across Muse Framework applications (some of which may use an evergreen single-line model), the major-version boundary check in `AppUpdateService` is driven by a configuration policy (`IUpdateConfiguration::allowInPlaceMajorUpgrade()`), defaulting to `false` (and explicitly `false` for MuseScore Studio). Platform identity pinning (`UpgradeCode`, `CFBundleIdentifier`) remains unconditional regardless of this setting.

### 2. Major version transitions are side-by-side, never in-place

* Installing a new major version (`5.x`) never overwrites or uninstalls a previous major version (`4.x`), whether installed manually or triggered from an in-app notification.
* Update feeds are scoped by major version (and release track per `00114`), so `4.x` continues to receive `4.x` patch/minor updates even after `5.0` ships.
* To notify users of a new major release without overwriting their existing installation, the update system supports an **informational / side-by-side upgrade flow** (analogous to Sparkle's `sparkle:informationalUpdate`):
  * When a newer major version is announced (either via a dedicated feed field or when `AppUpdateService` encounters `update.major() > current.major()` with `allowInPlaceMajorUpgrade() == false`), the app does **not** stage or invoke `museupdater` and does **not** force-close the current major version.
  * Instead, the UI presents a "New major version available" notice explaining that the new version installs alongside the current one, with an action to open the download page / Muse Hub or launch the downloaded installer manually.
* Settings remain isolated per major version (`MuseScore4` vs `MuseScoreStudio5`). Carrying preferences, shortcuts, or paths forward from an older major version is handled as an optional, non-destructive first-launch import in the new major version (like Blender / JetBrains), never by mutating the older version's profile.

### 3. Product renames

* **Rename on a major boundary (preferred rule):** changes to machine-readable product names, `CFBundleIdentifier`, `.app` bundle filename, Windows install directory, `.exe` filename, and Linux desktop IDs are deferred to the next major version (`MuseScore 4.app` / `MuseScore4.exe` stay as-is in 4.x; `MuseScore Studio 5.app` / `MuseScoreStudio5.exe` start cleanly in 5.0).
* **Rename within an existing major line (when unavoidable):** only user-facing strings (window title, `CFBundleDisplayName`, Windows `ProductName` / shortcut labels) and icons may change. Technical identifiers (`UpgradeCode`, `CFBundleIdentifier`, `applicationName`, update task `appId`, on-disk `.app` name) stay unchanged, and the updater explicitly refreshes OS icon/metadata caches after the swap.
* As defense in depth in `muse/framework/update`, Windows `museupdater` decouples its task `appId` from the executable basename and re-reads `AppPath` from the registry **after** `MsiInstallProductW` succeeds, so even if a sibling Muse Framework app renames its executable inside a single `UpgradeCode`, relaunch and task ownership do not break.

### 4. Product identifiers: unique per `(major, track)`

* Every `(major, track)` pair — e.g. `(4, release)`, `(4, preview)`, `(5, release)`, `(5, preview)` — has its own stable set of OS identifiers:
  * **Windows:** dedicated MSI `UpgradeCode` per `(major, track)`, dedicated `RegisterTypes` component GUID per major version, and dedicated install directory / executable / update task `appId`.
  * **macOS:** dedicated `CFBundleIdentifier` per `(major, track)` (including major version starting from 5.x: `org.musescore.MuseScoreStudio5`, `org.musescore.MuseScoreStudio5Preview`, `org.musescore.MuseScoreStudio5Development`) and matching `.app` bundle name.
  * **Linux:** major-versioned desktop entry, AppStream `<id>`, icon name, `WM_CLASS`, and major-scoped AppImage `UPDATE_INFORMATION`.
* Windows `UpgradeCode` GUIDs are **not secrets** (they are stored in plain text in every published `.msi`'s `Property` table). Storing them in CI secrets named after a specific major version (`WIN_MSI_STABLE_MU4_GUID`) caused 5.0 to silently inherit 4.x's GUID. Starting with 5.x, `UpgradeCode`s are defined explicitly in the repository configuration (keyed by major version and track) or derived deterministically (UUIDv5 from `(org.musescore, major, track)`), while preserving the legacy 4.x GUIDs unchanged for existing 4.x installations.

## Consequences

### Positive

* **Safe side-by-side major versions:** installing `MuseScore Studio 5` (manually or via notification) never removes `MuseScore 4`, never overwrites its directory, and never corrupts its workspaces, plugins, or preferences. Musicians can keep working on existing 4.x scores while adopting 5.x.
* **Consistent behavior across all three platforms:** Windows, macOS, and Linux follow the exact same lifecycle rules for minor updates vs major upgrades.
* **No silent identity corruption or broken relaunches:** macOS rejects cross-bundle-ID swaps; Windows keeps update tasks isolated per `(major, track)` and always relaunches the post-install `AppPath`; Linux keeps existing `.desktop` and AppImage integrations intact during minor updates.
* **Fresh icons after updates:** explicit cache invalidation on macOS, Windows, and Linux resolves stale icons when artwork changes within a major version.
* **Eliminates the "forgot to rotate CI secret" failure mode:** version-keyed `UpgradeCode`s in repository config make accidental `UpgradeCode` reuse on future major bumps (5 -> 6) impossible.

### Trade-offs and limitations

* **No automated one-click in-place `4.x -> 5.x` migration:** users moving from 4.x to 5.x go through a standard side-by-side install (and uninstall 4.x themselves if/when they no longer need it).
* **Two installations on disk during transition:** users who keep both 4.x and 5.x pay for disk space for two binaries and two profile directories.
* **Mid-major rebranding stays cosmetic on disk:** if a product is renamed mid-major, existing installations retain their old directory/bundle filenames on disk until the next major version (matching Sparkle, Squirrel/Velopack, and Homebrew Cask conventions).
* **Feed infrastructure must become major-aware:** `updates.musescore.org` (and CI release publishing) needs per-major feed routing or query filtering so 4.x and 5.x streams do not collide.
* **Existing 4.x clients in the wild:** already-shipped 4.x binaries do not have the new client-side major guard. Preventing them from attempting an in-place jump to 5.0 relies on keeping the legacy 4.x feed pinned to 4.x releases (and giving 5.x a new `UpgradeCode` on Windows, which existing `museupdater.exe` will already reject).

## Alternatives

### 1. Support in-place upgrades across major versions (with bundle/directory renaming and cleanup)

Considered: letting `museupdater` rename `/Applications/MuseScore 4.app` to `MuseScore Studio 5.app`, migrate or drop old Windows install directories and scheduled tasks, and replace `$APPIMAGE` under a new filename.

Rejected because:

* **Breaks MuseScore's side-by-side contract:** composers and educators rely on keeping 4.x alongside 5.x while active scores depend on 4.x engraving layout and plugins.
* **Platform fragility:** changing `CFBundleIdentifier` and renaming `.app` in place breaks macOS TCC grants, Dock pins, QuickLook extensions, and Homebrew casks; changing the Linux AppImage filename breaks external `.desktop` files, symlinks, `AppImageLauncher`, and `Gear Lever`; relocating Windows `INSTALL_ROOT` during a silent MSI upgrade overrides user-chosen install paths and complicates rollback.
* **Split user data:** because `applicationName` already changes with the major version, an in-place binary swap would still launch into a blank profile and lose the old `installingVersion` state unless a full cross-major profile migration were built into the updater itself.

### 2. Share a single `UpgradeCode` across major versions (evergreen model)

Considered: adopting the Chrome / VS Code model — no major version in install paths, bundle names, `CFBundleIdentifier`, `applicationName`, or `UpgradeCode`, so `5.0` seamlessly replaces `4.x` everywhere.

Rejected for MuseScore Studio because:

* Engraving and score format changes between major versions are not backward-compatible; forcing every user onto 5.0 in place removes their ability to open or print legacy projects with identical layout.
* MuseScore's existing runtime (`QCoreApplication::applicationName`), Windows packaging (`MuseScore4.exe`, `ProgIdSuffix`), and macOS packaging (`MuseScore 4.app`) are already structured around versioned major installations; abandoning side-by-side would regress a long-standing user expectation.
* Note that evergreen Muse Framework apps that *do* want this model remain supported by opting into `allowInPlaceMajorUpgrade() == true` and keeping their `UpgradeCode`, `CFBundleIdentifier`, and install paths version-free.

### 3. Rename the Linux AppImage file on every in-place minor update

Considered: having `museupdater` write the new AppImage under the new release's filename (`MuseScore-Studio-5.1.0-x86_64.AppImage`) and delete the old file (`MuseScore-Studio-5.0.0-x86_64.AppImage`).

Rejected as the default swap behavior because `museupdater` cannot safely discover and rewrite every external reference to the old filename (user-created `.desktop` files, desktop panel pins, CLI symlinks, `AppImageLauncher`, `Gear Lever`). Keeping the `$APPIMAGE` path stable during swap — and using a version-free major filename (`MuseScore-Studio-5-x86_64.AppImage`) when installed/integrated — avoids both stale version numbers in filenames and broken launchers.

## Implementation

### Product identity matrix across major versions

Extending [00114](00114-Release-Pre-release-channels.md)'s track table across major versions:

| Aspect | 4.x `release` (existing) | 5.x `release` | 5.x `preview` |
| --- | --- | --- | --- |
| `QCoreApplication::applicationName` | `MuseScore4` | `MuseScoreStudio5` | `MuseScoreStudio5Preview` |
| IPC server name | `musescore-app-ipc-4` | `musescore-app-ipc-5` | `musescore-app-ipc-5-preview` |
| Windows `UpgradeCode` | Legacy MU4 stable GUID | Dedicated MU5 stable GUID | Dedicated MU5 preview GUID |
| Windows `RegisterTypes` Component GUID | Legacy GUID | New MU5 GUID (or `Guid="*"`) | Separate / `SupportedTypes` only |
| Windows install dir | `MuseScore 4` | `MuseScore Studio 5` | `MuseScore Studio 5 Preview` |
| Windows executable | `MuseScore4.exe` | `MuseScoreStudio5.exe` | `MuseScoreStudio5Preview.exe` |
| Windows updater `appId` | `MuseScore4` | Stable line ID (e.g. `MuseScoreStudio5` or `UpgradeCode`) | Stable line ID (`MuseScoreStudio5Preview`) |
| macOS `.app` bundle name | `MuseScore 4.app` | `MuseScore Studio 5.app` | `MuseScore Studio 5 Preview.app` |
| macOS `CFBundleIdentifier` | `org.musescore.MuseScore` | `org.musescore.MuseScoreStudio5` | `org.musescore.MuseScoreStudio5Preview` |
| Linux desktop / AppStream ID | `org.musescore.MuseScore` | `org.musescore.MuseScoreStudio5` | `org.musescore.MuseScoreStudio5Preview` |
| Linux `WM_CLASS` | `MuseScore4` | `MuseScoreStudio5` | `MuseScoreStudio5Preview` |
| Update feed | `v4` (`latest` / `all`) | `v5` (`latest` / `all`) | `v5` (`latest.prerelease` / `all.prerelease`) |

### Cross-platform (`muse/framework/update` & feed)

1. **Major-scoped feeds:** route update checks by major version (via `IUpdateRequestParamsProvider` query parameters or major-versioned feed paths in `src/app/configs/update.cfg`) so `4.x` stays on `4.x` releases after `5.0` ships. Keep the legacy unversioned `feed/latest.xml` serving `4.x` for already-shipped 4.x clients.
2. **Client-side major boundary guard:** add `bool allowInPlaceMajorUpgrade() const` to `IUpdateConfiguration` (default `false`). In `AppUpdateService` / `AppUpdateScenario`, when `update.major() != current.major()` and in-place major upgrade is disallowed, skip `prepareUpdate()` / `finalizeUpdate()` and present the informational side-by-side upgrade flow (open download URL or launch downloaded installer manually without forcing an in-place swap).

### Windows

1. **Per-major `UpgradeCode` in repository config:** move 5.x `UpgradeCode` definitions out of the `WIN_MSI_*_MU4_GUID` CI secrets in `.github/workflows/build_windows.yml` into explicit `(major, track)` configuration in `SetupWindowsPackaging.cmake` (retaining legacy MU4 GUIDs for 4.x builds).
2. **Side-by-side-safe `RegisterTypes` component in `WIX.template.in`:** assign a distinct Component GUID for 5.x (`Guid="*"` or new per-major GUID) and separate shared version-independent keys (`.mscz`, `CurVer`, `musescore` URL protocol) from version-specific keys so uninstalling 4.x cannot break 5.x file associations (and vice versa).
3. **Decouple `museupdater` task `appId` from exe name and fix post-install relaunch:**
   * Pass an explicit stable line identifier (`MUSE_APP_UPDATE_ID` or `UpgradeCode`) to `--register-task` / `--unregister-task` and `WinUpdateInstaller::appId()` instead of deriving it from `completeBaseName()`.
   * In `helper/updatetask_win.cpp::applyRun()`, re-read `REG_VALUE_APP_PATH` from `HKLM\SOFTWARE\Muse\Update\<appId>` **after** `MsiInstallProductW` succeeds before calling `startInUserSession()`, so an exe rename within the same `UpgradeCode` still relaunches cleanly.
4. **Refresh shell icon cache:** call `SHChangeNotify(SHCNE_ASSOCCHANGED, SHCNF_IDLIST, nullptr, nullptr)` after a successful update install.

### macOS

1. **Pin `CFBundleIdentifier` in `MacUpdateInstaller` and `museupdater`:**
   * Read the running bundle's `CFBundleIdentifier` and reject staged `.app` bundles whose `Info.plist` identifier differs (both in `MacUpdateInstaller::prepareUpdate()` and in `helper/platform_mac.cpp::verifyInstall()`, e.g. extending the `codesign -R` requirement with `and identifier "<bundleId>"`).
2. **Invalidate Finder / Dock / LaunchServices icon cache:**
   * After swapping the bundle in `helper/swap.cpp` / `helper/platform_mac.cpp` (before `open`), update the bundle modification time (`utimensat(AT_FDCWD, dst, nullptr, 0)`) and force LaunchServices re-registration (`LSRegisterURL` or `lsregister -f <dst>`).
3. **Apply the product rename cleanly on 5.0:**
   * Update `buildscripts/ci/macos/package.sh` (resolving `#32235`) to package 5.x as `MuseScore Studio 5.app` (and `MuseScore Studio 5 Preview.app`), while keeping 4.x as `MuseScore 4.app`.

### Linux

1. **Version desktop integration by major version:** update `SetupAppImagePackaging.cmake`, `org.musescore.MuseScore.desktop.in`, `org.musescore.MuseScore.appdata.xml.in`, and `src/app/main.cpp` so 5.x uses major-scoped `.desktop`, AppStream `<id>`, icon, and binary/symlink names that coexist cleanly with 4.x.
2. **Scope `UPDATE_INFORMATION` to the major version:** in `buildscripts/ci/linux/package.sh`, restrict the zsync pattern for `stable` to `MuseScore-Studio-${MAJOR_VERSION}.*-${PACKARCH}.AppImage.zsync` (or equivalent major-scoped channel).
3. **Keep `$APPIMAGE` stable on in-place swap and refresh `portable-utils` integration:**
   * Keep swapping into `$APPIMAGE` inside a major version so external `.desktop` entries, symlinks, `AppImageLauncher`, and `Gear Lever` do not break.
   * For 5.x, have `portable-utils install` place/normalize the integrated AppImage under a patch-version-free filename (`MuseScore-Studio-5-<arch>.AppImage`) so the filename does not go stale after minor updates.
   * When an in-place swap updates an AppImage integrated via `portable-utils` (detected by a matching `Exec=` entry in `~/.local/share/applications`), refresh the extracted `.desktop` and icon files and run `update-desktop-database` / `gtk-update-icon-cache`.
