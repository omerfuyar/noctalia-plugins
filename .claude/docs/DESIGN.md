# Design

How the plugins are built. What they are and why is in the [README](../../README.md) and in each plugin's own README.

## Contents

- [Design](#design)
  - [Contents](#contents)
  - [1. Code conventions](#1-code-conventions)
  - [2. Repository layout](#2-repository-layout)
  - [3. Plugin manifest](#3-plugin-manifest)
  - [4. Architecture](#4-architecture)
  - [5. Bar widget](#5-bar-widget)
  - [6. Panel](#6-panel)
  - [7. Look and feel](#7-look-and-feel)
  - [8. Settings](#8-settings)
  - [9. Dependencies and setup](#9-dependencies-and-setup)
  - [10. Noctalia and external commands](#10-noctalia-and-external-commands)
  - [11. Data and state](#11-data-and-state)
  - [12. Text and translations](#12-text-and-translations)
  - [13. Checks and testing](#13-checks-and-testing)
    - [13.1 Static checks](#131-static-checks)
    - [13.2 Live test](#132-live-test)
    - [13.3 The owner's machine](#133-the-owners-machine)
    - [13.4 CI](#134-ci)
  - [14. Publishing](#14-publishing)
    - [14.1 This repository as a source](#141-this-repository-as-a-source)
    - [14.2 community-plugins](#142-community-plugins)
    - [14.3 Other authors' plugins](#143-other-authors-plugins)
  - [15. Glossary](#15-glossary)

## 1. Code conventions

1. Plugins are written in Luau for Noctalia v5. Each entry script starts with `--!nonstrict`, the mode `.luaurc` sets.
2. Entry scripts are named after their entry kind: `widget.luau`, `panel.luau`, `service.luau`, `shortcut.luau`, `launcher.luau`, `layer.luau`. A plugin with two entries of one kind adds a word: `panel_setup.luau`.
3. Code that more than one entry uses lives in `lib/` and is loaded with `require("./lib/<name>.luau")`.
4. Names: `camelCase` for variables and functions, as in Noctalia's API; `PascalCase` for types; `UPPER_SNAKE_CASE` for constants.
5. The top level of a script only sets up state and watchers. Work happens in callbacks.
6. UI callbacks are functions, not names of global functions.
7. Code is plain and readable. No generated, minified or obfuscated code.

## 2. Repository layout

1. Each plugin is one top-level directory. Its name is the part of the plugin id after `/`: `omerfuyar/agenda` lives in `agenda/`.
2. A directory name must also be free in community-plugins, where names are first come, first served. Before a plugin is created, its name is checked there.
3. A plugin directory holds:
   - `plugin.toml`, the manifest (section 3);
   - the entry scripts and `lib/` (section 1);
   - `translations/en.json` (section 12);
   - `README.md`, `thumbnail.webp` and `screenshots/` (section 14.2);
   - any other files its scripts read, such as sounds or helper scripts.
4. A plugin directory holds at most 200 files.

## 3. Plugin manifest

1. `id` is `omerfuyar/<directory>`. `author` is `omerfuyar`. `license` is `MIT`.
2. `version` is `MAJOR.MINOR.PATCH` and goes up with every change to the plugin.
3. A new plugin sets `plugin_api` to the newest level Noctalia documents. Later it is raised only when the plugin starts to use something a newer level adds.
4. `description` is at most 120 characters. Details go in the plugin's README.
5. `tags` is required and uses only the tags community-plugins allows.
6. `icon` is a Tabler glyph name.
7. `dependencies` lists every external command the plugin runs (section 9).

## 4. Architecture

1. A plugin with data to fetch has a `service.luau`. The service is the only entry that fetches. It keeps a model, as plain data, in `noctalia.state`.
2. The widget and the panel watch the model with `noctalia.state.watch` and only render it.
3. A user action in the widget or panel either runs one command directly or asks the service through `noctalia.state`.
4. A plugin with nothing to fetch has no service.

```
service.luau ── fetches ──► noctalia.state ──► widget.luau (bar)
                                         └───► panel.luau  (details and controls)
```

## 5. Bar widget

1. A plugin uses the entries that suit it: bar widget, panel, service, launcher provider, shortcut, desktop widget or layer. A bar widget is the usual way in, not a must.
2. It shows one glyph and, when there is room, a short text. On a vertical bar it shows only the glyph.
3. A tooltip gives the details that do not fit.
4. Left click opens the plugin's panel. Right click runs the plugin's main quick action when it has one, such as switching night light or downloading the copied link. Middle click keeps Noctalia's default: the widget's settings. Scroll changes the plugin's main value when it has one, such as brightness.
5. When setup is needed, the widget shows a warning glyph, and its click opens the setup card (section 9).
6. When there is nothing to show, the widget hides instead of showing zeros or errors.

## 6. Panel

1. The panel holds the details and controls that do not fit the bar.
2. Its height follows its content, up to a limit.
3. Long lists scroll inside the panel. A `ui.scroll` takes the height of its content the first time it is laid out, and it ignores its own `height`. So the list sits in a `ui.column` whose `height` the plugin works out from its rows, plus the scroll's own padding of 8 above and below, at most what fits in the panel's `max_height` and on the screen, and the scroll inside it has `flexGrow = 1`. The scroll also pads its content by 4 on each side and keeps 11 beside it for its scrollbar, so content that must fit its width is that much narrower. The scroll then follows that column as the list grows or shrinks. Rows that the height is worked out from get a fixed `height`. Where a height can only be estimated, such as a label that wraps, the row keeps its own height, so a wrong estimate scrolls a little instead of cutting text off.
4. It shows a placeholder while data loads, and never an empty frame.
5. A panel that a bar widget opens has `placement = "attached"`, `position = "auto"` and `open_near_click = true`, so it opens next to the widget, as Noctalia's own panels do. Opened by IPC or a key binding, it follows the same settings.
6. A row whose fill changes with its state sets a transparent fill, such as `primary/0`, when it is off, never `nil`, so the old fill does not stay.

## 7. Look and feel

1. Colors are palette roles, such as `primary`, `on_surface` or `surface_container/0.6`. UI code has no hex colors, so plugins follow every theme and light or dark mode. The one exception is a layer that dims the screen, which is black in every theme.
2. Sizes use `controlSize` and Noctalia's default fonts. In the bar, labels and glyphs inherit the bar's font and color.
3. Icons are Tabler glyphs, as in Noctalia's own widgets.
4. Button variants follow their meaning: `primary` for the main action, `destructive` for actions that delete or stop, `ghost` for small actions.
5. Nothing depends on one machine. Monitors come from `noctalia.outputs()`, paths from `noctalia.expandPath` and `noctalia.pluginDataDir()`.

## 8. Settings

1. Every setting is declared in `plugin.toml` with a type and a default that works for most people.
2. A plugin has few settings. Rarely used ones are `advanced`.
3. A setting that only matters for one choice of another setting uses `visible_when`.
4. Settings that change how the bar widget looks are widget settings. All others are plugin settings.
5. What a plugin takes from the system and can differ between systems, such as the command that does a job, its arguments, a path, a device or a detection, has an advanced setting that overrides it. Its default is what the plugin finds by itself. So when something does not work on one system, the user fixes it in the settings.
6. A safeguard against a mistake, such as starting extra dim by scrolling, can be turned off with an advanced setting.

## 9. Dependencies and setup

1. A plugin first uses what Noctalia provides (section 10). It runs an external command only when Noctalia cannot do the job.
2. Every external command is listed in `dependencies` and in the README's Requirements. The Requirements are a table of each command, whether it is required or optional, what it is for, and what stops working without it.
   - A command is required when the plugin's default settings use it, even when the plugin still runs without it. A command that only some systems use says which: "Required on Hyprland".
   - A command is optional only when a setting that is off by default needs it, or a program the user may not have, such as Flatpak.
3. On start, the service checks each command the plugin cannot work without with `noctalia.commandExists`.
4. When something is missing, the panel shows a setup card in place of its normal content. The card names what is missing and has one button that installs it in a terminal with `noctalia.runInTerminal`. The bar widget shows the setup state as section 5 says.
5. One-time setup that needs root, such as loading a kernel module, uses the same card.
6. A missing command that only one feature needs hides that feature. When the command is required, the panel says so in one line that names it, with a button that installs it in a terminal with `noctalia.runInTerminal`.

## 10. Noctalia and external commands

1. Noctalia's runtime API covers monitors, wallpaper, calendar events, system stats, idle time, notifications, the on-screen display, sounds, files, HTTP and downloads. Plugins use it before any external command.
2. Shell features, such as brightness and night light, are reached with `noctalia msg` through `noctalia.runAsync`.
   - Brightness is set with `noctalia msg brightness-set <connector> <value>`, which also reaches external monitors through ddcutil when Noctalia's `brightness.enable_ddcutil` is on. Noctalia cannot report brightness, so a plugin reads the built-in display's from `/sys/class/backlight` and an external monitor's with `ddcutil getvcp 10`.
   - Dimming below the lowest brightness lowers the gamma with `hyprctl hyprsunset gamma <percent>` on Hyprland, starting `hyprsunset --identity --gamma <percent>` when it is not running, and sets it back to 100 when the plugin stops. Gamma is one level for all monitors and does not show in screenshots. Outside a Hyprland session, where hyprsunset is missing, and when hyprsunset still does not answer 3 seconds after the plugin started it, a black overlay layer dims each monitor. A gamma request that fails is sent again on the next update tick. When the layer takes over, each monitor gets the level gamma had for all of them.
   - Night light is set with `noctalia msg config-set nightlight.<key>`, including its temperature, and read with `noctalia.getSetting`. The `nightlight-*` commands change a temporary state that plugins cannot read. Its schedule is in `location`: `custom_schedule`, `sunset` and `sunrise`.
   - Another plugin's settings are read with `noctalia.getSetting` from their tables: `plugin_settings` for a plugin's own and its panels', `widget` for each bar widget, and `desktop_widgets.widget` and `lockscreen_widgets.widget` for the others, under `settings`. A plugin id has a slash, which a `config-set` path cannot hold, so the path is the top-level table and the value an inline table: `config-set plugin_settings '{ "<id>" = { "<key>" = <value> } }'`. Noctalia merges it into the table and checks the value against the plugin's manifest.
   - Each `config-set` reloads Noctalia's config, so a plugin runs them one at a time. String values are TOML strings, with quotes: `'"21:30"'`. A missing key passed to `noctalia.getSetting` logs a warning, so optional keys are read from their parent table.
3. Hyprland comes first; other compositors follow where a feature maps cleanly. Noctalia's plugin API has no workspaces or windows, so a plugin reaches each compositor with its own tool: `hyprctl` for Hyprland, `niri msg` for niri, `swaymsg` for sway. A plugin keeps each compositor's commands in one `lib/` module, and a feature a compositor cannot do hides there. The plugin's tags name the compositors it supports. Hyprland is reached with `hyprctl -j` through `noctalia.runAsync`. Dispatchers are sent in Lua first, such as `hyprctl dispatch 'hl.dsp.focus({ window = "address:0x…" })'`, since a Hyprland with a Lua config takes only those, and in the older form, such as `hyprctl dispatch focuswindow address:0x…`, when that fails. Values go into the Lua text through `string.format("%q")`.
4. Commands with any changing value use the argument list form of `noctalia.runAsync`, never a shell string.
5. Nothing blocks. Commands, HTTP and file reads are asynchronous, and the UI renders again when their results arrive. Each callback has 25 ms of CPU, and Noctalia turns off a script that keeps going over it until it reloads. Parsing runs in Luau, with pattern functions such as `find`, `match` and `gsub` rather than loops over single characters: inside Noctalia, Luau parses a few kilobytes in a few milliseconds. When there is more, such as one file for each plugin, the service reads one per update tick. `noctalia.readFileAsync` takes only a few reads at once and refuses the rest, so a plugin that reads many small files, such as one for each process, keeps a few in flight and asks for the next as each one comes in. Long work, such as a save that runs many commands and reads many files, runs in a coroutine: it pauses while each command runs, and when it has used a few milliseconds of the update tick, and goes on in the next one. Each loop whose length grows with the data, such as one over the lines of a command's output, checks whether to pause on each pass. A service that reads the same files again, such as on each sync, keeps what it found in each and parses again only a file whose text changed. A slow call such as `noctalia.appIconPath`, a few milliseconds each, runs in the service, a few per update tick while it has time left, and its results are kept there and published: a panel's script starts again each time the panel opens, so a cache in it is lost.
6. Something drawn over the whole screen, such as dimming, is a `[[layer]]` entry on the `overlay` layer with `click_through`. The service shows and hides it with `noctalia.layer`; a layer's own entry cannot drive another layer. In a layer only buttons take the pointer, not rows, columns or boxes, and a button reports no position, press or release. So a layer cannot be dragged: one the user moves offers fixed places, anchored to the screen's edges. `layer.outputName()` is nil inside a state watch callback, so a layer keeps its output's name from its first run or an update tick.
7. A key binding a plugin offers is a setting, empty or free by default. The service adds it to the compositor while Noctalia runs, never to its config, only when the key is free, and adds it again after the compositor reloads. On Hyprland: `hyprctl eval 'hl.bind(…)'` and `hl.unbind(…)`, or `hyprctl keyword bind` and `unbind` with the older config. A plugin where the user gives keys to any number of actions, such as Plugin Hub, keeps them in its data file instead of a setting.
8. A command that can run longer than a minute, such as a download, runs detached: `noctalia.runAsync` without a callback, on `sh -c` with a short fixed script and the changing values as its arguments. Only a shell can do this: it outlives the service when the service reloads, and it is still there to write the exit code when the command ends. A command that only waits, such as a `git push`, may use a simpler script that runs it and then writes its output and exit code. The script starts the command in the background and writes its output, its process id and then its exit code to files in the data directory; the service reads them on its update tick. When the process id appears, the service saves it with the boot id and the process's start time, read from `/proc`, and later signals or counts on that process only while both still match, since after a reboot another process can have the same id. Signals are sent with `kill` and argv.
9. What a plugin sets in the compositor besides key bindings, such as the monitor layout, follows the same rule: the service sets it while Noctalia runs, never in the compositor's config, and sets it again when outputs change and after the compositor reloads. On Hyprland: `hyprctl eval 'hl.monitor({…})'` and `hl.workspace_rule({…})`. Hyprland merges each into the rule it has and cannot remove a rule while it runs, so a plugin gives a rule back its old fields. A monitor rule that changes only VRR does not apply, so a VRR change is sent twice: first with the brightness of normal content 0.01 higher, then as it is. A change that can leave a screen dark waits for the user to keep it and is undone when they do not; the layout before it is kept in the data file until then, so a change Noctalia stopped before it was kept is undone on exit and again on the next start. The data file keeps it until the compositor took the layout back, also when the plugin is turned off, since nothing can confirm a request sent as it stops. On exit, the requests that put the layout back run in order in one detached `sh -c` (section 10.8), since no callback runs after the plugin stops. A plugin knows a monitor by its make, model and serial, never by its connector, except when two monitors report the same: then the connector tells them apart. A rule names a monitor by its connector, never by its description, which comes from the monitor. On Hyprland's older config, each rule is its own `hyprctl keyword` request, never a `--batch`: the monitor rules, then all workspace rules, then a move for each workspace that exists, since Hyprland refuses to move one that does not.

## 11. Data and state

1. Data shared between a plugin's entries is in `noctalia.state`. It lives in memory only.
2. Data that must survive a restart is JSON in `noctalia.pluginDataDir()`. Nothing is written to the plugin's own directory, because updates replace it.
3. Remote images are downloaded to the data directory before they are shown.

## 12. Text and translations

1. Every text the user sees goes through `noctalia.tr` or `noctalia.trp`.
2. `translations/en.json` holds every key, including each setting's `label_key` and `description_key`.
3. Only English is written here. Other languages come from Noctalia's translation service.

## 13. Checks and testing

### 13.1 Static checks

`.github/scripts/check.sh` checks every plugin without running Noctalia:

1. It runs the validator that community-plugins runs, shared from official-plugins, from a fixed commit, with its community profile. The validator checks manifests, entry scripts, translations, READMEs and thumbnails as community-plugins does. Its one Python package, `langdetect`, goes into a virtual environment next to it.
2. `rules.py` checks this repository's own rules. A slow call such as `noctalia.appIconPath` is an error in a panel, widget, launcher or layer entry, and in any file such an entry loads with `require` (section 1.5). Every translation key written in full in a Luau file must be in `translations/en.json`. No Luau file runs a shell script (`sh -c` or `bash -c` in an argv, or `runAsync` with one string) except the ones listed in `rules.py`, each with why only a shell can do it.
3. It checks every Luau file with `luau-lsp analyze` against `noctalia.d.luau`, which it fetches from official-plugins, from a fixed commit. It fetches luau-lsp itself, from a fixed release, and checks it against its checksum, so a check never runs without it. That works on Linux x86_64; elsewhere the check fails.
4. Fetched files go to `ignore/` and are not committed.

### 13.2 Live test

`.github/scripts/live.sh <plugin>` tests one plugin in the running Noctalia:

1. The plugin source `dev` is the folder `ignore/live/`, which holds a link to the plugin under test only, since Noctalia disables every plugin of a source when the source is removed. It is not the repository root, because Noctalia reads only `catalog.toml` from a path source that has one, and the root's `catalog.toml` lists only what is on `main`.
2. It reloads Noctalia's config, then disables and enables the plugin, so that every entry loads again. `noctalia msg plugins enable` answers `ok` even for a plugin it cannot find, so the script checks `noctalia msg plugins list` instead.
3. It puts the plugin's widgets at the start of the first bar's `end` section with `noctalia msg config-set`. Noctalia saves this in its settings overrides, so the widgets stay until `live.sh --remove <plugin>` takes them out, disables the plugin and removes the `dev` source. When the plugin was enabled from its own source before the test, `--remove` enables it again.
4. It opens each of the plugin's panels for a few seconds, so their renders run with real data, then takes a screenshot of the focused monitor into `ignore/shots/` and prints its path.
5. It prints the plugin's new warnings and errors from Noctalia's log, `$XDG_CACHE_HOME/noctalia/noctalia.log`, and fails when there are errors. Plugin errors there have the form `[ERR] [luau] plugin <id>:<entry>: ...`, a callback over its CPU time among them.
6. Before the test, it copies Noctalia's `settings.toml` to `ignore/live/`. After the test and after `--remove`, it fails when a setting changed that the test does not change itself: the plugin's widgets in the bar, its place in the enabled list, the `dev` source, its own settings and the wallpaper's paths. It names the changed settings without their values, and keeps the copy for the owner to compare.
7. One plugin is tested at a time. While another plugin's settings copy is in `ignore/live/`, the script stops before changing anything and names that plugin: a second test would replace the first plugin's link in `dev`, and Noctalia would leave the first plugin disabled.

Edits to Luau files reload by themselves while the plugin is enabled. Panels and IPC events are tested with `noctalia msg panel-toggle <id>:<panel>` and `noctalia msg plugin <id>:<entry> <target> <event> [payload]`, followed by `noctalia msg screenshot-fullscreen`.

### 13.3 The owner's machine

1. Live tests run only on the owner's machine, where Noctalia runs. The clone lives there, and Claude Code works on it either by running there or from a cloud session attached to the folder through Remote Control.
2. The machine needs `noctalia`, `git`, `python3`, `curl` and, to publish, `gh`. `check.sh` fetches `luau-lsp` itself.

### 13.4 CI

On every pull request, CI runs `check.sh`.

## 14. Publishing

### 14.1 This repository as a source

1. Anyone can add the repository to Noctalia as a git plugin source and install its plugins.
2. `catalog.toml` is the source's index. On every push to `main`, CI generates it with the catalog script of community-plugins, from the same fixed commit as the validator, and commits it.

### 14.2 community-plugins

1. A finished plugin is offered to community-plugins in its own pull request, unchanged.
2. `.github/scripts/publish.sh <plugin>` copies the plugin, as it is on `main`, onto its branch of the fork `omerfuyar/community-plugins`, in a clone in `~/.cache/noctalia-plugins/fork/`, and pushes it. The branch is the one of the author's open pull request that touches the plugin. Without one, it is a branch named after the plugin, made again from community-plugins' `main`, and the script prints the link to open the pull request.
3. Its `README.md` follows the template of community-plugins: a title, a short explanation, the plugin table, Usage, Requirements, Settings, and IPC and Notes when needed.
4. `thumbnail.webp` is 960 × 540 pixels and made with the thumbnail generator that community-plugins links.
5. A plugin with a visible surface has screenshots in its README, at least the panel and the bar widget. They are WebP files in the plugin's `screenshots/` directory, linked with relative paths.

### 14.3 Other authors' plugins

1. A plugin directory in community-plugins belongs to its author. A change to it needs the author's approval.
2. A change is offered as an issue or pull request that mentions the author.
3. When the author does not answer or does not agree, the feature becomes a plugin here under a new name, and its README credits the original.

## 15. Glossary

| Term              | Meaning                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| Bar widget        | A plugin's item in Noctalia's bar: the `[[widget]]` entry.                                              |
| community-plugins | The repository `noctalia-dev/community-plugins`, Noctalia's store of community plugins.                 |
| Entry             | One part of a plugin, such as a bar widget, panel or service, with its own script.                      |
| IPC               | Commands sent to the running Noctalia with `noctalia msg`.                                              |
| luau-lsp          | The Luau language server. Its `analyze` command checks Luau files from the command line.                |
| official-plugins  | The repository `noctalia-dev/official-plugins`, plugins by Noctalia's team. It holds `noctalia.d.luau`. |
| Palette role      | A named color of the user's theme, such as `primary`.                                                   |
| Panel             | A plugin's pop-up surface: the `[[panel]]` entry.                                                       |
| Path source       | A plugin source that is a local folder. Noctalia reads its plugins straight from the folder.            |
| Service           | A plugin's background entry with no UI: the `[[service]]` entry.                                        |
| Setup card        | The panel content that names a missing requirement and offers to install it.                            |
