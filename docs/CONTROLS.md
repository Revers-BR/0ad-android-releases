**English** | [Português (Brasil)](CONTROLS.pt-BR.md)

# Touch controls

Guide to the touch controls of 0 A.D. for Android.

## Basic gestures

| Gesture | Action | PC equivalent |
|---|---|---|
| 1 finger — tap | Select a unit, click the UI | Left click |
| 1 finger — press and hold | Move, attack, build | Right click |
| 1 finger — press, hold and drag | Sets the formation facing on release | Right click + drag |
| 1 finger — drag | Selection rectangle | Click and drag |
| 1 finger — vertical drag, in menus | Scroll lists (maps, lobby, options) | Mouse wheel |
| 2 fingers — drag | Move the camera | Arrow keys |
| 2 fingers — pinch | Zoom | Mouse wheel |
| 2 fingers — twist | Rotate the camera | Q / E |
| Android Back button | Esc (game menu, cancel building) | Esc |

## Selection

- **One unit:** tap it.
- **Several units:** drag with 1 finger; on release, the units inside the rectangle are selected.
- **Add to selection:** use an on-screen **Shift** button (*hold* mode) and select with your other hand.
- **By type or idle:** use on-screen keyboard buttons with the game's keys (for example `.` for the next idle worker, `I` for idle units only).

## Camera

- **Move:** 2 fingers, drag.
- **Zoom:** 2 fingers, pinch. The limits come from `view.zoom.min` and `view.zoom.max`.
- **Rotation:** 2 fingers, twist as if turning a screw. It only starts after passing a small dead zone, so it does not turn by accident while pinching or dragging. If the direction feels inverted, use `touch.rotateinvert = true`.
- **Reset rotation:** an on-screen keyboard button with the `R` key.
- **Jump to the last attack:** a button with the `Space` key.

Screen-edge scrolling is turned off while touch is active, so the camera does not move on its own.

## Actions

- **Move:** select and press and hold on the destination; release. Drag before releasing to choose the formation facing.
- **Attack:** select and press and hold on the enemy.
- **Build:** select the builder, choose the building in the HUD and place it in two steps (see *Placing buildings*).
- **Gather resources:** select the worker and press and hold on the resource.

## Placing buildings

*(Available from version 0.28.0-android-7.)*

A tap no longer places a building at once. After choosing a building in the HUD:

1. **Tap the ground** to put the building's outline (the ghost) there. Nothing is built yet.
2. **Drag the ghost** with one finger to move it. You can grab it anywhere on its body, including the roof. Letting go does not place it.
3. **Turn it:** keep one finger on the ghost and drag a second finger **up** (clockwise) or **down** (anticlockwise) anywhere on the screen. Each step turns it 15°.
4. **Confirm:** tap a free spot away from the ghost. The building is placed **where the ghost is**, not where you tapped.

Taps on buttons and panels work as usual, so you can still pick another building or cancel (press and hold, or the Android Back button). Advanced settings in `user.cfg`: `touch.ghostgrabradius` (grab area to the sides and below, default 160 px), `touch.ghostgrabup` (above, default 380 px) and `touch.ghostrotatestep` (pixels per 15° step, default 40).

## Interface (HUD)

- **Train units:** select a building and tap the unit button. To train in batches, hold an on-screen **Shift** button and tap the unit.
- **Technologies:** select the building, open the tab and tap the technology.
- **Menus:** drag vertically to scroll lists.
- **Chat:** tapping the text field brings up the Android keyboard.

## On-screen keyboard buttons

The keyboard buttons are **built into the app**, not a mod. They send keys the same way a physical keyboard does, so they work in online matches with PC players, with no mod. They appear **only during a match**, never in menus.

### Open the editor

During a match, tap the three-line icon on the left edge. It opens **Settings**, with **Graphics…** (the performance monitor, see the README) and **Touch buttons…**. The touch buttons menu has:

- **Add button**
- **Edit layout** (move, resize, edit)
- **Show/hide buttons**
- **Remove all**

### Create and edit a button

For each button you choose:

| Field | Options |
|---|---|
| Key | Letters, numbers, F1–F12, Shift/Ctrl/Alt, arrows, Space, Enter, Esc, Tab, Delete, Home/End, PgUp/PgDn, punctuation, numeric keypad |
| Name (alias) | Text shown on the button (for example "Idle" instead of ".") |
| Shape | Square, rectangle or circle |
| Mode | **Hold** (the key stays pressed while your finger is on the button) or **Toggle** (tap on, tap off) |

In edit mode, drag a button to move it, drag the yellow corner to resize it and tap it to edit. **Done** leaves edit mode.

You can press several buttons at once, and touching outside the buttons still controls the game normally. Each key stays pressed for at least 80 ms so the game does not miss a quick tap.

### Usage examples

| Button | Key | Mode | Purpose |
|---|---|---|---|
| Batch | Shift | Hold | Train units in batches; add to selection; queue orders |
| Idle | `.` | Hold | Select the next idle worker |
| Ctrl | Ctrl | Toggle | Attack-move; save control groups with 1–9 |
| Groups | `1`…`9` | Hold | Select a control group |
| Recenter | R | Hold | Reset the camera rotation |
| Attack | F | Hold | Force attack |
| Pause | Pause | Hold | Pause the game |

### Where they are saved

The layout is saved in `/sdcard/0ad/appdata/config/touchkeys.json`. You can back up the file or copy it to another device. To start over, use **Remove all** or delete the file.

## Relevant settings

Touch options in `/sdcard/0ad/appdata/config/user.cfg`:

| Setting | Default | Description |
|---|---|---|
| touch.dragthreshold | 40 | Minimum distance (in pixels) to count a gesture as a drag |
| touch.onefingerpan | false | If true, 1 finger drags the camera instead of selecting |
| touch.rotate | true | Turns on two-finger camera rotation |
| touch.rotatethreshold | 8 | Twist dead zone, in degrees |
| touch.rotateinvert | false | Inverts the rotation direction |
| touch.longpresstime | 0.6 | Time (seconds) for a long press to become a right click |
| touch.menuscroll | true | Scroll menu lists by dragging |
| touch.menuscrollstep | 30 | Pixels of drag per scroll step |
| gui.scale | 1.5 | Interface scale (increase for small screens) |

> The defaults above reflect the current version. If a value differs in your `default.cfg`, the file wins.

## Known limitations

- No gamepad support (planned).
- Physical keyboard: keys work, but there is no dedicated shortcut mapping.
- Scenario editor unavailable (see TROUBLESHOOTING.md).
- Online multiplayer: connecting to the lobby works; creating and joining matches through the lobby has not been tested yet.

## Feedback

Found something confusing or missing? Open an issue at
https://github.com/YOUR_USERNAME/0ad-android-releases/issues
