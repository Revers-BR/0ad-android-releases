**English** | [Português (Brasil)](TROUBLESHOOTING.pt-BR.md)

# Common problems

Solutions for the most frequent problems.

## Index

1. App closes on launch
2. Error installing the APK
3. Black or pink screen
4. No audio
5. Game opens but won't start a match
6. Mod does not load
7. Data screen, download and existing folder
8. `.dae` models and scenario editor
9. Other problems

---

## 1. App closes on launch

**Most common cause:** missing storage permission on Android 11+.

**Solution:**

1. Open Android **Settings**
2. Go to **Apps** -> **0 A.D.**
3. Tap **Permissions** -> **Files and media**
4. Select **Allow management of all files**
5. Open the game again

If that does not help, check that the game data is installed.
See INSTALL.md Step 4.

---

## 2. Error installing the APK

**Symptom:** a message such as app not installed or invalid APK.

**Solutions:**

1. **Uninstall** any previous version of 0 A.D. and try again
2. **Restart** the device and try again
3. Check that there is enough **free space** (at least 1 GB)
4. If you downloaded the APK from the internet, download it again
5. If the APK came from another source, check that it is the right file

---

## 3. Black or pink screen

**Most common cause:** game data missing or incomplete.

**Solution:**

1. Check that public.zip and mod.zip are installed
2. See INSTALL.md Step 4 for installation instructions
3. If the data is installed, try clearing the game cache:

   - Settings -> Apps -> 0 A.D. -> Storage
   - Tap **Clear cache**
   - Open the game again

---

## 4. No audio

**Solutions:**

1. Check that the **device volume** is up
2. Check that **silent mode** is off
3. Check whether another app is playing audio (close it)
4. Restart the game

---

## 5. Game opens but won't start a match

**Most common cause:** incomplete game data (missing maps).

**Solution:**

1. Reinstall the game data (see INSTALL.md Step 4)
2. Check that there is enough **free space** on the device
3. Try a match with a smaller setup (fewer players)

---

## 6. Mod does not load

The app does not include mods: the on-screen keyboard buttons are built in. If you installed your own or a third-party mod:

1. Check that the mod is in /sdcard/0ad/data/mods/MOD_NAME/
2. Check that the mod is an **extracted folder** with a mod.json, not a .zip file
3. Check that it is **enabled** in user.cfg:

   mod.enabledmods = "mod public MOD_NAME"

4. Restart the game completely
5. If you had the old `quickbar` mod, remove it from `mod.enabledmods`: it was replaced by the native buttons. An enabled but missing mod stops the game from starting.
6. In online matches, all players must have the same mods.

For third-party mods, see the author's documentation. See also mods/README.md.

---

## 7. Data screen, download and existing folder

**The download starts over:** the download is cancelled if you close the app or switch screens. Keep the app open and the screen on until it finishes.

**Slow or failed download:** use a stable Wi-Fi connection and have ~4 GB free. Try again; an incomplete file is discarded.

**"Invalid folder":** choose the folder that contains `mods/public/public.zip` (and `mods/mod/mod.zip`). The app searches a few subfolder levels deep.

**The app copied everything instead of using the folder:** this happens when the folder is in a location the app cannot access directly. Use a folder on internal storage or the SD card, and grant the permission to manage all files (Step 3 of INSTALL.md).

**`default.cfg` not found:** the app puts it in place automatically. If it is still missing, delete `/sdcard/0ad/data/config/` and reopen the app.

---

## 8. `.dae` models and scenario editor

**`.dae` (Collada) models from mods:** supported since 0.28.0-android-4. Earlier versions do not open them. If it still fails, send the `mainlog.html` (see REPORTING.md).

**Scenario editor:** **not available** on Android. 0 A.D.'s editor (Atlas) is a computer program with no Android version. The menu button still appears and shows a notice. Create the map on a PC and copy it to `/sdcard/0ad/appdata/data/mods/user/maps/scenarios/`.

---

## 9. Other problems

If none of the solutions above worked, **report the problem**.

See REPORTING.md for how to report.

**When reporting, include:**

- Device model
- Android version
- Description of the problem
- Steps to reproduce
- Logs (see REPORTING.md)

---

## Scope notice

This project **does not support**:

- Bugs in the original game (gameplay, balance, AI)
- Third-party mods
- Very hardware-specific configurations

For bugs in the original game, report on the official forum:
https://wildfiregames.com/forum/

For third-party mods, contact the mod author.
