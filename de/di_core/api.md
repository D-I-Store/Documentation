---
order: 4
---

# API

Jede Funktion und jedes Event, das `di_core` Scripts anbietet. Du brauchst diese Seite, wenn du ein Script auf `di_core` aufbaust oder eine andere Ressource damit verbindest. Funktionen verhalten sich bei Qbox, QBCore, ESX und Standalone gleich, außer ein Hinweis sagt etwas anderes.

## di_core in einem Script nutzen

Trage `di_core` in der `fxmanifest.lua` deines Scripts ein:

```lua
dependencies { 'ox_lib', 'di_core' }
shared_scripts { '@ox_lib/init.lua', '@di_core/import.lua' }
```

`import.lua` legt in deinem Script eine globale Tabelle `DI` an. Jeder Aufruf `DI.<Name>(...)` geht an den gleichnamigen Export von `di_core`, auf der Seite (Server oder Client), auf der du ihn aufrufst. Gibt es keine Ressource namens `di_core`, bricht dein Script mit einem Fehler ab.

```lua
-- Server
local player = DI.GetPlayer(source)
if DI.RemoveMoney(source, 'bank', 500, 'bought a fishing rod') then
    DI.AddItem(source, 'fishingrod', 1)
    DI.Notify(source, 'You bought a fishing rod', 'success')
end

local cops = DI.CountJob('police', true) -- Polizei im Dienst

-- Client
if DI.HasJob({ police = 2 }) and DI.IsOnDuty() then
    DI.AddBoxZone({
        coords = vec3(441.8, -982.1, 30.7),
        size = vec3(1.5, 1.5, 2.0),
        options = {
            { label = 'Open armory', icon = 'fa-solid fa-gun', job = 'police', onSelect = function(ctx) end },
        },
    })
end

DI.OnPlayerLoaded(function(data) print('Hello ' .. data.name) end)
```

Ohne den Import rufst du die Exports direkt auf:

```lua
local player = exports.di_core:GetPlayer(source)
```

Für alles, was `di_core` nicht abdeckt, liefern `GetRawPlayer` (Server) und `GetRawPlayerData` (Client) das Objekt des Frameworks.

## Datenformate

### Spieler

```lua
Player = {
    source,                    -- Server-ID, nil bei Offline-Spielern
    identifier,                -- Qbox und QBCore citizenid, ESX identifier, Standalone license
    license,
    name, firstname, lastname,
    charinfo = { firstname, lastname, birthdate, gender, nationality, phone, height },
    job = Job,                 -- oder nil
    gang = Gang,               -- oder nil (Qbox und QBCore)
    group,                     -- ESX-Gruppe, nil bei Qbox, QBCore und Standalone
    metadata = {},             -- die Metadaten-Tabelle des Frameworks
    money = { cash = 0, bank = 0, black = 0 },   -- ein Eintrag je Konto in Config.Accounts
}
```

- `gender` ist `'male'`, `'female'` oder `nil`.
- `name` ist der Charaktername, meist `firstname lastname`. Bei Standalone ist es der FiveM-Name.
- Nicht jedes Framework füllt jedes Feld in `charinfo`. Qbox und QBCore haben kein `height`, ESX hat kein `nationality`, Standalone hat ein leeres `charinfo`.

### Job und Gang

```lua
Job  = { name, label, type, grade, gradeName, gradeLabel, isBoss, onDuty, salary }
Gang = { name, label, grade, gradeName, gradeLabel, isBoss }
```

- `grade` ist eine Zahl.
- Bei ESX ist `isBoss` `true`, wenn der Rangname `boss` ist.
- Bei Qbox und QBCore ist `gradeLabel` der Rangname.
- Bei QBCore hat ein Job ohne Typ (`type = 'none'`) `type = nil`, wie bei Qbox.

### Job-Info

`GetJobs()` und `GetGangs()` liefern Definitionen in diesem Format:

```lua
JobInfo = {
    name, label, type, defaultDuty,
    grades = { [grade] = { grade, name, label, salary, isBoss } },
}
```

`defaultDuty` kommt von Qbox und QBCore und ist bei ESX `nil`.

### Item

```lua
Item = { name, label, count, weight, slot, metadata }
```

Das ESX-Standardinventar hat keine Slots. Dort ist `slot` `nil` und `metadata` eine leere Tabelle.

### Job- und Gang-Filter

Jedes Argument `jobs` oder `gangs` akzeptiert drei Formen:

```lua
'police'                          -- ein Name
{ 'police', 'sheriff' }           -- einer dieser Namen
{ police = 0, ambulance = 2 }     -- Name zu Mindestrang
```

Bei den ersten beiden Formen legt das optionale Argument `minGrade` den Mindestrang fest (Standard `0`).

## Server-Funktionen

Alle Server-Funktionen erwarten die Server-ID des Spielers als `src`. Eine ID als String wird in eine Zahl umgewandelt.

### Info

| Funktion | Rückgabe |
|----------|----------|
| `GetActive()` | `{ framework, inventory, gangs, version }`: die Namen der aktiven Adapter, ob Gangs unterstützt werden und die Version von `di_core`. |
| `GetFramework()` | `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` oder `nil`. |
| `SupportsGangs()` | `true` bei Qbox und QBCore, sonst `false`. |
| `GetLocale()` | Der Sprachcode aus `Config.Locale`, `'en'`, wenn er nicht gesetzt ist. |

