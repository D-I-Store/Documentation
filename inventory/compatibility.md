---
order: 5
---

# Compatibility

Scripts written for ox_inventory or qb-inventory keep working with `di_inventory`. The two compat resources carry the old names (`ox_inventory` 2.48.0 and `qb-inventory` 2.2.3), register the exports of the original (the exceptions are listed below) and pass each call on to `di_inventory`. The ox_inventory layer runs on Qbox and ESX, the qb-inventory layer on QBCore. On every other framework a layer registers no events, callbacks or commands.

The answers copy the old inventory wherever a script could depend on them: return shapes, error strings, which slots are taken, ids, events, hook payloads and the quirks of `Search`. `di_inventory` is more lenient in three places only, where the old inventory fails a request a script obviously meant:

- A count given as a string (`'5'`) is read as a number.
- Item names are found without regard to case (`Water` is `water`).
- Spaces around an item name are ignored (`' water '` is `water`).

Everything else that differs is listed on this page.

> [!NOTE]
> Calls that arrive through a compat resource show `ox_inventory` or `qb-inventory` as the calling resource. You see this in the logs and in the `resource` of ox_inventory's `createItem` hook.

## ox_inventory

### Server exports

The server exports of ox_inventory 2.48.0 are there: `Inventory`, `GetInventory`, `GetInventories`, `GetInventoryItems`, `GetContainerFromSlot`, `RemoveInventory`, `UpdateVehicle`, `GetItem`, `SwapSlots`, `SetItem`, `GetCurrentWeapon`, `GetSlot`, `SetDurability`, `SetMetadata`, `SetSlotCount`, `SetMaxWeight`, `AddItem`, `Search`, `GetItemSlots`, `RemoveItem`, `CanCarryItem`, `CanCarryAmount`, `CanCarryWeight`, `CanSwapItem`, `CustomDrop`, `CreateDropFromPlayer`, `ConfiscateInventory`, `ReturnInventory`, `ClearInventory`, `GetEmptySlot`, `GetSlotForItem`, `GetSlotWithItem`, `GetSlotIdWithItem`, `GetSlotsWithItem`, `GetSlotIdsWithItem`, `GetItemCount`, `RegisterStash`, `CreateTemporaryStash`, `InspectInventory`, `setPlayerInventory`, `forceOpenInventory`, `registerHook`, `removeHooks`, `Items`, `ItemList`, `RegisterShop`, `ConvertItems` and `setContainerProperties`. The pefcl helpers `addCash`, `removeCash`, `getCash`, `getCards`, `giveCard` and `getBank` are not provided.

| Export | Difference |
|--------|------------|
| `AddItem` and the other exports with a slot | A slot outside the inventory's slots is not used: the item goes where it would go without a slot. A slot above `Config.Backpack.slotOffset` is a slot of the worn backpack. |
| `SetMetadata` | Runs the durability check afterwards, so metadata with an expired `durability` takes effect at once. |
| `SetSlotCount` | Refuses player inventories. Backpack scripts that grow the player's pockets do not work: use the backpacks of `di_inventory`, see [Items](./items.md#backpacks). |
| `CreateDropFromPlayer` | Runs the `createItem` hook on the items it moves to the ground. A hook that stamps metadata changes them; a hook that answers `false` leaves them where they were. |
| `ReturnInventory` | The same for items it adds back to the player. |

### Client exports

Every client export is there: `getCurrentWeapon`, `setStashTarget`, `openInventory`, `useItem`, `useSlot`, `openNearbyInventory`, `closeInventory`, `giveItemToTarget`, `Search`, `GetPlayerItems`, `GetPlayerWeight`, `GetPlayerMaxWeight`, `GetSlotWithItem`, `GetSlotIdWithItem`, `GetSlotsWithItem`, `GetItemCount`, `displayMetadata`, `Items`, `ItemList`, `setContainerProperties`, `notify`, `suppressItemNotifications`, `weaponWheel`, `setGetPlayerNameMethod`, `Keyboard`, `Progress`, `CancelProgress` and `ProgressActive`. The last four call ox_lib: `Keyboard(header, rows)` is `lib.inputDialog`, `Progress(options, completed)` is `lib.progressBar` and then calls `completed(cancelled)`, `CancelProgress()` is `lib.cancelProgress` and `ProgressActive()` is `lib.progressActive`. `setContainerProperties` answers `false` on the client, as in ox_inventory: call it on the server.

