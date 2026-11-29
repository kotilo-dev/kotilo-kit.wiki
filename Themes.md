# Themes

Kit has seven built-in dark themes, five of which have a light pair. You can switch themes instantly, make Kit follow your system's light and dark mode, and import your own themes.

![Settings, Appearance, showing the seven built-in theme cards, the font settings and the window options.](images/settings-themes.png)

## The built-in themes

| Name | Id | Light pair |
|---|---|---|
| Catppuccin Mocha (default) | `catppuccin-mocha` | Catppuccin Latte (`catppuccin-latte`) |
| Gruvbox Dark | `gruvbox-dark` | Gruvbox Light (`gruvbox-light`) |
| Tokyo Night | `tokyo-night` | Tokyo Night Day (`tokyo-night-day`) |
| Everforest Dark | `everforest-dark` | Everforest Light (`everforest-light`) |
| Nord | `nord` | none |
| Rosé Pine Moon | `rose-pine-moon` | Rosé Pine Dawn (`rose-pine-dawn`) |
| Dracula | `dracula` | none |

Only the dark themes appear as cards in Settings; the light ones are used through the pairing. The text colors of every theme are checked for contrast against its background.

### Catppuccin Mocha

![Catppuccin Mocha](images/theme-catppuccin-mocha.png)

### Gruvbox Dark

![Gruvbox Dark](images/theme-gruvbox-dark.png)

### Tokyo Night

![Tokyo Night](images/theme-tokyo-night.png)

### Everforest Dark

![Everforest Dark](images/theme-everforest-dark.png)

### Nord

![Nord](images/theme-nord.png)

### Rosé Pine Moon

![Rosé Pine Moon](images/theme-rose-pine-moon.png)

### Dracula

![Dracula](images/theme-dracula.png)

## Switch themes

- **Settings › Appearance.** Click a theme card. The window changes at once, with no restart.
- **Title bar.** The **Theme** button in the full window switches to the next theme ("Next theme").
- **Tray.** The **Theme** entry in the tray menu.
- **Config file.** Set `id` under `[theme]` in [`config.toml`](Configuration-File), for example `id = "nord"`.

![JSON format in the Tokyo Night theme.](images/full-window-tokyo-night.png)

## Follow the system light and dark mode

Turn on **Follow system light/dark mode** in Settings › Appearance (`theme.follow_system`, on by default). When your system is in light mode, Kit uses the light pair of your chosen theme. When it is in dark mode, it uses the dark theme. A theme without a pair, such as Nord or Dracula, stays as it is in both modes.

## Fonts and window options

Settings › Appearance also controls the font, its size, ligatures, the palette's opacity, corner radius and a compact density. The ranges are listed under [Settings](Settings#appearance) and in the [Configuration File](Configuration-File) reference.

## Import a custom theme

Custom themes use the same format as the built-in ones: one `[themes.<id>]` block per theme.

1. In Settings › Appearance, click **Import theme (.toml)** (or the **+ Custom theme** card) and choose your file.
2. Kit reports "Imported N theme(s)." and the theme appears as a card.

Kit stores imported themes in a file called `themes.toml` next to `config.toml`. You can also create or edit that file by hand; the windows reload their themes when it changes.

### Theme file format

```toml
[themes.my-theme]
name = "My Theme"
variant = "dark"
crust   = "#11111b"
mantle  = "#181825"
base    = "#1e1e2e"
s0      = "#313244"
s1      = "#45475a"
overlay = "#6c7086"
subtext = "#a6adc8"
text    = "#cdd6f4"
blue    = "#89b4fa"
mauve   = "#cba6f7"
green   = "#a6e3a1"
yellow  = "#f9e2af"
peach   = "#fab387"
red     = "#f38ba8"
teal    = "#94e2d5"
```

| Key | Meaning |
|---|---|
| `name` | The name shown on the card. |
| `variant` | `"dark"` or `"light"`. |
| `pair` | Optional. The id of the matching light or dark theme, used when following the system mode. |
| Fifteen color tokens | `crust`, `mantle`, `base`, `s0`, `s1`, `overlay`, `subtext`, `text`, `blue`, `mauve`, `green`, `yellow`, `peach`, `red`, `teal`. |

What the tokens are for:

| Token | Role |
|---|---|
| `crust` | Status bar and the lowest layer. Text on top of an accent color. |
| `mantle` | Sidebar, panels and the title bar. |
| `base` | Window background. |
| `s0`, `s1` | Selected rows, cards and borders. |
| `overlay` | Secondary icons, shortcut text and section headings. |
| `subtext` | Descriptions and inactive menus. |
| `text` | Main text. |
| `blue` | Primary actions and the Encoding category. |
| `mauve` | The selected tool's icon in the palette and the Generate category. |
| `green` | The offline badge, output text and the Text category. |
| `yellow` | The Format category and warnings. |
| `peach` | The Time category. |
| `red` | Errors and the Color category. |
| `teal` | The clipboard detection strip and the Web category. |

### Rules and limits

- A built-in theme id cannot be replaced: "Built-in theme ids cannot be replaced: <ids>". Choose a new id.
- If a token is missing or invalid, Kit fills it from Catppuccin Mocha and reports a warning ("N warning(s), e.g. …"). A custom theme never breaks the interface.
- A file with no `[themes.<id>]` block is refused with "no [themes.<id>] block found".
- Broken TOML in `themes.toml` is ignored; only the built-in themes remain until it is fixed.

## Related pages

- [Settings](Settings#appearance)
- [Configuration File](Configuration-File)
- [Full Window](Full-Window)
