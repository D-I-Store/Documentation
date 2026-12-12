---
order: 2
---

# Items

`di_inventory` keeps every item definition in ox_inventory's format. Weights are in grams everywhere.

## Where the items come from

| Framework | Item list |
|-----------|-----------|
| Qbox and ESX | `ox_inventory/data/items.lua` and `ox_inventory/data/weapons.lua` in the compat resource. Without `items.lua`, the own list in `di_inventory/data` is used, with a console warning. |
| ESX, in addition | The rows of ESX's SQL table `items` that the item file does not define. The weight is taken as it is (ox_inventory does the same), so an ESX weight of `1` means 1 g. Put real weights into `items.lua`. |
| QBCore | qb-core's `shared/items.lua`. `unique = true` becomes `stack = false`, `shouldClose` becomes `close`. The equipment fields `backpack`, `vest` and `long` are taken over when you add them to an item there (see below). |
| Standalone | `di_inventory/data/items.lua` and `di_inventory/data/weapons.lua`. |

Other scripts add their items through di_core's item hub (`DI.RegisterItems`, see [di_core](../di_core/api.md)), or through the export `RegisterItems` of `di_inventory`. A name that already exists is never changed. An item added this way shows **Use** on the screen when its spec has `usable = true`.

Names are found without regard to case: `Water`, `water` and ` water ` are the same item. Scripts always get the name as it is spelled in the definition.

The own starter list in `di_inventory/data/items.lua` has food and drink, `money` and `black_money`, a `backpack`, a `vest` and the items `phone`, `tablet`, `radio` and `lockpick_blueprint`. `di_inventory/data/weapons.lua` has every GTA weapon with its ammunition. Both files stay editable when the resource is escrowed.

## The item format

```lua
water = {
    label = 'Water',
    weight = 500,                -- grams
    stack = true,                -- default true; false: every item gets its own slot
    close = true,                -- default true: using it closes the screen
    description = 'A bottle of water.',
    consume = 1,                 -- how many one use takes; 0.2 lowers durability by 20 instead
    client = {
        status = { thirst = 200000 },
        anim = 'drinking', prop = 'water', usetime = 2500,
    },
    server = { export = 'myresource.water' },
    buttons = { { label = 'Pour out', action = function(slot) end } },
},
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | the name | The name players see. |
| `weight` | `0` | Weight of one item in grams. |
| `stack` | `true` | `false` gives every item its own slot. Weapons, backpacks and containers never stack. |
| `close` | `true` | Using the item closes the screen. |
| `description` | none | Text in the tooltip. |
| `consume` | see below | A whole number takes that many items per use. A fraction (for example `0.2`) lowers the durability by that share of 100, and the item goes at 0. `0` takes nothing. |
| `degrade` | none | Minutes until the item expires, counted from when it was made. |
| `decay` | none | `true`: an item that has expired or reached durability 0 is removed. |
| `client` | none | ox_inventory's client block: `status`, `anim`, `prop`, `usetime`, `cancel`, `export`, `image`, `useWhileDead` and the rest. |
| `server.export` | none | `'resource.function'`, called on use as in ox_inventory. |
| `buttons` | none | Extra rows in the context menu. |
| `image` | `name .. '.png'` | The picture file, or a full address. `client.image` works too. |
| `backpack` | none | Makes the item a backpack, see below. |
| `container` | none | `{ slots, maxWeight }`: the item opens like a small stash (ox_inventory's paperbag and pizzabox). |
| `vest` | none | `true` makes the item a vest, see below. |
| `long` | none | `true` on a weapon lets it sit in the long weapon slot, see below. |

Without `consume`, an item gets `consume = 1` when it has a client block with `status`, `usetime` or `export`, or a `server.export`. An item that a usable item callback of your framework handles, and that sets no `consume` of its own, gets `0`: the callback removes it, not the inventory. A QBCore item never gets a consume or a status from a copied client block, its usable callback does the work.

### Weapons

The weapons file has the tables `Weapons`, `Components`, `Ammo` and `Tints`, as in ox_inventory. On a weapon, `durability` is the wear per shot, `ammoname` the ammunition item, and `throwable = true` makes it stack without a serial number. A new weapon gets `durability` 100, `ammo` 0, `components` and, unless it is throwable, a serial number and the name of the player who got it (`registered`). On QBCore, weapons get qb's `serie` and `quality` instead.

Reloading takes ammunition items from the player: as many rounds as the weapon still takes, at most the stack and never more than 250 at once.

## Using an item

A use runs in this order, as in ox_inventory: the `usingItem` hooks, the item's `server.export`, the client block (animation, prop, progress), the usable item callback of your framework, the `consume`, and finally the used event (`ox_inventory:usedItem` on Qbox and ESX). A player uses one item at a time, and the slot is locked while the use runs. If a usable item callback never returns, that use and its slot stay locked until it returns or the player leaves, and the console prints one line about it.

## Pictures

With `Config.ImagePath = 'auto'` the pictures come from the first of:

1. the `inventory:imagepath` convar;
2. the `web/images` folder of the compat resource `ox_inventory`;
3. the `html/images` folder of the compat resource `qb-inventory`;
4. the `web/images` folder of `di_inventory`, which is empty on delivery.

So after a switch, the pictures you copied into the compat resource are used. An item without a picture shows a placeholder. A slot whose `metadata.image` names a file or an address shows that picture instead.

`metadata.imageurl` shows a picture from the web, as in ox_inventory. The address must start with `http://` or `https://`, its host must be in the `inventory:validhosts` convar, and the file must end in `.png`, `.apng` or `.webp`. Without the convar, the hosts `r2.fivemanage.com` and `i.fmfile.com` are allowed. The convar is a JSON list (`["r2.fivemanage.com"]`) or object (`{"r2.fivemanage.com": true}`). An address that fails a check is ignored: then `metadata.image`, then the item's picture is used. Set `Config.ImagePath` to a folder or an address of your own to use another place.

