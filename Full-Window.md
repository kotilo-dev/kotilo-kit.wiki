# Full Window

The full window is Kit's main window. It lists every tool in a sidebar and shows live input and output side by side. Use it when you want to see the result, change options, work with files, or chain tools.

![The full window decoding a JWT: tool sidebar, input on the left, decoded header, payload and time claims on the right.](images/full-window.png)

## Open it

- From the tray: **Open**.
- From the palette: select a tool and press `Ctrl+Enter` (`Cmd+Enter` on macOS). The clipboard becomes the input.
- At launch, if you turned off **Start hidden** in [Settings](Settings#general).

## Layout

- **Title bar.** The Kit logo and name, the search box (`ctrl K`), a **Theme** button that switches to the next theme, and a **Settings** button.
- **Sidebar.** Tools grouped by category: Encoding, Format, Text, Time · Number, Generate · Crypto, Web · Network and Color · Visual. Saved pipelines appear in their own **PIPELINES** section above the categories.
- **Tool area.** The tool's name, its options, an **Input** panel and an **Output** panel. On a wide window they sit side by side; on a narrow one (under 960 px) they stack.
- **Suggestion strip.** If the input looks like something else, a strip such as "Input looks like JSON:" offers links to the matching tools.
- **Status bar.** The "offline · no network · no telemetry" badge, the theme name, the font, the number of tools, plugins and pipelines, and the version.

## Keyboard shortcuts

`Ctrl` is `Cmd` on macOS, and `Alt` is `Option`.

| Keys | What it does |
|---|---|
| `Ctrl+K` | Focus the search box. |
| `Enter` in the search box | Open the first matching tool. |
| `Esc` in the search box | Clear the search. |
| `Ctrl+Shift+C` | Copy the output. |
| `Ctrl+L` | Clear the input. |
| `Alt+letter` | Change the option with that letter. Segmented options and toggles cycle; a text or number option is focused so you can type. The letter is shown next to the option, for example "alt m". |
| `Esc` in Settings | Leave Settings and go back to the tools. |

These in-app shortcuts are fixed; only the global shortcut can be changed. The full list also appears in [Settings](Settings#shortcuts).

## Search

Type in the search box to filter tools by name, category or keyword. If you **paste** into the search box and Kit recognizes the content with enough confidence, it opens the matching tool with the pasted text as its input. The box reads "Search tools or paste from clipboard…".

![JSON format in the full window with the Tokyo Night theme: sidebar, search box in the title bar, input and output panels.](images/full-window-tokyo-night.png)

## Input panel

| Button | What it does |
|---|---|
| **Paste** | Replaces the input with the clipboard. |
| **File** | Loads a file as the input (useful for hashing or Base64 of files). |
| **Clear** | Empties the input (`Ctrl+L`). |

A line under the panel title shows the size, for example "text · 12 bytes · UTF-8", or the file name and size.

## Output panel

The output updates as you type. Errors appear as a red line at the top of the panel, and Kit keeps running. When the input is empty the panel says "Paste or type something".

| Button | What it does |
|---|---|
| **Copy** | Copies the output (`Ctrl+Shift+C`). |
| **Save** | Saves the output to a file. |
| **Send to tool ›** | Makes the output the input and lets you pick the next tool. |
| **Add to pipeline** | Adds this tool and its current options to a pipeline. See [Pipelines](Pipelines). |

Output that is not text (for example decoded Base64 that is not valid UTF-8) shows a message such as "Binary data, N bytes (not valid UTF-8 text). Save or copy as file." Use **Save**.

Large inputs (over 1 MB) are processed in a background worker so the window stays responsive.

## Examples

Screenshots of tools that use the output panel in different ways.

### Regex tester

Enter the text on the left. The pattern, flags, mode and replacement are options of the tool.

![The Regex tester in the full window: pattern and flags options, the text, and highlighted matches with groups.](images/full-regex.png)

### Unix timestamp

![The Unix timestamp tool showing one value in several formats and in the chosen time zone.](images/full-timestamp.png)

### Text diff

Use the **Compare with** option for the second text.

![The Text diff tool showing differences between two texts line by line.](images/full-diff.png)

### Hash

![The Hash tool with all algorithms listed for one input.](images/full-hash.png)

### CSV to Markdown

![The CSV tool converting a CSV into a Markdown table.](images/full-csv-markdown.png)

### Base64

![The Base64 tool decoding text, with the Mode, URL-safe and Wrap at options.](images/full-base64.png)

## Related pages

- [Palette](Palette)
- [Tools](Tools)
- [Pipelines](Pipelines)
- [Themes](Themes)
