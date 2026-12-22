---
order: 26
icon: i-lucide-boxes
---

# Prop Placer

Prop Placer (`di_propplacer`) lets you map live in the game and lets players decorate their own places. It has two modes in one script:

- **Staff mode** (`/propplacer`): your team places props anywhere while the server runs. Work happens in projects. A new project is a draft that only its editors see, and it goes live for everyone with one publish. Projects can be exported as a real `.ymap` file.
- **Player mode** (`/decorate`): players decorate the zones they may build in. They pick props from your categories (or search every prop of the game, where you allow it), pay with money or an item, and get a share back when they remove a prop. Housing scripts create and move these zones through exports.

## Features

- Projects: drafts, publish, visible, locked, duplicate, delete. A project named `General` always exists.
- Placing with the game's own gizmo (arrows to move, rings to turn) or with the mouse cursor: the prop follows the cursor and rests on the surface.
- The menu works with the mouse and with the keys: point at a row, click it, scroll through the rows, click into the search field.
- Grid and angle snapping, snap to the ground, align to a surface, exact numbers by input dialog, nudge keys, a measuring tool.
- A freecam for staff (and for players inside their zone, when you allow it).
- Multi-select, groups, copy and paste, rows, grids and circles.
- Undo and redo, a history of every change with undo of a single change, and snapshots of whole projects.
- Lights: give a prop a point or spot light, or place a bare light.
- Doors: placed door props and doors of the map become lockable doors, with access rules, pairs and auto-lock. Built in, or through ox_doorlock when it runs.
- Hide objects of the map.
- Export a project, a group or a selection as a binary `.ymap` plus a CodeWalker `.ymap.xml`. Import a CodeWalker `.ymap.xml` as a new draft.
- Zones for players: shape, routing bucket, who may decorate, who may use the doors, an owner, limits, allowed categories, the search, prices and the refund share.
- A search over every placeable object of the game: 16,541 names of the base game and the DLCs. Favourites and recently placed props.
- Categories of your own: 14 ready categories with about 310 props and prices in `categories.lua`, and more made in the game without a restart.
- The server checks every request: rights, reach, limits, the zone, the price and conflicting changes.
- Hooks for your own rules, payments and logs. Exports for housing and other scripts. An optional Discord webhook.
- English and German texts included.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Prop Placer keeps everything in tables of its own, created on the first start.
- `di_propplacer_maps`, the second resource in the download. It streams the exported `.ymap` files.

Optional:

| Resource | What it adds |
|----------|--------------|
| [ox_doorlock](https://github.com/overextended/ox_doorlock) | With `Config.Doors.system = 'auto'` (the default), new doors are made in ox_doorlock while it runs. See [Doors](./mapping.md#doors). |
| `ox_target` | Doors open with the target instead of the key prompt (`Config.Doors.interaction`; with `'auto'` only without di_interact). di_core finds the target resource. |

## Installation

1. Put both folders into your `resources` folder. Keep the names `di_propplacer` and `di_propplacer_maps`.
2. Start them after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`, and give the script the right to restart the maps resource:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_propplacer
ensure di_propplacer_maps

add_filesystem_permission di_propplacer write di_propplacer_maps
add_ace resource.di_propplacer command.ensure allow
```

3. Restart your server. The tables are created on the first start. The console then prints `[di_propplacer] ready: 1 projects, 0 props`.

The `add_filesystem_permission` line lets Prop Placer write the exported `.ymap` files into the maps resource. FXServer does not let a resource write into another one without it. Without the line an export is refused with `The ymap could not be written. The server console says why.` Prop Placer checks this at every start: when it may not write, the console says `ymap exports will fail` and names the missing line. The check leaves the file `xml/write-check.txt` in the maps resource. The line only counts at server start, so restart the server after you add it.

The `add_ace` line lets **Reload maps** in the staff menu run `ensure di_propplacer_maps`. Without it, the menu refuses with `The server does not allow this script to restart the maps. See the installation guide.` Everything else works without it. New exports then load at the next server restart.

If a table cannot be created or a start step fails, the console prints a red line and Prop Placer stays off. Requests are then refused with `The Prop Placer is not ready yet. Try again in a moment.`

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `categories.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The page (`html/`, its source in `web/`) is never escrowed.

> [!IMPORTANT]
> Keep `stream/di_pp_placeholder.ymap` in `di_propplacer_maps`. A resource with an empty `stream` folder does not stream anything, so the file must stay until your first export.

Optional: a Discord webhook for the log. Put it into `server.cfg`, never into `config.lua` (that file reaches every game):

```bash
set di_propplacer_webhook "https://discord.com/api/webhooks/..."
```

## First steps

1. Join as an admin. By default staff mode is for admins only (`Config.Staff.access = { admin = true }`, checked with di_core's admin check). Every right of the menu is also admin only. See [Staff access and rights](./configuration.md#staff-access-and-rights).
2. Type `/propplacer`. The editor opens on the project `General`, which is live.
3. Open **Projects**, then **New project** to work on a draft that only you see.
4. Open **Place**, type a name into the search or pick a category, then a prop. Click to place it.
5. When the draft is ready, open the project in **Projects** and press **Publish**.

`/propplacer` and `/decorate` open and close the editor. You can bind keys to both: open **Settings > Key Bindings > FiveM** in the pause menu and look for the Prop Placer entries. `Config.Staff.key` sets a default key for staff mode, which is none by default.

Players open player mode with `/decorate` while they stand inside a zone they may decorate. No zone exists after the install. Add one in [config.lua](./configuration.md#zones), in the staff menu under **Zones**, or from a housing script, see [Decorating](./decorating.md).

The editor does not open while the player is dead or downed, while the pause menu is open, or while `OpenClient.CanOpen` says no. It closes on death, on logout and when the resource stops.

## The menu

The menu sits on the side of the screen, with an info panel that shows the mode, the project and its state (or the zone and its count), the selection, the position, the rotation, the snapping, the gizmo and the freecam speed.

| Row | What it holds | Right |
|-----|---------------|-------|
| **Place** | The search over every prop of the game, favourites, recently placed and the categories. **Manage categories** makes categories in the game. | `place` (the search: `Config.Props.search`, manage: `categories`) |
| **Selection** | Position, rotation, gizmo, snap and align, options, light, door, group, move to project, copies, delete. | `place` |
| **Nearby** | The props within 40 m of the camera (60 at most). | |
| **Projects** | New project and the list of projects, each with open, rename, visible, locked, publish, duplicate, snapshot and delete. | `place` |
| **Doors** | Make a door of the map lockable, and the doors nearby. | `doors` |
| **Zones** | New zone, show zones, and every zone with its settings. | `zones` |
| **Hide map objects** | Hide an object of the map with a click, and the hidden objects nearby. | `hide` |
| **YMAP** | Export, bring the props back, files, import and reload maps. | `export`, `import` or `reloadMaps` |
| **History** | Snapshots, the last changes and older changes. | `history` |
| **Settings** | Grid step, angle step, align, boxes, zones, freecam, measure, the keys. | |

Player mode shows **Place** (the zone's categories with prices, and the search where the zone allows it), **Selection**, **Nearby** and **Settings**. Every tool is explained in [Mapping](./mapping.md) and [Decorating](./decorating.md).

## Keys

Every key below is a key mapping. Each player can change it in **Settings > Key Bindings > FiveM**. The defaults:

| Mapping | Default | What it does |
|---------|---------|--------------|
| Open staff mode | none (`Config.Staff.key`) | Opens and closes staff mode. |
| Open player mode | none | Opens and closes player mode. |
| Search | `TAB` | Search in the menu. A click into the search field does the same. |
| Add to a category | `K` | Adds the selected prop of the **Place** menu to a category made in the game. Right `categories`. |
| Click | Left mouse button | Place, select, drag, and the rows of the menu. Hold `Ctrl` to add to the selection. |
| Undo / Redo | `Z` / `Y` | Undo and redo your own steps. |
| Copy / Paste | `C` / `V` | Copy the selection and paste it. |
| Delete | `Delete` | Delete the selection. |
| Deselect | `X` | Clear the selection, or stop placing. |
| Raise / Lower | `Page Up` / `Page Down` | Lift the prop while placing. |
| Snap to the ground | `End` | Put the selection on the ground (aligned when **Align to surfaces** is on). |
| Nudge | `Numpad 8`, `2`, `4`, `6` | Move forward, back, left, right. |
| Nudge up / down | `Numpad 9` / `Numpad 3` | Move up and down. |
| Turn | `Numpad 7` / `Numpad 1` | Turn left and right. |
| Turn axis | `Numpad 5` | Switch the axis for turning: z, x, y. |
| Freecam | `H` | Freecam on and off. |
| Gizmo | `G` | Gizmo on and off. |
| Gizmo mode | `R` | Move or rotate. |
| Gizmo space | `L` | World or local axes. |
| Use a door | `E` | Lock or unlock the door you stand at. |

Hold `Shift` for fine steps: 1° turns and 0.01 m moves. The scroll wheel turns the prop while placing (by the angle step, or 5° when the step is off). In the freecam, the scroll wheel sets the speed.

The menu itself uses fixed game keys: the arrow keys move and change values, `Enter` opens, `Backspace` goes back and closes the editor at the top. `Esc` and the pause menu are off while the editor is open.

### Mouse

The cursor shows the whole time the editor is open.

- Hold the right mouse button to look around. The cursor hides and a dot marks the middle of the screen.
- On the menu: pointing at a row selects it, a click opens it, the scroll wheel moves through the rows. A click on a row with a list (`<` value `>`) shows the next value, a click on its left arrow the one before.
- A click into the search field types into it. While you type, point at a result and click it: the editor takes it and gets its keys back. `Enter`, `Esc` or a click outside the menu also gives the keys back.
- Anywhere else the cursor aims: placing, selecting, measuring and the doors and objects of the map follow it.

A dialog that asks for a number has one field. Rows that hold several numbers (a position, a rotation, the copies of **Row**, **Grid** and **Circle**, the size of a zone) show one row per number.

## When something is refused

The server answers every request. A refusal shows as a notification. The most common ones:

| Message | Why |
|---------|-----|
| You do not have the right for that. | The staff member lacks the right of this tool in `Config.Staff.rights`. |
| You may not do that here. | No staff access, or the player may not decorate this zone, or the prop belongs to someone else. |
| Only the team can change that option. | A player tried to change collision, frozen, invisible, the view distance, a light, a room or a group. |
| You are not in a place you can decorate. | `/decorate` outside every zone, or in another routing bucket. |
| That is too far away. | The prop is out of reach: `Config.Player.reach` for players, freecam distance plus `Config.Editor.reach` for staff. |
| This project is locked. | Unlock the project first. |
| This project lives in a ymap now. Bring it back to change it. | The project was exported with **Replace the props by the file**. |
| Someone changed that in the meantime. Nothing was changed. | Another editor changed the prop first. |
| That does not fit inside this place. | The prop would stick out of the zone. |
| That kind of prop is not allowed here. | The zone does not allow this category. |
| You may not place that prop here. | The prop is in no category the player may use here, and neither the search nor a typed name is allowed for it. See [Props](./configuration.md#props). |
| This place holds the most props it may. | The zone's prop limit is reached. |
| You do not have enough money. | The player cannot pay the price. |
| You do not have the item for that. | The prop's category entry costs an item the player does not carry. |
| That model is blocked on this server. | The model is in `Config.Models.block`. |
| Not so fast. | More than `Config.Limits.requests` requests in a second. |
| Not while you are down. | The player is dead or downed. |
| The editor window does not answer. Close the editor and open it again. | The menu page did not load or stopped answering. See below. |

When the menu page does not answer, the game does not hand it the mouse and shows that message. When the page stops answering while a dialog or the search is open, the game takes the mouse and the keys back after about 6 seconds.

Every text is in `locales/en.lua` and `locales/de.lua`.

## Pages

- [Mapping](./mapping.md): projects, placing, history, doors, hidden map objects, the ymap export and import.
- [Decorating](./decorating.md): zones, prices and refunds, and a housing example with the exports.
- [Configuration](./configuration.md): every setting, the access filters, the search and the categories.
- [Customization](./customization.md): hooks, exports, events, the tables and the webhook.
