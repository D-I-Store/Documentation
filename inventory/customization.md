---
order: 4
---

# Customization

Change the texts, hook your own rules into the inventory, and use it from other scripts. The files named here stay editable when the resource is escrowed.

## Languages

English (`locales/en.lua`) and German (`locales/de.lua`) are included. Pick one with `Config.Locale`. To change a text, edit it in the locale file and restart `di_inventory`. Keep the keys and the `%s` placeholders as they are.

## Server hooks

These functions are in `server/open.lua`.

| Function | What it decides |
|----------|-----------------|
| `OpenServer.IsDead(src)` | Whether a player counts as dead: they cannot use their inventory, and others may search them. On Qbox and QBCore it reads the framework's `isdead` metadata first, then the statebags `dead` and `isDead`; either one counts. On ESX and standalone only the statebags. |
| `OpenServer.IsCuffed(src)` | Whether a player is cuffed: they cannot use their inventory, and others may search them. On Qbox and QBCore it reads the framework's `ishandcuffed` metadata first, then the statebags `isCuffed`, `cuffed` and `handcuffed`; either one counts. On ESX and standalone only the statebags. |
| `OpenServer.HandsUp(src)` | Whether a player holds their hands up, so others may search them. Reads `handsUp` and `handsup`. |
| `OpenServer.CanOpen(src, inv)` | The last word before an inventory or shop opens for a player. Answers `true` by default. |
| `OpenServer.HasLicense(src, name)` | Licences on a server without a framework: the statebag `licenses` as `{ weapon = true, ... }`. |
| `OpenServer.Log(kind, text, src)` | Every log line, when di_core has no log of its own. Send it to your log tool here. |

Log lines go through di_core's `DI.Log` when it is available, else through `OpenServer.Log`. The kinds `add`, `remove`, `move` and `drop` come with every action and are not printed by default: remove a kind from the `QUIET` list in `server/open.lua` to print it. Other kinds are, for example, `give`, `buy`, `admin`, `drop_expired` and `rate_limited`.

## Client hooks

These functions are in `client/open.lua`.

| Function | What it decides |
|----------|-----------------|
| `OpenClient.IsDead()` | Whether the player counts as dead or downed: the inventory does not open, an open screen closes and the weapon is put away. |
| `OpenClient.IsCuffed()` | Whether the player is cuffed: the inventory does not open. |
| `OpenClient.CanOpen(target)` | An extra rule before the inventory opens, for example not during a phone call. |
| `OpenClient.OnOpen(target)` / `OnClose()` | Runs when the screen opens or closes, for example to hide your HUD. |
| `OpenClient.Notify(message, kind)` | Messages outside the screen. Uses di_core's notification, else ox_lib's. |
| `OpenClient.Progress(options)` | The progress bar of an item use (ox_lib progress bar options). Answers `true` when it ran to the end. |
| `OpenClient.PlayerName(serverId)` | The name in the give list when `Config.Give.showNames` is on and the server sent none. |
| `OpenClient.RedressEvents` | Events after which your appearance script has dressed the ped anew. Pieces taken off in the clothing pane are forgotten then. Add the events of your appearance script. |

## Exports

New scripts can call `di_inventory` directly. Each export answers like the ox_inventory export of the same purpose. Old scripts keep calling `ox_inventory` or `qb-inventory`, see [Compatibility](./compatibility.md). D-I Store scripts use the inventory through di_core's item hub and need nothing of this.

An inventory is a player's server id or any full inventory id:

| Id | Inventory |
|----|-----------|
| `1` (a number) | The player with that server id. |
| `'police_locker'` | A stash. |
| `'police_locker:<identifier>'` | One player's copy of a stash registered with `owner = true`. |
| `'returned_<identifier>'` | The stash of returned items after a conversion or export. |
| `'trunkABC123'`, `'gloveABC123'` | The trunk or glovebox of a plate (trimmed). On QBCore, qb-inventory's `'trunk-<plate>'` and `'glovebox-<plate>'` work too. |
| `'drop-000123'` | A drop on the ground. |

A table `{ id = 'police_locker', owner = 'char1:abc' }` names the owner of an owned stash.

### Server

