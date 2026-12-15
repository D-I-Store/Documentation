---
order: 1
---

# Konfiguration

Alles stellst du in der `config.lua` ein. Die Datei bleibt bearbeitbar, wenn die Resource escrowed ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_hud`).

## Allgemein

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Locale` | `'auto'` | Die Sprache der Kompass-Buchstaben und der Geschwindigkeitseinheit. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt in die Konsole, wohin die Minimap gesetzt wurde (F8), und wenn eine Meldung des Kilometerzählers zu schnell war (Server-Konsole). |
| `Config.ToggleCommand` | `'hud'` | Der Befehl, der das ganze HUD aus- und einblendet. `false` für keinen. |
| `Config.Scale` | `1.0` | Die Größe des ganzen HUD. `1.2` ist ein Fünftel größer. Die Minimap folgt. |

## Farben

```lua
Config.Colors = {
    accent = '#09A4FC',   -- der Kompass-Buchstabe, der Waffenname
    health = '#81C514',
    armour = '#09A4FC',
    money = '#8ED336',    -- das Währungszeichen und ein Plus an Bargeld
    loss = '#FD4264',     -- ein Minus an Bargeld
    food = '#F7C329',
    drink = '#09A4FC',
    fuel = '#FCC73D',
    warning = '#FCC73D',  -- ein beschädigter Motor
    danger = '#FD4264',   -- ein Motor kurz vor dem Ausfall, wenig Sprit
}
```

## Oben rechts

```lua
Config.Info = {
    enabled = true,
    clock = 'real',
    dateFormat = 'YYYY.MM.DD',
    showId = true,
    showPlayers = true,
    logo = 'icons/logo.svg',
    playersInterval = 10,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `clock` | `'real'` | `'real'` zeigt die Uhrzeit des Spieler-Computers, `'game'` Uhrzeit und Datum im Spiel. |
| `dateFormat` | `'YYYY.MM.DD'` | `YYYY`, `MM` und `DD` werden eingesetzt, `'DD.MM.YYYY'` geht also auch. `false` blendet das Datum aus. |
| `showId` | `true` | Die Server-ID des Spielers. |
| `showPlayers` | `true` | Spieler online und die Slots des Servers (`sv_maxclients`). |
| `logo` | `'icons/logo.svg'` | Dein Server-Logo, 39 x 25 Pixel auf einem 1080p-Bildschirm. Eine Datei in `html/` oder eine Adresse, die das Spiel laden kann, zum Beispiel `'https://...'` oder `'nui://my_resource/logo.png'`. `false` blendet es aus. |
| `playersInterval` | `10` | Sekunden zwischen zwei Aktualisierungen der Spielerzahl. |

> [!TIP]
> Lege dein eigenes Logo in `html/` und setze `logo = 'my-logo.png'`. Trage die Datei unter `files` in der `fxmanifest.lua` ein, wenn sie kein SVG in `html/icons/` ist.

## Voice und Funk

```lua
Config.Voice = {
    enabled = true,
    ranges = { '#09A4FC', '#82DB59', '#FD4264' },
    radio = '#FCC73D',
    radioTalking = '#82DB59',
}
```

Das Mikrofon ist weiß, solange der Spieler spricht, sonst grau. Sein Punkt hat die Farbe der Sprachreichweite: die erste Farbe für die erste Reichweite von pma-voice (Flüstern), die zweite für die zweite und so weiter. Das Funkgerät ist mit seinen Wellen weiß, solange der Spieler in einem Funkkanal ist, und sein Punkt wechselt von `radio` zu `radioTalking`, solange der Spieler funkt.

## Waffe

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Weapon.enabled` | `true` | Der Name der Waffe in der Hand. |
| `Config.Weapon.showAmmo` | `true` | Die Schuss im Magazin und die übrigen Schuss, als `0032 / 160`. |

