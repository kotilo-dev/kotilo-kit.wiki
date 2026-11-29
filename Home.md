# Kotilo Kit 1.1.2 User Guide

Kotilo Kit is an offline, keyboard-first developer toolbox. It bundles the small conversions you do ten times a day (Base64, JSON, JWT, timestamps, regular expressions, hashes and more) into one desktop app and one command-line tool. Nothing leaves your machine: Kit makes no network calls, collects no telemetry and keeps no clipboard history.

The idea is **clipboard to result in two keystrokes**. Copy a JWT, press `Ctrl+Shift+K`, press `Enter`. The decoded payload is now on your clipboard.

![The Kotilo Kit palette. A JWT on the clipboard was detected, so JWT decode is suggested at the top; recently used tools are listed below.](images/palette.png)

## What is in the box

- **31 built-in tools** in seven categories: Encoding, Format, Text, Time and Number, Generate and Crypto, Web and Network, Color and Visual.
- **A palette** that opens from anywhere with a global shortcut, reads your clipboard, and writes the result back.
- **A full window** with every tool in a sidebar and live input and output panels.
- **Pipelines** that chain tools, for example "Base64 decode, then JSON format".
- **Plugins**: your own tools, written as one TypeScript file and run in a sandbox, or installed from the signed kit-tools repository.
- **A command-line tool** that uses the same tools, for scripts and CI.
- **Seven dark themes** with light pairs, and an English and Turkish interface.

![The full window decoding a JWT: tool sidebar, input on the left, decoded header, payload and time claims on the right.](images/full-window.png)

## Get started

- [Installation](Installation): download and install on Windows, macOS or Linux.
- [Quick Start](Quick-Start): your first conversion, in five minutes.

## Using Kit

- [Palette](Palette): the two-keystroke workflow and every palette shortcut.
- [Full Window](Full-Window): the main window, panels, options and keyboard shortcuts.
- [Tools](Tools): all 31 tools, their options and what they detect.
- [Pipelines](Pipelines): chain tools and save the chain.
- [Settings](Settings): a walk through every Settings section.
- [Themes](Themes): the seven themes, light pairs and custom themes.

## Extending

- [Plugins](Plugins): write a tool, or install one with `kit add`.
- [CLI](CLI): run any tool, pipeline or plugin from a terminal.

## Reference

- [Configuration File](Configuration-File): every key in `config.toml`.
- [Privacy and Security](Privacy-and-Security): what Kit reads, stores and sends.
- [Troubleshooting](Troubleshooting): when something does not work.

## Links

- Source code and releases: <https://github.com/kotilo-dev/kotilo-kit>
- Signed plugin repository: <https://github.com/kotilo-dev/kit-tools>
- Kotilo: <https://kotilo.dev>

Kit is released under the MIT License.
