**English** | [Português (Brasil)](CHANGELOG.pt-BR.md)

# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project follows [Semantic Versioning](https://semver.org/).

---

## [0.28.0-android-7] — 2026-12-22

### Added

- **Launcher with two tabs:** **Data** (installed status and version, download or folder) and **Graphics** (OpenGL ES, Vulkan with the system driver, or a custom driver).
- **Start game button.** With the data installed it starts by itself after a **10-second** countdown; touching the screen, switching tabs or leaving the app cancels it. After a data download or import the game no longer starts by itself.
- **Performance monitor** during a match (**Settings → Graphics…**): graphics API, game and system RAM, CPU, GPU, temperatures and thermal status. You choose what to show, its opacity, position and size. Off by default.
- The Graphics tab shows the saved custom driver's name, and a notice explains that the app returns to OpenGL ES if the game fails with it.

- **Placing buildings in two steps:** tap to put the ghost, drag it to move (grab it anywhere on its body), turn it with a second finger dragging up or down, and tap a free spot to place it where the ghost is. A tap no longer builds at once.

### Changed

- **Settings → Graphics…** in the match now opens the performance monitor. To change API or driver, close the game and use the launcher's Graphics tab.

---

## [0.28.0-android-6] — 2026-12-21

### Added

- **Graphics dialog** before starting the game: checks Vulkan compatibility, explains limitations, and lets you choose OpenGL ES or Vulkan.
- **Custom Vulkan driver, fully automatic:** select the driver as a `.so` library or a `.zip` package. The app validates it and enables it; no manual `user.cfg` editing and no driver folder to create.
- **Settings menu** in the left-edge icon, with **Graphics…** and **Touch buttons…**.

### Changed

- If the game closes unexpectedly while using Vulkan, the app switches back to OpenGL ES the next time and tells you.
- When the graphics driver stops responding, the game now closes with a clear message in the log instead of a crash.

---

## [0.28.0-android-5] — 2026-12-21

### Fixed

- **Download mods** (mod.io) failed with an SSL certificate error. It now uses the Android system certificates.
- **Vulkan graphics with the system driver:** the terrain appeared corrupted (gray noise, stripes, black patches). It now renders correctly.
- **Vulkan:** the game closed when you left the app and came back. It now recovers and keeps running.
- The key list in the on-screen button editor could barely be scrolled.

---

## [0.28.0-android-4] — 2026-12-19

### Added

- **Data screen on first launch.** The app downloads the official data (~1.3 GB, with speed and time remaining) or uses an **existing game folder in place, without copying**. The official files are not modified. Leaving the app during the download cancels it.
- **Configurable on-screen keyboard buttons**, during matches only: key, name (alias), shape (square, rectangle, circle), mode (hold or toggle), position and size. Keys follow the same path as a physical keyboard, so they work in online matches with PC players. The layout is saved in `/sdcard/0ad/appdata/config/touchkeys.json`.
- **Two-finger camera rotation** (twist). `user.cfg` options: `touch.rotate`, `touch.rotatethreshold`, `touch.rotateinvert`.
- **Long press with drag:** the right button stays pressed until you lift your finger, so dragging sets the formation facing.
- **List scrolling in menus** with one finger (vertical drag): `touch.menuscroll`, `touch.menuscrollstep`.
- **Collada (`.dae`) 3D models**, for example in mods, now open normally.
- App interface in **English and Portuguese**, following the device language.
- Notice that the download requires keeping the app open.

### Changed

- Long press (right click) went from 1 s to 0.6 s (`touch.longpresstime`), and the order is given on release.
- The Android **Back** button is now **Esc** instead of closing the game.
- The app screens were redesigned (two-column data screen with a rotating background of official 0 A.D. artwork).

### Removed

- The **`quickbar`** mod: the native keyboard buttons replace it, without changing the game or requiring the same mod from everyone in an online match.

### Fixed

- Edge scrolling that kept going on its own after touching near the screen edge.
- A synthetic left button that got stuck when the second finger lifted before the first during rectangle selection.
- Game not starting when `config/default.cfg` was missing from the data folder: the app now places it automatically.

