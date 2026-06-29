# Hiberbee Theme — `.icls` color scheme for JetBrains IDEs

A converted, drop-in version of the classic **Hiberbee** editor color scheme in the modern
`.icls` format, so you can import it into any current JetBrains IDE without the old plugin.

> **TL;DR:** Download [`Hiberbee.icls`](./Hiberbee.icls), import it via
> *Settings → Editor → Color Scheme → ⚙ → Import Scheme*, and you're done.

---

## Why this repo exists

[Hiberbee](https://plugins.jetbrains.com/plugin/12118-hiberbee-theme) is a vivid,
color-intensive dark theme for JetBrains IDEs, beloved for its consistent color identity map
across languages. It was distributed as a **plugin packaged in a `.jar` file**.

The original plugin hasn't been maintained for a long time, and it's bound to a fixed IDE
build range — so on newer releases it's flagged as incompatible and won't install the normal
way. Meanwhile, modern JetBrains IDEs expect editor color schemes in the **`.icls`** format
(an IDE-version-independent XML), which can be imported directly without any plugin.

This repository extracts the editor color scheme from the legacy `.jar` and ships it as a clean
`.icls` file, so the scheme keeps working on current IDE versions.

> [!NOTE]
> A `.jar` theme plugin can contain **two** things: a UI theme (window chrome, tool windows,
> menus) and an **editor color scheme** (syntax highlighting). `.icls` covers **only the editor
> color scheme**. After importing, your code/editor will look like Hiberbee, but the overall
> IDE interface will keep using whatever UI theme you already have selected. If you want the
> full original UI as well, you'll still need the original plugin.

---

## Installation

### Option A — Import via Settings (recommended)

1. Download [`Hiberbee.icls`](./Hiberbee.icls) from this repo.
2. Open your IDE settings:
   - **Windows / Linux:** `File → Settings` (`Ctrl+Alt+S`)
   - **macOS:** `IntelliJ IDEA → Settings…` (`⌘,`)
3. Go to **Editor → Color Scheme**.
4. Click the gear icon **⚙** next to the scheme dropdown → **Import Scheme…**
5. Select the downloaded `Hiberbee.icls` file.
6. Pick **Hiberbee** from the scheme dropdown, then click **Apply / OK**.

### Option B — Manual copy

Drop `Hiberbee.icls` into your IDE's `colors` config folder, then restart the IDE:

| OS | Path |
|----|------|
| **Windows** | `%APPDATA%\JetBrains\<IDE><version>\colors\` |
| **macOS** | `~/Library/Application Support/JetBrains/<IDE><version>/colors/` |
| **Linux** | `~/.config/JetBrains/<IDE><version>/colors/` |

Replace `<IDE><version>` with your product folder, e.g. `IntelliJIdea2025.1`,
`PyCharm2025.1`, `WebStorm2025.1`, etc.

---

## Compatibility

The `.icls` format is shared across the JetBrains platform, so this scheme works in
practically any modern JetBrains IDE that supports importing color schemes, including:

IntelliJ IDEA · PyCharm · WebStorm · PhpStorm · Rider · CLion · GoLand · RubyMine ·
DataGrip · Android Studio

Tested on: *(fill in the IDE + version you verified, e.g. IntelliJ IDEA 2025.1)*

---

## Credits

All design credit goes to the original author of the Hiberbee theme:

- **Original plugin:** [Hiberbee Theme on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/12118-hiberbee-theme)
- **Original source:** [github.com/hiberbee/themes](https://github.com/hiberbee/themes)

This repository does **not** claim authorship of the color design. It only re-packages the
existing color scheme into the `.icls` format for continued use on current IDE versions.
