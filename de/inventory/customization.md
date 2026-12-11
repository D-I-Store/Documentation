---
order: 4
---

# Anpassung

Ändere die Texte, häng eigene Regeln ins Inventar und nutze es aus anderen Scripts. Die hier genannten Dateien bleiben bearbeitbar, auch wenn die Ressource verschlüsselt ist.

## Sprachen

Englisch (`locales/en.lua`) und Deutsch (`locales/de.lua`) sind enthalten. Du wählst mit `Config.Locale`. Um einen Text zu ändern, bearbeite ihn in der Sprachdatei und starte `di_inventory` neu. Lass die Schlüssel und die Platzhalter `%s` dabei, wie sie sind.

## Server-Hooks

Diese Funktionen stehen in `server/open.lua`.

| Funktion | Was sie entscheidet |
|----------|---------------------|
| `OpenServer.IsDead(src)` | Ob ein Spieler als tot gilt: Er kann sein Inventar nicht benutzen, und andere dürfen ihn durchsuchen. Auf Qbox und QBCore liest es zuerst die Metadaten `isdead` des Frameworks, dann die Statebags `dead` und `isDead`; eines davon reicht. Auf ESX und Standalone nur die Statebags. |
| `OpenServer.IsCuffed(src)` | Ob ein Spieler gefesselt ist: Er kann sein Inventar nicht benutzen, und andere dürfen ihn durchsuchen. Auf Qbox und QBCore liest es zuerst die Metadaten `ishandcuffed` des Frameworks, dann die Statebags `isCuffed`, `cuffed` und `handcuffed`; eines davon reicht. Auf ESX und Standalone nur die Statebags. |
| `OpenServer.HandsUp(src)` | Ob ein Spieler die Hände hebt, sodass andere ihn durchsuchen dürfen. Liest `handsUp` und `handsup`. |
| `OpenServer.CanOpen(src, inv)` | Das letzte Wort, bevor sich ein Inventar oder Shop für einen Spieler öffnet. Antwortet standardmäßig `true`. |
| `OpenServer.HasLicense(src, name)` | Lizenzen auf einem Server ohne Framework: das Statebag `licenses` als `{ weapon = true, ... }`. |
| `OpenServer.Log(kind, text, src)` | Jede Log-Zeile, wenn di_core kein eigenes Log hat. Leite sie hier an dein Log-Tool weiter. |

Log-Zeilen gehen über `DI.Log` von di_core, wenn es das gibt, sonst über `OpenServer.Log`. Die Arten `add`, `remove`, `move` und `drop` kommen bei jeder Aktion und werden standardmäßig nicht ausgegeben: Nimm eine Art aus der Liste `QUIET` in `server/open.lua`, um sie auszugeben. Andere Arten sind zum Beispiel `give`, `buy`, `admin`, `drop_expired` und `rate_limited`.

## Client-Hooks

Diese Funktionen stehen in `client/open.lua`.

| Funktion | Was sie entscheidet |
|----------|---------------------|
| `OpenClient.IsDead()` | Ob der Spieler als tot oder niedergeschlagen gilt: Das Inventar öffnet sich nicht, ein offenes Fenster schließt, und die Waffe wird weggesteckt. |
| `OpenClient.IsCuffed()` | Ob der Spieler gefesselt ist: Das Inventar öffnet sich nicht. |
| `OpenClient.CanOpen(target)` | Eine zusätzliche Regel, bevor das Inventar öffnet, zum Beispiel nicht während eines Telefonats. |
| `OpenClient.OnOpen(target)` / `OnClose()` | Läuft, wenn das Fenster öffnet oder schließt, zum Beispiel um dein HUD auszublenden. |
| `OpenClient.Notify(message, kind)` | Meldungen außerhalb des Fensters. Nutzt die Benachrichtigung von di_core, sonst die von ox_lib. |
| `OpenClient.Progress(options)` | Der Fortschrittsbalken einer Item-Benutzung (Optionen des ox_lib-Fortschrittsbalkens). Antwortet `true`, wenn er bis zum Ende lief. |
| `OpenClient.PlayerName(serverId)` | Der Name in der Geben-Liste, wenn `Config.Give.showNames` an ist und der Server keinen geschickt hat. |
| `OpenClient.RedressEvents` | Events, nach denen dein Appearance-Script den Ped neu angezogen hat. Teile, die im Kleidungsbereich ausgezogen wurden, sind dann vergessen. Trag die Events deines Appearance-Scripts ein. |

