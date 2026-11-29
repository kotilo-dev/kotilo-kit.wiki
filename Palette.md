# Palette

The palette is Kit's fast path. It opens over any application with a global shortcut, works on whatever is on your clipboard, and puts the result back on the clipboard. Most of the time you spend two keystrokes in it.

![The palette with a JWT on the clipboard: the detection strip, the Suggested section, the Recently used section and the footer with shortcuts.](images/palette.png)

## How the palette works

The palette does **not** have an input box for your data. Its data always comes from the clipboard:

- **Enter** reads the clipboard, runs the selected tool on it, writes the result back to the clipboard, closes the palette and shows a short "Copied to clipboard" notice.
- **Ctrl+Enter** (`Cmd+Enter` on macOS) opens the selected tool in the [full window](Full-Window) with the clipboard as its input, and closes the palette.

The search box at the top is only for finding a tool. Text you type there is never sent to a tool.

## Open and close

| Action | Shortcut |
|---|---|
| Open the palette from anywhere | `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS) |
| Close the palette | The same shortcut again, or `Esc` |

The global shortcut can be changed in [Settings](Settings#shortcuts). The palette is a window that is already loaded and only hidden, so it appears almost instantly.

## What the palette shows

From top to bottom:

1. **Search box.** Matches tool names, categories and keywords, in English and Turkish.
2. **Clipboard strip.** A teal strip appears when Kit recognizes the clipboard, for example "JWT detected in clipboard", followed by a one-line preview of the content. When detection is switched off or nothing is recognized, there is no strip. On first launch the strip instead asks the clipboard question (see [Quick Start](Quick-Start)).
3. **Suggested.** The three tools that fit the clipboard best, best match first and already selected. Hidden when the clipboard is empty or unrecognized, or when detection is off.
4. **Recently used.** The last five tools you ran from the palette, each with how long ago.
5. **Results** or **All tools.** While you type, matching tools are listed under **Results**; with an empty search box and nothing else to show, the full list appears under **All tools**. If nothing matches, the palette says "No matching tool".
6. **Footer.** A reminder of the main shortcuts and the name of the active theme.

Pipelines you saved with "Show in palette" turned on are listed like tools; see [Pipelines](Pipelines).

## Keyboard shortcuts

`Ctrl` is `Cmd` on macOS, and `Alt` is `Option`.

| Keys | What it does |
|---|---|
| `Up`, `Down` | Select the previous or next tool. |
| `Enter` | Run the selected tool on the clipboard and copy the result. |
| `Ctrl+Enter` | Open the selected tool in the full window with the clipboard as input. |
| `Ctrl+1` to `Ctrl+9` | Run the Nth row in the list directly, without selecting it. The number is shown on the right of each row. |
| `Tab` | Show or hide the selected tool's options. |
| `Alt+letter` | Change an option: cycles through its values, or flips a toggle. The letter is shown next to the option, for example "alt m". |
| `Esc` | Hide the options if they are open; otherwise close the palette. |

You can also click a row to run it, and move the mouse over a row to select it.

## Run a tool with other options

Some tools have options that matter, such as Encode or Decode in Base64.

1. Select the tool with the arrow keys.
2. Press `Tab`. An options row opens under the tool.
3. Press the `Alt` shortcut shown next to an option to change it, or click a value.
4. Press `Enter`.

![The palette with the options row open under Base64: Mode, URL-safe and their Alt shortcuts.](images/palette-options.png)

Only options that are a choice or a switch appear in the palette. Options you type, such as the JSONPath query in JSON format or the secret in JWT decode, keep their defaults here. Open the tool in the full window with `Ctrl+Enter` to set them. Option changes you make in the palette last until the palette is hidden.

## Find a tool by name

Type in the search box. Results update as you type, and `Enter` runs the selected one on the clipboard.

![The palette after typing in the search box; matching tools are listed under Results.](images/palette-search.png)

## Clipboard detection and consent

The first time the palette opens, it asks "Detect clipboard content locally to suggest tools?"

![The palette with the consent strip and its Yes and No buttons.](images/palette-consent.png)

- **Yes** turns detection on. Each time the palette opens, Kit reads the clipboard once, computes a match score for every tool in memory, and shows the best three under **Suggested**.
- **No** turns it off. The palette then shows no suggestions, and the clipboard is read only when you run a tool with `Enter`, `Ctrl+Enter` or a click.

Either way, Kit never watches the clipboard in the background and never stores what it reads. You can change the choice at any time in [Settings](Settings#clipboard-detection), or by editing `[clipboard] detect` in [`config.toml`](Configuration-File).

## When something goes wrong

- If the tool cannot process the clipboard (for example, "Invalid base64: wrong length or padding"), the message appears in red on the selected row. Fix the input and press `Enter` again. The palette stays open.
- If the result is binary, nothing is copied to the clipboard and the row says "Binary output — open it in the full window (ctrl ↵)". Press `Ctrl+Enter` to open it there and save it as a file.
- If the palette does not open at all, see [Troubleshooting](Troubleshooting#the-global-shortcut-does-nothing).

## Related pages

- [Full Window](Full-Window)
- [Tools](Tools)
- [Settings](Settings#shortcuts)
