**English** | [Português (Brasil)](README.pt-BR.md)

# Mods

This folder does not distribute any mods at the moment.

## The quickbar mod was removed

Up to version 0.28.0-android-3, this repository shipped the `quickbar` mod, a shortcut bar for playing without a keyboard. Starting with **0.28.0-android-4**, the app has **native, configurable keyboard buttons** (see [`../docs/CONTROLS.md`](../docs/CONTROLS.md)) that do the same job without a mod. That is why `quickbar` was removed.

If you still use `quickbar`, delete the `quickbar` folder from `mods/` and remove `quickbar` from the `mod.enabledmods` line in `user.cfg`:

```
mod.enabledmods = "mod public"
```

## Why the native buttons are better

A mod changes the game data, and **in an online match all players must have the same mods**. A PC player would have to install a mod just to play with someone on Android. The native buttons live in the app, do not change the game and work with any player.

## Install or create your own mod

Third-party mods are **not officially supported** by this project, but they can be used. Collada (`.dae`) 3D models are supported since 0.28.0-android-4.

### 1. Copy the folder to the device

Copy the mod **folder**, not a `.zip` file, into the game data's `mods/` folder. If you use the data in the default location:

```
adb push my-mod/ /sdcard/0ad/data/mods/my-mod/
```

If you chose **use an existing game folder**, use that folder's `mods/`.

### 2. Check the structure

```
/sdcard/0ad/data/mods/my-mod/mod.json   → OK
/sdcard/0ad/data/mods/my-mod.zip        → ZIP, will not load
```

### 3. Enable the mod

Edit `/sdcard/0ad/appdata/config/user.cfg` and add the mod at the end of the `mod.enabledmods` list:

```
mod.enabledmods = "mod public my-mod"
```

### 4. Restart the game

Fully close the app and open it again.

## Online matches

Players in an online match must have **the same mods, in the same version**. Use mods only in local matches, or agree on the mod with all participants. If unsure, leave mods disabled.

## Your own maps

Maps do not need a mod. See `docs/CONTROLS.md` and `README.md` to find where to put the files of a map created on a PC.
