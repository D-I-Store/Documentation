---
order: 1
---

# Dein Tank-System

Gas Station ersetzt nur das, was an der Zapfsäule passiert. Dein Tank-System behält den Rest: den Füllstand jedes Fahrzeugs, den Verbrauch, die Tankanzeige und seine Blips. Ein bezahlter Tankvorgang landet dort.

## Welches genutzt wird

`Config.FuelSystem = 'auto'` findet das laufende Tank-System, in dieser Reihenfolge:

| Tank-System | Wie getankt wird |
|-------------|------------------|
| `ox_fuel` | Der Server setzt den `fuel`-State des Fahrzeugs, wie ox_fuel selbst. Ein Fahrzeug, das noch niemand gefahren hat, hat keinen State: Der Server legt ihn an, mit dem Füllstand des Spiels plus der bezahlten Menge. |
| `qb-fuel` | über dessen `SetFuel`-Export (das Tank-System des QBCore-Rezepts) |
| `LegacyFuel` | über dessen `SetFuel`-Export |
| `cdn-fuel` | über dessen `SetFuel`-Export |
| `ps-fuel` | über dessen `SetFuel`-Export |
| `lj-fuel` | über dessen `SetFuel`-Export |
| `qs-fuelstations` | über dessen `SetFuel`-Export |
| `native` | Der Füllstand des Spiels, wenn kein Tank-Script läuft. Das Spiel führt ihn in Litern, bis zum `fPetrolTankVolume` im Handling des Fahrzeugs. Gas Station rechnet ihn in Prozent um und zurück. |

Die Serverkonsole nennt beim Start das genutzte System. Um eines zu erzwingen, trag seinen Namen ein, zum Beispiel `Config.FuelSystem = 'LegacyFuel'`. Ist diese Ressource nicht gestartet, warnt die Konsole beim Start in Rot:

```bash
[di_fuel] Config.FuelSystem is "LegacyFuel", but that resource is stopped. Fills cannot go into it until it runs: start it before di_fuel, or set Config.FuelSystem = 'auto'.
```

