---
order: 5
---

# Kompatibilität

Scripts, die für ox_inventory geschrieben sind, laufen mit `di_inventory` weiter. Die Compat-Ressource trägt den alten Namen (`ox_inventory` 2.48.0), registriert die Exporte des Originals (die Ausnahmen stehen unten) und reicht jeden Aufruf an `di_inventory` weiter. Sie läuft auf Qbox und ESX. Auf jedem anderen Framework registriert sie keine Events, Callbacks oder Befehle.

Die Antworten gleichen denen des alten Inventars überall dort, wo ein Script davon abhängen könnte: Rückgabeformen, Fehlertexte, welche Slots belegt werden, IDs, Events, Hook-Payloads und die Eigenheiten von `Search`. Nur an drei Stellen ist `di_inventory` großzügiger, nämlich dort, wo das alte Inventar eine Anfrage ablehnt, die ein Script offensichtlich so gemeint hat:

- Eine Anzahl als Text (`'5'`) wird als Zahl gelesen.
- Item-Namen werden unabhängig von Groß- und Kleinschreibung gefunden (`Water` ist `water`).
- Leerzeichen um einen Item-Namen werden ignoriert (`' water '` ist `water`).

Alles andere, was abweicht, steht auf dieser Seite.

> [!NOTE]
> Aufrufe, die über die Compat-Ressource kommen, zeigen `ox_inventory` als aufrufende Ressource. Das siehst du in den Logs und in `resource` des `createItem`-Hooks von ox_inventory.

## ox_inventory

### Server-Exports

Die Server-Exporte von ox_inventory 2.48.0 sind da: `Inventory`, `GetInventory`, `GetInventories`, `GetInventoryItems`, `GetContainerFromSlot`, `RemoveInventory`, `UpdateVehicle`, `GetItem`, `SwapSlots`, `SetItem`, `GetCurrentWeapon`, `GetSlot`, `SetDurability`, `SetMetadata`, `SetSlotCount`, `SetMaxWeight`, `AddItem`, `Search`, `GetItemSlots`, `RemoveItem`, `CanCarryItem`, `CanCarryAmount`, `CanCarryWeight`, `CanSwapItem`, `CustomDrop`, `CreateDropFromPlayer`, `ConfiscateInventory`, `ReturnInventory`, `ClearInventory`, `GetEmptySlot`, `GetSlotForItem`, `GetSlotWithItem`, `GetSlotIdWithItem`, `GetSlotsWithItem`, `GetSlotIdsWithItem`, `GetItemCount`, `RegisterStash`, `CreateTemporaryStash`, `InspectInventory`, `setPlayerInventory`, `forceOpenInventory`, `registerHook`, `removeHooks`, `Items`, `ItemList`, `RegisterShop`, `ConvertItems` und `setContainerProperties`. Die pefcl-Helfer `addCash`, `removeCash`, `getCash`, `getCards`, `giveCard` und `getBank` gibt es nicht.

