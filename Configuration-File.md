# Configuration File

All of Kit's settings live in one TOML file, `config.toml`. You rarely need to touch it, because Settings edits it for you, but it is plain text and safe to edit by hand.

## Where it is

| System | Path |
|---|---|
| Windows | `%APPDATA%\kotilo\kit\config.toml` |
| macOS, Linux | `~/.config/kotilo/kit/config.toml` (or `$XDG_CONFIG_HOME/kotilo/kit/config.toml` if that variable is set) |

The folder holding it is called the **configuration folder** on this wiki:

| Item | What it is |
|---|---|
| `config.toml` | All settings, the recently used tool ids and the record of plugins installed from kit-tools. |
| `themes.toml` | Themes you imported. See [Themes](Themes). |
| `pipelines/` | One `.toml` file per saved pipeline. See [Pipelines](Pipelines). |
| `tools/` | One `.ts` file per plugin. See [Plugins](Plugins). |

**Settings › General** shows the exact path and has an **Open folder** button.

## Editing by hand

- Kit applies a change within about a second. You do not need to restart.
- An empty or broken file is ignored. Kit keeps working with its current settings until the file is valid again.
- Unknown keys and invalid values fall back to their defaults instead of causing an error. Numbers outside a valid range are clamped to the nearest limit.
- Kit rewrites the file when you change a setting in the app, so comments you add by hand are not guaranteed to survive.
- To reset everything, delete the file. See [Troubleshooting](Troubleshooting#reset-kit-to-its-defaults).

## Key reference

### `[general]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `locale` | text: `"en"` or `"tr"` | System language on first launch, otherwise `"en"` | Interface and tool-name language. Settings › General › Language. |
| `hotkey` | text | `"Ctrl+Shift+K"` (`"Cmd+Shift+K"` on macOS) | The global shortcut that opens and closes the palette. Needs `Ctrl`, `Alt` or `Cmd`, unless it is a function key. Settings › Shortcuts. |
| `start_hidden` | true/false | `true` | Start in the tray without showing the full window. Applies from the next launch. |

### `[clipboard]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `detect` | true/false | not set | Whether the palette reads the clipboard when it opens, to suggest tools. When the key is absent, Kit asks on the next palette open. |

### `[theme]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `id` | text | `"catppuccin-mocha"` | The chosen theme. A built-in id (see [Themes](Themes)) or an id from your `themes.toml`. |
| `follow_system` | true/false | `true` | Use the theme's light pair in system light mode. |
| `font` | text | `"JetBrains Mono"` | Monospace font for input, output and shortcuts. Bundled choices: JetBrains Mono, Fira Code, Cascadia Code, Iosevka. |
| `size` | number, 11 to 18 | `13` | Monospace font size in pixels. |
| `ligatures` | true/false | `true` | Enable font ligatures. |
| `palette_opacity` | number, 60 to 100 | `96` | Opacity of the palette window, in percent. |
| `radius` | number, 0 to 16 | `12` | Corner radius in pixels. |
| `compact` | true/false | `false` | Compact density. |

### `[recent]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `ids` | list of text | `[]` | Ids of the last five tools used in the palette, most recent first. Only ids, never content. |
| `used` | list of numbers | `[]` | When each tool was used, in Unix seconds, in the same order as `ids`. `0` means unknown. |

Settings › Privacy › **Clear list** empties both.

### `[plugins]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `disabled` | list of text | `[]` | Ids of plugins switched off. The file stays in `tools/`. |
| `installed.<id>` | table with `version` (text) and `sha256` (64 lowercase hex characters) | none | Written by `kit add`. Records the version and hash of a tool installed from kit-tools, so Kit can show the "signature verified" badge and a later `kit add` of the same tool counts as an update. Kit never checks for updates on its own. If you edit the plugin file, the hash no longer matches and the badge becomes "local file". Do not edit these by hand. |

## Example

```toml
[general]
locale = "en"
hotkey = "Ctrl+Alt+K"
start_hidden = true

[clipboard]
detect = true

[theme]
id = "nord"
follow_system = false
font = "Fira Code"
size = 14
ligatures = true
palette_opacity = 92
radius = 10
compact = false

[recent]
ids = ["jwt", "base64", "timestamp"]
used = [1762512000, 1762500000, 1762400000]

[plugins]
disabled = ["rot13"]

[plugins.installed.slug]
version = "1.0.0"
sha256 = "0000000000000000000000000000000000000000000000000000000000000000"
```

The `slug` entry above is only an illustration of the shape; `kit add` writes real values for you.

## Related pages

- [Settings](Settings)
- [Themes](Themes)
- [Privacy and Security](Privacy-and-Security)
- [Troubleshooting](Troubleshooting)