Die Namen stehen in `shared/weapons.lua`, siehe [Anpassung](./customization.md#waffennamen).

## Minimap

```lua
Config.Map = {
    enabled = true,
    show = 'always',
    items = { 'phone', 'gps' },
    vehicleWithItem = true,
    place = true,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `show` | `'always'` | `'always'`: Die Karte zeigt immer. `'vehicle'`: nur im Fahrzeug, wie ein Navi. `'item'`: nur mit einem der `items` im Inventar. |
| `items` | `{ 'phone', 'gps' }` | Mit `'item'`: die Items, die die Karte zeigen. Eines reicht. |
| `vehicleWithItem` | `true` | Mit `'item'`: Ein Fahrzeug zeigt die Karte auch, als hätte es ein Navi. |
| `place` | `true` | Setzt die Minimap des Spiels in den Rahmen über den Balken. Schalte es aus, wenn eine andere Resource die Minimap setzt. |

Die Karte folgt `Config.Scale`, dem Sicherheitsbereich des Spiels und breiten Bildschirmen von selbst.

## Leben und Rüstung

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Bars.enabled` | `true` | Die beiden Balken unter der Karte. Leben blinkt unter 20 Prozent. |
| `Config.Bars.hideArmourWhenEmpty` | `false` | Blendet den Rüstungsbalken aus, solange der Spieler keine trägt. |

## Hunger und Durst

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Status.enabled` | `true` | Die beiden Hexagone. Jedes leert sich von oben. |
| `Config.Status.low` | `20` | Unter so vielen Prozent blinkt das Hexagon. |

Auf Qbox kommen die Werte aus den Metadaten des Spielers, auf ESX aus esx_status. Ein Server ohne sie zeigt volle Hexagone. Ein anderes System kommt in `OpenClient.GetStatus`, siehe [Anpassung](./customization.md#hunger-und-durst).

## Bargeld

```lua
Config.Money = {
    enabled = true,
    account = 'cash',
    currency = '$',
    thousands = '.',
    change = true,
    changeTime = 4000,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `account` | `'cash'` | Das di_core-Konto, das angezeigt wird. Bargeld als Inventar-Item zählt auch (siehe `Config.Accounts` von di_core). |
| `currency` | `'$'` | Das Zeichen vor dem Betrag, `'€'` für Euro. |
| `thousands` | `'.'` | Das Trennzeichen der Tausender: `25.548.421`. `','` oder `' '` gehen auch. |
| `change` | `true` | Zeigt `+ 250` in Grün oder `- 250` in Rot hinter dem Betrag, wenn sich das Bargeld ändert. Schnell aufeinanderfolgende Änderungen werden zusammengezählt. |
| `changeTime` | `4000` | Wie lange es steht, in Millisekunden. |

## Ort

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Location.enabled` | `true` | Die Straße, das Gebiet und der Kompass-Buchstabe. |
| `Config.Location.directions` | `8` | `8` zeigt auch NO, SO, SW und NW, `4` nur N, O, S und W. |
| `Config.Location.compass` | `'camera'` | `'camera'`: wohin der Spieler schaut. `'ped'`: wohin der Körper oder das Fahrzeug des Spielers zeigt. |

## Tacho

```lua
Config.Speedometer = {
    enabled = true,
    unit = 'kmh',
    max = 'auto',
    digits = 3,
    odometer = true,
    lowFuel = 15,
    engineWarning = 600,
    engineDanger = 300,
    noFuel = { [13] = true },
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `unit` | `'kmh'` | `'kmh'` oder `'mph'`. Der Kilometerzähler folgt (Kilometer oder Meilen). |
| `max` | `'auto'` | Die Geschwindigkeit eines vollen Rings. `'auto'` nimmt die Höchstgeschwindigkeit des Fahrzeugs, auf die nächsten 20 aufgerundet, jedes Auto füllt also seinen eigenen Ring. Eine Zahl legt sie für jedes Fahrzeug fest. |
| `digits` | `3` | `058`: Die führenden Nullen sind grau. |
| `odometer` | `true` | Die gefahrene Strecke des Fahrzeugs, siehe unten. |
| `lowFuel` | `15` | Unter so vielen Prozent wird das Tanksymbol rot und blinkt. |
| `engineWarning` | `600` | Motorzustand (0 bis 1000), unter dem das Motorsymbol gelb wird. |
| `engineDanger` | `300` | Darunter wird es rot und blinkt. |
| `noFuel` | `{ [13] = true }` | Fahrzeugklassen (die Zahl von `GetVehicleClass`) ohne Sprit. Ihr Tankring und ihr Symbol bleiben ausgeblendet. 13 sind Fahrräder. |

Das Türsymbol wird weiß, solange eine Tür, die Motorhaube oder der Kofferraum offen ist. Das Motorsymbol ist blass, solange der Motor aus ist.

### Der Kilometerzähler

Jedes Fahrzeug zählt die gefahrene Strecke. Der Server speichert sie pro Kennzeichen im eigenen Speicher der Resource (KVP), sie läuft also auf jedem Framework und braucht keine Datenbank. Der Fahrer meldet die Strecke alle 30 Sekunden und beim Aussteigen; der Server glaubt höchstens etwa 500 km/h. Mitfahrer sehen denselben Wert. Andere Resources lesen und setzen ihn mit den Exports `GetOdometer` und `SetOdometer`, siehe [Anpassung](./customization.md#kilometerzähler).

## Punktetafel

```lua
Config.Score = {
    left = '#B580E9',
    right = '#82DB59',
}
```

Die Farben der beiden Teams, wenn die Resource, die die Tafel zeigt, keine nennt. Wie du sie zeigst: [Anpassung](./customization.md#punktetafel).

## Das HUD des Spiels

```lua
Config.HideGameHud = {
    areaName = true,
    streetName = true,
    vehicleName = true,
    vehicleClass = true,
    cash = true,
    weaponIcon = true,
}
```

Die Teile, die das Spiel selbst zeichnet und das HUD ersetzt. Setze einen auf `false`, um den Teil des Spiels zu behalten.