## Exports

Neue Scripts können `di_inventory` direkt aufrufen. Jeder Export antwortet wie der Export von ox_inventory mit demselben Zweck. Alte Scripts rufen weiter `ox_inventory` oder `qb-inventory` auf, siehe [Kompatibilität](./compatibility.md). Scripts von D-I Store nutzen das Inventar über den Item-Hub von di_core und brauchen nichts davon.

Ein Inventar ist die Server-ID eines Spielers oder eine volle Inventar-ID:

| ID | Inventar |
|----|----------|
| `1` (eine Zahl) | Der Spieler mit dieser Server-ID. |
| `'police_locker'` | Ein Stash. |
| `'police_locker:<Identifier>'` | Die Kopie eines Spielers von einem Stash, der mit `owner = true` registriert ist. |
| `'returned_<Identifier>'` | Der Stash mit zurückgelegten Items nach einer Umwandlung oder einem Export. |
| `'trunkABC123'`, `'gloveABC123'` | Kofferraum oder Handschuhfach eines Kennzeichens (ohne Leerzeichen am Rand). Auf QBCore gehen auch `'trunk-<Kennzeichen>'` und `'glovebox-<Kennzeichen>'` von qb-inventory. |
| `'drop-000123'` | Eine Ablage auf dem Boden. |

Eine Tabelle `{ id = 'police_locker', owner = 'char1:abc' }` nennt den Besitzer eines Stashes pro Spieler.

### Server

| Export | Rückgabe |
|--------|----------|
| `AddItem(inv, name, count, metadata?, slot?)` | `ok, result` |
| `RemoveItem(inv, name, count, metadata?, slot?)` | `ok, result` |
| `GetItemCount(inv, name, metadata?, strict?)` | Die Anzahl. |
| `CanCarryItem(inv, name, count, metadata?)` | `true` oder `false`. |
| `GetItems(inv)` | Die Slots des Inventars. |
| `GetSlot(inv, slot)` | Ein Slot oder `nil`. |
| `SetMetadata(inv, slot, metadata)` | Ersetzt die Metadaten eines Slots und führt die Haltbarkeitsprüfung aus. |
| `OpenInventory(playerId, target)` | Öffnet einem Spieler ein Inventar. `target` ist eine volle ID oder `{ type = 'stash', id, owner? }`. |
| `CloseInventory(playerId)` | Schließt das Fenster eines Spielers. |
| `RegisterStash(def)` | Registriert einen Stash: `{ name, label, slots, maxWeight, owner?, groups?, coords?, distance? }`. Die Argumentliste von ox_inventory geht auch. |
| `RegisterShop(id, def)` | Registriert einen Shop: `{ label, groups?, coords?, distance?, items = { { name, price, count?, metadata?, license?, currency?, grade? } } }`. `count` ist der Bestand, ohne ihn ist er unbegrenzt. |
| `Items(name?)` | Eine Item-Definition oder alle. |
| `ImagePath(name)` | Die Bildadresse eines Items. |
| `CreateDrop(options)` | Legt eine Ablage auf den Boden. Antwortet mit der Ablage-ID und dem, was nicht hineinkam. |
| `VehicleInventory(kind, plate, netid?)` | Die ID eines Kofferraums (`'trunk'`) oder Handschuhfachs (`'glovebox'`). |
| `RegisterUsableItem(name, cb)` | Legt eine Benutzung für ein Item an. |
| `RegisterItems(specs)` | Fügt zur Laufzeit Item-Definitionen hinzu. Antwortet `{ added, existing }`. |

Ein Slot über `Config.Backpack.slotOffset` (1001, 1002, ...) ist ein Slot des getragenen Rucksacks. Ist `Config.Backpack.addOverflow` an, füllt `AddItem` zuerst die Taschen und dann den Rucksack.

Ein Stash-Name darf `:` enthalten, außer seine IDs würden mit denen eines Stashes pro Spieler kollidieren. So ein Stash wird mit einer Konsolenzeile abgelehnt. Ein Stash, der schon im Speicher ist, behält seine Größe bis zum nächsten Neustart.

### Client

