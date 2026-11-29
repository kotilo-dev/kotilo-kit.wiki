# Installation

Kit ships as a desktop app for Windows, macOS and Linux, and as a single-file command-line tool that runs with Node. Every installer works offline.

## Download

Open the [latest release](https://github.com/kotilo-dev/kotilo-kit/releases/latest) on GitHub and download the file for your system.

| System | Files | Notes |
|---|---|---|
| Windows | MSI, `setup.exe` | Each is 25 MB or smaller. |
| macOS | Universal `.dmg` | One file for Intel and Apple silicon; 25 MB or smaller. |
| Linux | `.AppImage`, `.deb` | The `.deb` is 25 MB or smaller. The AppImage embeds WebKitGTK and is about 80 MB. |
| Any system with Node 20 or newer | `kotilo-kit-cli-v1.1.3.cjs` | The command-line tool, one file. See [CLI](CLI). |

## Install on Windows

1. Run the MSI or `setup.exe`.
2. The builds are not code-signed yet, so Windows SmartScreen may show "unknown publisher". See [Troubleshooting](Troubleshooting#windows-smartscreen-says-unknown-publisher).
3. Start Kit. It waits in the system tray; the palette opens with `Ctrl+Shift+K`.

## Install on macOS

1. Open the `.dmg` and drag Kit to Applications.
2. The app is not code-signed yet. The first time, open it with right-click, then **Open**. See [Troubleshooting](Troubleshooting#macos-will-not-open-the-app).
3. The default global shortcut on macOS is `Cmd+Shift+K`.

## Install on Linux

- AppImage: make the file executable and run it.
- Debian and Ubuntu: install the `.deb` with your package manager.

## Package managers

Manifests for winget, Homebrew and the AUR are attached to every release, but they have not been submitted to those repositories yet. For now `winget install`, `brew install` and `yay -S` do not find Kit. Use the installers above.

## First launch

By default Kit starts hidden: it sits in the tray and shows nothing until you press the global shortcut. The first time the palette opens, it asks whether Kit may read the clipboard to suggest tools (see [Quick Start](Quick-Start)). If you would rather see the full window at launch, turn off **Start hidden** in [Settings](Settings#general).

The tray menu has four entries: **Open** (the full window), **Palette**, **Theme** and **Quit**.

## The command-line tool

Download `kotilo-kit-cli-v1.1.3.cjs` from the same release and run it with Node 20 or newer:

```sh
node kotilo-kit-cli-v1.1.3.cjs base64 decode < in.txt
```

Details are on the [CLI](CLI) page.

## Updating

Kit never checks for updates by itself. To update, download the new installer from the releases page and install it. Your settings live in `config.toml` in the configuration folder, outside the app; see [Configuration File](Configuration-File).

## Uninstalling

Remove the app with your system's usual method. Kit's files stay in the configuration folder until you delete it yourself; see [Privacy and Security](Privacy-and-Security#what-is-stored-on-disk).
