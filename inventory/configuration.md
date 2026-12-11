---
order: 3
---

# Configuration

Every setting is in `config.lua`, which stays editable when the resource is escrowed. Restart `di_inventory` after a change.

Several settings also exist as ox_inventory convars (`inventory:keys`, `inventory:imagepath`, `inventory:slots`, ...). A value you set in `config.lua` wins. `'auto'` (or no value) reads the convar, then ox_inventory's default, so a server coming from ox_inventory keeps its settings without touching `config.lua`.

## General

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'en'` | Language of every text: `'en'` or `'de'`. |
| `Config.Framework` | `'auto'` | Follows di_core (Qbox, QBCore, ESX or standalone). di_core's choice always wins. |
| `Config.Identifier` | `'license'` | Standalone only: the identifier type that keys a player's saved inventory (`'license'`, `'fivem'`, ...). A player without one plays with an inventory that is never saved. |

## Pockets

```lua
Config.Pockets = { slots = 'auto', weight = 'auto', columns = 6 }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `slots` | `'auto'` | Number of pocket slots. `'auto'`: the `inventory:slots` convar on Qbox and ESX (else 50), 40 on QBCore, 50 standalone. |
| `weight` | `'auto'` | Most weight in grams. `'auto'`: the `inventory:weight` convar on Qbox and ESX, 120000 on QBCore, 30000 otherwise. |
| `columns` | `6` | Slots per row on the screen. |

## Backpack

```lua
Config.Backpack = { slotOffset = 1000, addOverflow = true, columns = 6 }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `slotOffset` | `1000` | Scripts see the slots of the worn backpack as `slotOffset + n` (1001, 1002, ...). |
| `addOverflow` | `true` | Items that do not fit the pockets go into the backpack. |
| `columns` | `6` | Slots per row on the screen. |

## Equipment

The three equipment slots: backpack, long weapon and vest.

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Equipment.enabled` | `true` | Shows the equipment slots. |
| `backpackProp` | `true` | Shows the worn backpack on the player's back. |
| `weaponOnBack` | `true` | Shows the weapon in the long weapon slot on the back while it is not drawn. |
| `weaponKey` | `'6'` | The key that draws and holsters the weapon in the long weapon slot. |
| `vest.enabled` | `true` | Vests give armour and their look. |
| `vest.brokenKeep` | `false` | `true`: a vest at armour 0 stays (broken) instead of being removed. |
| `vest.drawable` | `{ male = { 9, 0, 0 }, female = { 9, 0, 0 } }` | The vest piece (clothing component 9) per ped: drawable, texture, palette. |
| `backpackModel` | `p_michael_backpack_s` on bone `24818` | The backpack prop with its bone, `offset` and `rotation`. An item's `backpack.prop` replaces the model. |
| `weaponBack` | bone `24818` | Bone, `offset` and `rotation` of the long weapon on the back. |

## Clothing

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Clothing.enabled` | `true` | Shows the clothing pane, where players take clothes off and put them back on. |

## Keys

```lua
Config.Keys = { open = 'auto', second = 'auto', hotbar = 'auto', reload = 'R' }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `open` | `'auto'` | Opens the inventory. `'auto'`: the first key of the `inventory:keys` convar (`F2`), `TAB` on QBCore. |
| `second` | `'auto'` | Opens the trunk, glovebox or a stash. `'auto'`: the second key of `inventory:keys` (`K`). None on QBCore. |
| `hotbar` | `'auto'` | Shows the hotbar. `'auto'`: the third key of `inventory:keys` (`TAB`), `Z` on QBCore. |
| `reload` | `'R'` | Reloads the drawn weapon. |

These are defaults: every player can change the keys under **Settings > Key Bindings > FiveM**.

## Hotbar

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Hotbar.slots` | `5` | How many pocket slots the hotbar shows (keys `1` to `5`). |
| `Config.Hotbar.showSeconds` | `2` | How many seconds the hotbar stays on screen. |

## Giving

```lua
Config.Give = { distance = 3.0, showNames = false, marker = { ... } }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `distance` | `3.0` | The furthest distance in metres to a player you give to. |
| `showNames` | `false` | Shows character names in the player list. |
| `marker` | type `2`, blue | The marker over the player the list points at: `type`, `scale`, `colour` (r, g, b, alpha), `rotation`, `bob`, `rotate`, `faceCamera` and `height` in metres. |

## Drops

```lua
Config.Drops = { model = 'auto', lifetime = 1800, slots = 50, maxWeight = 1000000, perPlayer = 50, stream = { near = 60, far = 70 }, marker = { ... } }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `model` | `'auto'` | The prop of a drop. `'auto'`: on Qbox and ESX the `inventory:dropmodel` convar when `inventory:dropprops` is `true` (else no prop), on QBCore a duffel bag. |
| `lifetime` | `1800` | Seconds until a drop disappears. `0`: until the restart. Drops always end with a restart. |
| `slots` | `50` | Slots of one drop. |
| `maxWeight` | `1000000` | Most weight of one drop in grams. |
| `perPlayer` | `50` | How many of their own drops one player may have on the ground at once. A drop beyond it is refused and the item stays with the player. `0`: no limit. Drops made by other scripts do not count. |
| `stream.near` / `stream.far` | `60` / `70` | Drop props appear within `near` metres and disappear beyond `far`. |
| `marker` | type `2`, blue | The marker over a drop: `type`, `scale`, `colour`, `rotation`, `bob`, `rotate`, `faceCamera` and `range`, the distance in metres it is drawn from. |

## Animations

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Animations.give` | `mp_common` / `givetake1_a`, 1500 ms, flag 50 | Handing an item to another player. |
| `Config.Animations.trunk` | `amb@prop_human_bum_bin@idle_b` / `idle_d`, loop, flag 49 | Searching a trunk while it is open. |