## Backpacks

```lua
backpack = {
    label = 'Backpack', weight = 900, stack = false, close = false,
    backpack = { slots = 20, maxWeight = 25000, prop = 'p_michael_backpack_s' },
},
```

- A backpack is worn in the backpack equipment slot. Its slots then appear on the screen, and the prop shows on the player's back (`backpack.prop`, else `Config.Equipment.backpackModel`).
- The contents are saved like a stash, under the id in the item's `metadata.container`. They stay in the backpack when it is taken off, dropped or given away.
- Scripts address the slots of the worn backpack as `Config.Backpack.slotOffset + n` (1001, 1002, ...) in every export and in the player's item list.
- With `Config.Backpack.addOverflow` on, `AddItem` fills the pockets first and then the backpack.
- A backpack never goes into another backpack or container, and a container never goes into itself.
- Neither the equipment slots nor the backpack's contents weigh on the pockets.

## Vests

```lua
vest = { label = 'Body Armour', weight = 3000, stack = false, close = false, vest = true },
```

- A vest is worn in the vest equipment slot. While it is on, `di_inventory` owns the player's armour: the armour is the vest's `metadata.armour` (0 to 100), and the vest piece from `Config.Equipment.vest.drawable` is put on.
- A new vest starts at full armour (`100`). Give a different value when you add it, for example `AddItem(source, 'vest', 1, { armour = 50 })`.
- Armour only goes down. When it reaches 0, the vest is removed, or kept as a broken vest when `Config.Equipment.vest.brokenKeep` is on. A broken vest gives no armour and no look.

## Long weapons

A weapon with `long = true` may sit in the long weapon slot. It shows on the player's back while it is not drawn (`Config.Equipment.weaponOnBack`), and the main weapon key (`6`) draws and holsters it. The own `di_inventory/data/weapons.lua` sets `long = true` for rifles, shotguns, machine guns, sniper rifles and launchers. ox_inventory's original weapons file has no `long`: add `long = true` to the weapons in your `ox_inventory/data/weapons.lua` that should fit that slot.

## Equipment items on QBCore

The items of qb-core have no `backpack`, `vest` or `long` field, so on QBCore the equipment slots stay empty until you mark items. Add the fields to the items in qb-core's `shared/items.lua`:

```lua
backpack = {
    name = 'backpack', label = 'Backpack', weight = 900, type = 'item', image = 'backpack.png', unique = true,
    backpack = { slots = 20, maxWeight = 25000 },
},
vest = {
    name = 'vest', label = 'Body Armour', weight = 3000, type = 'item', image = 'vest.png', unique = true,
    vest = true,
},
weapon_carbinerifle = {
    -- the fields qb-core already has, plus:
    long = true,
},
```

`backpack` must be a table, `vest` must be `true`, and `long` counts only on items of `type = 'weapon'`.

## Status

ox_inventory's `client.status` (for example `{ hunger = 200000 }`) is applied by the server, once for every successful use, before the item is consumed:

- **Qbox:** `hunger`, `thirst` and `stress` only, other keys are ignored. A value beyond plus or minus 100 is multiplied by 0.0001 (so 200000 becomes 20), a value from -100 to 100 is used as it is. The new value is the current one plus this, kept between 0 and 100, written with qbx_core's `SetMetadata`.
- **ESX:** only while esx_status runs. Every key is passed to esx_status with its value unchanged, so all of esx_status's statuses work.
- **QBCore and standalone:** nothing. On QBCore the item's usable callback does it, as before.

## Durability

`metadata.durability` from 0 to 100 is a percentage. A value above 100 is a time (unix seconds) when the item expires, set by `degrade`.

- An item at durability 0 cannot be used, unless it has `degrade`.
- An item with `decay` is removed when it reaches 0 or expires.
- An expired item without `decay` drops to durability 0 and stays.
- New weapons and items with `degrade` or a fractional `consume` get a durability when they are made.
- Items that scripts register through di_core with `durability = true` are tools: they never stack and start at 100.

## Unknown items

A saved item whose name has no definition is kept: it is loaded and saved unchanged, weighs nothing, cannot be used or moved, and shows as unknown. When a resource that registers the item starts later, it becomes a normal item.
