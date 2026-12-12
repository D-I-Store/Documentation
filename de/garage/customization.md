---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, binde dein Schlüssel-, Tank- und Kilometer-Script an, ergänze eigene Regeln und ändere den Bildschirm selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `garages.lua` | Die eigene Garagenliste. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Garagen-Bildschirm. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel pro Aktion, Schlüssel, Tankinhalt, die Gebühr der Verwahrstelle und wie sie bezahlt wird, Kilometer, die Fahrzeugnotiz, ein Log, die Prüfung auf tote Spieler. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor sich der Bildschirm öffnet, Lesen und Anwenden des Fahrzeugzustands, Tankinhalt, der Name auf einer Karte, ein Callback pro ausgeparktem Fahrzeug, der Hinweis. |
| `html/`, `web/` | Der Garagen-Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Garagen-Bildschirm nimmt seine Texte aus derselben Datei. Die Fahrzeugkategorien auf den Karten sind die Texte `class_0` bis `class_22`.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUse(src, action, garage, vehicle)` | Vor jeder Aktion, nach jeder eingebauten Prüfung. `action` ist `'open'` (der Bildschirm, `vehicle` ist `nil`), `'park_in'` oder `'park_out'`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GiveKeys(src, entity, netId, vehicle)` | Ein Fahrzeug ist herausgekommen: Gib seine Schlüssel aus. Standard: qbx_vehiclekeys, qb-vehiclekeys (dessen Export `GiveKeys`) und auf ESX das Server-Event `esx_garage:giveKeys`. |
| `Open.GetFuel(entity, reported)` | Gibt den Füllstand (0 bis 100) zurück, der beim Einparken gespeichert wird. `reported` ist, was das Spiel des Spielers gelesen hat (`OpenClient.GetFuel`). Standard: der Füllstand von ox_fuel vom Server, sonst `reported`. |
| `Open.SetFuel(entity, level, vehicle)` | Stellt den gespeicherten Füllstand wieder her, wenn ein Fahrzeug herauskommt. Standard: ox_fuel auf dem Server. Jedes andere Tank-Script wird vom Spiel des Spielers geschrieben (`OpenClient.SetFuel`). |
| `Open.GetImpoundFee(src, vehicle, garage, fee)` | Gibt zurück, was die Verwahrstelle verlangt. `fee` ist, was `Config.Impound` daraus gemacht hat. Gib `0` für kostenlos zurück. |
| `Open.Charge(src, method, amount, reason)` | Nimmt die Gebühr der Verwahrstelle. `method` ist ein Eintrag aus `Config.Impound.payment`. Gib `true` zurück, wenn bezahlt wurde. |
| `Open.Refund(src, method, amount, reason)` | Gibt die Gebühr zurück, wenn das Fahrzeug nicht herausgebracht werden konnte. |
| `Open.GetMileage(vehicle)` | Gibt die Kilometer eines Fahrzeugs zurück. Die Kachel **Kilometer** erscheint nur, wenn das eine Zahl ist. Standard: `nil`. |
| `Open.GetNote(vehicle)` | Gibt den Text der Kachel **Fahrzeugnotiz** zurück (höchstens 60 Zeichen). Standard: der Name, den der Spieler dem Fahrzeug in esx_garage gegeben hat, oder die Notiz der eigenen Tabelle. |
| `Open.Log(src, action, data)` | Nach `'park_in'` und `'park_out'`, und für `'owed'`: eine Gebühr der Verwahrstelle, die nicht von selbst zurückgegeben werden konnte. Für deine Logs oder einen Discord-Webhook. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder kampfunfähig gilt. Die Garage bleibt dann zu. Trag hier die Prüfung deines Death-Scripts ein, wenn es eine eigene nutzt. |

### Die Tabellen der Garage und des Fahrzeugs

Die Hooks bekommen die Garage und das Fahrzeug als Tabellen:

| Feld | Inhalt |
|------|--------|
| `garage.id`, `garage.label` | Die ID und der Name der Garage. |
| `garage.kind` | `'public'`, `'job'`, `'gang'` oder `'impound'`. |
| `garage.vehicles` | `'car'`, `'boat'`, `'air'` oder `nil` (alles). |
| `garage.groups`, `garage.shared`, `garage.fee` | Wer sie öffnet, ob sie ein gemeinsamer Fuhrpark ist, ihre Gebühr als Verwahrstelle. |
| `vehicle.key` | Woran die Tabelle das Fahrzeug erkennt: seine ID auf Qbox, QBCore und in der eigenen Tabelle, sein Kennzeichen auf ESX. |
| `vehicle.id` | Die Fahrzeug-ID auf dem Bildschirm. `nil` auf ESX. |
| `vehicle.plate`, `vehicle.owner` | Das Kennzeichen und der Identifier des Besitzers. |
| `vehicle.model`, `vehicle.modelName` | Der Modell-Hash, und der Modellname, wo die Tabelle ihn hat (Qbox und QBCore). |
| `vehicle.class` | `'car'`, `'boat'`, `'air'` oder `nil` (unbekannt). |
| `vehicle.state`, `vehicle.garage` | `'in'`, `'out'` oder `'impound'`, und die Garage, in der es steht. |
| `vehicle.fuel` | Der gespeicherte Füllstand, 0 bis 100. |
| `vehicle.props` | Der gespeicherte Zustand (Tuning, Farben, Schäden) im Format deines Frameworks. |
| `vehicle.row` | Die Zeile der Fahrzeugtabelle, wie sie gelesen wurde, mit jeder Spalte. |