### Known limitations

- **Scenario editor (Atlas) unavailable.** 0 A.D.'s editor is a computer program with no Android version. The menu button shows a notice. Maps made on a PC can be copied to the device.
- **Third-party mods are not officially supported.** In an online match, all players must have the same mods.
- **Local multiplayer works.** Between Android, Windows and Steam Deck using the host's IP.
- **Online multiplayer.** Connecting to the lobby works. Creating and joining matches through the lobby has not been tested yet.
- **Custom shaders are not supported.** Only the shaders in `public.zip` are used.
- **Custom Vulkan drivers are still being tested.**

---

## [0.28.0-android-3] — 2026-11-14

### Added

- **Connection to the online multiplayer lobby.** You can now connect to the online game lobby.

### Known limitations

- **Local multiplayer works.** Between Android, Windows and Steam Deck using the host's IP.
- **Online multiplayer.** Connecting to the lobby works. Creating and joining matches through the lobby has not been tested yet.
- **Mods are not officially supported.** Untested; only `quickbar` was maintained.
- **Custom shaders are not supported.** Only the shaders in `public.zip` are used.
- **Custom Vulkan drivers are still being tested.** Compatibility varies by GPU (Adreno 6xx/7xx/8xx) and by Turnip/PurpleVK build.

---

## [0.28.0-android-2] — 2026-11-05

### Added

- **Custom Vulkan driver support.**
  - Loads custom drivers from `/sdcard/0ad/drivers/<name>/`.
  - Configured through `user.cfg`: `rendererbackend.vulkan.library = "<name>"`.
- Support for `rendererbackend = "vulkan"` with a custom driver, with automatic fallback to the system Vulkan driver on failure.

### Known limitations

- **Local multiplayer works.** Between Android, Windows and Steam Deck using the host's IP.
- **Online multiplayer.** The lobby and online connection were not adapted.
- **Mods are not officially supported.** Untested; only `quickbar` was maintained.
- **Custom shaders are not supported.** Only the shaders in `public.zip` are used.
- **Custom Vulkan drivers are still being tested.** Compatibility varies by GPU (Adreno 6xx/7xx/8xx) and by Turnip/PurpleVK build. Try different driver versions and, if needed, `TU_DEBUG=sysmem` to work around rendering problems.

---

## [0.28.0-android-1] — 2026-10-15

### Added

- First public release of the 0 A.D. 0.28.0 Android ARM64 port.
- Signed release APK (~32 MB).
- `quickbar` helper mod — an expandable shortcut bar for playing without a keyboard.
- Complete documentation: `INSTALL.md`, `CONTROLS.md`, `TROUBLESHOOTING.md`, `REPORTING.md`.

### Features

- Game running on Android ARM64.
- Touch controls: tap, press and hold, drag, pinch.
- Working audio (music and sound effects).
- GUI rendering correctly.

### Fixed

- Crash when opening the game on Android 11+ because of the missing storage permission.
- APK install error (`INSTALL_FAILED_INVALID_APK`).

### Optimized

- Much smaller final APK (142 MB → 32 MB).

### Known limitations

- **Local multiplayer works.** Between Android, Windows and Steam Deck using the host's IP.
- **Online multiplayer.** The lobby and online connection were not adapted.
- **Mods are not officially supported.** Untested; only `quickbar` was maintained.
- **Custom shaders are not supported.** Only the shaders in `public.zip` are used.
- **No physical keyboard or gamepad support.** Untested.

---

## Changelog format

### Change types

- `Added` — new features
- `Changed` — changes to existing features
- `Deprecated` — features that will be removed
- `Removed` — removed features
- `Fixed` — bug fixes
- `Security` — vulnerability fixes

### Versioning

This project uses the pattern `MAJOR.MINOR.PATCH-variant`:

- **MAJOR/MINOR/PATCH** — version of the base 0 A.D. (e.g. `0.28.0`)
- **variant** — port number (e.g. `android-1`, `android-2`)
