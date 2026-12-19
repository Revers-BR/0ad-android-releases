**English** | [Português (Brasil)](REPORTING.pt-BR.md)

# How to report problems

Guide to reporting bugs and problems effectively.

## Before reporting

1. **Read TROUBLESHOOTING.md** — your problem may already have a solution
2. **Check whether an issue already exists** for the same problem
3. **Update to the latest APK version**

---

## Support scope

This project only supports:

- The Android port (installation, running, touch controls)
- On-screen keyboard buttons and touch gestures

**Not supported:**

- Bugs in the original game (gameplay, balance, AI)
- Third-party mods
- Specific hardware compatibility that has not been tested

For bugs in the original game, use the official forum:
https://wildfiregames.com/forum/

---

## What to include in an issue

### Required information

| Field | Example |
|---|---|
| Device model | POCO F3 (M2012K11AG) |
| Android version | 13 |
| APK version | 0.28.0-android-4 |
| Type of problem | Crash / Black screen / No audio / etc. |
| Description | What goes wrong |
| Steps to reproduce | 1. Open the app; 2. Start a match; 3. ... |

### Logs

Attach at least `mainlog.html`. For crashes, also include the logcat.

See how to generate them in: [How to generate logs](#how-to-generate-logs)

---

## How to generate logs

### Game logs

The logs are in /sdcard/0ad/appdata/logs/ on the device.

To copy them all at once:

    mkdir -p ~/my-logs
    adb pull /sdcard/0ad/appdata/logs/ ~/my-logs/

Or individually:

    adb pull /sdcard/0ad/appdata/logs/mainlog.html
    adb pull /sdcard/0ad/appdata/logs/interestinglog.html
    adb pull /sdcard/0ad/appdata/logs/system_info.txt

### Android log (logcat)

For crashes, also capture the Android log:

    adb logcat -d > logcat-android.txt

If the app crashed a while ago, the log may no longer be available. In that case:

    adb logcat -c
    # Open the app and reproduce the problem
    adb logcat -d > logcat-android.txt

### Which logs to attach

| Type of problem | Attach |
|---|---|
| Immediate crash | mainlog.html, logcat-android.txt |
| Black screen | mainlog.html |
| No audio | mainlog.html, system_info.txt |
| Poor performance | mainlog.html, system_info.txt |
| Mod does not work | mainlog.html, the mod files |

---

## How to open an issue

1. Go to [Issues](../../issues) in the repository
2. Click **New Issue**
3. Choose the **Bug report** template
4. Fill in the required information
5. Attach the logs (drag the files into the text field)
6. Submit

---

## Privacy notice

Logs may contain:

- Your device name
- Your user name
- Local file paths
- Personal settings

**Review the logs before attaching them publicly.** Remove or replace
anything you do not want to make public.

To remove the user and device name from mainlog.html:

    sed -i 's/YOUR_NAME/USER/g; s/YOUR_DEVICE/DEVICE/g' mainlog.html

---

## Attaching large files

GitHub has a 25 MB per-file limit. If mainlog.html is too big:

1. Compress it:

       gzip mainlog.html

2. Or host it elsewhere (Google Drive, Dropbox) and paste the link in the issue

3. Or paste the last 100 lines:

       tail -100 mainlog.html > mainlog-short.html

---

## Response time

This is a volunteer-run project. There is no response SLA.

Issues with complete logs and a clear description get solved faster.

If you want to help solve the problem, consider:

- Investigating the code or the logs
- Proposing a solution
- Contributing a Pull Request

---

## Other channels

- **Official 0 A.D. forum**: https://wildfiregames.com/forum/
- **Official Gitea**: https://gitea.wildfiregames.com/0ad/0ad

For questions about the original 0 A.D. (not the Android port),
use the official channels above.
