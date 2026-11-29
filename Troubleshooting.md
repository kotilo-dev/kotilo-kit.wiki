# Troubleshooting

Find your symptom below. If nothing here helps, use "Report a bug" in Settings › About (it gives you the address to copy) and paste the output of **Copy version info**.

## The global shortcut does nothing

The palette should open with `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS) from any application.

1. **Is Kit running?** It starts in the system tray. If you do not see its icon, start the app. Starting it does not open a window by default (see **Start hidden** in [Settings](Settings#general)).
2. **Is another app using the same combination?** A shortcut can be owned by only one application. If another program, such as a screenshot tool, a clipboard manager or an IDE, already has `Ctrl+Shift+K`, Kit cannot use it. Open the full window (tray, then **Open**), go to **Settings › Shortcuts**, press **Change** and choose another combination.
3. **Did Kit refuse your new shortcut?** You will see "Could not register <combo>: another app is using it. The previous shortcut (<current>) is still active." Kit keeps the old shortcut, so nothing is lost. Try a different combination.
4. **Is the combination allowed?** It needs `Ctrl`, `Alt` or `Cmd`, unless it is a function key. The Windows key is not accepted. On Windows, `Alt+Space` is reserved by the system, so pick something else.
5. **Is the setting wrong?** Open `config.toml` and check `[general] hotkey`. If you edited it by hand and Kit cannot register it, fix the value or delete the line to use the default.

You can always open the full window from the tray, even if the shortcut is not working.

## The palette shows no suggestions

The palette lists suggestions under **Suggested** only when:

- **Clipboard detection is on.** Open Settings › Clipboard detection and check **Suggest tools for what is on the clipboard**. If you answered **No** on first launch, it is off. When it is off, Kit reads the clipboard only when you run a tool.
- **The clipboard holds text that a tool recognizes.** Images and files are not read. Very short or unusual content may not match anything; you can still search for a tool by name.
- **You have answered the question.** Until you choose **Yes** or **No** on the first-launch strip, detection stays off.

Suggestions use only text on the clipboard, and nothing is stored.

## Enter did not copy the result

- **A red message appears on the row.** The tool could not process the clipboard. Read the message, fix the input and try again. For example, "Invalid base64: wrong length or padding" means the clipboard is not valid Base64.
- **"Binary output — open it in the full window (ctrl ↵)".** The result is binary, so it is not copied as text. Press `Ctrl+Enter`, then use **Save** in the output panel.
- **The wrong tool ran.** The palette runs the selected row. Check which row is highlighted before you press `Enter`.

## The palette opens but a tool uses the wrong option

In the palette, press `Tab` to see the options of the selected tool and change them with `Alt+letter`. Options you type (for example the JSONPath in JSON format or the secret in JWT decode) cannot be set in the palette; open the tool in the full window with `Ctrl+Enter`.

## A plugin failed to load

Settings › Plugins shows "N enabled · N failed". A failed plugin has a red line, "Could not load: <reason>", and a **Reload** button. After fixing the file, press **Reload**.

Common reasons are in the table on the [Plugins](Plugins#loading-errors) page. The ones that come from the sandbox limits:

| Message | What to do |
|---|---|
| "The plugin used more than 50 ms of CPU and was stopped" | The plugin does too much work per call, or loops. Make the work lighter, or process less input at once. The limit is 50 ms of CPU per call. |
| "The plugin hit the 32 MB memory limit and was stopped" | The plugin builds data that is too large. Reduce what it keeps in memory. The cap is 32 MB per plugin. |
| "The plugin failed: <detail>" | The plugin threw an error while running. The detail has the cause. |

For a plugin that takes long when it nears the memory limit, Kit may need a few seconds before it stops it.

Other things to check:

- The id must be unique ("The id “…” is already taken by another tool or pipeline").
- Only `defineTool` and `fail` may be imported from `@kotilo/kit-core`.
- A plugin turned off with the **Enabled** checkbox does not show as a tool. Check `plugins.disabled` in `config.toml`.
- In the CLI, run `kotilo kit list`; skipped plugins are named on the error output ("Skipped plugin <file>: <reason>").

## `kit add` errors

Each message below comes from the install flow (the dialog in Settings › Plugins, or the terminal). In every case where a check fails, nothing was installed.

| Message | What it means and what to do |
|---|---|
| “<name>” is not a valid tool name (a-z, 0-9, -). | The name has other characters. Use lowercase letters, digits and hyphens, exactly as listed in kit-tools. |
| Could not reach kit-tools: <detail> | There is no connection to `kotilo.dev/kit-tools`. Check your internet connection, VPN, proxy or firewall, and try again. Nothing is downloaded without your approval, so just repeat the install. |
| The kit-tools signature did not verify. Nothing was installed. | The downloaded list does not match its signature, so Kit refuses it. This can be caused by a proxy or captive portal changing the response, or by a problem on the server. Try again on another network. Do not install the file by hand unless you trust it. |
| kit-tools sent a list this version of Kit cannot read. Nothing was installed. | The list uses a newer format. Update Kit to the latest release. |
| kit-tools has no tool named “<name>”. | There is no plugin with that name. Check the spelling against the [kit-tools](https://github.com/kotilo-dev/kit-tools) repository. |
| <file> does not match the signed list. Nothing was installed. | The tool file differs from the one the signed list describes. Try again later; if it persists, report it. |
| tools/<name>.ts already exists and was not installed from kit-tools. Remove it first. | You have a file with this name in `tools/` that did not come from kit-tools (or you edited it). Remove or rename it in Settings › Plugins, or in the terminal run the install again with `--force`, which overwrites it. |

Terminal-only messages:

| Message | What to do |
|---|---|
| kit add asks before going online. Run it in a terminal, or add --yes to approve this one install. | You ran `add` without a terminal, for example in a script. Add `--yes`. |
| Cancelled. Nothing was downloaded. | You answered something other than `y` or `yes`. Run it again and type `y`. |
| Run again with --force to overwrite it. | The same case as the "already exists" message above. |
| <name> <version> is already installed. | Nothing to do; you have this version. |

## Windows SmartScreen says "unknown publisher"

The Windows builds are not code-signed yet, so SmartScreen warns about an unknown publisher. If you downloaded the installer from the official [releases page](https://github.com/kotilo-dev/kotilo-kit/releases/latest), choose **More info**, then **Run anyway**.

## macOS will not open the app

The macOS build is not code-signed yet, so Gatekeeper blocks a double-click the first time. Open it once with right-click, then **Open**, and confirm. After that it opens normally.

## A pipeline is missing or shows an error

- Open **Settings › Pipelines**. A broken pipeline is listed with its reason, for example "Step 2: no tool named “xyz” is installed" or "The name “json” is already used by another tool or pipeline".
- A pipeline appears in the palette only when its **Palette** checkbox is on (`palette = true` in the file).
- If a step uses a plugin, the plugin must be installed and enabled.
- In the CLI, running the pipeline's name prints the reason; `kotilo kit list` names skipped files on the error output.

See [Pipelines](Pipelines) for the messages.

## Settings or colors did not change after a hand edit

Kit applies hand edits of `config.toml` within about a second. If nothing happens:

- The file may be empty or have a TOML syntax error. Kit ignores such a file and keeps its current settings. Fix the syntax; the next change is picked up.
- A value may be invalid, in which case Kit uses the default for that key. Check the allowed ranges in [Configuration File](Configuration-File#key-reference).
- Some settings apply later: **Start hidden** applies from the next launch.

## Turkish letters look wrong after conversion

Set **Language** to Turkish in Case converter and Line tools to force Turkish rules for `İ` and `ı`; Auto picks the rules itself. See [Tools](Tools#text).

## Where Kit keeps its files

| System | Folder |
|---|---|
| Windows | `%APPDATA%\kotilo\kit` |
| macOS, Linux | `~/.config/kotilo/kit` (or `$XDG_CONFIG_HOME/kotilo/kit`) |

It contains `config.toml`, `themes.toml`, `pipelines/` and `tools/`. Settings › General and Settings › Privacy have an **Open folder** button. See [Configuration File](Configuration-File).

## Reset Kit to its defaults

1. Quit Kit from the tray (**Quit**).
2. Delete `config.toml` from the configuration folder.
3. Start Kit again. It uses the defaults and asks the clipboard question again.

Deleting the file also clears the recently used list and the "installed from kit-tools" records. Your pipelines, imported themes and plugin files are separate and stay. To remove those as well, delete `pipelines/`, `themes.toml` and `tools/`, or the whole folder for a clean start.

## Related pages

- [Settings](Settings)
- [Plugins](Plugins)
- [Pipelines](Pipelines)
- [Privacy and Security](Privacy-and-Security)
