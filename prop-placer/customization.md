---
order: 5
---

# Customization

Change the texts, hook your own rules into Prop Placer, use it from other scripts and read its tables. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting, see [Configuration](./configuration.md). |
| `categories.lua` | The categories and props of the menu, see [Categories](./configuration.md#categories). |
| `locales/en.lua`, `locales/de.lua` | The texts. |
| `server/open.lua` | Server hooks: rules before opening, placing and using doors, the death check, payment, refunds, the log. |
| `client/open.lua` | Client hooks: a rule before opening, the death check, open and close, notifications, the door prompt, the target. |
| `html/`, `web/` | The menu page and its source. Build it in `web/` with `pnpm install` and `pnpm build`. |

## Texts

`Config.Locale` picks the file in `locales/`. `'auto'` (the default) follows di_core's language. A text missing in the German file comes from the English one.

| Keys | Where they show |
|------|-----------------|
| `msg_...` | The refusals and messages of the server, shown through `OpenClient.Notify`. |
| `menu_...`, `dlg_...` | The rows, titles and dialogs of the menu. |
| `door_...` | The door prompt. |
| `info_...` | Notes of the editor, for example after an export. |
| `log_...` | The names of the actions in the log. |

The names of the categories and their props are in `categories.lua` (`label = { en, de }`). A category made in the game has one plain name.

## Server hooks

`server/open.lua`. A hook runs protected: an error is named in the server console and the script goes on. A failed check counts as "no", a failed payment as "not paid".

| Hook | When it runs | Return | Default |
|------|--------------|--------|---------|
| `Open.CanOpen(src, mode, zone)` | Before the editor opens, after the built-in checks (`Config.Staff.access`, or a zone the player stands in and may decorate). `mode` is `'staff'` or `'player'`. `zone` is the zone key in player mode, else `nil`. | `false` to refuse. A second value may name a `msg_` key; without one the player sees `msg_no_access`. | `true` |
| `Open.CanPlace(src, prop, zone)` | Player mode only, once for every new prop. It runs after every built-in check (rights, categories and search, the zone's shape, reach, limits) and before any payment. `prop` is `{ model, category, pos, rot, price }`. `model` is `nil` for a bare light, `category` is `nil` for a searched or named prop. `price` is `{ money, account }`, `{ item }` or `{ free = true }`. `zone` is `{ key, label, origin, shape, bucket, owner, limits, count, counts, categories, search, prices, refund }`, where `owner` is `true` when `src` owns the zone. | `false` to refuse, optional `msg_` key. | `true` |
| `Open.CanUseDoor(src, door, allowed)` | A player wants to lock or unlock a built-in door, and when the server decides whom to show a door's prompt. `door` is `{ id, prop, model, pos, label, locked, zone }` (`zone` is the zone key or `nil`). `allowed` is the built-in answer. | The final answer, `true` or `false`. Anything else keeps `allowed`. | `allowed` |
| `Open.IsDead(src)` | On every request, and every second for players with the editor open. | `true` when dead or downed. An error counts as dead. | Ped health, the `isDead` and `dead` state bags, the `isdead` and `inlaststand` metadata of Qbox. |
| `Open.TakePayment(src, price, reason)` | A player places a prop that costs something. `price` is `{ money, account }` or `{ item }`. | Exactly `true` when paid. | `DI.RemoveItem(src, item, 1)` or `DI.RemoveMoney(src, account, money, reason)`. |
| `Open.Refund(src, price, reason)` | Money or an item goes back to an online player: a removed prop, a removed zone, a new owner with `'refund'`, a payout at login. Same `price` as above. | Exactly `true` when given. Anything else: it waits for the player's next login. | `DI.AddItem(src, item, 1)` or `DI.AddMoney(src, account, money, reason)`. |
| `Open.Log(src, action, data)` | Something changed. See below. | Ignored. | Console and webhook, see below. |

Example: a police raid may open every door.

```lua
function Open.CanUseDoor(src, door, allowed)
    if DI.HasJob(src, { police = 3 }) then return true end
    return allowed
end
```

`Open.CanUseDoor` does not run for doors that ox_doorlock owns. ox_doorlock checks those itself.

`Open.TakePayment` runs for every new prop of a request that costs something, before anything is saved. When one payment fails, the payments already taken are given back through `Open.Refund` and nothing is placed. A hook that returns something other than `true` makes the player see `msg_no_money` or `msg_no_item`. A hook that raises an error makes the player see `msg_payment_failed`.

> [!IMPORTANT]
> `Open.TakePayment` and `Open.Refund` must return exactly `true`. A hook that takes the money and returns nothing counts as not paid, and a refund that returns nothing is logged as `lost`.

### The log

`Open.Log(src, action, data)` gets every change. `src` is `nil` when another script did it through an export.

| `action` | What happened |
|----------|---------------|
| `place`, `update`, `remove` | Props were placed, changed or removed. |
| `moveTo` | Props moved into another project. |
| `group` | A group was made, changed or dissolved. |
| `project` | A project was made, changed, published, duplicated or deleted. |
| `snapshot` | A snapshot was saved or restored. |
| `revert` | A single change was undone from the history. |
| `door` | A door was made, changed or removed. |
| `door_toggle` | A player locked or unlocked a door. |
| `zone` | A zone was made, changed, given an owner or removed. |
| `category` | A category was made, changed or deleted in the game. |
| `hide` | A map object was hidden or shown again. |
| `ymap` | An export, an import, a bring back, a removed file or a reload. |
| `lost` | A refund could not be given. `data` holds the identifier, the price and the reason. |
| `payout` | A stored refund was paid at login. |

The default writes `lost` to the console in red, every line with `Config.Debug`, and every line to a Discord webhook when one is set:

```bash
set di_propplacer_webhook "https://discord.com/api/webhooks/..."
```

Put this into `server.cfg`, never into `config.lua`: `config.lua` reaches every game. The lines are collected and sent every 5 seconds, 15 lines per message, as the user `Prop Placer`. A line is cut at 130 characters, and at most 500 lines wait. Replace `Open.Log` for your own log system.

## Client hooks

`client/open.lua`. A hook that raises an error is named in the F8 console, and the editor goes on as if it had answered with its default.

| Hook | When it runs | Return | Default |
|------|--------------|--------|---------|
| `OpenClient.CanOpen(mode)` | Before the editor opens. `mode` is `'staff'` or `'player'`. The server checks rights and zones itself. | `false` to refuse. | `true` |
| `OpenClient.IsDead()` | Before opening, and every 500 ms while the editor is open. | `true` when dead or downed. | Ped dead, the `isDead` and `dead` state bags, the `isdead` and `inlaststand` metadata of Qbox. |
| `OpenClient.OnOpen(mode)` | The editor opened, for example to hide your HUD. | Ignored. | Nothing. |
| `OpenClient.OnClose()` | The editor closed. | Ignored. | Nothing. |
| `OpenClient.Notify(message, kind)` | Every message: refusals, exports, refunds, doors. `kind` is `'info'`, `'success'` or `'error'`. | Ignored. | `DI.Notify` |
| `OpenClient.ShowPrompt(text, entity)` | The key prompt of a door appears. `entity` is what it belongs to (outlined by di_interact) or `nil`. | Ignored. | `DI.ShowTextUI` |
| `OpenClient.HidePrompt()` | The key prompt goes. | Ignored. | `DI.HideTextUI` |
| `OpenClient.DoorPrompt(door, key)` | The text of a door's prompt and target option. `door` is `{ id, label, locked }`, `key` is the key label (`nil` for the target). | The text. | `[E] Office: Unlock the door`, without the key for the target. |
| `OpenClient.UseTarget()` | With `Config.Doors.interaction = 'auto'`: target option or key prompt. | `true` for the target. | What `Config.Interaction` of di_core says (`UseTarget()`): the key prompt while di_interact is installed, else `true` when di_core found a target resource. |

Example: not while handcuffed.

```lua
function OpenClient.CanOpen(mode)
    return not LocalPlayer.state.isCuffed
end
```

## Server exports

All exports run on the server. Each returns `nil`, `false` or an empty list until Prop Placer is ready.

### Zones

| Export | Returns | What it does and checks |
|--------|---------|-------------------------|
| `CreateZone(data)` | The key, or `nil` | Makes a zone, or updates the zone with the same key (its owner stays). `data` has the fields of a [zone](./decorating.md#zones). `label`, `origin` and `shape` are required. `origin` is a `vector4`, a `vector3` (heading 0) or a table `{ x, y, z, h }` (or `w` for the heading). `owner` may be set only when the zone is new. On an existing zone, the fields left out go back to their defaults: use `UpdateZone` to change single fields. A zone of `Config.Zones` cannot be changed this way. |
| `UpdateZone(key, data)` | `true` or `false` | Changes some fields of a zone made in the game or by a script. Fields left out stay. `categories = false` clears the list (every category again). `key` and `owner` are not changed this way (use `SetZoneOwner`). A zone of `Config.Zones` is changed only in `config.lua`. |
| `RemoveZone(key, keepProps)` | `true` or `false` | Removes a zone, also one of `Config.Zones` and one that was taken out of `Config.Zones` (not loaded). Editors in the zone are sent out. `keepProps = true`: the props become a staff project `<label> (zone)` (or `(zone 2)` and so on) in world positions. Their doors keep the zone's `doors` filter as access, or `{ admin = true }` when it was empty. Else `Config.Player.zoneRemoved` decides about refunds. |
| `SetZoneAccess(key, kind, filter)` | `true` or `false` | `kind` is `'build'` or `'doors'`. The filter must be valid. Editors who may no longer decorate are sent out. A new `doors` filter reaches the door prompts and ox_doorlock at once. |
| `SetZoneOwner(key, identifier)` | `true` or `false` | The owner, at most 80 characters, or `nil` for none. With an owner before, `Config.Player.ownerChange` decides what happens to the props. With `nil`, the old owner's props are always removed with refunds. Doors in the zone follow the new owner at once, in ox_doorlock too. |
| `SetZoneOrigin(key, coords, heading)` | `true` or `false` | Moves the zone: `coords` is a `vector3`, a `vector4` or a table. `heading` falls back to `coords.w` or `coords.h`, then to the old heading. The props follow. |
| `SetZoneBucket(key, bucket)` | `true` or `false` | The routing bucket (0 to 2147483647). Editors in another bucket are sent out with `msg_session_ended`. |
| `GetZone(key)` | A table or `nil` | `{ key, label, origin, shape, bucket, owner, limits, count, counts, categories, search, prices, refund, build, doors, source, persistent }`. `owner` is the identifier, `count` the number of props, `counts` per category. |
| `GetZoneProps(key)` | A list | The zone's props in world positions, each with its `owner`. |
| `OpenDecorate(src, key)` | `true` or `false` | Opens player mode for this zone. Checks that the player is loaded and may decorate the zone (owner or `build` filter). It does not check where the player stands, nor `Open.CanOpen`. |

### Props and doors

| Export | Returns | What it does and checks |
|--------|---------|-------------------------|
| `CreateProp(data, target)` | A prop or `nil` | Places a prop in a project (`target` is the project's number) or a zone (`target` is the zone key). `data`: `model`, `pos` (`vector3` or table, world position), optional `rot` (a quaternion `{ x, y, z, w }`), `kind` (`'object'` or `'light'`), `light`, `dims`, `collision`, `frozen`, `invisible`, `lod` (1–5000), `owner` (at most 80 characters). Checks `Config.Models` (with `allowOnly`, the model must be on the list or in a category) and `Config.Limits.props`. The prop counts to the first category that has its model. It does not check the reach, the zone's shape, the project or zone limits, a locked project, and takes no payment. |
| `RemoveProp(id)` | `true` or `false` | Removes a prop and its door. No refund. |
| `GetProp(id)` | A prop or `nil` | With its `owner`. |
| `SetDoorState(id, locked)` | `true` or `false` | Locks or unlocks a door and its pair. For an ox_doorlock door through ox_doorlock. |
| `IsDoorLocked(id)` | `true`, `false` or `nil` | `nil` when the door does not exist. |
| `GetDoors()` | A list | Every door, sorted by number. |

A prop as the exports return it:

| Field | Meaning |
|-------|---------|
| `id` | The prop's number. |
| `project` | The number of its project. |
| `kind` | `'object'` or `'light'`. |
| `model`, `hash` | The model name and its hash. |
| `pos`, `rot` | World position and rotation (a quaternion). |
| `dims` | The model's box, when known. |
| `group` | The group's number or `nil`. |
| `collision`, `frozen`, `invisible`, `lod`, `light` | Its options. |
| `door` | The number of its door, or `nil`. |
| `rev` | Goes up with every change. |
| `owner` | The owner's identifier (`GetProp`, `GetZoneProps`). |

A door: `{ id, prop, model, pos, pair, label, locked, distance, autoLock, ox }`. `prop` is `nil` for a door of the map. `model` is the model hash. `ox` is `true` when ox_doorlock owns the door.

Example:

```lua
local key = exports.di_propplacer:CreateZone({
    key = 'shop_24_7',
    label = '24/7 Strawberry',
    origin = { x = 25.7, y = -1347.3, z = 29.5, h = 270.0 },
    shape = { type = 'box', size = { x = 12.0, y = 10.0, z = 5.0 } },
    build = { jobs = { shop247 = 2 } },
    doors = { jobs = { shop247 = 0 } },
    prices = 'free',
})
```

## Client exports

| Export | Returns | What it does |
|--------|---------|--------------|
| `IsEditing()` | `true` or `false` | Whether the editor is open. |
| `CloseEditor()` | - | Closes the editor and tells the server. |

## Events

Local server events, for your own scripts with `AddEventHandler`:

| Event | Arguments | When |
|-------|-----------|------|
| `di_propplacer:placed` | A list of props | Props were placed (menu, paste, import, snapshot, `CreateProp`). |
| `di_propplacer:changed` | A list with one prop | A prop was moved or changed in the editor, by an undo or from the history. A new zone owner and a moved zone send no event. |
| `di_propplacer:removed` | A list of prop numbers | Props were removed. |
| `di_propplacer:doorState` | `id`, `locked` | A door was locked or unlocked: by a player, the door menu, auto-lock, `SetDoorState` or ox_doorlock. It fires once for each door whose state changed, so a pair sends it twice. |

```lua
AddEventHandler('di_propplacer:doorState', function(id, locked)
    print(('door %d is now %s'):format(id, locked and 'locked' or 'open'))
end)
```

## The tables

Prop Placer creates these tables on the first start. The server loads them at the start and keeps them in memory, so it never reads them while players move. Change them only while `di_propplacer` is stopped. While it runs, use the exports.

| Table | What it holds |
|-------|---------------|
| `di_propplacer_projects` | Projects: `id`, `name`, `kind` (`staff` or `zone`), `zone`, `state` (`draft`, `live`, `exported`), `visible`, `locked`, `bucket`, `created_by`, `updated_at`. |
| `di_propplacer_props` | Props: `id`, `project`, `kind`, `model`, `hash`, `x`, `y`, `z`, `qx`, `qy`, `qz`, `qw`, `dims`, `grp`, `collision`, `frozen`, `invisible`, `lod`, `light`, `room`, `owner`, `paid`, `category`, `ymap`, `rev`, `created_by`, `updated_at`. Props of a zone keep their position relative to the zone's origin. |
| `di_propplacer_groups` | Groups: `id`, `project`, `name`. |
| `di_propplacer_ymaps` | Written files: `name`, `project`, `entities`, `at`, `loaded`. |
| `di_propplacer_history` | Changes: `id`, `project`, `prop`, `action`, `data_before`, `data_after`, `actor`, `actor_name`, `at`. |
| `di_propplacer_snapshots` | Snapshots: `id`, `project`, `name`, `data` (the whole project as JSON), `props`, `at`. |
| `di_propplacer_doors` | Doors: `id`, `prop`, `model`, `x`, `y`, `z`, `heading`, `pair`, `label`, `access`, `locked`, `auto_lock`, `distance`, `ox_id`. |
| `di_propplacer_hides` | Hidden map objects: `id`, `project`, `hash`, `x`, `y`, `z`, `radius`. |
| `di_propplacer_zones` | Zones: `zone_key`, `label`, `ox`, `oy`, `oz`, `oh`, `shape`, `bucket`, `build`, `doors`, `owner`, `limits`, `categories`, `search`, `prices`, `refund`, `source`, `persistent`. |
| `di_propplacer_categories` | Categories made in the game: `id`, `label`, `access`, `price`, `props` (JSON), `sort`, `created_by`, `updated_at`. |
| `di_propplacer_payouts` | Refunds waiting for a player's next login: `id`, `identifier`, `amount`, `account`, `item`, `reason`, `at`. |

### Character identifiers

For a script that deletes characters, these columns hold a character identifier (the value of di_core's `DI.GetIdentifier`, the citizenid on Qbox):

| Table | Column | What to do when a character is deleted |
|-------|--------|----------------------------------------|
| `di_propplacer_zones` | `owner` | Call `SetZoneOwner(key, nil)`, or `RemoveZone`. |
| `di_propplacer_props` | `owner` | The player's decorations in zones. Remove them with `RemoveProp`, or keep them for the zone owner. |
| `di_propplacer_props` | `created_by` | Who placed the prop. Staff props count against `Config.Limits.perPlayer` by it. |
| `di_propplacer_payouts` | `identifier` | Refunds waiting for this character. Delete the rows. |
| `di_propplacer_projects` | `created_by` | Who made the project. Only for information. |
| `di_propplacer_categories` | `created_by` | Who made the category. Only for information. |
| `di_propplacer_history` | `actor` | Who made a change. Only for information. Old rows go after `Config.History.days`. |

Identifiers can also sit inside JSON columns: the `identifiers` lists of the filters in `di_propplacer_zones.build`, `di_propplacer_zones.doors`, `di_propplacer_doors.access` and `di_propplacer_categories.access`, and the props inside `di_propplacer_snapshots.data`.
