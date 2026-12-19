---
order: 3
---

# Configuration

All Radial Menu settings are in `config.lua`. The list of items has its own page: [Menu items](./menu-items.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 console. |

## The menu

```lua
Config.Menu = {
    key = 'X',
    hold = true,
    openDelay = 0,
    inVehicle = 'vehicle',
    maxSlots = 8,
    keys = true,
    command = false,
    replaceOxRadial = true,
}
```

| Option | Meaning |
|--------|---------|
| `key` | The default key. Every player can set their own under **Settings > Key Bindings > FiveM**. [Key names](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/). `''` sets no default key. |
| `hold` | `true`: hold the key, point at an action and let go to run it. Let go on an item with a sub menu and the sub menu opens and stays for a click. Let go on the centre or on nothing and the menu closes. `false`: the key opens and closes the menu, an item needs a click. |
| `openDelay` | Milliseconds. With `hold`, pointing this long at an item with a sub menu opens it while the key is still held. `0` (the default) turns this off. |
| `inVehicle` | The id of an item in `Config.Items`. In a vehicle the menu shows only that item's sub menu, right at the top: with `'vehicle'` the engine, cruise control, lock, hazard lights, doors, windows, seats and extras. `false` shows the whole menu as on foot. |
| `maxSlots` | The most pieces one ring has, from 3 to 12. With more items, the last piece is **More**. |
| `keys` | `true`: the arrow keys move the highlight and Enter runs the item. The game and your other scripts get these keys as well while the menu is open, so set `false` if one of them acts on them. |
| `command` | A chat command that opens and closes the menu as well, for example `'radial'`. `false` for none. |
| `replaceOxRadial` | `true` switches off ox_lib's own radial menu (key `Z`, `Y` on a German keyboard) while Radial Menu runs, so players have one radial menu. What other scripts put into ox_lib's radial menu is out of reach then: qbx_garages (park, open the garage), illenium-appearance (clothing rooms) and scully_emotemenu do. Stop qbx_radialmenu in your `server.cfg` as well: the console warns while it runs. `false` keeps both menus. |

> [!WARNING]
> Do not put the menu on Escape, Backspace, Enter or an arrow key. The menu uses these keys itself, so such a key would go back or run an item instead of closing the menu.

> [!NOTE]
> A key a player has already set stays as it is when you change `key`. FiveM stores the binding per player. The new default only reaches players who have not started the script before.

> [!NOTE]
> The menu does not open while a progress bar of ox_lib or di_interact runs: ox_lib cancels its bars with `X`, the menu's key. scully_emotemenu cancels an emote with `X` as well. Free it with `setr scully_emotemenu:emoteCancelKey ""` before scully_emotemenu starts, or give the menu another key.

## The look

```lua
Config.Look = {
    accent = '#09A4FC',
    scale = 1.0,
    dim = true,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | The colour of the piece the mouse points at. Any CSS colour, for example `'#09A4FC'` or `'rgb(9, 164, 252)'`. A colour the menu does not understand (`'09A4FC'` without the `#`) gives the default. |
| `scale` | The size of the menu, from `0.5` to `2.0`. `1.0` is 664 x 664 pixels on a 1080p screen. The menu scales with the screen on its own and never grows past the screen's height. |
| `dim` | `true` darkens the game behind the menu. |

## The player and the vehicle in view

Items with `target` show only while the player looks at a player or a vehicle close by.

```lua
Config.Target = {
    player = { range = 2.5, angle = 14.0 },
    vehicle = { range = 6.0, angle = 22.0 },
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres between the player and the target. For a vehicle, its middle, its front or its rear has to be this close. 2.5 m for a player is the reach of the usual police and medic scripts. |
| `angle` | Degrees between the line of sight and the target. The crosshair does not have to sit exactly on it: a higher value is more forgiving. |

"In view" means the target is visible and no wall or object stands between the two. With several targets in view, the one closest to the line of sight counts. A vehicle does not block the view, so items on a player work from inside a car as well.

While nothing is in focus, the centre names the player in view (`ID 12`), or else the vehicle in view (its plate). Change that text with [`OpenClient.TargetLabel`](./customization.md#client-hooks).

## The trunk

The item **Hide in the trunk** puts the player into the trunk of the vehicle in view. The vehicle must not be locked, and nobody may lie in its trunk already. The player rides along, hidden while the lid is shut. Inside, `E` opens the lid (not while the vehicle is locked), and once it is open, `E` gets the player out behind the vehicle, only while it stands still.

```lua
Config.Trunk = {
    classes = {
        [0] = { forward = 0.6, up = 0.0 },     -- compacts
        [1] = { forward = 0.5, up = 0.0 },     -- sedans
        [2] = { forward = 1.3, up = 0.25 },    -- SUVs
        -- ...
    },
    noModels = { 'adder', 'zentorno', ... },
}
```

| Option | Meaning |
|--------|---------|
| `classes` | The [vehicle classes](https://docs.fivem.net/natives/?_0x29439776AAA00A62) a person fits into, and where they lie: `forward` in metres from the rear end of the vehicle, `up` from its centre. A class that is missing has no room: motorcycles, cycles, boats, helicopters, planes and trains. |
| `noModels` | Models with the engine at the back. The lid there covers the engine, not a trunk. |

## Changing seats

```lua
Config.SeatChangeSpeed = 20
```

The fastest a vehicle may go, in km/h, while the player changes seats with the menu. Faster, the seat stays as it is and the player gets a message, so a driver cannot leave the wheel at speed. `false` for no limit.

## Clothing

```lua
Config.Clothing = {
    animations = true,
    male = { top = 15, undershirt = 15, arms = 15, pants = 61, shoes = 34 },
    female = { top = 15, undershirt = 15, arms = 15, pants = 15, shoes = 35 },
}
```

| Option | Meaning |
|--------|---------|
| `animations` | `true` plays a short animation while the player changes, on foot. |
| `male`, `female` | The values that mean "nothing" on the two freemode models: a bare top, undershirt and arms, bare legs, bare feet. These are the game's own values. Change them only for a clothing pack that uses others. |

The clothing items work on the two freemode models, the player models of Qbox, ESX and most servers. On any other ped the **Clothing** menu does not show. What the player takes off is remembered, and the menu puts exactly that back on, with its colour. If the player dresses some other way in between (a clothing shop, an outfit), the menu forgets what it kept.

## While the menu is open

- The player keeps walking and driving. The mouse moves the cursor and not the camera, and it does not steer a car, an aircraft or a submarine.
- Firing, aiming, punching and the weapon wheel are off, because the menu uses the mouse itself. Escape closes the menu and does not open the pause menu.
- The chat (T and Y) does not open: what a player types into it would reach the game as well.
- The menu takes only a few keys: Escape, Backspace and, with `keys`, the arrow keys and Enter. Every other key works as always, for example the hotbar of your inventory.
- The menu does not open while the player is dead, downed or handcuffed, while another screen has the cursor (the chat, an inventory) or while the pause menu is open. It closes when one of these happens while it is open, and when the check itself fails (di_core restarting, for one). The check for downed and handcuffed players is [`OpenClient.CanOpen`](./customization.md#client-hooks): add your own death or cuff script there if it is not covered.
