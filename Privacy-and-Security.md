# Privacy and Security

Kit is built to be safe to use with sensitive text such as tokens, passwords and production data. This page says exactly what it reads, what it stores and what it sends.

![Settings, Privacy: the no network, no telemetry and no clipboard history promises.](images/settings-privacy.png)

## The short version

- **No network.** Kit never goes online by itself and does not check for updates. The one exception is installing a plugin from kit-tools, which you start and approve every time.
- **No telemetry.** No usage data, crash reports or device details are collected or sent.
- **No clipboard history.** Clipboard content is never written anywhere.
- **Plugins are sandboxed.** They have no network, file or DOM access.

The status bar of the full window shows the badge "offline · no network · no telemetry".

## What Kit reads

| What | When |
|---|---|
| The clipboard | When the palette opens, if clipboard detection is on. And when you run a tool from the palette (`Enter`, `Ctrl+Enter` or a click), to get the input. It is not read in the background. |
| Files | Only the ones you choose with the **File** button in the full window or **Import theme (.toml)** in Settings. |
| Your configuration folder | `config.toml`, `themes.toml`, `pipelines/` and `tools/`. |

With detection on, Kit computes a match score for each tool, in memory, and keeps neither the scores nor the content.

## What is stored on disk

All in the [configuration folder](Configuration-File):

| File or folder | Contents |
|---|---|
| `config.toml` | Your settings, the ids and use times of the last five tools you ran in the palette (never input or output), and the version and hash of plugins installed from kit-tools. |
| `themes.toml` | Themes you imported. |
| `pipelines/` | Pipelines you saved. |
| `tools/` | Plugins. |

Settings › Privacy shows this list, a **Clear list** button for the recently used tools, and an **Open folder** button. Nothing else is written. To remove everything Kit has stored, delete the configuration folder.

## The one network call

`kit add` (and **Settings › Plugins › Add from kit-tools…**) is the only time Kit connects to the internet.

- **Always asks.** Every install needs your approval. There is no "do not ask again". In the CLI, a script must pass `--yes` for each call.
- **Where.** `https://kotilo.dev/kit-tools/` only. The app's content security policy allows connections to that path and nothing else.
- **What it downloads.** `index.json`, `index.json.sig` and `tools/<name>.ts`.
- **What it sends.** Only the file requests. No clipboard, settings or usage data. No cookies and no referrer; redirects are refused.
- **How it is verified.** `index.json.sig` is an ed25519 signature over `index.json`, checked against a public key built into Kit. `index.json` pins each tool's version and sha256, and the downloaded tool file must match its sha256.
- **All or nothing.** If any check fails, no file is written.

![The kit-tools install dialog listing what Kit connects to, downloads, sends and how it verifies the file.](images/kit-add-dialog.png)

Kit does not open a browser either. The links in Settings › About have **Copy** buttons; you open them yourself.

## Plugin sandbox

A plugin, whether installed from kit-tools or written by you, runs in a QuickJS sandbox, separate from the app:

- no network, no file system, no DOM,
- 50 ms of CPU per call,
- 32 MB of memory,
- it can import only `defineTool` and `fail`.

Plugin code never runs in the main part of the app. A plugin that goes over a limit is stopped. Still, treat a plugin like any other code you install: a plugin you install from kit-tools has been signature-checked against Kit's built-in key, but a `.ts` file you copy into `tools/` has not.

## Local checks only

JWT decoding and HS256, HS384 and HS512 signature checks happen on your machine. Kit has no network code in its tools, so a secret you type into a tool cannot be sent anywhere. Hashes, UUIDs and passwords are also generated locally.

## Fonts

Fonts (Inter, JetBrains Mono, Fira Code, Cascadia Code, Iosevka) are packaged with the app under the SIL Open Font License 1.1. Kit never loads fonts from the internet.

## Reporting a security problem

Use the "Report a bug" link in Settings › About, or the issues page of the [repository](https://github.com/kotilo-dev/kotilo-kit/issues). Do not include secrets in a report.

## Related pages

- [Settings](Settings#privacy)
- [Plugins](Plugins)
- [Configuration File](Configuration-File)