| Export | Rückgabe |
|--------|----------|
| `OpenInventory(target?)` | Öffnet das Inventar. Ohne Ziel öffnet es wie mit der Öffnen-Taste. Ein Stash-Name oder `{ type, id?, owner?, netid? }` öffnet genau das. |
| `CloseInventory()` | Schließt das Fenster. |
| `GetItemCount(name, metadata?)` | Die Anzahl eines Items beim Spieler. |
| `GetItems()` | Die Slots des Spielers mit `name`, `count`, `slot`, `metadata`, `label` und `weight`. |
| `ImagePath(name)` | Die Bildadresse eines Items. |
| `Items(name?)` | Eine Item-Definition mit der Anzahl (`count`) beim Spieler, oder alle Definitionen. |

## Hooks

Mit Hooks erlauben oder verbieten deine Scripts, was Spieler tun. Du registrierst sie über die Compat-Ressource deines Frameworks.

### Hooks von ox_inventory (Qbox und ESX)

```lua
local hookId = exports.ox_inventory:registerHook('swapItems', function(payload)
    if payload.toInventory == 'police_evidence' and payload.fromType == 'player' then
        return false -- ablehnen
    end
end, { print = true })
```

| Hook | Wann er läuft |
|------|---------------|
| `openInventory` | Bevor sich ein Inventar öffnet. |
| `usingItem` | Bevor ein Item benutzt wird. |
| `swapItems` | Vor einem Verschieben, Stapeln, Tauschen oder Geben. |
| `createItem` | Wenn ein Item entsteht. Er darf neue Metadaten zurückgeben. |
| `openShop` | Bevor sich ein Shop öffnet. |
| `buyItem` | Vor einem Kauf. |
| `craftItem` | Vor dem Craften. |

Optionen: `itemFilter`, `inventoryFilter`, `typeFilter` und `print`. Ein Hook antwortet `false`, um abzulehnen. Hook-IDs sehen aus wie `<resource>:<event>:<n>`. `removeHooks(id)` entfernt einen Hook, `removeHooks()` ohne ID entfernt jeden Hook der aufrufenden Ressource. Stoppt eine Ressource, verschwinden ihre Hooks. Wo die Payloads von ox_inventory abweichen, steht unter [Kompatibilität](./compatibility.md#ox_inventory).

### Hooks von qb-inventory (QBCore)

```lua
local index = exports['qb-inventory']:AddHook('ItemMoved', function(subType, payload)
    if payload.toId == 'police_evidence' and payload.fromType == 'player' then
        return false -- ablehnen
    end
end)
```

| Hook | Wann er läuft |
|------|---------------|
| `ItemMoved` | Vor einem Verschieben. |
| `ItemDropped` | Bevor ein Item abgelegt wird. |
| `ItemUsed` | Bevor ein Item benutzt wird. |
| `ItemBought` | Vor einem Kauf. |
| `ItemAdded` | Bevor ein Item hinzukommt. Er darf eine neue `info`-Tabelle zurückgeben. |
| `ItemRemoved` | Bevor ein Item entfernt wird. |
| `InventoryOpened` | Bevor sich ein Inventar öffnet. |
| `ShopOpened` | Bevor sich ein Shop öffnet. |

Ein Hook bekommt die Art der Aktion (bei `ItemMoved` zum Beispiel `moved` oder `split`) und eine Payload, wie bei qb-inventory. Er antwortet genau `false`, um abzulehnen. `AddListener` nimmt dieselben Namen und läuft, nachdem die Aktion geklappt hat. `RemoveHook(name, index)` und `RemoveListener(name, index)` entfernen einen. Stoppt eine Ressource, verschwinden ihre Hooks und Listener.

## Events

| Event | Seite | Wann |
|-------|-------|------|
| `di_inventory:currentWeapon` | Client | Die gezogene Waffe hat sich geändert. Das Argument ist die Waffe (`name`, `slot`, `count`, `metadata`, `label`, `hash`, `ammo`, `throwable`, `melee`) oder `nil`. |

Auf Qbox und ESX feuern zusätzlich die Events von ox_inventory (`ox_inventory:openedInventory`, `ox_inventory:closedInventory`, `ox_inventory:usedItem`, `ox_inventory:currentWeapon`, ...), auf QBCore die von qb-inventory. Siehe [Kompatibilität](./compatibility.md).

## Das Fenster

Das Fenster ist eine Vue-Seite in `web/`, gebaut nach `html/`. Beides wird nie verschlüsselt. Seine Texte kommen aus den Sprachdateien.
