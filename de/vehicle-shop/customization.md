---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, binde dein Schlüssel- und dein Tank-Script an, setze Preise pro Spieler, ergänze eigene Regeln und ändere den Bildschirm selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `shops.lua` | Die Händler. |
| `vehicles.lua` | Die eigene Fahrzeugliste. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Händler-Bildschirm. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel pro Aktion, der Preis pro Spieler, wie bezahlt wird, Schlüssel, Tankinhalt, deine eigene Fahrzeugtabelle, ein Log, die Tot-Prüfung. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel vor dem Öffnen, der Name eines Modells, das gezeigte Fahrzeug, Kennzeichen und Farbe anwenden, Tankinhalt, ein Callback pro übergebenem Fahrzeug, die Tastenanzeige, die Benachrichtigungen. |
| `html/`, `web/` | Der Händler-Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch sind dabei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes D.I-Store Script.

Eine Sprache hinzufügen:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Händler-Bildschirm nimmt seine Texte aus derselben Datei: `title`, `subtitle`, `color`, `buy` und `empty`.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUse(src, action, shop, offer)` | Vor jeder Aktion, nach jeder eingebauten Prüfung. `action` ist `'open'` (der Bildschirm, `offer` ist `nil`) oder `'buy'`. Gib `false` und eine Nachricht zurück, um abzulehnen. |
| `Open.GetPrice(src, shop, offer, price)` | Gibt zurück, was ein Fahrzeug diesen Spieler kostet. `price` ist der Preis der Liste. Der Bildschirm zeigt den zurückgegebenen Preis, und dieser Preis wird abgebucht. |
| `Open.Charge(src, method, amount, reason)` | Nimmt den Preis. `method` ist ein Eintrag aus `Config.Payment`. Gib `true` zurück, wenn bezahlt ist. |
| `Open.Refund(src, method, amount, reason)` | Gibt den Preis zurück, wenn das Fahrzeug nicht angemeldet werden konnte. |
| `Open.GiveKeys(src, entity, netId, vehicle)` | Ein Fahrzeug wurde übergeben: Gib seine Schlüssel aus. Standard: qbx_vehiclekeys und auf ESX das Server-Event `esx_garage:giveKeys`. |
| `Open.SetFuel(entity, level, vehicle)` | Füllt den Tank eines übergebenen Fahrzeugs. Standard: ox_fuel auf dem Server. Jedes andere Tank-Script schreibt das Spiel des Käufers (`OpenClient.SetFuel`). |
| `Open.StoreVehicle(src, vehicle)`, `Open.MoveToGarage(vehicle, garage)`, `Open.PlateTaken(plate)` | Nur mit `Config.Storage = 'custom'`, siehe [Deine eigene Fahrzeugtabelle](#deine-eigene-fahrzeugtabelle). |
| `Open.Log(src, action, data)` | Nach `'buy'` und für `'owed'`: ein Preis, der nicht von selbst zurückgegeben werden konnte. Für deine Logs oder einen Discord-Webhook. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Der Händler bleibt dann zu. Ergänze hier die Prüfung deines Death-Scripts, wenn es eine eigene hat. |

### Die Tabellen von Händler, Angebot und Fahrzeug

Die Hooks bekommen den Händler, das Angebot und das gekaufte Fahrzeug als Tabellen:

| Feld | Inhalt |
|------|--------|
| `shop.id`, `shop.label` | Die ID und der Name des Händlers. |
| `shop.position`, `shop.heading` | Wo der Händler steht. |
| `shop.groups`, `shop.payment`, `shop.garage` | Wer dort kauft, die Konten, die er annimmt, seine Garage. |
| `offer.model`, `offer.label` | Der Spawn-Name und der Name in der Liste. |
| `offer.name`, `offer.brand`, `offer.category` | Was die Fahrzeugliste darüber sagt. |
| `offer.price` | Der Preis der Liste, vor `Open.GetPrice`. |
| `vehicle.owner` | Der Identifier des Käufers: die citizenid auf Qbox, der ESX-Identifier. |
| `vehicle.plate`, `vehicle.model` | Das neue Kennzeichen und der Spawn-Name. |
| `vehicle.type`, `vehicle.class` | Der Fahrzeugtyp des Spiels und `'car'`, `'boat'` oder `'air'`. |
| `vehicle.state`, `vehicle.garage` | `'out'`, wenn es am Händler übergeben wird, `'in'`, wenn es in `vehicle.garage` wartet. |
| `vehicle.props` | `{ plate, color1, color2, fuelLevel, dirtLevel }`. |

### Ein Führerschein

```lua
function Open.CanUse(src, action, shop, offer)
    if action == 'buy' then
        local meta = DI.GetMetadata(src)
        if not (meta and meta.licences and meta.licences.driver) then
            return false, 'Du brauchst einen Führerschein.'
        end
    end
    return true
