# Monk's Common Display V13

Foundry VTT module for a shared in-person display. Designate a player account, log that account in on a second screen (a TV at the table, for example), and drive what that screen shows from the GM client.

**This repository is [AxiumDND](https://github.com/AxiumDND)'s fork** of Ironmonk's module, updated to load on Foundry VTT v13. The package version is **13.0.6**. The module id is `axium-monks-common-display`.

The original module is [Monk's Common Display](https://github.com/ironmonk108/monks-common-display) by **Ironmonk** ([ironmonk108](https://github.com/ironmonk108); the project was previously published as [ironmonk88/monks-common-display](https://github.com/ironmonk88/monks-common-display)). The upstream package listing is on [foundryvtt.com](https://foundryvtt.com/packages/monks-common-display).

This fork carries the feature set through upstream **12.01**, plus the v13 compatibility work described below. Later upstream releases, including the official v13 and v14 packages, are published from Ironmonk's repository under the original module id `monks-common-display`.

## What changed for v13

`module.json` sets `compatibility.minimum` and `compatibility.verified` to `"13"`. The title is "Monk's Common Display V13". Ironmonk remains an author; AxiumDND is listed as well.

The gameplay is the 12.01 module. The fork changes how that code talks to Foundry v13:

- **Application windows.** `ControllerApp`, `PlayerInterface`, and `CommonToolbar` extend `foundry.applications.api.ApplicationV2`.
- **Core class paths.** `MonksCommonDisplayLayer` extends `foundry.canvas.layers.InteractionLayer`. Toolbar menus use `foundry.applications.ux.ContextMenu`. The drag-end patch targets `foundry.applications.ux.Draggable.implementation.prototype._onDragMouseUp`.
- **Scene-controls button.** Foundry v13 passes an `HTMLElement` into `renderSceneControls`. The "Toggle Common Display Bar" control is built with DOM APIs (`querySelector`, `createElement`, `addEventListener`) and appended to `.main-controls`.
- **Separate module id.** Settings, scene flags, the socket (`module.axium-monks-common-display`), keybindings, libWrapper registration, log prefixes, and template paths all use `axium-monks-common-display`. That id does not collide with the official `monks-common-display` package. A world that already used the official module needs the display player configured again; saved settings do not move across.
- **Patch fallback.** When libWrapper is inactive, patches go through `foundry.utils.getProperty` and `foundry.utils.setProperty`.
- **Manifest.** The `manifest` field points at this repository. The `download` field was removed, so the package is identified by the manifest URL alone.

## Installation

Requires Foundry VTT v13. After install, enable **Monk's Common Display V13** in the world. The data folder name must be the module id: `Data/modules/axium-monks-common-display`.

If the official `monks-common-display` package is installed, leave it disabled in worlds that use this fork.

### Manifest URL

The `manifest` value in [`module.json`](module.json) is:

```
https://raw.githubusercontent.com/AxiumDND/monks-common-display/main/module.json
```

In the Foundry setup screen:

1. Open **Add-on Modules**.
2. Click **Install Module**.
3. Paste the URL above into the manifest field at the bottom of the window.
4. Install, then enable **Monk's Common Display V13** in the world.

Foundry's installer fetches `module.json` from that URL and then downloads the zip named by its `download` field. This fork's manifest does not set `download`, so the installer has no archive to fetch. Use a local copy until a `download` URL is added back to `module.json`.

### Local copy

1. Clone this repository, or download it from GitHub.
2. Put the files in your Foundry user data as `Data/modules/axium-monks-common-display`. The folder name has to match the module id.
3. Enable **Monk's Common Display V13** in the world.

The repository includes `monks-common-display-v13.0.6.zip` (and zips for 13.0.3–13.0.5). The 13.0.6 archive stores entry names with Windows separators (`axium-monks-common-display\module.json`), which Foundry's unzip step does not treat as a normal module tree. Install from the repository files.

## Usage

Log a player account in on the shared screen. Mark that player as the common display in either of these ways:

- Open **Configure Common Display** from the module settings. That menu is the controller window.

  ![Player configuration](screenshots/players.png)

- Right-click the player in the player list and choose **Show as Common Display**.

  ![Player list](screenshots/player-list.png)

A display player shows a screen icon beside their name. With **Hide UI** on (the default), that client's interface is stripped back to the canvas. Module settings choose what stays visible: chat log, camera views, and the combat tracker. **Allow GM Players** adds Assistant GM users to the list of accounts that can be the display.

The GM toggles the common-display toolbar from the scene-controls button (chalkboard icon). The toolbar clears shared journal entries and images. **Auto close popouts** closes shared image popouts after a number of seconds (`0` leaves them open).

![Toolbar](screenshots/toolbar.png)

Click a toolbar control to turn screen mirroring or token focus on or off. Right-click it, or click the header, to choose the source:

- **GM** — follow the GM view or the GM's selection
- **Full Scene** — frame the whole scene (screen only)
- **Combatant** — follow the active combatant
- **Party** — frame tokens the display player can see (screen only)
- **Select Actors** — follow specific actors, including across a scene change

![Toolbar menu](screenshots/toolbar-menu.png)

**Setting per scene** stores the screen and focus choices on the scene instead of once for the world. **Screen Padding** sets the margin when the view is fitted to the party or a focused token. **Show all combatants** and **Limit shown combatants** change the combat tracker on the display.

Keybindings (editable in Foundry's controls):

| Binding | Action |
| --- | --- |
| `Ctrl` + `,` | Clear shared images |
| `Ctrl` + `.` | Clear shared journals |

## Project structure

```
module.json                      Manifest (id, version 13.0.6, Foundry 13, manifest URL)
monks-common-display.js          Startup, hooks, socket, screen and focus behavior
monks-common-display-layer.js    Canvas interaction layer
settings.js                      World and client settings, configure menu
apps/controller.js               GM window for choosing display players
apps/player-interface.js         Display-player interface
apps/toolbar.js                  Toolbar rendered on the GM client
templates/                       Handlebars templates for those windows
css/monks-common-display.css     Module styles
lang/en.json                     English
lang/pl.json                     Polish
screenshots/                     Images used above
CHANGELOG.md                     Upstream notes through 12.01, plus the 13.0.3 v13 note
```

`.github/ISSUE_TEMPLATE/` holds the bug and feature templates. `monks-common-display-v13.0.3.zip` through `monks-common-display-v13.0.6.zip` are packaged snapshots of those releases.

## Current status

| | |
| --- | --- |
| Package version | 13.0.6 |
| Foundry compatibility | minimum `13`, verified `13` (`module.json`) |
| Module id | `axium-monks-common-display` |
| Base | Upstream 12.01, then this fork's v13 commits |
| Languages | English, Polish |
| Issues for this fork | [AxiumDND/monks-common-display](https://github.com/AxiumDND/monks-common-display/issues) |

`CHANGELOG.md` records the 13.0.3 compatibility note (ApplicationV2, `InteractionLayer` and `ContextMenu` namespaces, and the `renderSceneControls` HTML element). Versions 13.0.4–13.0.6 continued that work: module-id fixes, the rename to `axium-monks-common-display`, zip packaging, and removal of the `download` field. Those later releases are in the git history.

The three windows extend ApplicationV2 and still define `defaultOptions` / `getData`, and some listeners still use jQuery. The port updates the classes Foundry v13 expects; it is the same UI as the 12.01 module.

Report bugs in this fork on the [issue tracker](https://github.com/AxiumDND/monks-common-display/issues). Include the Foundry build, the game system, and module version 13.0.6.

Discord (`ironmonk88#4075`), [Patreon](https://www.patreon.com/ironmonk), and [Ko-fi](https://ko-fi.com/R6R7BH5MT) on the upstream README are Ironmonk's. They are not support or donation channels for this fork. Credit and upstream development stay with [Ironmonk's repository](https://github.com/ironmonk108/monks-common-display).

## License

The module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by the [Commons Clause](https://commonsclause.com/). See [LICENSE](LICENSE).

This work is also covered by the Foundry Virtual Tabletop [EULA — Limited License Agreement for module development from May 29, 2020](https://foundryvtt.com/article/license/).
