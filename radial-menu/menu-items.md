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
| `label` | The text in the centre: your own text, the name of a text in `locales/`, or a function `function(ctx) ... end` that returns one of the two. |
| `description` | A second line under the label, in the same forms. Optional. |
| `icon` | A free [Font Awesome](https://fontawesome.com/search?ic=free&s=solid) icon by its name, for example `'car'` (`'fa-solid fa-car'` works too), or a brand as `'fab fa-discord'`. Or your own picture, for example `'images/my_icon.png'`. See [Your own icons](./customization.md#your-own-icons). |
| `items` | A list of entries like this one: the item opens a sub menu. |

An item without an icon shows its label in the ring, and so does an item whose icon does not load.

A function as `description` shows how something is right now. It runs each time the menu opens. With the `hazards` action of [Your own actions](./customization.md#your-own-actions):

```lua
{ id = 'hazards', label = 'Hazard lights', icon = 'triangle-exclamation', vehicle = 'driver', action = 'hazards',
  description = function(ctx)
      return Entity(ctx.vehicle).state.hazards and 'state_on' or 'state_off'
  end },
```

## What an item does

Give an item one of these:

| Field | What runs |
|-------|-----------|
| `event` | A client event: `TriggerEvent(event, ...)`. |
| `serverEvent` | A server event: `TriggerServerEvent(serverEvent, ...)`. |
| `command` | A command, as typed into the chat without the slash. `{target}` becomes the server id of the player in view, or the network id for an item on a vehicle. |
| `export` | An export of another resource, written as `'resource:Name'`. |
| `action` | A function, or the name of one in `client/actions.lua`. See [Your own actions](./customization.md#your-own-actions). |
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

The centre names the target under the label: `ID 12` for a player, the plate for a vehicle. With nothing in focus, it names the target alone. Change that text with [`OpenClient.TargetLabel`](./customization.md#client-hooks).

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

A function of an item (`label`, `description`, `action`, `canShow`, `disabled`) gets a table:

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

### Vehicle

| Item | Shows | What it does |
|------|-------|--------------|
| **Engine on / off** | As the driver, not on a bicycle | Starts or stops the engine. Starting it needs the keys, see [`OpenClient.HasKeys`](./customization.md#client-hooks). The second line says **On** or **Off**. |
| **Cruise control** | As the driver, not on a bicycle, boat or aircraft | Holds the speed the vehicle has at that moment, from about 10 km/h, driving forwards. Accelerating goes faster for a while; braking, the handbrake, a crash, a stopped engine or leaving the seat turns it off. di_hud shows its light. |
| **Lock / unlock** | Inside a vehicle, when the player may lock it | Locks or unlocks the vehicle; its lights flash and it beeps. Who may: [`OpenClient.CanLock`](./customization.md#client-hooks). The second line says **Locked** or **Unlocked**. |
| **Hazard lights** | As the driver, not on a bicycle | Turns both indicators on or off. |
| **Doors** | As the driver | Opens or shuts a door, the hood or the trunk, laid out like the vehicle seen from above. Only the doors the vehicle has show, each with **Open** or **Closed**. |
| **Windows** | As the driver | Rolls a window down or up, the driver's window at the top, then clockwise. Only the windows the vehicle has show, each with **Up** or **Down**. |
| **Seats** | Inside a vehicle | Moves the player to another seat, when it is free and the vehicle is slow enough ([`Config.SeatChangeSpeed`](./configuration.md#changing-seats)). Only the seats the vehicle has show, the own seat is greyed out. |
| **Extras** | As the driver | Turns an extra of the vehicle on or off, for example a light bar or a roof rack. Only the extras the vehicle has show, each with **On** or **Off**. The damage of the vehicle stays as it is. |

### At a vehicle, on foot

**Vehicle** shows while the player looks at a vehicle close by ([`Config.Target`](./configuration.md#the-player-and-the-vehicle-in-view)).

| Item | Shows | What it does |
|------|-------|--------------|
| **Lock / unlock** | When the player may lock it | As inside, with the key fob in the hand. |
| **Trunk**, **Hood** | When the vehicle has one | Opens or shuts it. Not while the vehicle is locked. The second line says **Open** or **Closed**. |
| **Hide in the trunk** | When the trunk has room ([`Config.Trunk`](./configuration.md#the-trunk)) | Opens the lid of an unlocked vehicle and puts the player inside. Inside, **Get out of the trunk** or `E` opens the lid first and then gets them out. |

### Voice, emotes and interaction

| Item | Shows | What it does |
|------|-------|--------------|
| **Voice range** | While `pma-voice` runs | Switches to the next voice range, as its own key does (`F11`). The second line names the range: **Whisper**, **Normal** or **Shout**. |
| **Emotes** | On foot, while scully_emotemenu, rpemotes or dpemotes runs | Opens the emote menu (`/emotemenu`). |
| **Interact** | On the player in view, while `qbx_police` runs | Rob, Kidnap, Escort, Cuff / uncuff, Put in the vehicle, Take out of the vehicle. qbx_police checks each one: robbing wants the other player's hands up or them down, cuffing wants handcuffs. |

### Clothing

Shows on the freemode models. Each piece says on its second line what a click does: **Take off** or **Put back on**. A piece the player does not wear, and that the menu did not take off, is greyed out.

| Item | What it takes off |
|------|-------------------|
| **Hat**, **Glasses** | The hat or helmet, the glasses. |
| **Mask** | The mask. |
| **Top** | Jacket, shirt and undershirt, down to the bare arms. |
| **Trousers**, **Shoes** | The trousers, the shoes. |
| **Accessories** | A sub menu: earrings, necklace or scarf, watch, bracelet, bag, vest. |
| **Put everything back on** | Puts on everything the menu took off. |

The values for "nothing" and the animations are in [`Config.Clothing`](./configuration.md#clothing).

### ID card

| Item | Shows | What it does |
|------|-------|--------------|
| **Show the ID card** | While `di_idcard` runs | Shows the card to the people next to the player. |
| **Look at your ID card** | While `di_idcard` runs | Shows the card only to the player. |

### Police and medic

The job menus of the police and medic scripts a server already runs. Each one shows only while its script runs and the player has the job (`police` or `ambulance`) and is on duty. The job script checks the player again: the menu only offers. Add more jobs to `jobs` if they use the same script, for example `{ 'police', 'sheriff' }`.

| Script | Items |
|--------|-------|
| `qbx_police` (Qbox) | Cuff / uncuff, Escort, Put in the vehicle, Take out of the vehicle, Search, Send to prison, Check their condition (with qbx_ambulancejob) on the player in view. Objects on foot: cone, barrier, road sign, tent, floodlight, spike strip, remove an object. Emergency button. |
| `esx_policejob` (ESX) | Cuff / uncuff, Escort, Put in the vehicle, Take out of the vehicle (on the player in view). |
| `qbx_ambulancejob` (Qbox) | Check their condition, Revive, Treat the wounds, Escort (with qbx_police) on the player in view, Emergency button. |
| `esx_ambulancejob` (ESX) | Revive, Treat small wounds, Treat serious wounds, Put in the vehicle (on the player in view). |

- The items of qbx_police and qbx_ambulancejob trigger the scripts' own client events. These act on the player closest to the officer or medic, as they do in qbx_radialmenu.
- The items of esx_policejob trigger its server events with the server id of the player in view.
- For esx_ambulancejob the animation runs in the menu's [`revive` and `heal` actions](./customization.md#your-own-actions): CPR for 13.5 seconds or a medic's kneel for 10 seconds, which the player can cancel. Then its server event gets the server id of the player in view. Before the animation the player needs a medikit (revive, serious wounds) or a bandage (small wounds). esx_ambulancejob takes the item on the server (ESX Legacy 1.16 and newer).

Remove an entry from `Config.Items` to take it out of the menu. The labels are texts in `locales/`.

At the end of `Config.Items` are examples you switch on by removing the two dashes in front of their lines: the tow job and the taxi meter of qbx_towjob and qbx_taxijob, and corner selling of qbx_drugs. Their texts are in `locales/` already.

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
