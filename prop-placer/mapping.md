---
order: 2
---

# Mapping

Staff mode is for your mapping team. Open it with `/propplacer` (or your key, see [Keys](./README.md#keys)). Who may open it and which tools each person gets is set in [Staff access and rights](./configuration.md#staff-access-and-rights). The right each tool needs is named in its section.

## Projects

Every staff prop belongs to a project. A project is a named set of props, groups, doors and hidden map objects. The editor works on one open project at a time, shown in the info panel.

| State | Who sees the props |
|-------|--------------------|
| Draft | Only staff who have this project open in the editor. A new project starts as a draft. |
| Live | Everyone, while **Visible** is on. |
| Exported | The props live in a `.ymap` file. The project cannot be changed until you bring the props back. See [Ymap export](#ymap-export). |

A project also belongs to the routing bucket in which it was made. Its props show only to players in that bucket.

The project `General` is made on the first start as a live project. If it is missing at a start, it is made again.

Open **Projects** (right `place`):

- **New project**: type a name (at most 64 characters, unique, not starting with `zone:`). The project starts as a draft and opens.
- The list shows each project with its state, its number of props and when it last changed. Open a project to get its submenu:

| Row | What it does | Right |
|-----|--------------|-------|
| **Open** | Makes it the project you work on. | `place` |
| **Rename** | A new name. | `place` |
| **Visible** | Off hides a live project from everyone except staff who have it open. | `publish` |
| **Locked** | On: nothing in the project can be changed or deleted. | `publish` |
| **Publish** | Only for drafts, with a confirm. The draft goes live for everyone. A snapshot `auto: publish` is saved first. | `publish` |
| **Duplicate as a draft** | Copies the props, groups, doors and hidden map objects into a new draft named `<name> copy`, in the same bucket, and opens it. | `place` |
| **Save a snapshot** | See [Snapshots](#history-and-snapshots). | `history` |
| **Delete the project** | Deletes the project with its props, groups, doors, hidden map objects, history and snapshots. A project with more than 50 props asks you to type its name. A locked project cannot be deleted. | `delete` |

After a publish, every change is live at once. To rework a live project out of sight, duplicate it as a draft, work on the copy, publish it and delete or hide the old one.

## Placing

Open **Place** (right `place`). Before you type, it lists **Favourites**, **Recently placed** (up to 20) and the [categories](./configuration.md#categories) you may see. Press `TAB` and type to search:

- The search looks through the props of your categories (name, search words, model name) and, with [`Config.Props.search`](./configuration.md#props), through every placeable object of the game: 16,541 names of the base game and the DLCs. Nothing of the game list shows before you type.
- Every word you type must appear. Accents do not count.
- Props of the categories come first, then the game names. Names that start with your first word come before the rest.
- Results come in pages of `Config.Props.results` (50). **More results** shows the next page.
- Names your game does not have (for example a DLC prop on an older game build) are left out.

In a prop row, `Enter` starts placing and left or right marks it as a favourite. Moving over a row swaps the prop at your cursor. Favourites and recently placed are kept per player. Which parts the menu shows is set in `Config.Props.parts`.

While you place, a see-through copy of the prop (the ghost) follows your cursor. It rests with its bottom on the surface under the cursor, and snaps to the grid in x and y. A green outline means it can be placed, a red one means it would be refused (for example too far away).

- Click to place. You keep placing the same prop until you press `X`.
- The scroll wheel turns the prop by the angle step.
- `Page Up` and `Page Down` lift and lower it by the grid step (0.05 m when the grid is off).
- `Shift` gives fine steps: 1° and 0.01 m.

A prop that is not in the game list, for example one another resource streams, is placed by its exact name: type the whole name, and a row **Place model** with that name appears once your game has that model (the resource that streams it runs). It needs `Config.Props.custom`, and every player must have the model. The server refuses models in `Config.Models.block`, and with `Config.Models.allowOnly` set, every model that is neither on that list nor in a category. These rules count for every model staff place, also for copies and pastes.

With the right `categories`, `K` adds the selected row of the **Place** menu to a category made in the game, or to a new one. **Place > Manage categories** makes, changes and deletes these categories. See [Categories made in the game](./configuration.md#categories-made-in-the-game).

A placed staff prop belongs to the staff member who placed it. To move, change or delete props of other staff you need the right `editOthers`. The same goes for grouping them and for dissolving a group that holds them.

## Selecting and editing

Click a prop to select it. `Ctrl` and click adds more props. `X` clears the selection. **Nearby** lists the props within 40 m of the camera (at most 60): `Enter` selects one (`Ctrl` adds), right flies the freecam to it.

**Selection** holds:

| Row | What it does |
|-----|--------------|
| **Position** | One row each for x, y and z: `Enter` or a click types the number. One prop only. |
| **Rotation** | One row each for pitch (x), roll (y) and heading (z) in degrees: `Enter` or a click types the number. One prop only. |
| **Gizmo** | The gizmo on or off (also `G`). |
| **Snap to the ground** | Puts the selection on what lies below it (also `End`). |
| **Align to the surface** | Puts the selection on the surface below it and turns it to that surface. |
| **Collision** | The prop blocks players and vehicles. On by default. |
| **Frozen** | On by default. Off: the prop has physics and settles in each game by itself. |
| **Invisible** | A blocker: collision without a picture. The editor draws its box. |
| **View distance** | Metres from which the prop shows: 10 up to `Config.Stream.radius`, in steps of 10. Default `Config.Stream.lod`. |
| **Light** | One prop only. Light on, kind (point or spot), red, green, blue (0–255), range (0.5–50 m), intensity (0.1–50), cone angle for a spot (5–120°), then **Apply**. |
| **Door** | One prop only, right `doors`. See [Doors](#doors). |
| **Group** | Group the selection, take a prop out of its group, dissolve the group (the props stay), select the whole group. |
| **Move to project** | The selection moves into another project. |
| **Duplicate** | A copy follows the cursor, a click places it. |
| **Copy** | Copies the selection. `V` pastes it at the cursor. |
| **Row** | Copies in a line along the side of the prop: count 2–200, the spacing starts at the prop's width plus 5 cm. |
| **Grid** | Copies in rows and columns: 1–50 each, with a spacing in x and y. |
| **Circle** | Copies in a circle, each turned to face outwards: count 2–200, radius (default 3 m). |

**Row**, **Grid** and **Circle** open a menu with one row per number: left and right change it, `Enter` or a click types it. **Make the copies** places them.
| **Delete** | Deletes the selection, right `delete`. Also the `Delete` key. |
| **Deselect** | Clears the selection. |

A request holds at most `Config.Editor.batch` props (200). A larger row, grid or paste is refused with `That is too many props at once.`

### The gizmo

The gizmo is the game's own editor gizmo: arrows move the selection, rings turn it. `R` switches between move and rotate, `L` between world and local axes. Hold the right mouse button to look around for a moment. What the gizmo returns snaps to the grid step and the angle step.

The gizmo uses a native that Cfx marks as not meant for direct use. If it fails on your game build, the editor says so and works without it: placing with the cursor and the nudge keys do everything.

### Nudging

The numpad moves and turns the selection one step per press, and repeats while held:

- `Numpad 8`, `2`, `4`, `6`: forward, back, left, right. The direction follows the camera, snapped to the nearest world axis.
- `Numpad 9` and `3`: up and down.
- `Numpad 7` and `1`: turn. `Numpad 5` switches the axis: z, x, y.

The step is the grid step and the angle step, or 0.01 m and 1° with `Shift`. Releasing the key saves the move as one undo step.

### Snapping

**Settings** holds the grid step (`0`, `0.05`, `0.1`, `0.25`, `0.5`, `1` m, default `0.1`) and the angle step (`0`, `1`, `5`, `15`, `45`, `90`°, default `15`). `0` turns snapping off. **Align to surfaces** makes `End` also turn the selection to the surface. The lists come from `Config.Editor.grid` and `Config.Editor.angles`. Your settings are kept per player.

### Freecam

`H` turns the freecam on. The ped stays where it stood.

- Right mouse button held: look around.
- `W`, `A`, `S`, `D`: fly. `E` up, `Q` down.
- `Shift`: faster (`Config.Freecam.fast`), `Ctrl`: slower (`Config.Freecam.slow`).
- The scroll wheel sets the speed (1–80) while you are not placing. It is also in **Settings > Freecam speed**.

The camera may go `Config.Freecam.maxDistance` metres (300) from the ped. Props within `Config.Editor.reach` metres (60) of the camera can be edited.

### Measuring

**Settings > Measure**: click two points. The info panel shows the distance and the height difference.

### Undo and redo

`Z` undoes your last step, `Y` redoes it. The editor keeps `Config.Editor.undo` steps (50). They are cleared when you close the editor. An undo is refused with `Someone changed that in the meantime. Nothing was changed.` when another editor changed the prop since.

## History and snapshots

Open **History** (right `history`) for the open project.

- **Last changes** lists the changes with who made them and when. `Enter` undoes this one change. That works only while the prop is still as that change left it. Otherwise nothing is changed and you see the conflict message.
- **Older changes** pages back in steps of 50.
- **Snapshots** saves the whole project (props, groups, doors, hidden map objects) under a name, and restores a snapshot with a confirm.

Restoring a snapshot first saves the current state as `auto: before restore`, then replaces the content of the project. Restored props get new numbers. The script also saves `auto: publish` before a publish and `auto: before export` before an export that replaces the props.

The history keeps `Config.History.days` days (30). Older entries are removed at the start and every 6 hours. Snapshots stay until their project is deleted. A locked or exported project cannot be restored or undone. Undo from the history and snapshots work only on staff projects, not on the props of zones.

## Doors

A door locks and opens. There are two kinds:

- A **placed door**: a placed prop of a door model. Select it, open **Door** (right `doors`) and press **Make it a lockable door**. The category **Doors and gates** of `categories.lua` holds door models. After 1.5 s the editor warns `The door system did not take this model. It may not be a door.` when the game's door system did not accept it.
- A **door of the map**: open **Doors > Make a door of the map lockable** (right `worldDoors`), then click the door, within 30 m. `Backspace` stops. With the keys: point the cursor at the door and press `Enter` on the row.

A new door takes `Config.Doors.locked` (locked) and `Config.Doors.distance` (2 m). **Doors > Doors nearby** lists the doors within 50 m (at most 40). The door submenu:

| Row | What it does |
|-----|--------------|
| **Name** | Shown in the prompt, at most 48 characters. An empty name clears it. |
| **Locked** | The state. A change works like using the door: the pair follows, auto-lock starts and `di_propplacer:doorState` fires. |
| **Locks again after** | Auto-lock: 0–3600 s in steps of 5. `0` is off. |
| **Use distance** | 0.5–10 m. |
| **Who may use the door** | A [filter](./configuration.md#filters). A new door starts with `{ admin = true }`. |
| **Pair with the nearest door** / **Unpair** | Pairs the door with the nearest door within 6 m. A pair locks and opens together. |
| **Save** | Saves the changes. |
| **Remove the lock** | The door is no longer lockable. The prop stays. |

A door of a placed prop follows its prop when you move it, and goes when the prop is deleted. Placed door props are never frozen, so they can swing.

Players use a door with `E` within its use distance, or with the target when one runs (`Config.Doors.interaction`). The prompt shows only to players who may use the door. The server checks the access and the distance again. With `Config.Doors.saveState = true`, the state survives a restart.

### Doors with ox_doorlock

With `Config.Doors.system = 'auto'` (or `'ox_doorlock'`) and ox_doorlock running, a new door is made in ox_doorlock under the name `di_pp_<number>`. From then on ox_doorlock owns it: its own prompt, its own state, its own access check. The Prop Placer prompt, `Open.CanUseDoor` and the use distance check do not apply to it.

The access filter is handed over as ox_doorlock's `groups` (jobs and gangs with their grades), `characters` (identifiers without a `:`, plus the zone owner) and `items`. The parts `ace`, `admin` and `public` have no counterpart there and are left out. A new zone owner or a changed `doors` filter of a zone is handed over at once.

ox_doorlock runs the auto-lock of its doors itself. Every change of state it reports reaches the games and fires `di_propplacer:doorState`, see [Events](./customization.md#events).

Doors made before ox_doorlock started stay built-in doors. ox_doorlock doors whose Prop Placer door no longer exists are removed when ox_doorlock starts.

## Hidden map objects

**Hide map objects** (right `hide`) hides objects that are part of the map.

- **Hide an object of the map**: choose it, then click the object, within 60 m. `Backspace` stops. The model is hidden within 0.5 m of that point.
- **Hidden nearby** lists the hidden objects around you (at most 50), named by their model hash. `Enter` shows one again.

A hidden map object belongs to the open project. It is hidden while the project's props show: only for its editors while it is a draft or not visible, for everyone once it is live. It is hidden only in the project's bucket. A locked or exported project cannot hide or show objects.

## Ymap export

**YMAP** writes props into the maps resource (`Config.Ymap.resource`, default `di_propplacer_maps`) as two files:

- `stream/<name>.ymap`: the binary file the game loads.
- `xml/<name>.ymap.xml`: the same map for CodeWalker. It is not streamed.

**Export** (right `export`):

| Row | What it does |
|-----|--------------|
| **What** | The whole project, the group of the selection, or the selection. |
| **File name** | Starts as the project's name. Letters, digits, `_` and `-`, at most 48 characters. |
| **Replace the props by the file** | Project only. See below. |
| **Write the file** | Writes it. Asks before it overwrites a file with the same name. |

When the file you overwrite still holds props of another project, those props come back into the script and their project goes live again. You see `The props of "<project>" were in <name>.ymap and are back in the script.`

Lights and invisible props are never written into a file: a `.ymap` has no place for them. Hidden map objects are not written either. The editor tells you how many of each stayed out.

The new file loads when the maps resource starts again: press **Reload maps** (right `reloadMaps`, with a confirm) or restart the server. Reload runs `ensure di_propplacer_maps`, which needs the `add_ace` line of the [installation](./README.md#installation). Every player gets a short hitch then.

> [!CAUTION]
> Without **Replace the props by the file**, the props stay in the script and the file holds a copy. Once the file loads on the same server, every prop shows twice. Use this to take a map to another server, or replace the props.

**Replace the props by the file** hands the project over to the file:

1. A snapshot `auto: before export` is saved.
2. The file is written and the project becomes **Exported**. Its props can no longer be changed.
3. Until the maps resource loads the file, the script still shows the props. After the reload, the file shows them and the script stops.
4. Doors on exported props stay lockable as doors of the map.
5. Lights and invisible props stay in the script.

**Bring the props back** (right `export`) works only on an exported project. Any other project is refused with `This project is not in a ymap.` It empties the file, gives the props back to the script and makes the project live again. Reload the maps so the old file content goes.

**Files** lists every written file with its number of entities and whether it is loaded. `Enter` removes a file: an empty file takes its place, and props that file replaced come back to the script.

The `.ymap` keeps each prop's model, position, rotation and view distance. Door props and props that are not frozen are written as dynamic, the others as static.

## Import

**YMAP > Import a .ymap.xml** (right `import`) reads a CodeWalker `.ymap.xml`:

1. Put the file into `di_propplacer_maps/import/`. This folder is not streamed.
2. Type the file name without `.ymap.xml`.
3. The entities become a new draft named after the file (`name (2)` when the name is taken), in your routing bucket. It opens.

The import refuses:

- a file over 8 MB: `That file is too large. A ymap.xml may have 8 MB at most.`
- a file with more than `Config.Ymap.maxImport` entities (5000): `That file has too many props.`
- a file that would put the new project over `Config.Limits.perProject`: `That file has 6200 props, but a project may hold 5000.`
- a file that would put the server over `Config.Limits.props`.

Entities with a blocked model or an invalid position are skipped. An entity with only a model hash and no name is checked against `Config.Models.block` and `Config.Models.allowOnly` too. Imported props are frozen, with collision, and keep the view distance of the file.

## Limits

| Setting | Default | What it limits |
|---------|---------|----------------|
| `Config.Limits.props` | 20000 | Props of all projects and zones together. |
| `Config.Limits.perProject` | 5000 | Props of one project, also of an imported one. |
| `Config.Limits.perPlayer` | 0 | Props one staff member placed in staff projects. `0` is no limit. |
| `Config.Limits.requests` | 15 | Requests per second per player. |
| `Config.Editor.batch` | 200 | Props in one request. |

Each game builds only the props around it: `Config.Stream.radius` metres (200), at most `Config.Stream.maxObjects` (800) at once. See [Streaming](./configuration.md#streaming).