Each has `dict`, `clip`, `duration` in ms (`-1` loops) and `flag`.

## Reach

```lua
Config.Reach = { trunk = 2.5, drop = 2.5, closeExtra = 1.5, trunkFacing = 72 }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `trunk` | `2.5` | How close in metres the player must be to a trunk to open it. |
| `drop` | `2.5` | How close to a drop. |
| `closeExtra` | `1.5` | Metres more before an open screen closes because the player walked away. |
| `trunkFacing` | `72` | The widest angle in degrees between the player and the trunk. |

## Vehicles

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Vehicles.source` | `'auto'` | Where trunk and glovebox sizes come from. `'auto'`: the sizes of your old inventory. `'ox'`: ox_inventory's `data/vehicles.lua`. `'qb'`: qb-inventory's sizes per vehicle class. `'own'`: the sizes of `di_inventory`. |
| `keepUnowned` | `false` | Keeps the trunk of a vehicle nobody owns in memory after the last player closed it. |
| `gloveboxSeatRestriction` | `'auto'` | `true`: only the driver and the front passenger open the glovebox. `'auto'`: the `inventory:gloveboxseatrestriction` convar. |

Without a framework, a trunk's size depends on the vehicle class, at most 60 slots and 500 kg. Empty trunk rows are deleted.

## Weapons

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Weapons.owner` | `'auto'` | Who handles weapons. `'auto'`: `di_inventory`, or qb-weapons on QBCore while it runs. `'inventory'` or `'qb-weapons'` fixes the choice. |
| `autoReload` | `false` | Reloads on its own when the clip is empty. |
| `disableWheel` | `true` | Turns off GTA's weapon wheel. |
| `mismatch` | `'auto'` | Takes away weapons the inventory did not give. `'auto'`: the `inventory:weaponmismatch` convar, else on. Set it to `false` when other scripts give weapons directly. |
| `ignore` | `'auto'` | Weapon names the check above never removes, as a list. `'auto'`: the `inventory:ignoreweapons` convar, else none. |

> [!IMPORTANT]
> With `mismatch` on (the default), a weapon that another script gives with `GiveWeaponToPed` is taken away again. Give weapons as items, add them to `ignore`, or turn `mismatch` off.

## Saving

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Save.interval` | `30` | Changed inventories are written every this many seconds (at least 5), and when a player leaves or the server stops. |

## Security

```lua
Config.Security = { actionsPerSecond = 20, range = { vehicle = 6.0, stash = 10.0, drop = 5.0, player = 3.0, shop = 10.0 } }
```

| Option | Default | Meaning |
|--------|---------|---------|
| `actionsPerSecond` | `20` | The most requests one player may send per second. The rest of that second is refused and logged. |
| `range` | see above | The furthest distance in metres the server allows a player to use an inventory from, per kind. |

A player in another routing bucket than the inventory is always too far away.

## Pictures, money, notes and tooltip

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.ImagePath` | `'auto'` | Where item pictures come from, see [Items](./items.md#pictures). A folder or an address of your own replaces the automatic choice. A picture from the web in `metadata.imageurl` must come from a host in the `inventory:validhosts` convar. |
| `Config.Currency.symbol` | `'$'` | The currency symbol in shops. |
| `Config.Currency.position` | `'before'` | `'before'` or `'after'` the amount. |
| `Config.Currency.separator` | `'.'` | The separator between thousands (50.000). |
| `Config.Notify.items` | `true` | The small notes when items are added, removed or used. |
| `Config.Notify.seconds` | `3` | How long a note stays. |
| `Config.Tooltip.details` | `false` | `false`: the item tooltip shows only the item's name. `true`: after a short hover it grows and also shows the description, weight, condition, serial number, ammunition, attachments, registered owner and shop price. A crafting bench lists the ingredients of its recipes either way. |

## Opening

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Open.inVehicle` | `true` | The open key works inside a vehicle. |
| `Config.Open.blur` | `false` | Blurs the game behind the screen. |

## Admin

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Admin.ace` | `'group.admin'` | The ace the admin commands need. di_core admins may use them too. |

## Old scripts

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Compat.qbLegacyStashOpen` | `false` | Lets qb-inventory's legacy client event open a stash by its name. Any client could send that event and open any stash, so it is off. Turn it on only for an old script that needs it. |
| `Config.Compat.dumpsterModels` | `nil` | Qbox and ESX: the dumpster models players may search. `nil` keeps the built-in list (`prop_dumpster_01a`, `prop_dumpster_02a`, `prop_dumpster_02b`, `prop_dumpster_3a`, `prop_dumpster_4a`, `prop_dumpster_4b`). A list of model names replaces it. |

## Converting from ESX

```lua
Config.Convert = {
    esxComponents = {
        suppressor = 'at_suppressor_light',
        clip_extended = { WEAPON_PISTOL = 'at_clip_extended_pistol' },
    },
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Convert.esxComponents` | `{}` (empty) | Turns ESX attachment names into component items when an ESX inventory is converted. A name maps to one item for every weapon (a string), or to a table with one item per weapon. `esxexport` maps the items back to the ESX names. |

A name that is not in the map, or that maps to an item which is no component item, stays set aside on the weapon (`metadata.esxComponents`) and goes back to ESX unchanged. Map each item only once per weapon: if two ESX names map to the same item, `esxexport` writes back one of them. See [Switching inventories](./switching.md#from-esxs-own-inventory).
