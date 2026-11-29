# Settings

Settings has eight sections. Open it from the **Settings** (gear) button in the title bar of the [full window](Full-Window). Press `Esc` or the "Back to tools (Esc)" link to leave.

Every setting is stored in one file, `config.toml`; see [Configuration File](Configuration-File). Changes you make here are saved immediately and apply without a restart, except where noted. You can also edit the file by hand: Kit picks up the change within about a second. An empty or broken file is ignored, and Kit keeps working with what it already has.

The sections, in order: [General](#general), [Appearance](#appearance), [Shortcuts](#shortcuts), [Clipboard detection](#clipboard-detection), [Plugins](#plugins), [Pipelines](#pipelines), [Privacy](#privacy) and [About](#about).

## General

![Settings, General: Language, Start hidden and the settings file location.](images/settings-general.png)

| Setting | What it does |
|---|---|
| **Language** | The language of the interface and tool names: English or Türkçe. It is chosen from the system language on first launch. Technical terms such as "Base64" and "JWT" stay in English. The window and the tray menu change immediately. Stored as `general.locale`. |
| **Start hidden** | When on, Kit waits in the tray at launch and the palette opens with the shortcut. When off, the full window also opens at launch. Applies from the next launch. Stored as `general.start_hidden`. |
| **Settings file** | Shows the path of `config.toml` and has an **Open folder** button. "All settings live in one TOML file. You can edit it by hand; Kit picks up changes immediately." |

## Appearance

![Settings, Appearance: theme cards, font, size and ligatures, and window options.](images/settings-themes.png)

**Theme**

- Pick one of the seven built-in themes from the cards, or **+ Custom theme** to import your own. The choice applies at once. See [Themes](Themes).
- **Follow system light/dark mode** switches to a theme's light pair when your system is in light mode, for the themes that have one. Stored as `theme.follow_system`.
- **Import theme (.toml)** reads a themes file. Kit reports "Imported N theme(s)." or the reason it could not, such as "no [themes.<id>] block found" or "Built-in theme ids cannot be replaced: <ids>". Warnings are summarized as "N warning(s), e.g. …".

**Font**

| Setting | Range or default |
|---|---|
| **Monospace** | The font for input, output and shortcuts. JetBrains Mono by default; Fira Code, Cascadia Code and Iosevka are bundled too. The interface font is Inter. Fonts ship with the app and are never downloaded. |
| **Size** | 11 to 18 px. Default 13. |
| **Enable ligatures** | On by default. |

**Window**

| Setting | Range or default |
|---|---|
| **Palette opacity** | 60 to 100 percent. Default 96. |
| **Corner radius** | 0 to 16 px. Default 12. |
| **Compact density** | Off by default. |

The footer shows "settings: <path>" with the file's location.

## Shortcuts

![Settings, Shortcuts: the global shortcut with Change and Default buttons, and the palette and full window key lists.](images/settings-shortcuts-nord.png)

The top card shows the **Open / close the palette** shortcut. The default is `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS). It works system-wide.

**Change the global shortcut**

1. Press **Change**. The keys are replaced by "Press keys…".
2. Press the new combination. The combination is read from the physical key, so it does not depend on your keyboard layout.
3. Press `Esc` or **Cancel** to stop without changing anything.

Rules:

- A combination needs at least `Ctrl`, `Alt` or `Cmd`, apart from function keys, which can be used alone. A bare letter or `Shift` plus a letter would break typing.
- The Windows key is not accepted.
- If another application already owns the combination, Kit refuses it and keeps the old one: "Could not register <combo>: another app is using it. The previous shortcut (<current>) is still active."
- **Default** puts back `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS). It is disabled when that is already the shortcut.

The new shortcut is saved to `general.hotkey` and works without a restart. If the app was built without support for changing the shortcut, the buttons are hidden and the card points you to `[general] hotkey` in `config.toml`.

**In-app shortcuts.** Below are two read-only lists. They are fixed; `mod` means `Ctrl`, or `⌘` on macOS.

| Palette | |
|---|---|
| `↑ ↓` | Select a tool |
| `Enter` | Run on the clipboard, copy the result |
| `Ctrl+Enter` | Open in the full window |
| `Ctrl+1` to `Ctrl+9` | Run the Nth result |
| `Tab` | Show / hide options |
| `Alt+letter` | Change an option (underlined letter) |
| `Esc` | Close |

