---
order: 3
---

# Standalone

Läuft kein Qbox, QBCore oder ESX, arbeitet `di_core` im Standalone-Modus, nur mit FiveM-Natives. Diese Seite zeigt, was von allein funktioniert und wie du deine eigenen Geld-, Job- und Item-Systeme in `custom/server.lua` anbindest.

## Wann Standalone genutzt wird

`di_core` läuft im Standalone-Modus, wenn:

- `Config.Framework = 'auto'` gesetzt ist und keins von `qbx_core`, `qb-core` und `es_extended` läuft, oder
- `Config.Framework = 'standalone'` gesetzt ist.

Die Konsole meldet das beim Start:

```bash
[di_core] running standalone: no framework found (Qbox / QBCore / ESX). See custom/server.lua for money and jobs.
[di_core] v0.4.0 ready | framework: standalone | inventory: none
```

## Was ohne Framework funktioniert

| Funktion | Verhalten bei Standalone |
|----------|--------------------------|
| Identifier | Der FiveM-Identifier `license` des Spielers. |
| Name | Der FiveM-Name des Spielers. |
| Charakter-Infos | Leere Tabelle. Es gibt keine Vornamen, Nachnamen oder Geburtsdaten. |
| Metadaten | Pro Spieler im Key-Value-Speicher (KVP) von `di_core` abgelegt. Sie überstehen Neustarts. |
| Admins | Nur über Aces (`Config.AdminAce`). Es gibt keine Gruppen. |
| Gangs | Nicht unterstützt. `SupportsGangs()` ist `false`. |
| Items | Funktionieren, wenn eine Inventar-Ressource läuft (zum Beispiel `ox_inventory`). Ohne sie liefern Item-Funktionen nichts. |
| Geld, Jobs, benutzbare Items | Gibt es ohne Framework nicht. Binde dein eigenes System mit `DI.Standalone` an, siehe unten. |
| Offline-Spieler | `GetOfflinePlayer` liefert einen Offline-Spieler nur, wenn `di_core` Metadaten zu diesem Identifier gespeichert hat. Sein Geld ist immer `0`. |

Was du nicht anbindest, liefert nichts: kein Geld, keinen Job. Fragt ein Script zum ersten Mal danach, schreibt die Konsole einmal einen Hinweis, zum Beispiel:

```bash
[di_core] standalone: getMoney needs your own system in custom/server.lua (DI.Standalone.getMoney)
```

## Eigene Systeme anbinden

Öffne `custom/server.lua`. Die Datei bleibt bearbeitbar, wenn `di_core` im Escrow liegt, und wird nur genutzt, wenn `di_core` im Standalone-Modus läuft. Sie definiert die Tabelle `DI.Standalone`. Jede Funktion ist optional.

```lua
DI.Standalone = {
    getMoney = function(src, account)
        return exports.my_money:GetBalance(src, account)          -- eine Zahl
    end,

    addMoney = function(src, account, amount, reason)
        return exports.my_money:Add(src, account, amount)         -- true, wenn es geklappt hat
    end,

    removeMoney = function(src, account, amount, reason)
        return exports.my_money:Remove(src, account, amount)
    end,

    setMoney = function(src, account, amount, reason)
        return exports.my_money:Set(src, account, amount)
    end,

    -- Job eines Spielers oder nil: { name, label, grade, gradeName, gradeLabel, isBoss, onDuty }
    getJob = function(src)
        return { name = 'police', label = 'Police', grade = 0, isBoss = false, onDuty = true }
    end,

    setJob = function(src, name, grade, onDuty) return false end,
    setDuty = function(src, onDuty) return false end,
    getJobs = function() return {} end,

    -- Benutzbare Items: Rufe cb(src, { name = item }) auf, wenn ein Spieler das Item benutzt.
    registerUsableItem = function(item, cb)
        exports.my_inventory:OnUse(item, function(src) cb(src, { name = item }) end)
    end,
}
```

`exports.my_money` und `exports.my_inventory` sind Platzhalter. Ersetze sie durch die Exports deiner Ressourcen. Starte `di_core` neu, nachdem du die Datei geändert hast.

## Hook-Referenz

### Geld

Konten kommen mit den Namen von `di_core` an (`'cash'`, `'bank'`, `'black'` und jeder andere Name, den ein Script nutzt). `amount` ist immer eine ganze Zahl über `0` (`setMoney`: `0` oder mehr).

