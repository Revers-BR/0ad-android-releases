**English** | [Português (Brasil)](CONTRIBUTING.pt-BR.md)

# How to contribute

Guide to contributing to the **0ad-android-releases** project.

## Contribution scope

This repository accepts contributions in **three areas**:

| Area | Accepted | Not accepted |
|---|---|---|
| Helper mods | Improving mobile usability through a mod (the app already has native keyboard buttons) | Changing units, technologies or game rules |
| Documentation | Fixes, improvements, translation | Rewriting from scratch without prior discussion |
| Port fixes | Bug fixes, compatibility adjustments | Forking the whole port, massive rewrites |

**We only accept contributions related to the mobile experience.** Bugs in the original game should be reported to the official 0 A.D. project.

---

## Contribution flow

### 1. Before you start

- **Check** whether an issue already exists on the same subject
- For **new mods**, open an issue using the **Mod contribution** template before coding
- For **bugs**, open an issue using the **Bug report** template
- For **small documentation fixes**, you can go straight to a PR

### 2. Fork and clone

    # Fork using the button on GitHub
    # Then clone YOUR fork:
    git clone https://github.com/YOUR_USERNAME/0ad-android-releases.git
    cd 0ad-android-releases

    # Add the original repository as the "upstream" remote:
    git remote add upstream https://github.com/Revers-BR/0ad-android-releases.git

### 3. Create a branch

    git checkout -b my-contribution

Use a descriptive name:

- `add-mod-batch-training` — for a new mod
- `fix-typo-readme` — for a text fix
- `docs-improve-install` — for documentation

### 4. Make your changes

- Follow the rules in the specific contribution section
- Test locally when applicable
- Keep commits small and focused

### 5. Commit

Use **Conventional Commits** when possible:

    git add .
    git commit -m "feat(mods): add batch-training mod"

Commit types:

| Type | Use |
|---|---|
| feat | New feature (new mod, new doc) |
| fix | Bug fix |
| docs | Documentation change |
| chore | Maintenance (gitignore, etc.) |
| style | Formatting (no logic change) |
| refactor | Restructuring (no behavior change) |

### 6. Push and Pull Request

    git push origin my-contribution

Then open a **Pull Request** on GitHub pointing to the original repository.

**The PR template loads automatically.** Fill in all sections.

---

## Rules for mod contributions

### Required structure

Each mod must have:

    mods/MOD_NAME/
    |-- README.md              (required)
    |-- mod.json               (required)
    |-- gui/                   (if applicable)
    |   |-- session/
    |       |-- ...
    |-- simulation/            (if applicable)
    |-- art/                   (if applicable)
    |-- audio/                 (if applicable)

### Valid mod.json

    {
      "name": "mod-name",
      "version": "1.0.0",
      "label": "Friendly Name",
      "description": "Short description of what the mod does.",
      "dependencies": ["0ad=0.28.0"]
    }

Fields:

| Field | Required | Description |
|---|---|---|
| name | Yes | Unique identifier, lowercase, no spaces |
| version | Yes | Semantic version (1.0.0, 1.1.0, etc.) |
| label | Yes | Friendly name shown to the user |
| description | Yes | Short description (1-2 sentences) |
| dependencies | Yes | Must always contain 0ad=0.28.0 |

### The mod's README.md

The README must contain:

- **Name and description** of the mod
- **Problem it solves** (why would anyone use it?)
- **Installation instructions** (folder or zip?)
- **How to use it** (buttons, shortcuts, gestures)
- **Compatibility** (0 A.D. version, Android)
- **Author** and license

### Content rules

**Accepted:**

- Adding shortcuts for frequent actions
- Improving usability on small screens
- Reducing the number of taps needed
- Adding support for custom gestures
- Layout and button size adjustments

**Not accepted:**

- Changing units, technologies, prices or game rules
- Changing balance
- Adding new content (maps, civilizations, units)
- Mods that break compatibility with 0 A.D. 0.28.0
- Mods with external dependencies (libraries, binaries, etc.)
- Mods that copy features that already exist in the base game

**Principle:** adapt the game to touch, do not modify it.

### Required testing

Before submitting:

1. Copy the folder to `/sdcard/0ad/data/mods/MOD_NAME/` on the device
2. Enable it in `/sdcard/0ad/appdata/config/user.cfg`:

       mod.enabledmods = "mod public MOD_NAME"

3. Restart the game and test
4. Check the mainlog.html:

       adb pull /sdcard/0ad/appdata/logs/mainlog.html

5. Look for errors related to the mod name

If there are errors in the log, fix them before submitting.

---

## Rules for documentation contributions

- Every document must exist in **English** (`FILE.md`) and **Brazilian Portuguese** (`FILE.pt-BR.md`), with a language link at the top
- Use **4-space indented code blocks** (not nested backticks)
- Keep **consistency** with the style of the existing files
- **Relative links** for files in this repository
- **Absolute links** for external resources

### Folder structure

| Folder | Contents |
|---|---|
| `docs/` | Installation, usage, troubleshooting and reporting guides |
| `mods/` | Mods guide (README); no official mods at the moment |
| `logs/` | Example logs for diagnosis |
| `.github/` | Issue and PR templates |

---

## Rules for code contributions

**At the moment, only fixes related to the Android port are accepted.**

Before submitting, open an issue for discussion. Large changes without prior agreement may be declined.

If approved:

1. Document the change in `README.md` or the appropriate file (both languages)
2. Update `CHANGELOG.md` with the change (both languages)
3. Test on a device
4. Follow the normal PR flow

---

## What NOT to do

- **Do not commit large files** (APKs, `.so`, `.zip`, `.jks`)
- **Do not change `LICENSE.txt`** without prior discussion
- **Do not change dependency versions** without discussion
- **Do not add** frameworks, build tools or CI without discussion
- **Do not commit** keys, passwords, tokens or `keystore.properties` files
- **Do not open a PR** with several unrelated changes (split it into smaller PRs)

---

## Pull Request review

PRs are reviewed by maintainers. Response time varies.

To speed things up:

- **Be clear** in the PR description
- **Fill in** all the template fields
- **Include logs** when relevant
- **Test** before submitting
- **Reply** to review comments

A PR may be:

- **Approved and merged** — when ready
- **Changes requested** — you make the changes and update it
- **Declined** — when out of scope or problematic

---

## License

By contributing, you agree that your contribution will be distributed under the **GPL v2 or later**, the same as 0 A.D.

---

## Questions?

- Open an [issue](../../issues/new/choose)
- See the [README.md](README.md)
- See the [guides in docs/](docs/)
