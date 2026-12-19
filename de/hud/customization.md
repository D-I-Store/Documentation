---
order: 2
---

# Anpassung

`client/open.lua` enthält einen Hook pro Wert, den das HUD von deinem Server liest, und `shared/weapons.lua` die Waffennamen. Beide bleiben bearbeitbar, wenn die Resource escrowed ist. Ändere einen Hook, wenn dein Server ein anderes System nutzt als die, die er von selbst liest.

## Hooks

| Hook | Rückgabe | Standard |
|------|----------|----------|
| `OpenClient.GetStatus()` | `hunger, thirst` von 0 bis 100, oder `nil` für einen Wert, den dein Server nicht hat | esx_status, dann die Metadaten des Spielers (Qbox) |
| `OpenClient.GetStress()` | der Stress von 0 bis 100, oder `nil`, wenn dein Server keinen hat | esx_status, dann die Metadaten `stress` des Spielers (Qbox) |
| `OpenClient.GetVoice()` | `{ talking, range }` | pma-voice |
| `OpenClient.GetFuel(vehicle)` | der Sprit von 0 bis 100 | der State Bag `fuel` (ox_fuel und andere), dann LegacyFuel, cdn-fuel, ps-fuel oder lj-fuel, dann der Wert des Spiels |
| `OpenClient.GetSeatbelt()` | `true` angeschnallt, `'harness'`, `false` nicht angeschnallt, oder `nil` ohne Gurte | die State Bags `harness` und `seatbelt` des Spielers (qbx_seatbelt) |
| `OpenClient.GetCruise(vehicle)` | `true`, solange der Tempomat die Geschwindigkeit hält | der State Bag `cruise` des Spielers, dann das Event von qbx_cruise |
| `OpenClient.GetNitro(vehicle)` | `{ level, active }`, oder `nil`, wenn das Fahrzeug kein Nitro hat | die State Bags `nitro` und `nitroFlames` des Fahrzeugs, dann das Event `hud:client:UpdateNitrous` |
| `OpenClient.LeftVehicle()` | nichts; wird aufgerufen, wenn der Spieler ein Fahrzeug verlässt | vergisst Tempomat und Nitro |
| `OpenClient.WeaponLabel(hash)` | der angezeigte Name, oder `nil` | `shared/weapons.lua`, dann das Label von ox_inventory |
| `OpenClient.HasMapItem()` | `true`, wenn der Spieler ein Item aus `Config.Map.items` dabeihat | `HasItem` von di_core |
| `OpenClient.IsHidden()` | `true` blendet das ganze HUD vorerst aus | Pausenmenü, ausgeblendeter Bildschirm, Spielerwechsel, Zwischensequenz |

### Hunger und Durst

Für eine Status-Resource mit eigenem Export:

```lua
function OpenClient.GetStatus()
    local status = exports.my_status:GetStatus()
    return status.food, status.water
end
```

Gib `nil` für einen Wert zurück, den du nicht hast: Sein Hexagon bleibt voll.

### Stress

Das HUD zeigt den Stress nur an. Für eine Stress-Resource mit eigenem Export:

```lua
function OpenClient.GetStress()
    return exports.my_stress:GetStress()     -- 0 bis 100, oder nil: das Hexagon bleibt ausgeblendet
end
```

### Voice

Für ein anderes Voice-System gibst du dieselbe Tabelle zurück:

```lua
function OpenClient.GetVoice()
    return {
        talking = NetworkIsPlayerTalking(PlayerId()),
        range = exports.my_voice:GetRange(),       -- 1, 2, 3: wie viele Reichweiten-Balken leuchten
    }
end
```

### Sprit

```lua
function OpenClient.GetFuel(vehicle)
    return exports.my_fuel:GetFuel(vehicle)
end
```

### Kontrollleuchten

Für deine eigene Gurt-, Tempomat- oder Nitro-Resource:

```lua
function OpenClient.GetSeatbelt()
    return exports.my_seatbelt:IsBuckled()     -- true, false, 'harness', oder nil, um die Leuchte auszublenden
end

function OpenClient.GetCruise(vehicle)
    return exports.my_cruise:IsActive()        -- true, solange er die Geschwindigkeit hält
end

function OpenClient.GetNitro(vehicle)
    local level = exports.my_nitro:GetLevel(vehicle)
    if not level then return nil end
    return { level = level, active = exports.my_nitro:IsBurning(vehicle) }
end
```