end
```

### Ein Rabatt

```lua
function Open.GetPrice(src, shop, offer, price)
    if DI.HasJob(src, 'cardealer') then return math.floor(price * 0.9) end
    return price
end
```

### Schlüssel

```lua
function Open.GiveKeys(src, entity, netId, vehicle)
    exports.my_keys:GiveKey(src, vehicle.plate)
end
```

### Ein Kauf-Log

```lua
function Open.Log(src, action, data)
    if action == 'buy' then
        print(('%s bought %s (%s) for %s'):format(GetPlayerName(src), data.offer.model, data.vehicle.plate, data.price))
    end
end
```

`data` ist bei `'buy'` `{ shop, offer, vehicle, price, method, netId }`. `netId` ist `nil`, wenn das Fahrzeug in die Garage ging. `data` ist bei `'owed'` `{ shop, offer, amount, method, reason }`.

### Deine eigene Fahrzeugtabelle

Mit `Config.Storage = 'custom'` schreibt Vehicle Shop selbst keine Tabelle. Drei Hooks übernehmen das:

```lua
function Open.StoreVehicle(src, vehicle)
    local id = MySQL.insert.await(
        'INSERT INTO my_vehicles (owner, plate, model, props, garage, stored) VALUES (?, ?, ?, ?, ?, ?)',
        { vehicle.owner, vehicle.plate, vehicle.model, json.encode(vehicle.props), vehicle.garage, vehicle.state == 'in' })
    return id ~= nil
end

function Open.MoveToGarage(vehicle, garage)
    MySQL.update.await('UPDATE my_vehicles SET stored = 1, garage = ? WHERE plate = ?', { garage, vehicle.plate })
end

function Open.PlateTaken(plate)
    return MySQL.scalar.await('SELECT 1 FROM my_vehicles WHERE plate = ?', { plate }) ~= nil
end
```

`Open.StoreVehicle` gibt `true` (oder die ID der neuen Zeile) zurück, wenn das Fahrzeug gespeichert ist. `false` gibt das Geld zurück. `Open.MoveToGarage` läuft, wenn ein als `'out'` gespeichertes Fahrzeug nicht übergeben werden konnte.

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(shop)` | Bevor sich der Bildschirm öffnet. Gib `false` zurück, um ihn zu lassen, zum Beispiel in Handschellen. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Ein offener Bildschirm schließt sich dann. |
| `OpenClient.DescribeModel(model, hash)` | Gibt den Namen eines Fahrzeugs zurück, dem deine Liste keinen gibt. Standard: der Name, den das Spiel dem Modell gibt. |
| `OpenClient.OnPreview(vehicle, model, colorIndex)` | Das gezeigte Fahrzeug wurde erstellt oder umlackiert, zum Beispiel um ein Livery zu setzen. |
| `OpenClient.SetProperties(vehicle, props)` | Schreibt das Kennzeichen und die Farbe auf ein gekauftes Fahrzeug, im Format deines Frameworks. |
| `OpenClient.SetFuel(vehicle, level)` | Füllt den Tank eines gekauften Fahrzeugs. Sucht nach di_fuel, LegacyFuel, cdn-fuel, ps-fuel, lj-fuel und qs-fuelstations. Ohne Tank-Script wird der Füllstand des Spiels gesetzt. |
| `OpenClient.OnDelivered(vehicle, data)` | Ein gekauftes Fahrzeug steht in der Welt. `data` ist `{ plate, fuel, engineOn, warp }`. Zum Beispiel, um einen Wegpunkt dorthin zu setzen. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Die Tastenanzeige "[E] Fahrzeughändler" im Tasten-Modus. Standard: die Text-UI von di_core. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Die Meldungen des Händlers. Standard: die Benachrichtigung von di_core. |
| `OpenClient.OnOpen(shop)`, `OpenClient.OnClose()` | Der Bildschirm hat sich geöffnet oder geschlossen, zum Beispiel um solange dein HUD auszublenden. |