`openInventory('stash', { id, owner })` and `setStashTarget(id, owner)` open the named owner's copy of a stash registered with `owner = true`. The stash's groups, coords and server-only flag still count. A stash with a fixed owner, or with none, ignores the owner a client names.

> [!WARNING]
> Any client can name any owner, as in ox_inventory. A stash registered with `owner = true` and without groups or coords can be opened by any player under any character's id. Give such stashes groups or coords, or open them from the server with `forceOpenInventory`.

### Events and callbacks

- **Fired on the server:** `ox_inventory:openedInventory`, `ox_inventory:closedInventory`, `ox_inventory:usedItem`, `ox_inventory:loadInventory` and `ox_inventory:itemList`.
- **Fired on the client:** `ox_inventory:currentWeapon`, `ox_inventory:itemCount`, `ox_inventory:updateInventory`, `ox_inventory:updateWeaponComponent` and `ox_inventory:usedItem`. On ESX also `esx:addInventoryItem` and `esx:removeInventoryItem`.
- **Server events it listens to:** `closeInventory`, `giveItem`, `updateWeapon`, `usedItemInternal`, `removeItem`, `setPlayerInventory` and `customDrop`.
- **Client events it listens to:** `openInventory`, `closeInventory`, `disarm`, `clearWeapons`, `inventoryConfiscated`, `notify`, `itemNotify` and `suppressItemNotifications`. The events `forceOpenInventory`, `updateSlots`, `inventoryReturned`, `createDrop`, `removeDrop`, `setPlayerInventory`, `viewInventory`, `refreshMaxWeight` and `refreshSlotCount` are registered but do nothing: `di_inventory` sends its own updates.
- **Callbacks** under `ox_inventory:`: `openInventory`, `isVehicleATrailer`, `buyLicense`, `getItemCount`, `getInventory`, `useItem`, `swapItems`, `giveItem`, `openShop`, `buyItem`, `openCraftingBench` and `craftItem`. `updateWeapon` and `removeAmmoFromWeapon` always refuse: weapons report to `di_inventory` directly.

`ox_inventory:updateInventory` fires once with the whole slot table each time the inventory is set up for the player (login, a restart of `di_inventory`), then with the changed slots. The slots are ox slot objects with `label`, `stack`, `close`, `description` and `weight`.

### Hooks

