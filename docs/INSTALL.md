**English** | [Português (Brasil)](INSTALL.pt-BR.md)

# Installation - 0 A.D. for Android

Complete installation guide for the Android ARM64 port.

## Requirements

- Android ARM64 device (arm64-v8a)
- Android 5.0+ (API 21+)
- 6 GB of RAM recommended
- ~4 GB of free space for the game data (~1.3 GB download, extracted data and cache)
- GPU with OpenGL ES 2.0+
- USB cable (for ADB install) or a file manager on the device
- (Android 11+) Full storage permission is required

## Step 1 - Download the APK

Download the latest APK from the Releases tab of this repository.

Expected size: ~30 MB. If it is very different, the download may be corrupted.

## Step 2 - Install the APK

### Option A - Via ADB (recommended)

    adb install -r 0ad-release.apk

### Option B - Manually on the device

1. Copy the .apk to the device (USB, Bluetooth, or direct download)
2. Open the file manager
3. Tap the .apk
4. If asked, allow installing from unknown sources

## Step 3 - Grant storage permission

This is required on Android 11+.

0 A.D. needs to read the game data in /sdcard/0ad/, which is outside the
app's sandbox. Without full permission, the game crashes on startup.

### How to grant it

Option A - Manually:

1. Android Settings
2. Apps -> 0 A.D.
3. Permissions -> Files and media
4. Select Allow management of all files

Option B - Via ADB:

    adb shell appops set com.sabino.play0ad MANAGE_EXTERNAL_STORAGE allow

### Check that it was granted

    adb shell dumpsys package com.sabino.play0ad | grep MANAGE_EXTERNAL_STORAGE

Expected: granted=true

## Step 4 - Game data

The APK does not include the game data (textures, sounds, models). On first
launch, with no data installed, the app shows a screen with two options.

### Option A - Download the official data (recommended)

Tap **Download data**. The app downloads about **1.3 GB** from the official
0 A.D. website and extracts only what is needed (`public.zip`, `mod.zip` and
`default.cfg`) into `/sdcard/0ad/data`. The official files are not modified.

The screen shows the speed and the time remaining.

> **Keep the app open on this screen.** If you close the app or switch
> screens, the download is cancelled and starts over.

Prefer Wi-Fi and keep the screen on.

### Option B - Use a game folder you already have

Tap **Use an existing folder** and choose the folder that contains
`mods/public/public.zip` (and `mods/mod/mod.zip`). The app uses it **in
place, without copying anything**. This suits an installation you already had
on the device, including on an SD card. The app searches a few subfolder
levels deep.

If the folder is in a location the app cannot use directly, it copies the
files to `/sdcard/0ad/data` (this takes more time and space).

### Option C - Copy by hand (advanced)

If you prefer, copy the data with ADB. Get it from the official package:

    wget https://releases.wildfiregames.com/0ad-0.28.0-unix-data.tar.xz
    tar -xJf 0ad-0.28.0-unix-data.tar.xz

You need:

    0ad-0.28.0/binaries/data/mods/public/public.zip
    0ad-0.28.0/binaries/data/mods/public/mod.json
    0ad-0.28.0/binaries/data/mods/mod/mod.zip

Required structure on the device:

    /sdcard/0ad/
    |-- data/
        |-- mods/
            |-- mod/
                |-- mod.zip
            |-- public/
                |-- public.zip
                |-- mod.json
    |-- appdata/          (created automatically)

Commands:

    adb shell mkdir -p /sdcard/0ad/data/mods/public
    adb shell mkdir -p /sdcard/0ad/data/mods/mod
    adb push public.zip /sdcard/0ad/data/mods/public/
    adb push mod.zip    /sdcard/0ad/data/mods/mod/

The `config/default.cfg` file does **not** need to be copied: the app puts it
in place when it is missing.

Check:

    adb shell ls -la /sdcard/0ad/data/mods/public/
    adb shell ls -la /sdcard/0ad/data/mods/mod/

## Step 5 - Mods (optional)

The app does not need mods for touch controls: the on-screen keyboard buttons
are built in (see CONTROLS.md). If you want to install a third-party mod, see
[`../mods/README.md`](../mods/README.md).

In an online match, all players must have the same mods.

## Step 6 - Start the game

Tap the 0 A.D. icon on the Android home screen.

First launch: may take 30-60 seconds (shaders, cache).

Expected: you see the 0 A.D. main menu.

## Common problems

| Symptom | Likely cause | Solution |
|---|---|---|
| App closes on launch | Missing MANAGE_EXTERNAL_STORAGE | See Step 3 |
| INSTALL_FAILED_INVALID_APK | Corrupted APK | Download the APK again |
| Black screen | Game data missing | See Step 4 |
| Download starts over | The app was closed or left the screen | Keep the app open during the download |
| "Invalid folder" when choosing a folder | The folder does not contain `mods/public/public.zip` | Choose the folder that contains `mods/` |
| No audio | Audio setup | See TROUBLESHOOTING |
| Crash when selecting a unit | Port bug | Report with logs |

More problems in TROUBLESHOOTING.md

## Uninstall

    adb uninstall com.sabino.play0ad

Note: the data in /sdcard/0ad/ is not removed. To clear everything:

    adb shell rm -rf /sdcard/0ad/

## Next steps

After installing and running the game:

- See CONTROLS.md to learn the touch controls
- Set up your on-screen keyboard buttons (CONTROLS.md)
- See TROUBLESHOOTING.md if something goes wrong
- For third-party mods, see ../mods/README.md