### Kilometer

Die Frameworks zählen nicht, wie weit ein Fahrzeug gefahren ist. Die Kachel bleibt also aus, bis ein Script von dir das tut. Gib dessen Wert in Kilometern zurück:

```lua
function Open.GetMileage(vehicle)
    return exports.my_mileage:Get(vehicle.plate)
end
```

Oder lies eine Spalte, die ein Script füllt. `vehicle.row` enthält die ganze Zeile der Tabelle:

```lua
function Open.GetMileage(vehicle)
    return tonumber(vehicle.row.mileage)
end
```

### Schlüssel

Trag dein eigenes Schlüssel-Script in `Open.GiveKeys` ein, wenn es keines der Standard-Scripts ist:

```lua
function Open.GiveKeys(src, entity, netId, vehicle)
    exports.my_keys:GiveKey(src, vehicle.plate)
end
```

### Eine zusätzliche Regel

Kein Ausparken, solange man gesucht wird, und die halbe Gebühr für die Polizei:

```lua
function Open.CanUse(src, action, garage, vehicle)
    if action == 'park_out' and Player(src).state.wanted then
        return false, 'Nicht, solange du gesucht wirst.'
    end
    return true
end

function Open.GetImpoundFee(src, vehicle, garage, fee)
    if DI.HasJob(src, 'police') then return math.floor(fee / 2) end
    return fee
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(garage)` | Bevor der Spieler den Bildschirm anfordert. Gib `false` zurück, um es zu blockieren, zum Beispiel in Handschellen. |
| `OpenClient.GetProperties(vehicle)` | Liest den Zustand eines Fahrzeugs beim Einparken. Standard: das eigene Format von ESX auf ESX, das eigene von QBCore (`QBCore.Functions.GetVehicleProperties`) auf QBCore, das von ox_lib überall sonst. |
| `OpenClient.SetProperties(vehicle, props)` | Stellt den gespeicherten Zustand wieder her, wo Garage das Fahrzeug selbst erzeugt hat: auf Standalone, auf QBCore (immer, wie es qb-garages macht, mit `QBCore.Functions.SetVehicleProperties`) und auf Qbox oder ESX, wenn das Framework das Fahrzeug nicht herausbringen konnte. Sonst wenden Qbox und ESX ihn selbst an. |
| `OpenClient.GetFuel(vehicle)` | Gibt den Füllstand (0 bis 100) eines Fahrzeugs beim Einparken zurück, aus deinem Tank-Script. Ohne eines die Liter des Spiels, in Prozent umgerechnet (über Gas Station, wenn es läuft). Die Einparken-Liste zeigt diesen aktuellen Stand ebenfalls. |
| `OpenClient.SetFuel(vehicle, level)` | Schreibt den gespeicherten Füllstand in ein Fahrzeug, das herausgekommen ist. |
| `OpenClient.DescribeVehicle(model, vehicle)` | Gibt den Namen und die Kategorie auf einer Karte zurück. Standard: der Name und die Fahrzeugklasse des Spiels. |
| `OpenClient.OnSpawned(vehicle, data)` | Ein Fahrzeug ist herausgekommen und existiert im Spiel des Spielers. `data` ist `{ plate, fuel, engineOn, warp }`. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | Der `[E]`-Hinweis. Standard: die Text-UI von di_core. |
| `OpenClient.Notify(message, kind)` | Eine Ablehnung, während der Bildschirm zu ist. Standard: die Benachrichtigung von di_core. |
| `OpenClient.OnOpen(garage)`, `OpenClient.OnClose()` | Der Bildschirm hat sich geöffnet oder geschlossen, zum Beispiel um solange dein HUD auszublenden. |

Beispiel: Namen und Kategorien aus deiner Qbox-Fahrzeugliste statt aus dem Spiel.