### Waffennamen

`shared/weapons.lua` ordnet jedem Spawn-Namen einer Waffe des Spiels den Namen zu, den das HUD zeigt. Deine eigenen Waffen trägst du genauso ein:

```lua
Weapons = {
    WEAPON_PISTOL = 'Pistol',
    WEAPON_MY_RIFLE = 'My Rifle',
}
```

Eine Waffe, die dort fehlt, zeigt das Label, das ox_inventory ihr gibt. Eine Waffe ganz ohne Namen zeigt nichts.

## Exports

Alle Exports des HUD sind Client-Exports, außer dem Kilometerzähler.

### Punktetafel

Eine Tafel mit zwei Teams, ihren Punkten und einem Timer oben in der Mitte, für Gangkriege, Paintball und andere Runden.

| Export | Rückgabe |
|--------|----------|
| `ShowScore(data)` | Nichts. Zeigt die Tafel oder ersetzt die, die gerade steht. |
| `UpdateScore(data)` | Nichts. Ändert Punkte und Zeit der Tafel, die gerade steht. Nur die übergebenen Felder ändern sich. |
| `HideScore()` | Nichts. Blendet die Tafel aus. |

```lua
exports.di_hud:ShowScore({
    left = { name = 'The Ballas', score = 0 },
    right = { name = 'The Families', score = 0, color = '#82DB59' },   -- color ist optional
    time = 900,                                                          -- Sekunden, zählt herunter; weglassen für keinen Timer
})

exports.di_hud:UpdateScore({ left = { score = 272 } })
exports.di_hud:HideScore()
```

In den letzten zehn Sekunden wird der Timer rot. Aus einem Server-Script schickst du dieselben Daten an einen Spieler oder an alle:

```lua
TriggerClientEvent('di_hud:client:score', -1, data)          -- zeigt die Tafel
TriggerClientEvent('di_hud:client:score', -1, data, true)    -- aktualisiert sie
TriggerClientEvent('di_hud:client:score', -1, false)         -- blendet sie aus
```

### Das HUD ausblenden

| Export | Rückgabe |
|--------|----------|
| `SetHidden(hidden)` | Nichts. `true` blendet das HUD aus, solange deine Resource den Bildschirm braucht, `false` zeigt es wieder. |
| `IsVisible()` | `true`, solange das HUD zu sehen ist. |

Jede Resource blendet nur für sich aus: Das HUD kommt zurück, wenn jede Resource, die es ausgeblendet hat, `SetHidden(false)` aufgerufen hat oder gestoppt ist.

```lua
exports.di_hud:SetHidden(true)    -- dein Menü öffnet sich
exports.di_hud:SetHidden(false)   -- dein Menü schließt sich
```

### Kilometerzähler

Server-Exports, in Kilometern:

| Export | Rückgabe |
|--------|----------|
| `GetOdometer(plate)` | Die gefahrene Strecke des Fahrzeugs mit diesem Kennzeichen. |
| `SetOdometer(plate, km)` | `true`, wenn sie gesetzt wurde. Für einen Händler, der Gebrauchtwagen verkauft, oder eine Werkstatt, die ihn zurücksetzt. |

```lua
local km = exports.di_hud:GetOdometer('ABC 123')
exports.di_hud:SetOdometer('ABC 123', 48250)
```

## Texte

`locales/en.lua` und `locales/de.lua` enthalten die Kompass-Buchstaben, die Einheiten für Geschwindigkeit und Höhe, die Beschriftung der Höhe und die Zeile, die `/hud` schreibt. Für deine eigene Sprache kopierst du `locales/en.lua`, benennst sie nach deinem Code und änderst `Locales.en` auf diesen Code.

## Die Seite

Das HUD ist einfaches HTML, CSS und JavaScript in `html/`, ohne Build-Schritt. Jede Größe in `html/style.css` ist ein Pixelwert eines 1080p-Bildschirms mal `--u`, eine Änderung passt also bei jeder Auflösung.
