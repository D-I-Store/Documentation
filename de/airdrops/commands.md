---
order: 5
---

# Befehle

Airdrops hat zwei Admin-Befehle: Einer spawnt einen Drop, einer entfernt alle Drops. Diese Seite behandelt auch automatische Drops per Timer.

## Berechtigungen

Beide Befehle funktionieren für:

- Spieler mit dem Ace aus `Config.Commands.ace` (Standard `command.airdrop`),
- di_core-Admins (`Config.AdminAce` und `Config.AdminGroups` in di_core),
- die Serverkonsole.

Um einer Gruppe die Befehle zu geben, ohne sie zum di_core-Admin zu machen, trage das Ace in deiner `server.cfg` ein:

```bash
add_ace group.mod command.airdrop allow
```

Alle anderen sehen `Dafür hast du keine Rechte.`

## /airdrop

Spawnt einen Drop.

```bash
/airdrop [crate type] [delay] [x y z]
```

| Argument | Standard | Bedeutung |
|----------|----------|-----------|
| `crate type` | `default` | Ein Kisten-Typ aus `Config.Crates`. |
| `delay` | `0` | Sekunden, bevor der Helikopter startet, von `0` bis `600`. |
| `x y z` | deine Position | Zielkoordinaten. Ohne sie fällt die Kiste zu deinen Füßen. |

Der Helikopter kommt aus einer zufälligen Richtung, fliegt über das Ziel und wirft die Kiste dort ab.

Beispiele:

```bash
/airdrop
/airdrop military
/airdrop military 60
/airdrop default 0 1691.1 3271.6 41.0
```

Bei Erfolg siehst du `Airdrop "military" gestartet.` Ein unbekannter Kisten-Typ ergibt `Unbekannter Kisten-Typ: <type>`. Existieren schon `Config.MaxActive` Drops, siehst du `Es sind schon zu viele Airdrops aktiv.`

### Aus der Serverkonsole

Die Konsole hat keine Position und braucht deshalb immer die volle Form mit Typ, Verzögerung und Koordinaten:

```bash
airdrop default 0 1691.1 3271.6 41.0
```

## /clearairdrops

Entfernt jeden Drop, egal ob sein Helikopter noch unterwegs ist, er fällt, gelandet ist oder noch auf seine Verzögerung wartet. Laufendes Plündern wird abgebrochen.

```bash
/clearairdrops
```

Du siehst `2 Airdrop(s) entfernt.` mit der Anzahl der entfernten Drops.

## Befehlsnamen

`Config.Commands` legt die Namen fest:

```lua
Config.Commands = {
    spawn = 'airdrop',        -- /airdrop
    clear = 'clearairdrops',  -- /clearairdrops
    ace = 'command.airdrop',
}
```

Setze `spawn` oder `clear` auf `false`, um diesen Befehl nicht zu registrieren.

## Automatische Drops

`Config.AutoSpawn` wirft zu zufälligen Zeiten Kisten an den Orten ab, die du einträgst.