Schlägt der `SetFuel`-Export eines Tank-Scripts fehl, gilt der Tankvorgang als nicht getankt und der Spieler bekommt sein Geld zurück (siehe [Erstattungen](./configuration.md#erstattungen)). Die F8-Konsole des Spielers zeigt den Fehler.

## Alte Zapfsäulen-Interaktion abschalten

Beide Scripts reagieren auf dieselben Zapfsäulen. Schalte die Zapfsäulen-Interaktion des alten ab, sonst sehen Spieler an jeder Zapfsäule zwei Hinweise. Das Tank-System selbst läuft weiter.

### ox_fuel

Setze in `ox_fuel/config.lua`:

```lua
ox_target = true,
pumpModels = {},
```

ox_fuel bietet dann an den Zapfsäulen nichts mehr an, weder im Tastenmodus noch mit Target. Seine Blips (`showBlips`) und der Verbrauch bleiben.

> [!NOTE]
> ox_fuel verkauft und befüllt seinen Benzinkanister an den Zapfsäulen. Ohne die Zapfsäulen-Interaktion fällt auch das weg.

### qb-fuel

qb-fuel bietet an jeder Zapfsäule über qb-target seine Zapfpistole, sein Tankmenü und seinen Benzinkanister an. Solange du das nicht abschaltest, erscheinen seine Optionen neben denen von Gas Station. Leere in `qb-fuel/Config.lua` die Liste der Zapfsäulen:

```lua
Config.PumpModels = {}
```

qb-fuel bietet dann an den Zapfsäulen nichts mehr an. Seine Blips (`Config.GasStations`), der Verbrauch und das Betanken eines Fahrzeugs mit einem Benzinkanister in der Hand bleiben.

> [!NOTE]
> qb-fuel verkauft und befüllt seinen Benzinkanister an den Zapfsäulen. Mit leerer Liste der Zapfsäulen fällt auch das weg.

### LegacyFuel

Leere in `LegacyFuel/config.lua` die Liste der Zapfsäulen:

```lua
Config.PumpModels = {}
```

### cdn-fuel, ps-fuel, lj-fuel, qs-fuelstations

Diese öffnen ihre Zapfsäulen über eigene Zonen oder Menüs. Schalte ihre Zapfsäulen-Interaktion so ab, wie es ihre Dokumentation beschreibt. Ihr Füllstand und ihre Exports `GetFuel` / `SetFuel` funktionieren weiter. Mehr braucht Gas Station nicht.

## Ohne Tank-Script

Auf einem Server ohne Tank-Script (eine reine ESX-Legacy-Installation hat keines) nutzt Gas Station den Füllstand des Spiels (`native`) und zeigt eigene Blips an den Tankstellen aus `Config.Stations`. Das Spiel führt diesen Füllstand in Litern, bis zum Tankvolumen im Handling des Fahrzeugs (65 bei den meisten Autos). Ein neues Fahrzeug startet voll. GTA verbraucht von sich aus keinen Kraftstoff, deshalb läuft dann der eigene Verbrauch von Gas Station (siehe [Konfiguration](./configuration.md#verbrauch)).

### Dein Tank-Script ausbauen

Gas Station kann dein Tank-Script ganz ersetzen. Entferne dessen `ensure`-Zeile (oder verschiebe den Ordner aus `resources`) und starte den Server neu. Gas Station führt dann den Füllstand, lässt den eigenen Verbrauch laufen und zeigt die Blips.

Andere Scripts fragen ein Tank-Script oft über dessen Namen, zum Beispiel `exports['LegacyFuel']:GetFuel(vehicle)` in einem HUD oder `SetFuel` in einem Job, der ein Fahrzeug ausgibt. Gas Station beantwortet die Exports `GetFuel` und `SetFuel` der Scripts aus `Config.StandIn` (LegacyFuel, qb-fuel, cdn-fuel, ps-fuel, lj-fuel), wenn sie nicht laufen. Diese Scripts funktionieren also ohne Änderung. Ein Tank-Script, das läuft, antwortet immer selbst.

ox_fuel hat keine solchen Exports: Sein Füllstand ist ein State am Fahrzeug. Ein Script, das den Füllstand des Spiels direkt liest, braucht stattdessen eine Zeile, wie die beiden HUDs unten.

### HUDs, die den Füllstand des Spiels lesen

qbx_hud liest den Füllstand des Spiels direkt, ein volles Auto mit 65-Liter-Tank zeigt also 65. Ersetze in `getFuelLevel` in `qbx_hud/client/main.lua` die Zeile mit `GetVehicleFuelLevel` durch:

```lua
lastFuelCheck = math.floor(exports.di_fuel:GetFuel(vehicle))
```

esx_hud zeigt diesen Füllstand so an, als wäre er ein Prozentwert: Ein volles Auto mit 65-Liter-Tank zeigt 65 %, und Gas Station meldet einen vollen Tank. Damit die echte Prozentzahl erscheint, ändere `HUD:FuelExport` in `esx_hud/client/vehicle/fuel.lua` (der Teil ohne LegacyFuel) so:

```lua
function HUD:FuelExport()
    local vehicle = HUD.Data.Vehicle
    local level = GetVehicleFuelLevel(vehicle)
    local volume = GetVehicleHandlingFloat(vehicle, "CHandlingData", "fPetrolTankVolume")
    if volume and volume > 0 then level = level / volume * 100 end
    return ESX.Math.Round(level, 2)
end
```

## Was übernommen wird

- **Füllstände:** ja, sie bleiben in deinem Tank-System.
- **Verbrauch und Tankanzeige:** ja, beides behält dein Tank-System.
- **Blips:** ja, dein Tank-System behält seine eigenen.
- **Preise:** nein. Gas Station nutzt seine eigenen `Config.Prices`. Stell sie auf das ein, was deine Spieler gewohnt sind.