```lua
function OpenClient.DescribeVehicle(model, vehicle)
    local info = exports.qbx_core:GetVehiclesByHash(model)
    if info then return info.brand .. ' ' .. info.name, info.category end
    return vehicle.modelName or 'Fahrzeug', ''
end
```

Auf QBCore ist die Fahrzeugliste `QBCore.Shared.Vehicles`, nach Modellname:

```lua
function OpenClient.DescribeVehicle(model, vehicle)
    local info = vehicle.modelName and exports['qb-core']:GetShared('Vehicles', vehicle.modelName)
    if info then return info.brand .. ' ' .. info.name, info.category end
    return vehicle.modelName or 'Fahrzeug', ''
end
```

## Exports

```lua
-- Server: die Fahrzeuge eines Spielers mit ihrem Standort, für die Garagen-App eines Handys.
-- target = eine Server-ID oder ein Identifier (citizenid auf Qbox und QBCore, der ESX-Identifier).
local vehicles = exports.di_garage:GetVehicles(source)
-- { { plate, id, model, modelName, class, state, garage, garageLabel, fuel, note }, ... }
-- state = 'in' | 'out' | 'impound'. garage und garageLabel sind nil bei einem ausgeparkten Fahrzeug.

-- Server: jede Garage, { [id] = { id, label, kind, vehicles, shared, groups, fee, points } }.
local garages = exports.di_garage:GetGarages()

-- Server: wo Garage die Fahrzeuge hält: 'qbox' oder 'qbcore' (player_vehicles), 'esx' (owned_vehicles)
-- oder 'own' (die eigene Tabelle). Für Scripts, die ein Fahrzeug anmelden, etwa ein Fahrzeughändler.
local storage = exports.di_garage:GetStorage()

-- Server: ob ein Spieler den Garagen-Bildschirm offen hat.
exports.di_garage:IsGarageOpen(source)

-- Client: dasselbe für den eigenen Spieler, den Bildschirm schließen, eine Garage öffnen, an der der Spieler steht.
exports.di_garage:IsGarageOpen()
exports.di_garage:CloseGarage()
exports.di_garage:OpenGarage('pillbox')      -- oder ('pillbox', 2) für den zweiten Punkt der Garage
```

`OpenGarage` ist für deine eigene Interaktion gedacht, zum Beispiel ein Radialmenü. Der Server prüft Entfernung und Zugang trotzdem.

Mit der eigenen Tabelle (Standalone, oder `Config.Storage = 'own'`) verwalten diese Exports die Fahrzeuge. Auf Qbox, QBCore und ESX kommen Fahrzeuge aus deinem Autohaus, und sie geben `false` zurück:

```lua
-- Fügt ein Fahrzeug hinzu. Gibt seine ID zurück, oder false und 'exists', 'invalid' oder 'backend'.
local id = exports.di_garage:AddVehicle(identifier, {
    plate = 'DI 2026',
    model = 'sultan',          -- ein Name oder ein Hash
    type = 'automobile',       -- 'automobile', 'bike', 'boat', 'heli', 'plane', ...
    state = 'in',              -- 'out' (Standard), 'in' oder 'impound'
    garage = 'pillbox',        -- für state = 'in'
    fuel = 100,
    props = {},                -- Fahrzeugeigenschaften von ox_lib, optional
})

exports.di_garage:RemoveVehicle('DI 2026')
exports.di_garage:SetVehicleNote('DI 2026', 'Firmenwagen')   -- nil löscht die Notiz
exports.di_garage:ImpoundVehicle('DI 2026', 750)             -- Gebühr optional; entfernt es aus der Welt
exports.di_garage:ImpoundVehicle('DI 2026', 750, 'boat_impound')  -- nur diese Verwahrstelle gibt es zurück
exports.di_garage:SetVehicleProperties('DI 2026', props)     -- für eine Tuning-Werkstatt: der ganze Zustand im Format von ox_lib
```

Ohne die ID einer Verwahrstelle gibt jede Verwahrstelle das Fahrzeug zurück. `SetVehicleProperties` ist der Weg, auf dem eine Tuning-Werkstatt mit `Config.Park.tuning = 'stored'` speichert.

Ein Hook in `client/open.lua`, der einen Fehler wirft, wird in der Client-Konsole (F8) genannt und zählt als keine Antwort. Er blockiert die Garagen also nie.

## Der Bildschirm

Der Garagen-Bildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Farbe, Währung und Kopfzeile kommen aus der `config.lua`, die Texte aus `locales/`. Die meisten Änderungen brauchen also keinen neuen Build.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet den Bildschirm in einem normalen Browser mit Beispieldaten. Die Adresse steuert ihn, zum Beispiel `?tab=out&open=1&lang=de`, `?impound=1` oder `?many=1`. Die Schrift ist Barlow (SIL Open Font License) und liegt dem Bildschirm bei.