```lua
Config.AutoSpawn = {
    enabled = false,
    interval = { min = 30, max = 45 },
    hours = nil,
    minPlayers = 1,
    requireJobs = nil,
    delay = 0,
    crates = { default = 80, military = 20 },
    locations = {
        vec3(1691.1, 3271.6, 41.0),     -- Flugplatz Sandy Shores
        vec3(-1083.3, 4925.3, 215.0),   -- Hügel von North Chumash
        vec3(2349.7, 4882.9, 42.0),     -- Felder von Grapeseed
        vec3(-118.8, 6376.4, 31.4),     -- Paleto Bay
        vec3(1384.3, -2071.0, 52.0),    -- El Burro Heights
    },
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `enabled` | `false` | Schaltet automatische Drops ein. |
| `interval` | `{ min = 30, max = 45 }` | Minuten zwischen den Drops: für jede Wartezeit eine zufällige ganze Zahl zwischen `min` und `max`. Alle 4 Stunden: `{ min = 240, max = 240 }`. |
| `hours` | `nil` | Ein Zeitfenster nach Serveruhr, zum Beispiel `{ from = 16, to = 24 }`. Drops kommen nur darin. `nil` = jederzeit. |
| `minPlayers` | `1` | Spieler, die online sein müssen. |
| `requireJobs` | `nil` | Spieler mit bestimmten Jobs, die online sein müssen, zum Beispiel `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `delay` | `0` | Zusätzliche Sekunden, bevor der Helikopter startet. Die Ankündigung kommt mit dem Start. |
| `crates` | `{ default = 80, military = 20 }` | Kisten-Typen mit einem Gewicht. Ein höheres Gewicht wird öfter gewählt. |
| `locations` | fünf Orte | Zielpositionen. Jeder Drop wählt zufällig eine. Siehe [Orte](#orte). |

### So arbeitet der Timer

1. Das Script wählt eine zufällige Zeit ein Intervall voraus. Der erste automatische Drop kommt ein Intervall nach dem Start der Ressource, nicht sofort.
2. Zu dieser Zeit prüft es die Voraussetzungen: `minPlayers`, `requireJobs` und mindestens einen freien Ort.
3. Sind sie erfüllt, wählt es einen Kisten-Typ nach Gewicht und einen zufälligen freien Ort und spawnt den Drop.
4. Es wählt die nächste Zeit, ein Intervall voraus.

Sind die Voraussetzungen nicht erfüllt, hat jeder Ort einen aktiven Drop oder ist `Config.MaxActive` erreicht, versucht das Script es 5 Minuten später erneut. Mit `Config.Debug = true` meldet die Konsole einen abgelehnten Spawn, zum Beispiel bei `Config.MaxActive`.

**Zeitfenster.** Mit `hours` wartet ein fälliger Drop außerhalb des Fensters auf das Fenster: Er kommt zu einer zufälligen Minute in dessen erster Stunde. `{ from = 22, to = 4 }` läuft über Mitternacht, von 22:00 bis 04:00 Uhr. `from` und `to` sind ganze Stunden von `0` bis `24` nach Serveruhr, und `from` gleich `to` heißt jederzeit.

**Server-Neustarts.** Die Zeit des nächsten Drops wird gespeichert, ein Neustart beginnt das Intervall also nicht von vorn. Ist diese Zeit verstrichen, während der Server aus war, kommt der Drop 5 bis 15 Minuten nach dem Start.

### Gewichtung der Kisten

Die Gewichte sind relativ. Mit `{ default = 80, military = 20 }` sind etwa vier von fünf automatischen Drops `default`. Namen, die nicht in `Config.Crates` stehen, werden ignoriert. Existiert kein genannter Name, nutzt der Drop `default`.

### Orte

Ein Ort in `locations` ist entweder eine Position oder eine Tabelle mit mehr Angaben:

```lua
locations = {
    vec3(1691.1, 3271.6, 41.0),
    { coords = vec3(-1083.3, 4925.3, 215.0), heading = 90.0 },
    { coords = vec3(2349.7, 4882.9, 42.0), crate = 'military' },
}
```

| Feld | Bedeutung |
|-------|---------|
| `coords` | Die Zielposition. |
| `heading` | Die Himmelsrichtung, aus der der Helikopter kommt: `0` Norden, `90` Osten, `180` Süden, `270` Westen. `nil` = zufällig. Gib eine an, wo der Weg über Hügel oder hohe Gebäude führt. |
| `crate` | An diesem Ort immer dieser Kisten-Typ. `nil` = nach Gewichtung gewählt. |

Ein Ort mit einem aktiven Drop im Umkreis von 100 Metern wird übersprungen, zwei Drops landen also nie am selben Ort.

### Beispiel

Ein Drop alle 20 bis 30 Minuten, nur mit mindestens 10 Spielern und 3 Polizisten im Dienst, und mit einer Minute Verzögerung, bevor der Helikopter startet:

```lua
Config.AutoSpawn = {
    enabled = true,
    interval = { min = 20, max = 30 },
    minPlayers = 10,
    requireJobs = { jobs = { 'police' }, count = 3, onDutyOnly = true },
    delay = 60,
    crates = { default = 70, military = 30 },
    locations = {
        vec3(1691.1, 3271.6, 41.0),
        vec3(2349.7, 4882.9, 42.0),
    },
}
```

Ein Drop alle 4 Stunden, nur abends:

```lua
Config.AutoSpawn = {
    enabled = true,
    interval = { min = 240, max = 240 },
    hours = { from = 18, to = 24 },
    locations = {
        { coords = vec3(1691.1, 3271.6, 41.0), heading = 270.0 },
    },
}
```

> [!TIP]
> Setze die z-Koordinate eines Ortes auf die Bodenhöhe. Der Helikopter fliegt `fall.height` Meter darüber, und die Kiste fällt von dort.
