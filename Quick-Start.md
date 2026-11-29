# Quick Start

This page takes you from a fresh install to your first result. It assumes Kit is [installed](Installation) and running in the tray.

## 1. Open the palette

Press `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS) from any application. A small window opens in front of whatever you are doing. Press the shortcut again, or `Esc`, to close it.

## 2. Answer the clipboard question

The first time, the palette shows a strip with the question "Detect clipboard content locally to suggest tools?" and two buttons, **Yes** and **No**.

![The palette showing the consent strip: "Detect clipboard content locally to suggest tools?" with Yes and No buttons.](images/palette-consent.png)

- **Yes**: when the palette opens, Kit reads the clipboard, scores each tool against it in memory and lists the best three under **Suggested**.
- **No**: Kit reads the clipboard only when you run a tool. You can still search and run everything.

You can change your answer later in [Settings](Settings#clipboard-detection). Nothing you copy is ever stored.

## 3. Decode a JWT from the clipboard

1. Copy a JWT, for example from a browser's developer tools.
2. Press `Ctrl+Shift+K`.
3. The strip reads "JWT detected in clipboard" and **JWT decode** is selected at the top of **Suggested**.
4. Press `Enter`.

The palette closes, a "Copied to clipboard" notice appears briefly, and the decoded header, payload and claims are on your clipboard. Paste them anywhere.

## 4. Look at the result first

Press `Ctrl+Enter` instead of `Enter`. The tool opens in the [full window](Full-Window) with the clipboard as its input, so you can read the output, change options and copy only what you need.

![The full window with JWT decode open: input on the left, decoded header, payload and time claims on the right.](images/full-window.png)

## 5. Search when nothing is suggested

The palette has a search box at the top. It is used only to find tools: type part of a name or a keyword, for example `b64`, use the arrow keys to pick a tool and press `Enter`.

![The palette after typing a search; matching tools are listed under Results.](images/palette-search.png)

The tool always works on the clipboard, not on the text in the search box.

## 6. Change an option without leaving the palette

Press `Tab` on a selected tool to show its options inline, for example Encode or Decode for Base64. Press `Alt` plus the option's letter (shown next to it as "alt m", for example) to cycle it, then `Enter` to run.

![The palette with the options row open under a selected tool.](images/palette-options.png)

## Next steps

- [Palette](Palette): every palette shortcut.
- [Full Window](Full-Window): live input and output, options and sending output to another tool.
- [Tools](Tools): what each of the 31 tools does.
- [Pipelines](Pipelines): chain steps you repeat, such as decode then format.
- [CLI](CLI): use the same tools in a terminal.
