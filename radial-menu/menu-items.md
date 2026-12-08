---
order: 2
---

# Menu items

The items of the menu are the list `Config.Items` in `config.lua`. One entry is one piece of the ring, clockwise from the top. Other scripts add their own items with an export.

## An item

```lua
{ id = 'wave', label = 'Wave', icon = 'hand', command = 'e wave' },
```

| Field | Meaning |
|-------|---------|
| `id` | A name of your own, unique in its menu. |
| `label` | The text in the centre: your own text, or the name of a text in `locales/`. |
| `description` | A second line under the label. Optional. |
| `icon` | A free, solid [Font Awesome](https://fontawesome.com/search?ic=free&s=solid) icon by its name, for example `'car'` (`'fa-solid fa-car'` works too). Or your own picture, for example `'images/my_icon.png'`. See [Your own icons](./customization.md#your-own-icons). |
| `items` | A list of entries like this one: the item opens a sub menu. |

An item without an icon shows its label in the ring.

## What an item does

Give an item one of these:

| Field | What runs |
|-------|-----------|
| `event` | A client event: `TriggerEvent(event, ...)`. |
| `serverEvent` | A server event: `TriggerServerEvent(serverEvent, ...)`. |
| `command` | A command, as typed into the chat without the slash. `{target}` becomes the server id of the player in view, or the network id for an item on a vehicle. |
| `export` | An export of another resource, written as `'resource:Name'`. |
| `action` | A function, or the name of one in `client/open.lua`. See [Your own actions](./customization.md#your-own-actions). |
| `args` | A list of values handed to the event, server event, export or action, for example `{ 'front', 2 }`. |

```lua
{ id = 'duty', label = 'On / off duty', icon = 'user-clock', serverEvent = 'my_jobs:toggleDuty' },
{ id = 'show', label = 'Show the ID card', icon = 'address-card', export = 'di_idcard:ShowCard' },
{ id = 'stretcher', label = 'Stretcher', icon = 'bed', event = 'my_ems:stretcher', args = { 'spawn' } },
```

> [!WARNING]
> A menu item is no permission. A player can trigger every server event without the menu, so the script that owns the event has to check the player: their job, their distance, their state. The conditions below only decide what the menu shows.

## When an item shows

All conditions are optional. An item shows when every condition it has is true.

| Field | The item shows |
|-------|----------------|
| `jobs` | With one of these jobs: `'police'`, `{ 'police', 'sheriff' }` or `{ police = 0, ambulance = 2 }` (job to lowest grade). |
| `minGrade` | From this grade on, for the first two forms of `jobs` and `gangs`. |
| `gangs` | In one of these gangs, in the same forms. Gangs exist on Qbox. |
| `onDuty = true` | Only on duty. |
| `vehicle = true` | Inside a vehicle. |
| `vehicle = 'driver'` | As the driver of a vehicle. |
| `vehicle = false` | On foot. |
| `target = 'player'` | While the player looks at another player close by. |
| `target = 'vehicle'` | While the player looks at a vehicle close by, other than the one they sit in. |
| `resource` | While this resource runs, for example `'di_idcard'`. |
| `canShow` | When this function returns `true`: `canShow = function(ctx) ... end`. |
| `disabled` | `true`, or a function returning `true`: the piece shows, greyed out, and cannot be chosen. |

A sub menu with no item to show is hidden. With no item at all, the menu does not open.

The player keeps moving while the menu is open. So the conditions of an item, and of the items above it, are checked again at the moment it is chosen: an item of the vehicle menu does nothing once the player has left the vehicle, and an item on a target does nothing once that target is gone.

```lua
{
    id = 'police', label = 'Police', icon = 'shield-halved', jobs = { 'police' }, onDuty = true,
    items = {
        { id = 'radar', label = 'Radar', icon = 'gauge-high', vehicle = 'driver', event = 'my_police:radar' },
        { id = 'cone', label = 'Place a cone', icon = 'triangle-exclamation', vehicle = false, command = 'cone' },
    },
},
```

## Items on a player or a vehicle

With `target`, an item shows only while the player looks at a player or a vehicle close by. How close and how exactly is set in [`Config.Target`](./configuration.md#the-player-and-the-vehicle-in-view). The entries of a sub menu get the target of the item above them.

The centre names the target under the label: `ID 12` for a player, the plate for a vehicle. Change that line with [`OpenClient.TargetLabel`](./customization.md#client-hooks).

An event, a server event or an export of such an item gets the id in view as its first value, before `args`:

| Target | First value |
|--------|-------------|
| `'player'` | The server id of that player. |
| `'vehicle'` | The network id of that vehicle. `0` for a vehicle that exists only on this client. |

```lua
-- police:server:cuff gets the server id of the player in view.
{ id = 'cuff', label = 'Cuff', icon = 'handcuffs', target = 'player', jobs = { 'police' },
  onDuty = true, serverEvent = 'police:server:cuff' },

-- /bill 12 for the player with the server id 12.
{ id = 'bill', label = 'Bill', icon = 'file-invoice-dollar', target = 'player', command = 'bill {target}' },
```

The server event has to check the id it gets: that the player has the job, and that the two really stand next to each other.

## The context

A function of an item (`action`, `canShow`, `disabled`) gets a table:

| Field | Content |
|-------|---------|
| `ctx.vehicle` | The vehicle the player sits in, or `nil`. |
| `ctx.seat` | Their seat in it: `-1` driver, `0` front passenger, `1` rear left, `2` rear right. |
| `ctx.player` | The server id of the player in view, or `nil`. |
| `ctx.playerPed` | The ped of that player. |
| `ctx.targetVehicle` | The vehicle in view, or `nil`. |
| `ctx.args` | The item's `args`. Only for `action`. |

```lua
{ id = 'plate', label = 'Read the plate', icon = 'magnifying-glass', target = 'vehicle',
  action = function(ctx)
      DI.Notify(GetVehicleNumberPlateText(ctx.targetVehicle))
  end },
```

## The items that ship with the script

| Item | Shows | What it does |
|------|-------|--------------|
| **Vehicle > Engine on / off** | As the driver | Starts or stops the engine. Starting it needs the keys, see [`OpenClient.HasKeys`](./customization.md#client-hooks). |
| **Vehicle > Doors** | As the driver | Opens or shuts a door, the hood or the trunk. Only the doors the vehicle has show. |
| **Vehicle > Seats** | Inside a vehicle | Moves the player to another seat, when it is free. Only the seats the vehicle has show, the own seat is greyed out. |
| **ID card > Show the ID card** | While `di_idcard` runs | Shows the card to the people next to the player. |
| **ID card > Look at your ID card** | While `di_idcard` runs | Shows the card only to the player. |

Remove an entry from `Config.Items` to take it out of the menu. The labels are texts in `locales/`.

## More items than the ring holds

One ring holds `Config.Menu.maxSlots` pieces, 8 by default. With more items to show, the last piece becomes **More** and holds the rest. Group items that belong together into a sub menu to keep the first ring short.

## Items from other scripts

Another script adds its items on the client:

```lua
exports.di_radialmenu:AddItem({
    id = 'my_garage',
    label = 'Garage',
    icon = 'warehouse',
    event = 'my_garage:open',
})
```

- `AddItem` takes one item or a list of items, with the fields of this page. It returns `true` when an item was added.
- An item with an `id` the same resource added before replaces the old one.
- Added items come after the items of `Config.Items`.
- A picture named in `icon` is looked up in the resource that added the item, which has to list the file under `files` in its `fxmanifest.lua`.
- `exports.di_radialmenu:RemoveItem('my_garage')` removes it again. A resource removes only its own items. When a resource stops, its items go with it.

Add the items again when `di_radialmenu` restarts:

```lua
local function addItems()
    exports.di_radialmenu:AddItem({ id = 'my_garage', label = 'Garage', icon = 'warehouse', event = 'my_garage:open' })
end

AddEventHandler('onClientResourceStart', function(resource)
    if resource == 'di_radialmenu' then addItems() end
end)

if GetResourceState('di_radialmenu') == 'started' then addItems() end
```

All exports are listed under [Customization](./customization.md#exports).
