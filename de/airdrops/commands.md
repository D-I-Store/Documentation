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
| `delay` | `0` | Sekunden, bevor die Kiste zu fallen beginnt, von `0` bis `600`. |
| `x y z` | deine Position | Zielkoordinaten. Ohne sie fällt die Kiste zu deinen Füßen. |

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

Entfernt jeden Drop, egal ob er fällt, gelandet ist oder noch auf seine Verzögerung wartet. Laufendes Plündern wird abgebrochen.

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

`Config.AutoSpawn` wirft per Timer Kisten an zufälligen Orten ab.

```lua
Config.AutoSpawn = {
    enabled = false,
    interval = { min = 30, max = 45 },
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
| `interval` | `{ min = 30, max = 45 }` | Minuten zwischen den Drops: für jede Wartezeit eine zufällige ganze Zahl zwischen `min` und `max`. |
| `minPlayers` | `1` | Spieler, die online sein müssen. |
| `requireJobs` | `nil` | Spieler mit bestimmten Jobs, die online sein müssen, zum Beispiel `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `delay` | `0` | Zusätzliche Sekunden, bevor der Fall beginnt. Die Ankündigung kommt mit dem Fall. |
| `crates` | `{ default = 80, military = 20 }` | Kisten-Typen mit einem Gewicht. Ein höheres Gewicht wird öfter gewählt. |
| `locations` | fünf Orte | Zielpositionen. Jeder Drop wählt zufällig eine. |

### So arbeitet der Timer

1. Das Script wartet ein Intervall. Der erste automatische Drop kommt ein Intervall nach dem Start der Ressource, nicht sofort.
2. Es prüft die Voraussetzungen: `minPlayers`, `requireJobs` und mindestens einen Ort.
3. Sind sie erfüllt, wählt es einen Kisten-Typ nach Gewicht und einen zufälligen Ort und spawnt den Drop.
4. Es wartet das nächste Intervall.

Sind die Voraussetzungen nicht erfüllt oder ist `Config.MaxActive` erreicht, wird dieser Drop übersprungen, und der Timer läuft weiter. Mit `Config.Debug = true` nennt die Konsole den Grund.

### Gewichtung der Kisten

Die Gewichte sind relativ. Mit `{ default = 80, military = 20 }` sind etwa vier von fünf automatischen Drops `default`. Namen, die nicht in `Config.Crates` stehen, werden ignoriert. Existiert kein genannter Name, nutzt der Drop `default`.

### Beispiel

Ein Drop alle 20 bis 30 Minuten, nur mit mindestens 10 Spielern und 3 Polizisten im Dienst, und mit einer Minute Verzögerung vor dem Fall:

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

> [!TIP]
> Setze die z-Koordinate eines Ortes auf die Bodenhöhe. Die Kiste fällt aus `fall.height` Metern darüber.
