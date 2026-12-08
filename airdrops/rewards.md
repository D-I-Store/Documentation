---
order: 2
---

# Rewards

Every crate type has a loot table in `rewards`. This page explains money and item rewards, chance and amount, item names per framework and loot with several boxes per drop.

## The loot table

`rewards` is a list. Each entry is one possible reward and rolls on its own:

```lua
Config.Crates = {
    default = {
        label = 'Airdrop',
        rewards = {
            { type = 'money', account = 'cash', min = 500, max = 1500, chance = 1.0 },
            { type = 'item', name = { qbcore = 'water_bottle', default = 'water' }, min = 2, max = 4, chance = 1.0 },
            { type = 'item', name = { esx = 'bread', qbox = 'burger', qbcore = 'sandwich' }, min = 1, max = 3, chance = 0.5 },
            { type = 'item', name = 'bandage', min = 1, max = 2, chance = 0.5 },
            { type = 'money', account = 'black', min = 1000, max = 2500, chance = 0.25 },
        },
    },
}
```

| Field | Meaning |
|-------|---------|
| `type` | `'money'` or `'item'`. |
| `account` | Money only: `'cash'`, `'bank'` or `'black'`. |
| `name` | Item only: the item name in your inventory, or one name per framework. |
| `min` | Smallest amount. |
| `max` | Largest amount. Leave it out for a fixed amount of `min`. |
| `amount` | A fixed amount, used instead of `min` when `min` is not set. |
| `chance` | Chance from `0.0` to `1.0` that this entry drops. Leave it out for `1.0` (always). |

A crate's `rewards` list replaces the list in `Config.CrateDefaults`, which is empty by default.

## Chance and amount

The loot of a box is rolled once, when the crate starts to fall. For every entry:

1. The entry must pass its `chance`. With `chance = 0.25` it drops in about one of four crates.
2. The amount is a random whole number between `min` and `max`, both included.
3. An amount of `0` drops nothing.

Several entries can drop at once. The table above always gives cash and water, and sometimes bread, bandages and dirty money as well.

## Money rewards

```lua
{ type = 'money', account = 'bank', min = 1000, max = 3000, chance = 1.0 }
```

`account` is one of the account names from di_core's `Config.Accounts` (`cash`, `bank`, `black`). di_core maps them to your framework, for example `cash` to `money` on ESX, and `black` to marked bills on QBCore (one `markedbills` bag that carries the amount). Without `account`, the money goes to `cash`.

> [!WARNING]
> If your framework does not know the account name, the money cannot be paid. The server console prints a warning and the money is discarded, so the box does not stay unlootable. Check `Config.Accounts` in di_core when you see this warning.

## Item rewards

```lua
{ type = 'item', name = 'bandage', min = 1, max = 2, chance = 0.5 }
```

`name` is the item name exactly as your inventory knows it. Items your inventory does not know are skipped, and the server console warns once per item name.

### Item names per framework

When your framework or inventory uses different names for the same item, give one name per framework:

```lua
{ type = 'item', name = { esx = 'bread', qbox = 'burger', qbcore = 'sandwich', default = 'water' }, min = 1, max = 3 }
```

The script uses the name for the framework di_core runs on (`esx`, `qbox` or `qbcore`), or `default` when that framework has no entry. With neither, the entry is skipped.

QBCore's default items call the water `water_bottle` and have no bread or burger. That is why the ready loot tables give `water_bottle` and `sandwich` on QBCore.

The same format works for a crate's `requiredItem` and for the item of a call item.

## Full inventory

When the player loots a box, the script pays what fits:

- Money is always paid.
- Items are given in the largest amount the player can carry. The rest stays in the box.

If something stays behind, the player sees `Inventory full: the rest stays in the crate.` (or `Inventory full: make room and loot again.` when nothing fit at all) and can loot the box again after making room. The box only counts as looted when it is empty.

## Several boxes per drop

With `multipleLootboxes` a drop brings several boxes that land close together:

```lua
Config.Crates = {
    military = {
        multipleLootboxes = { enabled = true, count = 4 }, -- radius 5.0 from the defaults
    },
}
```

- Every box falls with its own parachute and lands within `radius` metres of the target.
- **Every box rolls its own loot** from the crate's `rewards`. Four boxes mean four independent rolls of the whole table.
- Every box is looted on its own, so several players can loot the same drop at the same time.
- The drop has one blip and one announcement.
- The drop ends when every box is empty, or when its `lifetime` runs out.

For every crate type, set it in the defaults:

```lua
Config.CrateDefaults = {
    multipleLootboxes = { enabled = true, count = 3, radius = 5.0 },
}
```

## Loot for a single drop

Scripts can replace the loot table for one drop through the export. See [Customization](./customization.md#exports).