`registerHook` and `removeHooks` work as in ox_inventory, see [Customization](./customization.md#hooks). The differences:

- In a `swapItems` payload, another player's inventory has the type `player`, not `otherplayer`. A `typeFilter` on `otherplayer` never matches.
- A move to the ground has no `toInventory = 'newdrop'` and no `dropId`.
- Hook ids look like `<resource>:<event>:<n>`. `removeHooks()` with no id removes every hook of the calling resource.

### Statebags

The player statebags `invBusy`, `invOpen`, `invHotkeys`, `canUseWeapons`, `instance`, `dead` and `loadInventory` work as in ox_inventory. On Qbox, the entity statebag `vehicleid` names the owned vehicle of a trunk. `canSteal` is set by the server: a player can be searched while they are dead, cuffed or have their hands up (see `OpenServer` in [Customization](./customization.md#server-hooks)).

### Convars

`di_inventory` reads these ox_inventory convars: `inventory:slots`, `inventory:weight`, `inventory:keys`, `inventory:enablekeys`, `inventory:imagepath`, `inventory:dropprops`, `inventory:dropmodel`, `inventory:dropslots`, `inventory:dropweight`, `inventory:weaponmismatch`, `inventory:ignoreweapons`, `inventory:gloveboxseatrestriction`, `inventory:cleartime`, `inventory:police`, `inventory:evidencegrade`, `inventory:accounts`, `inventory:randomprices`, `inventory:randomloot`, `inventory:vehicleloot`, `inventory:dumpsterloot`, `inventory:loghookrejection`, `inventory:shopmarker`, `inventory:evidencemarker`, `inventory:craftingmarker`, `inventory:validhosts` and `inventory:enablestealcommand`. A value set in `config.lua` wins, see [Configuration](./configuration.md). `inventory:trimplate` is not read: spaces at the start and end of plates are always removed. `UpdateVehicle` upper-cases both plates, as in ox_inventory.

### Data files

The files in `ox_inventory/data` are read as in ox_inventory: `items.lua`, `weapons.lua`, `shops.lua`, `stashes.lua`, `crafting.lua`, `vehicles.lua`, `licenses.lua` and `evidence.lua`. ox_inventory's two containers, `paperbag` and `pizzabox`, work when your item list has them.

### Dumpsters and evidence lockers

- The dumpster models are our own list: `prop_dumpster_01a`, `prop_dumpster_02a`, `prop_dumpster_02b`, `prop_dumpster_3a`, `prop_dumpster_4a` and `prop_dumpster_4b`. `Config.Compat.dumpsterModels` replaces it.
- A dumpster rolls its loot once per place. A prop spawned again at the same spot gets no new roll.
- A player may open 5 new dumpsters and 5 new evidence lockers a minute.
- Dumpsters are props the client finds. If your server does not want clients to create entities, set `sv_entityLockdown strict`.

### Items and status

On Qbox and ESX, an ox item without an explicit `consume` gets `consume = 0` as soon as a usable item callback of the framework exists for its name: the callback removes the item then. Status itself is applied by the server, see [Items](./items.md#status).

## qb-inventory

### Exports and player methods

Every server export of qb-inventory 2.2.3 is there: `LoadInventory`, `SaveInventory`, `SetInventory`, `SetItemData`, `UseItem`, `GetSlotsByItem`, `GetFirstSlotByItem`, `GetItemBySlot`, `GetTotalWeight`, `GetItemByName`, `GetItemsByName`, `GetSlots`, `GetItemCount`, `CanAddItem`, `GetFreeWeight`, `ClearInventory`, `HasItem`, `CloseInventory`, `OpenInventoryById`, `ClearStash`, `CreateShop`, `OpenShop`, `OpenInventory`, `CreateInventory`, `GetInventory`, `RemoveInventory`, `AddItem`, `RemoveItem`, `AddHook`, `RemoveHook`, `AddListener` and `RemoveListener`. The client export `HasItem` and the player methods `AddItem`, `RemoveItem`, `GetItemBySlot`, `GetItemByName`, `GetItemsByName`, `ClearInventory` and `SetInventory` work too. `HasItem` counts per slot, as in qb-inventory.

### Ids

- Players are server ids. A number as a string works too.
- Trunks and gloveboxes are `trunk-<plate>` and `glovebox-<plate>` with the raw plate, trailing spaces included, in the database and in every id handed to qb scripts.
- Stashes keep their own id. Owned stashes are `<name>:<citizenid>`.
- Drops are `drop-NNNNNN`.

### Differences

| Topic | qb-inventory | di_inventory |
|-------|--------------|--------------|
| Items that never stack | `AddItem` with amount 3 gives one slot of 3. | 3 slots of 1, each with its own serial. |
| A given slot with another item | Overwritten or grown. | Left alone: the item goes where it would go without a slot. |
| Negative amounts | `RemoveItem` adds them. | Refused. |
| `RemoveItem` without an amount | A Lua error. | Answers `false`. |
| Saving a stash on close | In the same tick. | By the next save, started at once in a thread. |
| `SetInventory` | Prints a line on every call. | Prints only when the inventory is missing. It never deletes or copies an item whose definition is gone; an entry for such a slot, or for an equipment slot it does not fit, goes to the first free slot. With no free slot it changes nothing and answers `false`. |
| `inv_busy` | Set when a player opens their own inventory. | Set only on the target of `OpenInventoryById`; cleared on close, on `CloseInventory`, at start and on login. |
| Drops | Can be moved (`updateDrop`). | Do not move: `updateDrop` is ignored. Drops use `di_inventory`'s ids and props. |
| `SetItemData` | Any key. | `info` and `amount` only. |
| `SaveInventory(PlayerData, true)` for an offline player | Can wipe the saved inventory. | Writes only a character in memory or waiting to be saved. Both forms of `SaveInventory` only mark the character for the next save. |
| Vehicle size from export data | Applied. | Trunks and gloveboxes opened by export use qb-inventory's size for the vehicle class. |
| `qb-inventory:server:useItem` | Uses any item. | Does not use an item with a client block (progress, animation), so the progress cannot be skipped. |
| Legacy stash open (`inventory:server:OpenInventory('stash', ...)`) | Opens any stash by name. | Off, unless `Config.Compat.qbLegacyStashOpen = true`. Then it is a forced open without reach or groups check; the client's label, slots and maxweight are used only for a stash that does not exist yet. |
| Legacy shop open (`inventory:server:OpenInventory('shop', ...)`) | Opens a shop. | Opens nothing. A shop opens only through the `OpenShop` export. |

### Other notes

- `ItemAdded` and `ItemRemoved` hooks and listeners run only for the qb exports and the player methods, not for buying, giving, dropping, crafting or using on the screen. Moves fire `ItemMoved`, drops `ItemDropped`, purchases `ItemBought`.
- Every stash and shop the qb layer creates (`CreateInventory`, `OpenInventory`, `CreateShop`) can only be opened by the server. A client acts on it only after the server opened it.
- A stash another resource registered keeps its own rules: a qb call on it changes only its label, slots and maxweight.
- The callback `createDrop` answers a number `n`; the drop's id is `drop-n`. It is not a network id: never pass it to `NetworkGetEntityFromNetworkId`. `GetCurrentDrops` answers `{ [dropId] = { name, label, items, coords, slots, maxweight, isOpen, createdTime } }`.
- Vending machines are opened from the client and follow every client rule. They sell `kurkakola` and `water_bottle` at 4 each, with a stock of 50.
- The `giveitem` command fills `info` as qb-inventory does: `id_card` and `driver_license` from the character, `harness` 20 uses, `markedbills` a worth of 5000 to 10000, and `printerdocument` an empty `url`.
- The chat cards of `id_card` and `driver_license` show to players within 3 m.
- qb-weapons handles weapons only while it is started. Starting or stopping it hands the weapons over at once. While it runs, each weapon gets a button that removes its last attachment through qb-weapons.
- The legacy event names of qb-inventory 1.x that old scripts call work: `inventory:server:OpenInventory`, `inventory:client:ItemBox`, `inventory:client:requiredItems`, `inventory:client:SetCurrentStash`, and `inventory:server:SaveInventory`, which does nothing.
- On Qbox, the client qb layer is off (qbx_core also answers to `qb-core`). On every framework other than QBCore, the server qb layer registers nothing.
- While `di_inventory` refuses to run, the qb-inventory exports answer nothing.

## ESX

On ESX, es_extended runs in its ox_inventory mode and calls the compat resource `ox_inventory`, so everything under [ox_inventory](#ox_inventory) applies. `di_inventory` keeps `users.inventory` in the format es_extended reads and syncs the player's items, weight and money to es_extended. Cash and black money are the items `money` and `black_money`.

`Config.CustomInventory` of es_extended must be `'ox'` or unset. With any other value `di_inventory` refuses to run: it prints one console line, every request answers `not_ready`, the own exports answer nothing, and the admin commands print `not_ready`. The console commands `di_inventory export` and `esxexport` still work then.

## Commands

| Command | Layer | Who | What it does |
|---------|-------|-----|--------------|
| `giveitem <player id> <item> <count> [metadata type]` | ox_inventory | admin | Adds items to a player. |
| `takeinv <player id>` | ox_inventory | admin | Takes a player's inventory away (confiscates it). |
| `returninv <player id>`, `restoreinv <player id>` | ox_inventory | admin | Gives a confiscated inventory back. |
| `clearevidence <locker number>` | ox_inventory | admin, and a police boss for a player | Empties an evidence locker. |
| `convertinventory esx` | ox_inventory | console | Converts every ESX-format row at once, see [Switching inventories](./switching.md#from-esxs-own-inventory). |
| `steal` | ox_inventory | player | Searches the nearest player who is dead, cuffed or has their hands up. Off with the convar `inventory:enablestealcommand false`. |
| `giveitem <id> <item> <amount>` | qb-inventory | admin | Adds items to a player, through qb-core's commands. |
| `randomitems` | qb-inventory | god | Gives random items, through qb-core's commands. |

"admin" means the ace in `Config.Admin.ace` or di_core admin rights. The console may always. The own commands of `di_inventory` are listed in the [README](./README.md#admin-commands).