| Export | Abweichung |
|--------|------------|
| `AddItem` und die anderen Exports mit Slot | Ein Slot außerhalb der Slots des Inventars wird nicht benutzt: Das Item landet dort, wo es ohne Slot landen würde. Ein Slot über `Config.Backpack.slotOffset` ist ein Slot des getragenen Rucksacks. |
| `SetMetadata` | Führt danach die Haltbarkeitsprüfung aus, sodass Metadaten mit abgelaufener `durability` sofort wirken. |
| `SetSlotCount` | Lehnt Spieler-Inventare ab. Rucksack-Scripts, die die Taschen des Spielers vergrößern, funktionieren nicht: Nutze die Rucksäcke von `di_inventory`, siehe [Items](./items.md#rucksäcke). |
| `CreateDropFromPlayer` | Führt den `createItem`-Hook für die Items aus, die es auf den Boden legt. Ein Hook, der Metadaten setzt, ändert sie; ein Hook, der `false` antwortet, lässt sie, wo sie waren. |
| `ReturnInventory` | Dasselbe für die Items, die es dem Spieler zurückgibt. |

### Client-Exports

Jeder Client-Export ist da: `getCurrentWeapon`, `setStashTarget`, `openInventory`, `useItem`, `useSlot`, `openNearbyInventory`, `closeInventory`, `giveItemToTarget`, `Search`, `GetPlayerItems`, `GetPlayerWeight`, `GetPlayerMaxWeight`, `GetSlotWithItem`, `GetSlotIdWithItem`, `GetSlotsWithItem`, `GetItemCount`, `displayMetadata`, `Items`, `ItemList`, `setContainerProperties`, `notify`, `suppressItemNotifications`, `weaponWheel`, `setGetPlayerNameMethod`, `Keyboard`, `Progress`, `CancelProgress` und `ProgressActive`. Die letzten vier rufen ox_lib auf: `Keyboard(header, rows)` ist `lib.inputDialog`, `Progress(options, completed)` ist `lib.progressBar` und ruft danach `completed(cancelled)` auf, `CancelProgress()` ist `lib.cancelProgress` und `ProgressActive()` ist `lib.progressActive`. `setContainerProperties` antwortet auf dem Client `false`, wie bei ox_inventory: Ruf es auf dem Server auf.

`openInventory('stash', { id, owner })` und `setStashTarget(id, owner)` öffnen die Kopie des genannten Besitzers bei einem Stash, der mit `owner = true` registriert ist. Gruppen, Koordinaten und die Nur-Server-Einstellung des Stashs gelten weiter. Ein Stash mit festem Besitzer oder ohne Besitzer ignoriert den Besitzer, den ein Client nennt.

> [!WARNING]
> Jeder Client kann jeden Besitzer nennen, wie bei ox_inventory. Einen Stash mit `owner = true` ohne Gruppen oder Koordinaten kann jeder Spieler unter der ID jedes Charakters öffnen. Gib solchen Stashes Gruppen oder Koordinaten, oder öffne sie vom Server aus mit `forceOpenInventory`.

### Events und Callbacks

- **Auf dem Server ausgelöst:** `ox_inventory:openedInventory`, `ox_inventory:closedInventory`, `ox_inventory:usedItem`, `ox_inventory:loadInventory` und `ox_inventory:itemList`.
- **Auf dem Client ausgelöst:** `ox_inventory:currentWeapon`, `ox_inventory:itemCount`, `ox_inventory:updateInventory`, `ox_inventory:updateWeaponComponent` und `ox_inventory:usedItem`. Auf ESX außerdem `esx:addInventoryItem` und `esx:removeInventoryItem`.
- **Server-Events, auf die es hört:** `closeInventory`, `giveItem`, `updateWeapon`, `usedItemInternal`, `removeItem`, `setPlayerInventory` und `customDrop`.
- **Client-Events, auf die es hört:** `openInventory`, `closeInventory`, `disarm`, `clearWeapons`, `inventoryConfiscated`, `notify`, `itemNotify` und `suppressItemNotifications`. Die Events `forceOpenInventory`, `updateSlots`, `inventoryReturned`, `createDrop`, `removeDrop`, `setPlayerInventory`, `viewInventory`, `refreshMaxWeight` und `refreshSlotCount` sind registriert, tun aber nichts: `di_inventory` schickt seine eigenen Updates.
- **Callbacks** unter `ox_inventory:`: `openInventory`, `isVehicleATrailer`, `buyLicense`, `getItemCount`, `getInventory`, `useItem`, `swapItems`, `giveItem`, `openShop`, `buyItem`, `openCraftingBench` und `craftItem`. `updateWeapon` und `removeAmmoFromWeapon` lehnen immer ab: Waffen melden sich direkt bei `di_inventory`.

`ox_inventory:updateInventory` kommt jedes Mal einmal mit der ganzen Slot-Tabelle, wenn das Inventar für den Spieler aufgebaut wird (Login, ein Neustart von `di_inventory`), danach mit den geänderten Slots. Die Slots sind ox-Slot-Objekte mit `label`, `stack`, `close`, `description` und `weight`.

### Hooks

`registerHook` und `removeHooks` funktionieren wie bei ox_inventory, siehe [Anpassung](./customization.md#hooks). Die Abweichungen:

- In einer `swapItems`-Payload hat das Inventar eines anderen Spielers den Typ `player`, nicht `otherplayer`. Ein `typeFilter` auf `otherplayer` greift nie.
- Ein Verschieben auf den Boden hat kein `toInventory = 'newdrop'` und keine `dropId`.
- Hook-IDs sehen aus wie `<resource>:<event>:<n>`. `removeHooks()` ohne ID entfernt jeden Hook der aufrufenden Ressource.

### Statebags

Die Spieler-Statebags `invBusy`, `invOpen`, `invHotkeys`, `canUseWeapons`, `instance`, `dead` und `loadInventory` funktionieren wie bei ox_inventory. Auf Qbox nennt das Entity-Statebag `vehicleid` das Besitzfahrzeug eines Kofferraums. Ohne es wird das Kennzeichen in qbx_vehicles nachgeschlagen. Schlägt das fehl, während qbx_vehicles läuft, öffnet sich der Kofferraum oder das Handschuhfach nicht (wie auf ESX), statt als Fahrzeug ohne Besitzer aufzugehen. `canSteal` setzt der Server: Ein Spieler lässt sich durchsuchen, solange er tot oder gefesselt ist oder die Hände hebt (siehe `OpenServer` unter [Anpassung](./customization.md#server-hooks)).

### Convars

`di_inventory` liest diese Convars von ox_inventory: `inventory:slots`, `inventory:weight`, `inventory:keys`, `inventory:enablekeys`, `inventory:imagepath`, `inventory:dropprops`, `inventory:dropmodel`, `inventory:dropslots`, `inventory:dropweight`, `inventory:weaponmismatch`, `inventory:ignoreweapons`, `inventory:gloveboxseatrestriction`, `inventory:cleartime`, `inventory:police`, `inventory:evidencegrade`, `inventory:accounts`, `inventory:randomprices`, `inventory:randomloot`, `inventory:vehicleloot`, `inventory:dumpsterloot`, `inventory:loghookrejection`, `inventory:shopmarker`, `inventory:evidencemarker`, `inventory:craftingmarker`, `inventory:validhosts` und `inventory:enablestealcommand`. Ein in `config.lua` gesetzter Wert hat Vorrang, siehe [Konfiguration](./configuration.md). `inventory:trimplate` wird nicht gelesen: Leerzeichen am Anfang und Ende von Kennzeichen werden immer entfernt. `UpdateVehicle` schreibt beide Kennzeichen groß, wie ox_inventory.

### Datendateien

Die Dateien in `ox_inventory/data` werden gelesen wie bei ox_inventory: `items.lua`, `weapons.lua`, `shops.lua`, `stashes.lua`, `crafting.lua`, `vehicles.lua`, `licenses.lua` und `evidence.lua`. Die beiden Container von ox_inventory, `paperbag` und `pizzabox`, funktionieren, wenn deine Item-Liste sie enthält.

### Müllcontainer und Asservatenschränke

- Die Müllcontainer-Modelle sind unsere eigene Liste: `prop_dumpster_01a`, `prop_dumpster_02a`, `prop_dumpster_02b`, `prop_dumpster_3a`, `prop_dumpster_4a` und `prop_dumpster_4b`. `Config.Compat.dumpsterModels` ersetzt sie.
- Ein Müllcontainer würfelt seine Beute einmal pro Ort. Ein Prop, das an derselben Stelle neu erscheint, würfelt nicht noch einmal.
- Ein Spieler darf pro Minute 5 neue Müllcontainer und 5 neue Asservatenschränke öffnen.
- Müllcontainer sind Props, die der Client findet. Soll dein Server Clients keine Entities erstellen lassen, setz `sv_entityLockdown strict`.

### Items und Status

Auf Qbox und ESX bekommt ein ox-Item ohne eigenes `consume` `consume = 0`, sobald es für seinen Namen einen Usable-Item-Callback des Frameworks gibt: Dann entfernt der Callback das Item. Den Status selbst wendet der Server an, siehe [Items](./items.md#status).

## ESX

Auf ESX läuft es_extended in seinem ox_inventory-Modus und ruft die Compat-Ressource `ox_inventory` auf, also gilt alles unter [ox_inventory](#ox_inventory). `di_inventory` hält `users.inventory` im Format, das es_extended liest, und gleicht Items, Gewicht und Geld des Spielers mit es_extended ab. Bargeld und Schwarzgeld sind die Items `money` und `black_money`.

`Config.CustomInventory` von es_extended muss `'ox'` oder ungesetzt sein. Bei jedem anderen Wert verweigert `di_inventory` den Start: Es schreibt eine Zeile in die Konsole, jede Anfrage bekommt `not_ready`, die eigenen Exports antworten nichts, und die Admin-Befehle melden `not_ready`. Die Konsolenbefehle `di_inventory export` und `esxexport` funktionieren dann trotzdem.

## Befehle

| Befehl | Schicht | Wer | Was er macht |
|--------|---------|-----|--------------|
| `giveitem <Spieler-ID> <Item> <Anzahl> [Metadaten-Typ]` | ox_inventory | Admin | Gibt einem Spieler Items. |
| `takeinv <Spieler-ID>` | ox_inventory | Admin | Nimmt einem Spieler das Inventar ab (beschlagnahmt es). |
| `returninv <Spieler-ID>`, `restoreinv <Spieler-ID>` | ox_inventory | Admin | Gibt ein beschlagnahmtes Inventar zurück. |
| `clearevidence <Fachnummer>` | ox_inventory | Admin, bei Spielern zusätzlich Polizeichef | Leert einen Asservatenschrank. |
| `convertinventory esx` | ox_inventory | Konsole | Wandelt alle Zeilen im ESX-Format auf einmal um, siehe [Inventar wechseln](./switching.md#vom-eigenen-inventar-von-esx). |
| `steal` | ox_inventory | Spieler | Durchsucht den nächsten Spieler, der tot oder gefesselt ist oder die Hände hebt. Aus mit der Convar `inventory:enablestealcommand false`. |

"Admin" heißt: das Ace aus `Config.Admin.ace` oder Admin-Rechte in di_core. Die Konsole darf immer. Die eigenen Befehle von `di_inventory` stehen in der [Übersicht](./README.md#admin-befehle).