## Exports

```lua
-- Server: jeder Händler, { [id] = { id, label, position, heading, preview, delivery, garage, groups } }.
local shops = exports.di_vehicleshop:GetShops()

-- Server: was ein Händler zum Listenpreis verkauft, sortiert wie auf dem Bildschirm.
-- { { model, label, brand, name, category, price, type }, ... }. Ohne ID die ganze Liste.
local offers = exports.di_vehicleshop:GetOffers('showroom')

-- Server: der Listenpreis eines Modells, nil, wenn es nicht verkauft wird.
local price = exports.di_vehicleshop:GetPrice('sultan')

-- Server: liest die Fahrzeugliste neu, nachdem du Preise geändert hast. Gibt zurück, wie viele Fahrzeuge sie enthält.
exports.di_vehicleshop:Reload()

-- Server: ob ein Spieler den Händler-Bildschirm offen hat.
exports.di_vehicleshop:IsShopOpen(source)

-- Client: dasselbe für den eigenen Spieler, den Bildschirm schließen, den Bildschirm eines Händlers öffnen.
exports.di_vehicleshop:IsShopOpen()
exports.di_vehicleshop:CloseShop()
exports.di_vehicleshop:OpenShop('showroom')   -- ohne ID: der Händler, an dem der Spieler steht
```

`OpenShop` ist für deine eigene Interaktion gedacht, zum Beispiel ein Radialmenü. Der Server prüft die Entfernung und den Zugang trotzdem.

`GiveVehicle` macht ein Fahrzeug zum Eigentum eines Spielers, ohne Händler und ohne Preis, für eine Belohnung, ein Startfahrzeug oder ein Admin-Tool. Das Fahrzeug wartet in einer Garage:

```lua
-- target = eine Server-ID oder ein Identifier (citizenid auf Qbox, der ESX-Identifier).
-- Gibt das Kennzeichen zurück, oder false und einen Grund ('invalid', 'exists', 'no_plate' oder was die Tabelle gemeldet hat).
local plate = exports.di_vehicleshop:GiveVehicle(source, 'sultan', {
    color = 27,              -- die Farbnummer des Spiels
    plate = 'DI 2026',       -- Standard: ein neues Kennzeichen nach Config.Plate
    garage = 'pillboxgarage',
    type = 'automobile',     -- Standard: der Typ aus der Fahrzeugliste, sonst 'automobile'
    fuel = 100,
})
```

## Der Bildschirm

Der Händler-Bildschirm ist eine Vue-3-Seite mit Tailwind CSS. Ihr Quellcode liegt in `web/`, die gebaute Seite in `html/`:

```bash
cd web
pnpm install
pnpm dev      # der Bildschirm in deinem Browser, mit Beispielfahrzeugen
pnpm build    # schreibt html/
```

`pnpm dev` liest die Texte aus `locales/`, der Browser zeigt also, was das Spiel zeigen wird. Die Zustände stehen in der Adresse: `?lang=de`, `?few=1`, `?empty=1`, `?accent=%230a84ff`, `?scale=1.3`, `?side=right`, `?still=1`. Die ganze Liste steht in `web/src/dev.ts`.

Das Panel liegt in `web/src/components/VehicleShop.vue`. Die Akzentfarbe kommt aus `Config.Look.accent`, die meisten Änderungen am Aussehen brauchen also keinen Build.
