---
order: 2
---

# Konfiguration

Alle Einstellungen von Gas Station stehen in der `config.lua`. In welches Tank-System getankt wird, steht unter [Dein Tank-System](./fuel-systems.md).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und im Zapfsäulen-Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jeden Tankvorgang und jede fehlerhafte Anfrage in die Serverkonsole. Erstattungen und offene Beträge werden immer ausgegeben. |
| `Config.FuelSystem` | `'auto'` | Das Tank-System, in das getankt wird. |
| `Config.StandIn` | `{ 'LegacyFuel', 'qb-fuel', 'cdn-fuel', 'ps-fuel', 'lj-fuel' }` | Tank-Scripts, deren Exports `GetFuel` und `SetFuel` Gas Station beantwortet, wenn sie nicht laufen, siehe [Dein Tank-Script ausbauen](./fuel-systems.md#dein-tank-script-ausbauen). `{}` schaltet es ab. |

## Der Zapfsäulen-Bildschirm

```lua
Config.Look = {
    accent = '#09A4FC',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
    animate = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe der Schaltflächen **Betanken**, **Stoppen** und **Bezahlen**. |
| `currency` | Steht bei jedem Preis. |
| `numberLocale` | Zahlenformat: `'en-US'` zeigt `1.63`, `'de-DE'` zeigt `1,63`. |
| `scale` | Größe des Bildschirms. `1.0` ist das Design bei 1080p; mit der Auflösung wächst der Bildschirm von selbst. |
| `animate` | `false` zeigt und ändert den Bildschirm sofort, ohne Bewegung. |

## Preise und Bezahlung

```lua
Config.Prices = {
    petrol = 1.63,
    diesel = 1.53,
    electric = 0.23,
    kerosene = 1.73,
}

Config.Payment = { cash = true, bank = true }
```

Die Preise gelten pro Liter, bei Strom pro kWh. Ein Tankvorgang wird auf ganze Dollar aufgerundet. In `Config.Payment` blendet `false` eine Zahlungsart aus. Bleibt nur eine übrig, ist sie schon ausgewählt.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.CloseAfterPay` | `true` | Der Bildschirm schließt sich nach dem Bezahlen. Die Benachrichtigung zeigt weiterhin, was bezahlt wurde. |
| `Config.PumpSpeed` | `5.0` | Liter pro Sekunde, mit denen die Zapfsäule auf dem Bildschirm läuft. |
| `Config.OnlyRightFuel` | `true` | `true`: Nur der Kraftstoff, den das Fahrzeug tankt, ist wählbar, die anderen Kacheln sind ausgegraut. `false`: Jeder Kraftstoff ist wählbar, und der falsche wird beim Bezahlen abgelehnt. |
| `Config.Shortcuts` | `{ 25, 50, 100 }` | Die Schnelltasten, in Prozent dessen, was noch in den Tank passt. |

## Fahrzeuge

### Was ein Fahrzeug tankt

```lua
Config.Fuel = {
    diesel = { 'benson', 'biff', 'mule', 'pounder', 'phantom', ... },
    electric = { 'voltic', 'raiden', 'neon', 'tezeract', 'cyclone', ... },
}
```

Flugzeuge und Helikopter tanken Kerosin. Die Modelle in `diesel` und `electric` tanken diesen Kraftstoff, jedes andere Fahrzeug Benzin. Trag eigene Modelle in die Listen ein, auch Add-on-Fahrzeuge. Wer einen anderen Kraftstoff wählt, liest „Dein Fahrzeug tankt diesen Kraftstoff nicht.“

```lua
Config.NoFuel = { 'bmx', 'cruiser', 'fixter', 'scorcher', 'tribike', 'tribike2', 'tribike3' }
```

Fahrräder tanken nichts. Anhänger und Züge auch nicht.

### Tankgrößen

```lua
Config.Tanks = {
    automobile = 60,
    bike = 15,
    truck = 150,
    boat = 120,
    heli = 400,
    plane = 600,
    electric = 75,
}

Config.TankSizes = {
    ['adder'] = 70,
}
```

Liter (kWh) pro Fahrzeugtyp: `truck` gilt für die Diesel-Modelle, `electric` für die Elektro-Modelle. Ein Modell in `Config.TankSizes` nutzt seine eigene Größe. Diese Liste ist im Standard leer, der Eintrag oben ist ein Beispiel.

Gas Station rechnet mit dem Füllstand in Prozent des Tanks, wie die Tank-Scripts. Der Füllstand des Spiels (`native`) ist in Litern, bis zum `fPetrolTankVolume` im Handling des Fahrzeugs (65 bei den meisten Autos), und Gas Station rechnet ihn um. Die Tankgröße oben macht aus den Prozent Liter für den Bildschirm und den Preis.

## Verbrauch

Ohne Tank-Script verbraucht Gas Station selbst Kraftstoff, während ein Fahrzeug gefahren wird. Ein Tank-Script (ox_fuel, LegacyFuel und die anderen) behält seinen eigenen Verbrauch, deshalb läuft dies mit `enabled = 'auto'` nur auf dem Füllstand des Spiels (`native`).

| Schlüssel | Standard | Was er tut |
|-----------|----------|------------|
| `enabled` | `'auto'` | `'auto'`: nur ohne Tank-Script. `true`: immer, auch über dein Tank-Script (siehe unten). `false`: nie. |
| `perMinute` | `5.0` | Prozent des Tanks pro Minute bei Höchstdrehzahl. `5.0` leert einen vollen Tank in 20 Minuten Vollgas. |
| `idle` | `0.1` | Der Anteil davon im Leerlauf, von `0` (Leerlauf verbraucht nichts) bis `1`. Dazwischen steigt er mit der Drehzahl. |
| `interval` | `1000` | Millisekunden zwischen zwei Schritten. |
| `engineOffWhenEmpty` | `true` | Ein leerer Tank stellt den Motor ab, bis das Fahrzeug getankt wird. |
| `classes` | siehe `config.lua` | Ein Faktor pro Fahrzeugklasse (`GetVehicleClass`, 0 bis 22), zum Beispiel `1.5` für Supersportwagen und `0.6` für Motorräder. `0` = die Klasse verbraucht nichts. |
| `models` | `{}` | Ein Faktor pro Modell, der den Klassenfaktor ersetzt, zum Beispiel `['adder'] = 2.0`. `0` = das Modell verbraucht nichts. |

```lua
Config.Consumption = {
    enabled = 'auto',
    perMinute = 5.0,
    idle = 0.1,
    models = {
        ['adder'] = 2.0,   -- verbraucht doppelt so viel wie seine Klasse
        ['police'] = 0.0,  -- Polizeiautos laufen nie leer
    },
}
```

Er funktioniert auf Qbox, QBCore, ESX und standalone gleich. Um ihn auch mit einem Tank-Script zu nutzen, damit die Klassen und Modelle oben auch auf deinem Server gelten, setze `enabled = true` und schalte den eigenen Verbrauch des Tank-Scripts ab, sonst verbrauchen Fahrzeuge doppelt. Bei ox_fuel ist das `globalFuelConsumptionRate = 0.0` in seiner `config.lua`. Der Füllstand geht dann über das Tank-Script, sein HUD und andere Scripts lesen ihn also weiter.

Nur das Spiel des Fahrers zählt, und nur bei laufendem Motor. Der Füllstand reist mit dem Fahrzeug, der nächste Fahrer startet also beim selben Stand. Für eigene Regeln, etwa weniger Verbrauch für einen Job, nutze `OpenClient.ConsumptionFactor` (siehe [Anpassung](./customization.md#client-hooks)).

## Zapfsäulen

```lua
Config.Pumps = {
    models = { 'prop_gas_pump_1a', 'prop_gas_pump_1b', ... },
    range = 2.5,
    vehicleRange = 5.0,
}
```

Eine Zapfsäule mit einem dieser Modelle funktioniert nur an einer Tankstelle aus [`Config.Stations`](#tankstellen). `range` legt fest, wie nah der Spieler an der Zapfsäule stehen muss, `vehicleRange`, wie nah das Fahrzeug am Spieler stehen muss. Betankt wird das nächste Fahrzeug in dieser Reichweite.

## Regeln

```lua
Config.Rules = {
    engineOff = true,
    driverSeatEmpty = true,
    unlocked = false,
}
```

Der Motor muss aus und der Fahrersitz leer sein. Mit `unlocked = true` muss das Fahrzeug außerdem aufgeschlossen sein. Der Server prüft das beim Öffnen des Bildschirms und noch einmal, bevor er das Geld nimmt.

## Tankstellen

```lua
Config.Stations = {
    vec3(-70.21, -1761.79, 29.53),
    vec3(176.63, -1562.03, 29.26),
    -- die 27 Tankstellen der Karte
}
```

Nur eine Zapfsäule innerhalb von `Config.Security.stationRadius` (40 Meter) um einen dieser Punkte zeigt den Hinweis, und der Server akzeptiert keine anderen. Eine Zapfsäule, die der Server ablehnt, antwortet „Diese Zapfsäule ist außer Betrieb.“ (`not_station`). Für eigene Tankstellen, zum Beispiel aus einem MLO, trägst du hier deren Mitte ein. Sonst zeigen ihre Zapfsäulen keinen Hinweis.

### Flugplätze und Häfen

Keine der 27 Tankstellen der Karte liegt an einem Flugplatz oder Hafen. Flugzeuge, Helikopter und Boote lassen sich deshalb ohne Anpassung nicht betanken. So fügst du eine Tankstelle für sie hinzu:

1. Stell dort eine Zapfsäule auf: ein Prop aus `Config.Pumps.models` in deiner Karte (ein YMAP oder ein MLO), oder trag das Modell deines eigenen Zapfsäulen-Props in diese Liste ein.
2. Trag die Mitte der Tankstelle in `Config.Stations` ein, höchstens 40 Meter von ihren Zapfsäulen entfernt. Nimm die Koordinaten im Spiel, zum Beispiel mit dem Koordinaten-Befehl deines Frameworks.
3. Prüfe die Abstände. Der Spieler steht außerhalb des Fahrzeugs, innerhalb von `range` (2,5 Meter) um die Zapfsäule. Das Fahrzeug steht innerhalb von `vehicleRange` (5 Meter) um den Spieler, gemessen bis zur Fahrzeugmitte. Bei einem Flugzeug oder einem großen Boot liegt die Mitte weit von der Stelle entfernt, an der der Spieler stehen kann. Stell die Zapfsäule so auf, dass der Spieler nah an der Mitte steht (zum Beispiel unter der Tragfläche eines Flugzeugs), oder erhöhe `vehicleRange`. Der Wert gilt dann an jeder Zapfsäule.

```lua
Config.Stations = {
    -- die 27 Tankstellen der Karte, dann deine eigenen:
    vec3(x, y, z), -- dein Flugplatz: die Mitte seiner Zapfsäulen
}
```

Flugzeuge und Helikopter tanken Kerosin, Boote Benzin (siehe [Was ein Fahrzeug tankt](#was-ein-fahrzeug-tankt)). Ein großer Tank braucht eine Weile: 600 Liter dauern bei `Config.PumpSpeed = 5.0` 2 Minuten, und der Server wartet so lange (siehe [Sicherheit](#sicherheit)). Mit `Config.Blips.enabled = 'auto'` und ohne Tank-Script bekommt deine neue Tankstelle auch einen Blip.

## Blips

```lua
Config.Blips = {
    enabled = 'auto',
    sprite = 361, color = 47, scale = 0.7,
}
```

`'auto'` zeigt nur dann einen Blip an jedem Eintrag von `Config.Stations`, wenn kein Tank-Script läuft, denn dein Tank-System behält seine eigenen. `true` zeigt sie immer, `false` nie.

## Interaktion

Die Optionen von `Config.Interaction`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `method` | `'key'` | `'key'` (Taste an der Zapfsäule drücken) oder `'target'` (ox_target oder qb-target über di_core). |
| `key` | `38` | Control-ID der Taste, `38` ist `E`. |
| `keyLabel` | `'E'` | Name der Taste im Hinweis. |
| `targetIcon` | `'fa-solid fa-gas-pump'` | Icon der Target-Option. |

In beiden Modi bieten nur Zapfsäulen einer Tankstelle aus `Config.Stations` die Interaktion an. Ein Neustart von di_core entfernt jede Target-Option, die es hinzugefügt hat. Gas Station fügt seine Zapfsäulen-Option von selbst wieder hinzu.

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 2.0,
    stationRadius = 40.0,
    maxLitres = 1000,
    refundLimit = 0,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Der Client nennt nur die Zapfsäule, das Fahrzeug, die Liter und den Kraftstoff. Den Rest erledigt der Server:

- Er ermittelt Kraftstoff und Tankgröße des Fahrzeugs aus dem Modell und lehnt einen anderen Kraftstoff ab.
- Er berechnet den Preis aus `Config.Prices`, nicht aus dem Bildschirm, und nimmt das Geld, bevor getankt wird.
- Er prüft noch einmal, dass der Spieler an der Zapfsäule steht, das Fahrzeug neben ihm (`range` und `vehicleRange`, jeweils plus `rangeTolerance`), der Motor aus ist und niemand am Steuer sitzt. Die Zapfsäule selbst muss innerhalb von `stationRadius` um eine Tankstelle aus `Config.Stations` stehen.
- Die bezahlte Menge kommt zu dem dazu, was in diesem Moment im Tank ist. Bei ox_fuel setzt der Server sie selbst. Bei jedem anderen System tankt das Spiel des Spielers und meldet, wie viel in den Tank ging.
- Was nicht in den Tank ging, wird erstattet: „Nicht alles hat in deinen Tank gepasst. Du hast $3 zurückbekommen.“, wenn der Tank voller war, als der Bildschirm zeigte, und „Der Sprit konnte nicht getankt werden. Du hast $66 zurückbekommen.“, wenn das Tank-System fehlschlug oder das Spiel nicht innerhalb von 8 Sekunden antwortete. Siehe [Erstattungen](#erstattungen).
- Der Füllstand auf dem Bildschirm steigt nur um das, was wirklich getankt wurde. Bis das Spiel geantwortet hat, nimmt der Bildschirm keinen neuen Tankvorgang an („Bitte warte einen Moment.“).
- Ein Tankvorgang muss in den Tank passen und eine ganze Zahl Liter bis `maxLitres` sein.
- Eine Anfrage zur selben Zeit. `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde. Fehlerhafte Anfragen über `invalidLimit` innerhalb von `invalidWindow` Sekunden werden so lange ignoriert.
- Ein offener Zapfsäulen-Bildschirm läuft ab: nach 2 Minuten plus der Zeit, die der ganze Tank des Fahrzeugs bei `Config.PumpSpeed` braucht (12 Sekunden für ein Auto mit 60 Litern, 2 Minuten für ein Flugzeug mit 600 Litern bei `5.0`). Jede Zahlung startet diese Zeit neu. Eine Zahlung nach Ablauf wird abgelehnt mit „Die Zapfsäule hat zu lange gewartet. Bitte fang von vorn an.“ (`expired`): Drücke an der Zapfsäule erneut `E`.

Der Server kennt die Props der Karte nicht, deshalb kommt die Position einer Zapfsäule aus dem Spiel des Spielers. Der Server bindet den Spieler an diese Position und an die Tankstellen. Bei einem anderen Tank-System als ox_fuel kommt auch der aktuelle Füllstand aus dem Spiel. Er entscheidet nur, wie viel noch passt, nie, wie viel getankt wird.

### Erstattungen

Bei jedem Tank-System außer ox_fuel meldet das Spiel des Spielers, ob getankt wurde. Ein manipuliertes Spiel kann tanken, das Gegenteil melden und das Geld zurückbekommen. Der Server kann das nicht erkennen, deshalb führt er Buch:

- Jede automatische Erstattung steht in der Serverkonsole, mit dem Identifier des Charakters, den Litern und dem Betrag, und wird pro Charakter gezählt, seit di_fuel gestartet ist:

```bash
[di_fuel] refund: Alex (12, ABC12345) gets 66 back on "bank" for 40 l petrol (the game says it did not go in, refund 1 of this character)
```

- `refundLimit` begrenzt diese Erstattungen pro Charakter, bis di_fuel neu startet. Darüber wird eine Erstattung nicht ausgezahlt, sondern als offen protokolliert, und der Spieler liest „Ein Teammitglied prüft deine Erstattung von $66.“ (`refund_owed`). Der Standard `0` bedeutet: kein Limit.

Bei ox_fuel tankt der Server selbst, deshalb werden dessen Erstattungen nicht gezählt.

Geld bleibt außerdem offen und wird nie von selbst ausgezahlt, wenn der Charakter, der bezahlt hat, bei der Antwort schon weg ist (Charakter gewechselt oder Server verlassen), wenn di_fuel stoppt, bevor das Spiel geantwortet hat, oder wenn `Open.Refund` fehlschlägt:

```bash
[di_fuel] OWED: Alex (12, ABC12345) is owed 66 on "bank" for 40 l petrol (not confirmed before the character left). Check it and give it back by hand.
```

So ein Tankvorgang kann trotzdem im Tank gelandet sein. Prüfe das Fahrzeug und gib das Geld dann von Hand zurück. Der Hook `Open.OnOwed` bekommt jeden dieser Fälle, zum Beispiel für einen Discord-Webhook (siehe [Anpassung](./customization.md#server-hooks)).