| Hook | Rückgabe | Genutzt von |
|------|----------|-------------|
| `getMoney(src, account)` | Der Kontostand als Zahl. | `GetMoney`, `GetAccounts`, `player.money`, `RemoveMoney` |
| `addMoney(src, account, amount, reason)` | `true`, wenn es geklappt hat. | `AddMoney` |
| `removeMoney(src, account, amount, reason)` | `true`, wenn es geklappt hat. | `RemoveMoney` |
| `setMoney(src, account, amount, reason)` | `true`, wenn es geklappt hat. | `SetMoney` |

> [!IMPORTANT]
> `RemoveMoney` prüft zuerst den Kontostand über `getMoney` und lehnt ab, wenn der Spieler zu wenig hat. Ohne `getMoney` ist jeder Kontostand `0`, also schlägt `RemoveMoney` immer fehl. Schreibe `getMoney` zusammen mit `removeMoney`.

Nur der exakte Wert `true` zählt als Erfolg. Jeder andere Rückgabewert ist ein Fehlschlag.

Soll ein Konto auf einem Standalone-Server ein Inventar-Item sein, ordne es in `Config.Accounts` mit dem Schlüssel `standalone` zu, zum Beispiel `black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money', standalone = { item = 'black_money' } }`. `di_core` nutzt für dieses Konto dann das Inventar statt deiner Geld-Hooks. Siehe [Konten](./configuration.md#konten).

### Jobs

| Hook | Rückgabe | Genutzt von |
|------|----------|-------------|
| `getJob(src)` | Der Job des Spielers oder `nil`. | `GetJob`, `HasJob`, `IsOnDuty`, `GetPlayers`, `GetPlayersByJob`, `CountJob`, `player.job` |
| `setJob(src, name, grade, onDuty)` | `true`, wenn es geklappt hat. `onDuty` kann `nil` sein. | `SetJob` |
| `setDuty(src, onDuty)` | `true`, wenn es geklappt hat. | `SetDuty` |
| `getJobs()` | Alle Jobs. | `GetJobs`, `GetJobInfo`, `DoesJobExist` |

`getJob` liefert eine Tabelle im Job-Format von `di_core`:

```lua
{ name = 'police', label = 'Police', grade = 0, gradeName = 'recruit', gradeLabel = 'Recruit', isBoss = false, onDuty = true }
```

`IsOnDuty` ist nur `true`, wenn `onDuty` genau `true` ist.

`getJobs` liefert eine Tabelle mit dem Job-Namen als Schlüssel, im selben Format wie `GetJobs()` bei den anderen Frameworks. `DoesJobExist(name, grade)` liest die Tabelle `grades`, gib also jedem Job eine:

```lua
getJobs = function()
    return {
        police = {
            name = 'police',
            label = 'Police',
            grades = {
                [0] = { grade = 0, name = 'recruit', label = 'Recruit', salary = 50, isBoss = false },
                [1] = { grade = 1, name = 'chief', label = 'Chief', salary = 150, isBoss = true },
            },
        },
    }
end,
```

### Benutzbare Items

| Hook | Genutzt von |
|------|-------------|
| `registerUsableItem(item, cb)` | `RegisterUsableItem` |

Ruft ein Script `RegisterUsableItem(item, cb)` auf, gibt `di_core` den Item-Namen und den Callback des Scripts an deinen Hook weiter. Rufe `cb(src, { name = item })` auf, wenn ein Spieler das Item benutzt. Du kannst `metadata` und `slot` in diese Tabelle schreiben, wenn dein Inventar sie kennt.

## Grenzen von Standalone

- **Client-Daten:** Auf dem Client enthalten die Spielerdaten bei Standalone nur den Identifier und den Namen. `GetJob()` und `GetGang()` liefern `nil`, `GetMoney()` liefert `0` für Framework-Konten (Item-Konten werden aus dem Inventar gelesen), und `GetMetadata()` liefert eine leere Tabelle. Deine Hooks laufen nur auf dem Server, lies Geld und Jobs also auf dem Server.
- **Events:** Standalone löst `playerLoaded` (wenn ein Spieler beitritt) und `playerUnloaded` (wenn ein Spieler geht) aus. Änderungen über deine Hooks oder über `SetMetadata` lösen keine Events `jobUpdated`, `dutyChanged`, `moneyChanged` oder `metadataChanged` aus.
- **Gangs:** nicht verfügbar. `GetGang` liefert `nil` und `SetGang` liefert `false`.
