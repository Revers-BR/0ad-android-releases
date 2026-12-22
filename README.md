**English** | [Português (Brasil)](README.pt-BR.md)

# 0 A.D. for Android ARM64 — Releases

This repository distributes **unofficial builds of 0 A.D. 0.28.0 for Android ARM64**, plus documentation for the mobile version.

> **Notice:** this is an **unofficial port**. 0 A.D. is developed by Wildfire Games and the community. This project **does not change the game's original source code or data**; it only adapts the game to run on Android ARM64. The touch features (on-screen keyboard buttons, gestures) are built into the app and are not mods, so they work in online matches with PC players.

---

## 📥 Download

APKs are available in the [**Releases**](../../releases) tab of this repository.

| Version | Date | Size | What's new |
|---|---|---|---|
| 0.28.0-android-7 | 2026-12-22 | ~35 MB | Launcher with Data and Graphics tabs, Start button, performance monitor, two-step building placement |
| 0.28.0-android-6 | 2026-12-21 | ~35 MB | Graphics dialog, automatic custom Vulkan driver, Settings menu |
| 0.28.0-android-5 | 2026-12-21 | ~35 MB | Fixes: mod download, Vulkan graphics and app resume |
| 0.28.0-android-4 | 2026-12-19 | ~33 MB | In-app data download, configurable keyboard buttons, two-finger rotation, `.dae` models |
| 0.28.0-android-3 | 2026-11-14 | ~32 MB | Connection to the online multiplayer lobby |
| 0.28.0-android-2 | 2026-11-05 | ~32 MB | Custom Vulkan driver support |
| 0.28.0-android-1 | 2026-10-15 | ~32 MB | First public release |

**Requirements:**
- Android 5.0+ (API 21+) with ARM64 (arm64-v8a)
- 6 GB of RAM recommended
- ~4 GB of free space for the game data
- GPU with OpenGL ES 2.0+
- Tested on: POCO F3 (Adreno 650)

---

## 🎥 Test videos

Gameplay tests and demos of the port running on a real device:

- [**reddit.com/user/Revers1987**](https://www.reddit.com/user/Revers1987/)

---

## 🚀 Quick install

### 1. Install the APK

    adb install -r 0ad-release.apk

Or copy the `.apk` to the device and open it.

### 2. Grant storage permission

On **Android 11+**, the app **needs** full storage access. On first launch the app takes you to the Android permission screen, or you can do it manually:

**Settings → Apps → 0 A.D. → Permissions → Files and media → Allow management of all files**

Or via ADB:

    adb shell appops set com.sabino.play0ad MANAGE_EXTERNAL_STORAGE allow

> ⚠️ **Without this permission the app cannot access the game data.**

### 3. Game data

The 0 A.D. game data is **not included in the APK**. When you open the app without data, a screen offers two options:

- **Download official data** — about **1.3 GB**, downloaded from the official 0 A.D. website, with speed and time remaining. The official files are not modified. **Keep the app open on this screen during the download:** if you leave the app or switch screens, the download is cancelled and starts over.
- **Use an existing game folder** — pick the folder that contains `mods/public/public.zip` (for example, an installation you already had). It is used **in place, without copying anything**.

The app also handles the `config/default.cfg` file. If you prefer, you can copy the data by hand; see [`docs/INSTALL.md`](docs/INSTALL.md).

### 4. Start the game

Tap the **0 A.D.** icon on the home screen.

---

## 🎮 Touch controls

| Gesture | Action |
|---|---|
| 1 finger — tap | Select units |
| 1 finger — press and hold | Right click (move, attack). The order is given on release; dragging before releasing sets the formation facing |
| 1 finger — drag | Selection rectangle |
| 1 finger — vertical drag, in menus | Scroll lists (maps, lobby, options) |
| 2 fingers — drag | Move the camera |
| 2 fingers — pinch | Zoom |
| 2 fingers — twist | Rotate the camera |
| Android Back button | Esc (opens the game menu, cancels building placement) |

### On-screen keyboard buttons

During a match, a three-line icon on the left edge opens **Settings**; **Touch buttons…** there opens the button editor. You choose a keyboard key, give it a **name** (for example "Move up" instead of "W"), set the **shape** (square, rectangle or circle) and the **mode**:

- **Hold** — the key stays pressed while your finger is on the button.
- **Toggle** — one tap turns it on, another turns it off.

Buttons can be moved and resized, and they only appear during a match, never in menus. A **Shift** button (hold or toggle mode) lets you, for example, train units in batches or add to the selection. More details in [`docs/CONTROLS.md`](docs/CONTROLS.md).

---

## 🧩 Mods, scenario editor and maps

- **Mods:** the `quickbar` mod was removed because the native keyboard buttons replace it. You can install or create other mods; see [`mods/README.md`](mods/README.md). In an online match, all players must have the same mods.
- **`.dae` (Collada) 3D models:** supported since version 0.28.0-android-4.
- **Scenario editor:** **not available** on Android. 0 A.D.'s editor (Atlas) is a computer program and has no Android version. The menu button still appears and shows a notice. Create maps on a PC and copy the files to the device (`/sdcard/0ad/appdata/data/mods/user/maps/scenarios/`).

---

## 🖥️ Graphics: OpenGL ES, Vulkan and custom drivers

When you open the app it shows a **launcher** with two tabs and a **Start game** button.

### Start game button

- **Start game** starts the match. It is only enabled when the game data is installed.
- When the data is already installed, the button counts down **10 seconds** and starts by itself. **Touch the screen, switch tabs or leave the app** and the countdown is cancelled; then start it yourself when you are ready.
- After a data download or import the game does **not** start by itself, so you can check the graphics first.

### Data tab

Shows whether the game data is installed (and its version). If it is, the download button is hidden and the folder button reads **Use another folder**. If it is not, it offers the download or picking an existing folder (see *Game data* above).

### Graphics tab

The first time you open it, the app checks your device and shows **Current:** with what is in use. Options:

- **OpenGL ES (recommended).** Works on every device.
- **Vulkan (system driver).** The app tells you the GPU, the Vulkan version and any limitation. For example, some Adreno drivers do not support compressed textures; the game works around it, but uses more memory and Android may close it on devices with little RAM.
- **Vulkan with a custom driver** (Adreno GPUs, Android 10 or later), such as **Turnip**. Use **Change driver** to select the file, either the `.so` library or the `.zip` package. The app checks that it is a valid arm64 Vulkan driver and sets everything up automatically; nothing to edit by hand. The saved driver's name is shown, and **Remove** deletes it. Only one driver is kept at a time.
- **Check again** repeats the compatibility test.

The selected option is highlighted with a green ✓. After you pick a driver the app warns you: if the game fails with it, the app goes back to OpenGL ES the next time you open it (the driver stays saved).

Support for custom drivers is still being tested. Compatibility varies by GPU and by driver build; if a driver makes the game close, try another build.

To change the graphics later, close the game and open the app again: the launcher appears with the Graphics tab.

### Performance monitor

During a match, tap the three-line icon on the left edge, then **Settings → Graphics…**. There you can turn on an **on-screen monitor**, similar to the Steam Deck's, and choose:

- **What to show:** graphics API in use, game RAM, system RAM, CPU, GPU, temperatures (battery, CPU, GPU) and thermal status. Tap a row to show or hide it; the current values are shown live.
- **Opacity:** 25%, 50%, 75% or 100%.
- **Position:** any of the six spots (corners and top/bottom center).
- **Size:** small, medium or large.

The monitor does not intercept touches, so you can keep playing under it. It is off by default.

Notes: the CPU value is the game's use measured in cores, so it can go above 100% (for example 120% means a bit more than one core busy). Not every device lets apps read every value; if the system does not provide one, it is shown as unavailable.

---

## 📚 Documentation

- [`docs/INSTALL.md`](docs/INSTALL.md) — full installation
- [`docs/CONTROLS.md`](docs/CONTROLS.md) — touch controls and on-screen buttons
- [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) — common problems
- [`docs/REPORTING.md`](docs/REPORTING.md) — how to report a problem
- [`CHANGELOG.md`](CHANGELOG.md) — version history

## License

0 A.D. is distributed under the **GPL v2 or later**. See [`LICENSE.txt`](LICENSE.txt). The data-screen artwork is © Wildfire Games, under CC BY-SA 3.0.