| Export | Returns |
|--------|---------|
| `AddItem(inv, name, count, metadata?, slot?)` | `ok, result` |
| `RemoveItem(inv, name, count, metadata?, slot?)` | `ok, result` |
| `GetItemCount(inv, name, metadata?, strict?)` | The count. |
| `CanCarryItem(inv, name, count, metadata?)` | `true` or `false`. |
| `GetItems(inv)` | The slots of the inventory. |
| `GetSlot(inv, slot)` | One slot, or `nil`. |
| `SetMetadata(inv, slot, metadata)` | Replaces a slot's metadata and runs the durability check. |
| `OpenInventory(playerId, target)` | Opens an inventory for a player. `target` is a full id or `{ type = 'stash', id, owner? }`. |
| `CloseInventory(playerId)` | Closes the screen of a player. |
| `RegisterStash(def)` | Registers a stash: `{ name, label, slots, maxWeight, owner?, groups?, coords?, distance? }`. ox_inventory's argument list works too. |
| `RegisterShop(id, def)` | Registers a shop: `{ label, groups?, coords?, distance?, items = { { name, price, count?, metadata?, license?, currency?, grade? } } }`. `count` is the stock, without it the stock is endless. |
| `Items(name?)` | One item definition, or all of them. |
| `ImagePath(name)` | The picture address of an item. |
| `CreateDrop(options)` | Creates a drop on the ground. Answers the drop id and what was not added. |
| `VehicleInventory(kind, plate, netid?)` | The id of a trunk (`'trunk'`) or glovebox (`'glovebox'`). |
| `RegisterUsableItem(name, cb)` | Registers a use for an item. |
| `RegisterItems(specs)` | Adds item definitions at runtime. Answers `{ added, existing }`. |

A slot above `Config.Backpack.slotOffset` (1001, 1002, ...) is a slot of the worn backpack. With `Config.Backpack.addOverflow` on, `AddItem` fills the pockets first and then the backpack.

A stash name may contain `:`, unless its ids would collide with those of an owned stash. Such a stash is refused with a console line. A stash that is already in memory keeps its size until the next restart.

### Client

| Export | Returns |
|--------|---------|
| `OpenInventory(target?)` | Opens the inventory. Without a target it opens as with the open key. A stash name or `{ type, id?, owner?, netid? }` opens that. |
| `CloseInventory()` | Closes the screen. |
| `GetItemCount(name, metadata?)` | The player's count of an item. |
| `GetItems()` | The player's slots with `name`, `count`, `slot`, `metadata`, `label` and `weight`. |
| `ImagePath(name)` | The picture address of an item. |
| `Items(name?)` | One item definition with the player's `count`, or all definitions. |

## Hooks

Hooks let your scripts allow or refuse what players do. Register them through the compat resource of your framework.

### ox_inventory hooks (Qbox and ESX)

```lua
local hookId = exports.ox_inventory:registerHook('swapItems', function(payload)
    if payload.toInventory == 'police_evidence' and payload.fromType == 'player' then
        return false -- refuse
    end
end, { print = true })
```

| Hook | When it runs |
|------|--------------|
| `openInventory` | Before an inventory opens. |
| `usingItem` | Before an item is used. |
| `swapItems` | Before a move, stack, swap or give. |
| `createItem` | When an item is made. It may return new metadata. |
| `openShop` | Before a shop opens. |
| `buyItem` | Before a purchase. |
| `craftItem` | Before crafting. |

Options: `itemFilter`, `inventoryFilter`, `typeFilter` and `print`. A hook answers `false` to refuse. Hook ids look like `<resource>:<event>:<n>`. `removeHooks(id)` removes one hook; `removeHooks()` with no id removes every hook of the calling resource. A resource's hooks are removed when it stops. The differences to ox_inventory's payloads are listed under [Compatibility](./compatibility.md#ox_inventory).

### qb-inventory hooks (QBCore)

```lua
local index = exports['qb-inventory']:AddHook('ItemMoved', function(subType, payload)
    if payload.toId == 'police_evidence' and payload.fromType == 'player' then
        return false -- refuse
    end
end)
```

| Hook | When it runs |
|------|--------------|
| `ItemMoved` | Before a move. |
| `ItemDropped` | Before an item is dropped. |
| `ItemUsed` | Before an item is used. |
| `ItemBought` | Before a purchase. |
| `ItemAdded` | Before an item is added. It may return a new `info` table. |
| `ItemRemoved` | Before an item is removed. |
| `InventoryOpened` | Before an inventory opens. |
| `ShopOpened` | Before a shop opens. |

A hook gets the kind of action (for `ItemMoved`, for example, `moved` or `split`) and a payload, as in qb-inventory. It answers exactly `false` to refuse. `AddListener` takes the same names and runs after the action succeeded. `RemoveHook(name, index)` and `RemoveListener(name, index)` remove one. A resource's hooks and listeners are removed when it stops.

## Events

| Event | Side | When |
|-------|------|------|
| `di_inventory:currentWeapon` | client | The drawn weapon changed. The argument is the weapon (`name`, `slot`, `count`, `metadata`, `label`, `hash`, `ammo`, `throwable`, `melee`) or `nil`. |

On Qbox and ESX the events of ox_inventory fire as well (`ox_inventory:openedInventory`, `ox_inventory:closedInventory`, `ox_inventory:usedItem`, `ox_inventory:currentWeapon`, ...), on QBCore those of qb-inventory. See [Compatibility](./compatibility.md).

## The screen

The screen is a Vue page in `web/`, built into `html/`. Both are never escrowed. Its texts come from the locale files.
