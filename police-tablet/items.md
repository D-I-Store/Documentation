---
order: 1
---

# Items

By default a member of a department needs an item called `tablet` (`Config.Open.item`). Using it opens the tablet. The server checks the item on every request, so a member who drops it cannot go on working with an open tablet.

`Config.Open.item = false` lets every member of a department use the tablet without an item. They open it with the command or the key then.

## The item

| Item | Label | Usable |
|------|-------|--------|
| `tablet` | Tablet | yes |

The script registers the item as usable with your framework through di_core: you only create it. If your server already has an item called `tablet` (for example from another MDT), make sure it has no use action of its own, or put another name into `Config.Open.item`.

> [!NOTE]
> The script ships no item picture. Add your own image under the item name, the way your inventory documents it.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['tablet'] = {
    label = 'Tablet',
    weight = 500,
    stack = false,
    close = true,
    description = 'The tablet of your department.',
},
```

> [!IMPORTANT]
> Do not give the item a `client` or `server` block in ox_inventory. The use must reach the framework, where the tablet registers it.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
tablet = { name = 'tablet', label = 'Tablet', weight = 500, type = 'item', image = 'tablet.png', unique = true, useable = true, shouldClose = true, description = 'The tablet of your department.' },
```

## QBCore

QBCore ships an item `tablet`, but marks it as not usable, so qb-inventory offers no use for it. In `qb-core/shared/items.lua`, replace its line with:

```lua
tablet = { name = 'tablet', label = 'Tablet', weight = 500, type = 'item', image = 'tablet.png', unique = true, useable = true, shouldClose = true, description = 'The tablet of your department.' },
```

qb-inventory already has the picture `tablet.png`. Restart the server afterwards: qb-core reads its items at the start.

## ESX default inventory

In your database:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('tablet', 'Tablet', 1, 0, 1);
```

Restart the server afterwards: ESX reads its items at the start.

## Standalone

On standalone, di_core has no framework that registers usable items, and without an inventory nobody holds an item. Set `Config.Open.item = false` and let the members use the command or the key. With an inventory, either fill the `registerUsableItem` hook in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md#usable-items)), or open the tablet from your inventory's own use action with the server export:

```lua
exports.di_tablet:OpenTablet(source)
```

## Other rules

To check for something else than one item (an item with metadata, a tablet in the vehicle), change `Open.HasTablet` in `server/open.lua`, see [Customization](./customization.md#server-hooks).