| Full window | |
|---|---|
| `Ctrl+K` | Search tools |
| `Ctrl+Shift+C` | Copy the output |
| `Ctrl+L` | Clear the input |
| `Alt+letter` | Change an option |
| `Esc` | Leave Settings |

## Clipboard detection

![Settings, Clipboard detection: the toggle, how the clipboard is used, and an example of detection.](images/settings-clipboard.png)

- **Suggest tools for what is on the clipboard.** "When the palette opens, Kit reads the clipboard and lists the 3 best matching tools under Suggested. When off, the clipboard is only read when you press Enter." Stored as `clipboard.detect`. Until you answer the first-launch question, the key is absent.
- **How the clipboard is used.** Three promises: it is read only at the moment the palette opens and never watched in the background; the content is never written to disk, kept in a history or sent anywhere; only a match score is computed per tool, and the score is not kept either.
- **Example.** Shows a JWT "On the clipboard" and the three tools that would be suggested, in order, with their scores.

## Plugins

![Settings, Plugins: the sandbox notice and the list of plugins.](images/settings-plugins.png)

Lists and manages the plugin files in `tools/`. The header shows "N enabled · N failed", **Open folder** and **Add from kit-tools…**. A notice says "Plugins run in a sandbox: no network, file or DOM access · 50 ms CPU · 32 MB memory."

Each plugin card has the **Enabled** checkbox, **Remove** (with **Undo**) and, for a plugin that failed, the reason ("Could not load: …") and **Reload**. Disabled plugins are stored in `plugins.disabled`. The footer repeats that Kit never goes online by itself and does not check for updates.

![The kit-tools install dialog.](images/kit-add-dialog.png)

Full details, including the install dialog, are on the [Plugins](Plugins) page.

## Pipelines

![Settings, Pipelines: the saved pipelines with their steps, Palette checkbox and actions.](images/settings-pipelines.png)

Chain tools: each step's output becomes the next step's input. The page explains the CLI form, lists your pipelines and shows the TOML file format ("File format"). The header shows "N files", **Open folder** and **+ New pipeline**.

Each pipeline has a **Palette** checkbox (whether it is listed in the palette), **Edit**, **Duplicate** and **Delete** (with **Undo**). A broken pipeline shows the reason and "Not shown in the palette." With none, the page says "No pipelines yet. Use “Add to pipeline” on any tool, or create one here." See [Pipelines](Pipelines).

## Privacy

![Settings, Privacy: the three promises, the recently used list and what is stored on disk.](images/settings-privacy.png)

- **No network.** "Kit never goes online by itself and does not check for updates. The one exception: adding a plugin from kit-tools, with your approval every time."
- **No telemetry.** "No usage data, crash reports or device details are collected or sent."
- **No clipboard history.** "Clipboard content is never written anywhere. Detection only computes scores in memory."
- **Recently used.** The last 5 tools you used in the palette. Only the tool id and time are kept, never input or output. **Clear list** empties it; with nothing yet, it says "Nothing yet."
- **Stored on disk.** What Kit keeps and where: `config.toml` (settings and recently used tool ids), `themes.toml` (themes you imported), `pipelines/` (pipelines you saved) and `tools/` (plugins), with **Open folder**.

See [Privacy and Security](Privacy-and-Security).

## About

![Settings, About: version, summary, links and license.](images/settings-about.png)

- **Summary.** "Offline developer toolbox · N built-in tools · N plugins · N pipelines" with the version and an "offline" badge. **Copy version info** puts the version details on the clipboard, handy for a bug report.
- **Links.** Website, Source code and Report a bug. "Kit does not open a browser; copy the address and open it yourself." Each row has a **Copy** button.
- **License.** MIT License, © 2026 Kotilo. The bundled fonts (Inter, JetBrains Mono, Fira Code, Cascadia Code, Iosevka) are under the SIL Open Font License 1.1.

## Related pages

- [Configuration File](Configuration-File)
- [Themes](Themes)
- [Plugins](Plugins)
- [Pipelines](Pipelines)