### Spieler

| Funktion | Rückgabe |
|----------|----------|
| `GetPlayer(src)` | `Player` oder `nil`. |
| `GetRawPlayer(src)` | Das Spieler-Objekt von Qbox oder QBCore, das `xPlayer` von ESX oder bei Standalone `{ source, identifier, name }`. |
| `GetPlayerByIdentifier(identifier)` | Der `Player`, der mit diesem Identifier online ist, oder `nil`. |
| `GetOfflinePlayer(identifier)` | `Player` für einen Online- oder Offline-Spieler, oder `nil`. `source` ist `nil`, wenn der Spieler offline ist. |
| `GetPlayers(filter?)` | Liste von `Player`. `filter` ist optional: `{ job = jobs, gang = gangs, onDuty = true }`. |
| `GetPlayerSources()` | Liste der Server-IDs der Spieler mit geladenem Charakter (bei Standalone: jeder verbundene Spieler). |
| `GetIdentifier(src)` | Der Identifier oder `nil`. |
| `GetName(src)` | Der Name oder `nil`. |
| `GetCharInfo(src)` | Die Tabelle `charinfo` oder `nil`. |
| `IsLoaded(src)` | `true` zwischen `playerLoaded` und `playerUnloaded`. Spieler, die beim Start von `di_core` online waren, zählen als geladen. |

Hinweise zu `GetOfflinePlayer`:

