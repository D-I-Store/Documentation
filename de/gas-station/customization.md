---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in Gas Station ein und ändere den Zapfsäulen-Bildschirm. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und im Zapfsäulen-Bildschirm. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel vor dem Tanken, wie das Geld genommen und zurückgegeben wird, ein Callback pro Tankvorgang und einer für offene Beträge. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel an der Zapfsäule, welches Fahrzeug betankt wird, der Hinweis, Benachrichtigungen, Callbacks beim Öffnen und Schließen. |
| `html/`, `web/` | Der Zapfsäulen-Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Zapfsäulen-Bildschirm nimmt seine Texte aus derselben Datei.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanRefuel(src, vehicle, netId)` | Wenn der Bildschirm öffnet und bevor ein Tankvorgang bezahlt wird, nach allen eingebauten Prüfungen. Gib `false` und eine Meldung zurück, um abzulehnen, zum Beispiel damit nur der Besitzer ein Auto betankt. |
| `Open.Charge(src, method, price, reason)` | Nimmt das Geld. `method` ist `'cash'` oder `'bank'`. Ändere ihn für eine andere Zahlungsart, etwa eine Firmenkarte. |
| `Open.Refund(src, method, price, reason)` | Gibt das Geld zurück, wenn der bezahlte Kraftstoff ganz oder teilweise nicht in den Tank ging. Gib `true` zurück, wenn es zurückgegeben wurde. Sonst wird das Geld als offen protokolliert. |
| `Open.OnRefuel(src, data)` | Nach einem Tankvorgang, für deine Logs. `data` enthält `fuel`, `litres`, `price`, `method`, `netId` und `plate`: die getankten Liter und den bezahlten Preis nach einer Erstattung. |
| `Open.OnOwed(data)` | Geld, das einem Spieler zusteht und nicht von selbst zurückgegeben wurde (siehe [Erstattungen](./configuration.md#erstattungen)), zum Beispiel für einen Discord-Webhook. `data` enthält `identifier`, `src`, `method`, `amount`, `fuel`, `litres`, `plate` und `reason`. |

Beispiel: Auf Qbox betankt nur der Besitzer ein Auto.

```lua
function Open.CanRefuel(src, vehicle, netId)
    local plate = GetVehicleNumberPlateText(vehicle)
    local owner = MySQL.scalar.await('SELECT citizenid FROM player_vehicles WHERE plate = ?', { plate })
    if owner and owner ~= DI.GetIdentifier(src) then
        return false, 'This is not your vehicle.'
    end
    return true
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanUsePump()` | Bevor die Zapfsäule irgendetwas tut. Gib `false` zurück, um sie zu sperren, zum Beispiel in Handschellen. |
| `OpenClient.FindVehicle(coords, range)` | Wählt das Fahrzeug, das betankt wird: im Standard das nächste. Gib `0` zurück für keines. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] Tanken` im Tastenmodus. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Meldungen wie „Stell dein Fahrzeug neben die Zapfsäule.“ |
| `OpenClient.ConsumptionFactor(vehicle)` | Ein zusätzlicher Faktor auf den eigenen Verbrauch des Fahrzeugs, das der Spieler fährt, zum Beispiel weniger für einen Job. `1.0` = wie eingestellt, `0` = verbraucht nichts. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Der Bildschirm wurde geöffnet oder geschlossen, zum Beispiel um solange dein HUD auszublenden. `OnClose` läuft auch, wenn di_fuel stoppt, während der Bildschirm offen ist. |

## Exports

```lua
-- Server: was ein Fahrzeug tankt und seine Tankgröße.
local fuel, tank = exports.di_fuel:GetVehicleFuel(vehicle)

-- Server: was ein Tankvorgang kostet.
local price = exports.di_fuel:GetPrice('petrol', 40)

-- Client: ob der Zapfsäulen-Bildschirm offen ist.
exports.di_fuel:IsPumpOpen()

-- Client: der Füllstand in Prozent des Tanks (0 bis 100), über das genutzte Tank-System.
-- Ohne Tank-Script rechnet dies die Liter des Spiels um, für ein HUD oder eine Garage.
local level = exports.di_fuel:GetFuel(vehicle)
exports.di_fuel:SetFuel(vehicle, 50)
```

Mit ox_fuel kann nur der Server einen Füllstand erhöhen. Setze den State dort, danach zieht `SetFuel` im Spiel des Spielers die Anzeige sofort nach:

```lua
-- Server
Entity(vehicle).state:set('fuel', 100, true)
```

## Der Zapfsäulen-Bildschirm

Der Bildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Preise, Zahlungsarten, Akzentfarbe, Größe, Bewegung, Tempo der Zapfsäule und Schnelltasten kommen aus der `config.lua`, die meisten Änderungen brauchen also keinen neuen Build.

Um den Bildschirm selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet den Bildschirm mit Beispieldaten in einem normalen Browser; oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand (laufende Zapfsäule, Bezahlen, voller Tank). Die Schrift ist Barlow (SIL Open Font License) und liegt dem Bildschirm bei.