- Bei ESX liest es die Tabelle `users` über oxmysql und wartet auf das Ergebnis.
- `money` eines Offline-Spielers enthält nur Framework-Konten. Item-Konten (zum Beispiel `black` bei Qbox und QBCore) fehlen.
- Zu Standalone siehe [Standalone](./standalone.md#was-ohne-framework-funktioniert).

### Jobs

| Funktion | Rückgabe |
|----------|----------|
| `GetJob(src)` | `Job` oder `nil`. |
| `HasJob(src, jobs, minGrade?)` | `true`, wenn der Spieler einen der Jobs mit dem nötigen Rang hat. |
| `SetJob(src, name, grade, onDuty?)` | `true`, wenn der Job gesetzt wurde. Ohne `onDuty` gilt der Standardwert des Frameworks für den Dienst. Bei QBCore und ESX liefert ein Job oder Rang, den es nicht gibt, `false`. |
| `IsOnDuty(src)` | `true`, wenn der Job des Spielers im Dienst ist. |
| `SetDuty(src, onDuty)` | `true`, wenn der Dienst gesetzt wurde. |
| `GetJobs()` | Alle Jobs: `{ [name] = JobInfo }`. |
| `GetJobInfo(name)` | `JobInfo` oder `nil`. |
| `DoesJobExist(name, grade?)` | `true`, wenn es den Job gibt und er, falls `grade` angegeben ist, diesen Rang hat. |
| `GetPlayersByJob(jobs, onDutyOnly?)` | Liste der Server-IDs der Online-Spieler mit einem der Jobs. |
| `CountJob(jobs, onDutyOnly?)` | Anzahl der Online-Spieler mit einem der Jobs. |

### Gangs

Gangs gibt es bei Qbox und QBCore. Bei ESX und Standalone liefert `GetGang` `nil`, `SetGang` liefert `false` (mit einer Warnung in der Konsole) und `GetGangs` liefert eine leere Tabelle.

| Funktion | Rückgabe |
|----------|----------|
| `GetGang(src)` | `Gang` oder `nil`. |
| `HasGang(src, gangs, minGrade?)` | `true`, wenn der Spieler mit dem nötigen Rang in einer der Gangs ist. |
| `SetGang(src, name, grade)` | `true`, wenn die Gang gesetzt wurde. |
| `GetGangs()` | Alle Gangs: `{ [name] = JobInfo }`. |
| `GetGangInfo(name)` | Die Definition der Gang oder `nil`. |

### Geld

`account` ist ein Kontoname von `di_core` wie `'cash'`, `'bank'` oder `'black'` (siehe [Konten](./configuration.md#konten)). Der Standard ist `'cash'`. Beträge werden auf ganze Zahlen abgerundet.

| Funktion | Rückgabe |
|----------|----------|
| `GetMoney(src, account?)` | Der Kontostand als Zahl, `0`, wenn er unbekannt ist. |
| `GetAccounts(src)` | `{ cash = 0, bank = 0, black = 0, ... }` für jedes Konto in `Config.Accounts`. |
| `AddMoney(src, account, amount, reason?)` | `true`, wenn es geklappt hat. `amount` muss über `0` liegen. |
| `RemoveMoney(src, account, amount, reason?)` | `true`, wenn es geklappt hat. `false`, wenn der Spieler zu wenig hat: Dann wird nichts entfernt. |
| `SetMoney(src, account, amount, reason?)` | `true`, wenn es geklappt hat. `amount` muss `0` oder mehr sein. |

Bei einem Item-Konto lesen diese Funktionen das Item im Inventar, fügen es hinzu und entfernen es. `SetMoney` fügt die Differenz hinzu oder entfernt sie. Bei einem Item mit Wert (Schwarzgeld auf QBCore, siehe [Schwarzgeld auf QBCore](./configuration.md#schwarzgeld-auf-qbcore)) ist der Kontostand die Summe von `worth` über alle Beutel, `AddMoney` fügt einen Beutel hinzu, `RemoveMoney` nimmt Beutel und gibt das Wechselgeld als einen Beutel zurück, und `SetMoney` ersetzt alle Beutel durch einen Beutel mit dem neuen Betrag.

### Metadaten

| Funktion | Rückgabe |
|----------|----------|
| `GetMetadata(src, key?)` | Der Wert zu `key`, oder ohne `key` die ganze Metadaten-Tabelle. |
| `SetMetadata(src, key, value)` | `true`, wenn es geklappt hat. `key` muss ein String sein. |

- ESX akzeptiert Zahlen, Strings und Tabellen, keine Booleans. Der Wert `nil` löscht den Schlüssel.
- Standalone speichert Metadaten im KVP-Speicher von `di_core`. Siehe [Standalone](./standalone.md).

### Items

Item-Funktionen brauchen ein Inventar. Ohne Inventar liefern sie `0`, `false` oder eine leere Tabelle, und die Konsole schreibt einmal einen Hinweis.

| Funktion | Rückgabe |
|----------|----------|
| `GetItemCount(src, item, metadata?)` | Die Anzahl als Zahl. |
| `HasItem(src, item, count?, metadata?)` | `true`, wenn der Spieler mindestens `count` hat (Standard `1`). |
| `CanCarryItem(src, item, count?, metadata?)` | `true`, wenn der Spieler `count` weitere tragen kann (Standard `1`). |
| `AddItem(src, item, count, metadata?)` | `true`, wenn es geklappt hat. `count` muss über `0` liegen. |
| `RemoveItem(src, item, count, metadata?)` | `true`, wenn es geklappt hat. `false`, wenn der Spieler weniger hat: Dann wird nichts entfernt. |
| `GetInventory(src)` | Liste von `Item`. |
| `GetItems()` | Alle registrierten Items: `{ [name] = { name, label, weight } }`. |
| `GetItemData(item)` | `{ name, label, weight }` oder `nil`. |
| `GetItemLabel(item)` | Die Bezeichnung des Items, oder der Item-Name, wenn es keine hat. |
| `RegisterUsableItem(item, cb)` | `true`, wenn registriert. `cb(src, { name, metadata, slot })` läuft, wenn ein Spieler das Item benutzt. |

Items mit unterschiedlichen Metadaten bekommen immer eigene Stapel, bei jedem Inventar (das ESX-Standardinventar speichert keine Metadaten). `AddItem` legt nie etwas auf einen Stapel mit anderen Metadaten, auch ohne Metadaten nicht. Bei qb-inventory und qs-inventory wählt `di_core` den Slot: den Stapel mit denselben Metadaten, sonst einen freien Slot; gibt es keinen von beiden, antwortet `AddItem` mit `false`. `CanCarryItem` und `TrunkCanCarry` folgen derselben Slot-Regel: Mit Metadaten (oder für ein Item ohne Metadaten) antworten sie nur dann `true`, wenn es einen solchen Stapel oder einen freien Slot gibt und das Gewicht passt, also so wie `AddItem` und `TrunkAdd`. `RemoveItem` mit Metadaten nimmt nur von passenden Stapeln. Für das Hinzufügen in Kofferräume gilt dieselbe Slot-Regel; `TrunkRemove` nimmt keine Metadaten.

Wie `metadata` verglichen wird, hängt vom Inventar ab:

- **ox_inventory:** Items passen, wenn sie die angegebenen Metadaten enthalten (Teilmengen-Vergleich).
- **qs-inventory:** `AddItem`, `CanCarryItem` und `RemoveItem` nutzen Metadaten (Entfernen: eine Teilmengen-Prüfung auf `info` des Items). Zählen ignoriert sie. Kann qs-inventory das Inventar des Spielers nicht liefern, antworten `AddItem` und `CanCarryItem` mit `false`.
- **qb-inventory (QBCore):** Zählen und Entfernen treffen Items, die die angegebenen Metadaten enthalten (eine Teilmengen-Prüfung auf `info` des Items). `CanCarryItem` nutzt sie für die Slot-Regel oben.
- **ESX-Standardinventar:** Metadaten werden ignoriert. `AddItem` liefert `false` bei einem Item, das ESX nicht kennt oder das der Spieler nicht tragen kann.

`RegisterUsableItem` registriert das Item beim Framework (Qbox `CreateUseableItem`, QBCore `QBCore.Functions.CreateUseableItem`, `ESX.RegisterUsableItem`). Bei Standalone ruft es deinen Hook `registerUsableItem` auf, siehe [Standalone](./standalone.md#benutzbare-items).

### Item-Hub

`di_core` ist die Drehscheibe zwischen Scripts und Inventaren. Über diese Funktionen legt ein Script die Items an, die es braucht, nutzt seine Werkzeuge ab, arbeitet mit Kofferräumen und zeigt Item-Bilder, mit jedem Inventar.

```lua
ItemSpec = {
    label = 'Axe',
    weight = 1500,          -- Gramm
    description = 'Sharp',  -- optional
    stack = true,           -- optional, Standard true (false bei einem Werkzeug)
    close = true,           -- optional, Standard true: schließt das Inventar beim Benutzen
    image = 'axe.png',      -- optional, Dateiname, Standard name .. '.png'
    durability = true,      -- optional: ein Werkzeug mit Haltbarkeit 0 bis 100, neue starten bei 100
    usable = true,          -- optional, Standard false: true, wenn das Script eine Benutzung für das Item anlegt
    separate = { 'purity' },-- optional: Metadaten-Schlüssel, deren Werte nie zu einem Stapel verschmelzen
}
```

Item-Namen sind kleingeschrieben und haben höchstens 50 Zeichen. `usable` ist `true` oder `false`: Auf QBCore wird es zu `useable` von qb-core, das im qb-inventory-Fenster "Benutzen" anzeigt. `separate` ist eine Liste von Metadaten-Schlüsseln (Strings). Eine Spec, die gegen diese Regeln verstößt, wird mit einer Konsolenzeile übersprungen.

**Werte, die nie verschmelzen (`separate`).** `AddItem` hält Stapel mit anderen Metadaten schon getrennt. `separate` deckt auch das Verschieben durch den Spieler ab: Bei qb-inventory legt `di_core` einen `ItemMoved`-Hook an, der das Ziehen eines Stapels auf einen anderen Stapel desselben Items ablehnt, wenn einer der `separate`-Schlüssel abweicht (eine Charge mit 0 % auf einen Stapel mit 100 %). Er lehnt auch das Geben eines solchen Items an einen anderen Spieler ab, der irgendeinen Stapel dieses Items hat, der in einem dieser Schlüssel abweicht, weil qb-inventory das Geschenk auf einen davon legen würde; der Gebende bekommt einen kurzen Hinweis (Texte in `di_core/locales`), und ein Empfänger ohne dieses Item oder nur mit passenden Stapeln kann es immer nehmen, ebenso jeder bei einem Item, das nie stapelt (der Hook liest `unique` in der Item-Definition von qb, die `stack = false` bei Items setzt, die `di_core` anlegt, ebenso `durability = true` ohne Wert für `stack`; ein Item, das die `items.lua` des Servers schon definiert, behält sein eigenes `unique`). Teilen, Tauschen und Verschieben in einen freien Slot bleiben erlaubt, und andere Items behalten das Verhalten von qb-inventory. `di_core` behält die Schlüssel jedes Scripts, das sie angelegt hat, solange es läuft, und legt den Hook nach einem Neustart von qb-inventory wieder an. ox_inventory stapelt beim Verschieben nur auf gleiche Metadaten. **qs-inventory hat keinen solchen Hook:** Dort kann ein Spieler einen Wert, der in den Metadaten steht, von Hand verschmelzen. Ein Script, dessen Auszahlung von so einem Wert abhängt, nutzt bei qs-inventory eigene Item-Namen (Stufen).

| Funktion | Rückgabe |
|----------|----------|
| `RegisterItems(specs, resource)` | `{ added, existing, pending, missing }`, jeweils eine sortierte Liste von Item-Namen. `specs` ist `{ [name] = ItemSpec }`. Behält die `separate`-Schlüssel jedes Items (siehe oben). |
| `ItemEntries(specs, kind)` | Die Einträge aus `specs` als Text zum Einfügen, für `kind` `'ox'`, `'qb'`, `'qs'` oder `'esx'` (SQL-Zeilen). |
| `FindItemSlot(src, name)` | `{ slot, count, metadata }` des Slots, der genutzt wird, oder `nil`. Von mehreren der mit der höchsten Haltbarkeit, also zuerst einer über 0. |
| `ToolUsable(src, name)` | `true`, wenn der Spieler das Item hat und seine Haltbarkeit über 0 liegt oder nicht erfasst wird. |
| `WearTool(src, name, amount)` | `ok, left`. Senkt die Haltbarkeit des Slots, den `FindItemSlot` wählt, um `amount`, nie unter 0. |
| `Trunk(netId)` | Ein Handle für den Kofferraum des Fahrzeugs, oder `nil`. |
| `TrunkCount(handle, name)` | Die Anzahl im Kofferraum. `0` ohne Handle. |
| `TrunkCanCarry(handle, name, count?, metadata?)` | `true`, wenn der Kofferraum noch `count` (Standard `1`) mit diesen Metadaten aufnehmen kann. |
| `TrunkAdd(handle, name, count, metadata?)` | `true`, wenn es geklappt hat. |
| `TrunkRemove(handle, name, count)` | `true`, wenn es geklappt hat. `false`, wenn der Kofferraum weniger enthält: Dann wird nichts entfernt. |
| `GetItemImage(name)` | Das Bild des Items als `nui://`-Pfad, oder `nil`, wenn das Inventar keine Bilder hat. Auch auf dem Client. |

**RegisterItems.** Ein Name, den das Inventar schon kennt, landet in `existing` und wird nie geändert, bei jedem Inventar. Für die anderen Namen hängt es vom Inventar ab:

| Inventar | Ergebnis | Nutzbar |
|----------|----------|---------|
| di_inventory | `added` | sofort |
| qb-inventory (QBCore) | `added`: qb-core nimmt sie in `QBCore.Shared.Items` auf | sofort |
| ESX-Standardinventar, ox_inventory auf ESX | `pending`: ein `INSERT IGNORE` pro Item in die SQL-Tabelle `items`. Das Gewicht steht in der Einheit des Inventars, das die Tabelle liest: ganze kg, aufgerundet, mindestens 1, beim ESX-Standardinventar; Gramm bei ox_inventory, das die Zahl unverändert übernimmt. | nach dem nächsten Serverneustart |
| ox_inventory auf Qbox, QBCore und Standalone, qs-inventory | `missing` | sobald du sie einträgst |

Für Items in `missing` zeigt die Konsole einen Block zum Einfügen und die Datei, in die er gehört (`ox_inventory/data/items.lua` oder `qs-inventory/shared/items.lua`), jedes Item einmal pro Start des Scripts, auch wenn das Script in einem späteren Aufruf weitere Items anlegt. Mit `Config.Items.writeEsx = false` zeigt ESX die SQL-Zeilen, statt sie zu schreiben, siehe [Items](./configuration.md#items). `RegisterItems` antwortet sofort, auf ESX kommen die Items also als `pending` zurück; lehnt die Datenbank ein Insert danach ab, zeigt die Konsole eine Zeile, die das Item nennt und seinen Block zum selbst Eintragen enthält. Eine Konsolenzeile pro Fall sagt, was passiert ist:

```bash
[di_core] di_farming: items written to the ESX items table, usable after the next server restart: axe, log
```

Rufe es auf dem Server beim Start des Scripts auf, bevor die Items genutzt werden:

```lua
local result = DI.RegisterItems({
    log = { label = 'Log', weight = 2000 },
    axe = { label = 'Axe', weight = 1500, durability = true },
}, GetCurrentResourceName())
```

`di_core` merkt sich, was jedes Script angelegt hat, bis das Script stoppt. Startet di_inventory oder qb-core neu, sind die zur Laufzeit angelegten Items weg, und `di_core` legt sie erneut an. Startet di_inventory erst nach `di_core` (es sollte in der server.cfg vor `di_core` stehen), wechselt `di_core` zu ihm, legt die Items dort an und zeigt eine Zeile. Startet `di_core` selbst neu, vergisst es die angelegten Items, und der `ItemMoved`-Hook für `separate` ist weg; beides kommt zurück, sobald die Scripts `RegisterItems` wieder aufrufen. Starte nach einem Neustart von `di_core` also die Scripts neu, die es nutzen (oder den ganzen Server). di_farming, di_crafting, di_drugplants und di_methlab legen ihre Items außerdem von selbst wieder an und bauen ihre Targets im Spiel jedes Spielers neu auf, wenn sie noch laufen. Ein Script behält die `di_core`-Version, die es bei seinem eigenen Start gesehen hat; nach einem Update von einem älteren `di_core` auf 0.5.0 oder neuer startest du die Scripts also einmal neu.

**Werkzeuge.** Die Haltbarkeit ist `metadata.durability` bei di_inventory und ox_inventory, `info.quality` bei qb-inventory und qs-inventory. Ein Werkzeug ohne Wert gilt als neu (100). `WearTool` antwortet `false, nil`, wenn der Spieler kein solches Item hat. Das ESX-Standardinventar speichert keine Metadaten: Dort antwortet `WearTool` mit `true, nil` und schlägt nie fehl, und `ToolUsable` prüft nur, ob der Spieler das Item hat.

**Kofferräume.** `Trunk(netId)` nimmt die Netzwerk-ID des Fahrzeugs. Es wartet bis zu 5 Sekunden auf das Inventar (ox_inventory fragt eventuell erst das Spiel des Fahrzeugbesitzers; auf QBCore wartet `di_core` bis zu 2 Sekunden, bis das Spiel des Besitzers die Fahrzeugklasse eines Kofferraums nennt, den noch kein Spieler geöffnet hat), ruf es also in einem Thread auf. Es ist `nil`, wenn das Fahrzeug keinen Kofferraum hat oder das Inventar keinen Zugang bietet:

| Inventar | Kofferraum |
|----------|------------|
| di_inventory | sein Fahrzeug-Kofferraum |
| ox_inventory | das Inventar `trunk<plate>` |
| qb-inventory (QBCore) | der Stash `trunk-<plate>`. Ein Kofferraum, den seit dem Start noch kein Spieler geöffnet hat, bekommt die Größe, die qb-inventory seiner Fahrzeugklasse gibt, aus `Config.Vehicles.qbTrunks` (siehe [Fahrzeuge](./configuration.md#fahrzeuge)). Die Klasse kommt vom Spiel des Spielers, dem das Fahrzeug gehört. Ohne Besitzer, ohne Antwort innerhalb von 2 Sekunden oder bei einer Klasse ohne Kofferraum (Fahrräder, Dienst-, Militär- und Nutzfahrzeuge, Züge, auch wenn ein Spieler ihn geöffnet hat): `nil`. |
| qs-inventory, ESX-Standardinventar | keiner (`nil`) |

**Bilder.** `GetItemImage(name)` liefert den eigenen Pfad von di_inventory, das Bild von ox_inventory (`inventory:imagepath`, standardmäßig `nui://ox_inventory/web/images/<name>.png`), die Datei aus dem Feld `image` des qb-core-Items (`nui://qb-inventory/html/images/...`) oder das Bild von qs-inventory (`nui://qs-inventory/html/images/<name>.png`).

### Berechtigungen

| Funktion | Rückgabe |
|----------|----------|
| `IsAdmin(src)` | `true`, wenn der Spieler `Config.AdminAce` hat oder bei ESX eine Gruppe aus `Config.AdminGroups`. Siehe [Admins](./configuration.md#admins). |
| `HasPermission(src, ace)` | `true`, wenn das Ace für den Spieler erlaubt ist. |
| `GetGroup(src)` | Die ESX-Gruppe (`'user'`, `'admin'`, ...). `nil` bei Qbox, QBCore und Standalone. |

### Benachrichtigungen

| Funktion | Rückgabe |
|----------|----------|
| `Notify(src, message, kind?, duration?, title?)` | Nichts. Zeigt dem Spieler eine Benachrichtigung über `Config.UI.notify`. |

`kind` ist `'inform'` (Standard), `'success'`, `'error'` oder `'warning'`. `'info'` und `'warn'` werden auch akzeptiert. Jeder andere Wert wird zu `'inform'`. `duration` ist in Millisekunden.

`Notify` sendet das Client-Event `di_core:client:notify` mit den Argumenten `(message, kind, duration, title)`. Du kannst es aus jedem Server-Script auslösen:

```lua
TriggerClientEvent('di_core:client:notify', source, 'Saved', 'success', 5000, 'Garage')
```

## Client-Funktionen

### Info

| Funktion | Rückgabe |
|----------|----------|
| `GetActive()` | `{ framework, inventory, target, gangs, version }`. |
| `GetFramework()` | `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` oder `nil`. |
| `SupportsGangs()` | `true` bei Qbox und QBCore, sonst `false`. |
| `GetLocale()` | Der Sprachcode aus `Config.Locale`, `'en'`, wenn er nicht gesetzt ist. |

### Spieler

| Funktion | Rückgabe |
|----------|----------|
| `IsLoaded()` | `true`, wenn der Charakter des Spielers geladen ist. |
| `GetPlayerData()` | `Player` des lokalen Spielers, oder `nil`, bevor der Charakter geladen ist. `money` enthält die Framework-Konten aus `Config.Accounts`. |
| `GetRawPlayerData()` | Die `PlayerData` des Frameworks. |
| `GetIdentifier()` | Der Identifier oder `nil`. |
| `GetName()` | Der Name oder `nil`. |
| `GetCharInfo()` | Die Tabelle `charinfo` oder `nil`. |

### Jobs und Gangs

| Funktion | Rückgabe |
|----------|----------|
| `GetJob()` | `Job` oder `nil`. |
| `HasJob(jobs, minGrade?)` | `true`, wenn der Spieler einen der Jobs mit dem nötigen Rang hat. |
| `IsOnDuty()` | `true`, wenn der Job des Spielers im Dienst ist. |
| `GetGang()` | `Gang` oder `nil`. |
| `HasGang(gangs, minGrade?)` | `true`, wenn der Spieler mit dem nötigen Rang in einer der Gangs ist. |

### Geld und Metadaten

| Funktion | Rückgabe |
|----------|----------|
| `GetMoney(account?)` | Der Kontostand als Zahl. Standardkonto `'cash'`. Item-Konten werden aus dem Inventar gelesen. |
| `GetMetadata(key?)` | Der Wert zu `key`, oder ohne `key` die ganze Metadaten-Tabelle. |

Auf dem Client kennt `GetMoney` nur die Konten aus `Config.Accounts`. Andere Namen liefern `0`.

### Items

Diese Funktionen brauchen ein Inventar. Ohne Inventar schreiben sie einen Fehler in die Konsole und liefern `0`, `false`, eine leere Tabelle oder den Item-Namen.

| Funktion | Rückgabe |
|----------|----------|
| `GetItemCount(item, metadata?)` | Die Anzahl als Zahl. |
| `HasItem(item, count?, metadata?)` | `true`, wenn der Spieler mindestens `count` hat (Standard `1`). |
| `GetInventory()` | Liste von `Item`. |
| `GetItemLabel(item)` | Die Bezeichnung des Items, oder der Item-Name, wenn es keine hat. |
| `GetItemImage(name)` | Das Bild des Items als `nui://`-Pfad, oder `nil`, wenn das Inventar keine Bilder hat. Siehe [Item-Hub](#item-hub). |
| `OpenInventory()` | Öffnet das eigene Inventar des Spielers. `true`, wenn es aufging, `false` beim ESX-Standardinventar, das sich nur mit seiner eigenen Taste öffnet. |

### UI

Alle UI-Funktionen laufen über den Provider aus `Config.UI`, siehe [UI-Provider](./ui-providers.md).

| Funktion | Rückgabe |
|----------|----------|
| `Notify(message, kind?, duration?, title?)` | Nichts. Dieselben Werte für `kind` wie beim `Notify` auf dem Server. |
| `Progress(options)` | Wartet, bis der Balken endet. `true`, wenn abgeschlossen, `false`, wenn abgebrochen. `options` nutzen das progressBar-Format von ox_lib. |
| `CancelProgress()` | Nichts. Bricht den laufenden Fortschrittsbalken ab. |
| `IsProgressActive()` | `true`, solange ein Fortschrittsbalken läuft. |
| `ShowTextUI(text, options?)` | Nichts. Zeigt einen Hinweis wie `[E] Open`. `options` sind die textUI-Optionen von ox_lib. |
| `HideTextUI()` | Nichts. Blendet den Hinweis aus. Rufe es auf, wenn der Spieler weggeht. |

```lua
local done = DI.Progress({
    duration = 5000,
    label = 'Opening crate',
    canCancel = true,
    disable = { move = true, car = true, combat = true },
})
if done then
    -- abgeschlossen
end
```

### Target

Target-Funktionen brauchen `ox_target` oder `qb-target`. Ohne Target schreiben sie einen Fehler in die Konsole und liefern `nil`. Alles, was ein Script hinzufügt, wird entfernt, wenn dieses Script stoppt.

| Funktion | Rückgabe |
|----------|----------|
| `AddBoxZone(data)` | Die ID der Zone. `data`: `{ coords, size?, rotation?, debug?, options }`. |
| `AddSphereZone(data)` | Die ID der Zone. `data`: `{ coords, radius?, debug?, options }`. |
| `RemoveZone(id)` | Nichts. |
| `AddLocalEntity(entity, options)` | Die Liste der Optionsnamen. |
| `RemoveLocalEntity(entity, names?)` | Nichts. Ohne `names` werden alle Optionen der Entity entfernt. |
| `AddModel(models, options)` | Die Liste der Optionsnamen. |
| `RemoveModel(models, names?)` | Nichts. Ohne `names` werden alle Optionen der Modelle entfernt. |

Felder einer Zone:

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `coords` | | `vector3`, `vector4` oder `{ x, y, z }`. |
| `size` | `vec3(2.0, 2.0, 2.0)` | Größe der Box (nur Box-Zone). |
| `rotation` | `0.0` | Ausrichtung der Box (nur Box-Zone). |
| `radius` | `1.5` | Radius der Kugel (nur Kugel-Zone). |
| `debug` | | `true` zeichnet die Zone. |
| `options` | | Liste der Target-Optionen. |

Eine Target-Option:

```lua
{
    name = 'my_option',          -- optional, wird erzeugt, wenn er fehlt
    label = 'Open armory',
    icon = 'fa-solid fa-gun',    -- optional
    distance = 2.0,              -- optional
    job = 'police',              -- optional, jede Form des Job-Filters
    item = 'lockpick',           -- optional, benötigtes Item
    onSelect = function(ctx) end,                          -- ctx = { entity, coords, distance }
    canInteract = function(entity, distance, coords) return true end,   -- optional
}
```

Optionen ohne `name` bekommen einen (`di_core_option_<start>_<n>`, eindeutig für jeden Start von `di_core`). Übergib die zurückgegebenen Namen an `RemoveLocalEntity` oder `RemoveModel`, um einzelne Optionen zu entfernen.

> [!NOTE]
> qb-target nutzt eine Interaktionsdistanz pro Zone, Entity oder Modell. `di_core` nimmt die größte `distance` der Optionen, mindestens `2.0`. In `canInteract` ist `coords` bei qb-target `nil`, wenn es keine Entity gibt.

## Events

`di_core` löst seine Events als lokale Events aus. Höre mit `AddEventHandler` auf derselben Seite darauf, oder nutze die Helfer aus `import.lua`.

### Server-Events

| Event | Argumente |
|-------|-----------|
| `di_core:server:playerLoaded` | `src` |
| `di_core:server:playerUnloaded` | `src` |
| `di_core:server:jobUpdated` | `src, job` |
| `di_core:server:dutyChanged` | `src, onDuty` |
| `di_core:server:gangUpdated` | `src, gang` (Qbox und QBCore) |
| `di_core:server:moneyChanged` | `src, account, amount, action, reason` |
| `di_core:server:metadataChanged` | `src, key, value` |

`playerLoaded` wird einmal ausgelöst, bis der Spieler entladen wird. `playerUnloaded` wird auch ausgelöst, wenn ein Spieler den Server verlässt.

### Client-Events

| Event | Argumente |
|-------|-----------|
| `di_core:client:playerLoaded` | `data` (der lokale `Player`) |
| `di_core:client:playerUnloaded` | keine |
| `di_core:client:jobUpdated` | `job` |
| `di_core:client:dutyChanged` | `onDuty` |
| `di_core:client:gangUpdated` | `gang` (Qbox und QBCore) |
| `di_core:client:moneyChanged` | `account, amount, action` |
| `di_core:client:metadataChanged` | `key, value` |

Auf dem Client wartet `playerLoaded` bis zu 5 Sekunden, bis das Framework seine Spielerdaten gefüllt hat. `data` ist `nil`, wenn sie dann noch fehlen. Es wird pro Charakter einmal bis zum nächsten `playerUnloaded` ausgelöst, bei jedem Framework, auch wenn das Framework sein eigenes Lade-Event mehrmals sendet (QBCore tut das). Ein Charakterwechsel löst es wieder aus.

In `moneyChanged` ist `account` der Name von `di_core` (`'cash'`, nicht `'money'` von ESX) und `action` ist `'add'`, `'remove'` oder `'set'`. Bei `add` und `remove` ist `amount` die Änderung. Bei `set` ist `amount` der neue Kontostand.

### Event-Helfer

Mit `@di_core/import.lua` registrierst du Handler ohne Event-Namen. Jeder Helfer wählt das Server- oder Client-Event für die Seite, auf der du ihn aufrufst.

| Helfer | Server-Callback | Client-Callback |
|--------|-----------------|-----------------|
| `DI.OnPlayerLoaded(cb)` | `cb(src)` | `cb(data)` |
| `DI.OnPlayerUnloaded(cb)` | `cb(src)` | `cb()` |
| `DI.OnJobUpdated(cb)` | `cb(src, job)` | `cb(job)` |
| `DI.OnDutyChanged(cb)` | `cb(src, onDuty)` | `cb(onDuty)` |
| `DI.OnGangUpdated(cb)` | `cb(src, gang)` | `cb(gang)` |
| `DI.OnMoneyChanged(cb)` | `cb(src, account, amount, action, reason)` | `cb(account, amount, action)` |
| `DI.OnMetadataChanged(cb)` | `cb(src, key, value)` | `cb(key, value)` |

```lua
DI.OnJobUpdated(function(src, job)
    print(('%s is now %s (grade %d)'):format(GetPlayerName(src), job.name, job.grade))
end)
```

## Unterschiede zwischen den Frameworks

`di_core` gleicht die Frameworks an, wo es geht. Diese Unterschiede kommen von den Frameworks:

- **moneyChanged:** Bei Qbox und QBCore gibt `di_core` die Geld-Events des Frameworks weiter, auch `set`. Item-Konten (Schwarzgeld bei Qbox und QBCore) lösen es nur bei Änderungen über `di_core` aus. Auf dem ESX-Server wird `set` nur weitergegeben, wenn im selben Tick kein `add` oder `remove` für dasselbe Konto folgt. Auf dem ESX-Client vergleicht `di_core` den Kontostand vorher und nachher, das Event ist dort also immer `add` oder `remove`.
- **metadataChanged:** Auf dem ESX-Server werden nur Änderungen über `SetMetadata` gemeldet, weil ESX für Metadaten kein Server-Event auslöst. Auf dem ESX-Client wird jede Änderung gemeldet, die ESX sendet.
- **metadataChanged bei QBCore:** qb-core sendet die Metadaten als ganze Tabelle. `di_core` vergleicht sie mit der letzten und meldet jeden Schlüssel, der sich geändert hat.
- **Dienst bei QBCore:** Ändert sich nur der Dienst, wird `dutyChanged` ausgelöst und kein `jobUpdated`. `SetDuty` löst außerdem die eigenen Dienst-Events von QBCore aus, auf die qb-policejob und qb-ambulancejob hören.
- **Dienst bei ESX:** Ändert sich nur der Dienst, wird `dutyChanged` ausgelöst und auf dem Server kein `jobUpdated`. Auf dem Client löst das Job-Update von ESX zusätzlich `jobUpdated` aus. ESX-Versionen ohne Dienst-System zählen jeden Spieler als im Dienst.
- **Gangs:** Qbox und QBCore.
- **Standalone:** löst nur `playerLoaded` und `playerUnloaded` aus. Siehe [Standalone](./standalone.md#grenzen-von-standalone).

## Eigenes System hinzufügen

Jedes unterstützte Framework, Inventar, Target und UI-System ist ein Adapter-Ordner unter `bridge/<category>/<name>/`, zum Beispiel `bridge/inventory/ox_inventory/`. Der Ordner bleibt bearbeitbar, wenn `di_core` im Escrow liegt. So fügst du ein System hinzu, das `di_core` noch nicht unterstützt:

1. Kopiere den Ordner eines vorhandenen Adapters derselben Kategorie und benenne ihn um.
2. Rufe in der Kopie `DI.RegisterAdapter(category, name, { priority, detect, ... })` mit denselben Funktionen auf wie der kopierte Adapter. `detect` gibt zurück, ob das System auf diesem Server läuft. Unter den erkannten Adaptern gewinnt der mit der höchsten `priority`. Ein UI-Adapter füllt stattdessen `DI.UI.<name>`, wie die kopierte Datei zeigt.
3. Trage die neuen Dateien in der `fxmanifest.lua` von `di_core` neben den anderen Adaptern ein.

Ein Inventar-Adapter kann auch den Item-Hub bedienen, mit `registerItems`, `durabilityKey`, `findSlot`, `setMetadata`, `trunk`, `trunkCount`, `trunkCanCarry`, `trunkAdd`, `trunkRemove`, `imagePath`, `itemsRestart` (der Neustart welcher Resource ihre Laufzeit-Items verwirft) und auf dem Client `openInventory`. `bridge/inventory/di_inventory/` zeigt alle. Lass weg, was dein Inventar nicht kann: Die passende Funktion antwortet dann mit `nil` oder `false` oder führt die Items als `missing`.

Sonst ändert sich nichts. Soll dein Adapter statt des erkannten gelten, trage seinen Namen in der [config.lua](./configuration.md#systeme) ein.
