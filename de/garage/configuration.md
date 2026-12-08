---
order: 3
---

# Konfiguration

Alle Einstellungen von Garage stehen in der `config.lua`. Woher die Garagen und die Fahrzeuge kommen, steht unter [Deine Garagen](./your-garages.md).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Garagen-Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jedes Einparken, jedes Ausparken und jede fehlerhafte Anfrage in die Serverkonsole. |
| `Config.Source` | `'auto'` | Woher die Garagen kommen: `'auto'`, `'qbx_garages'`, `'qb-garages'`, `'esx_garage'` oder `'config'`. |
| `Config.Storage` | `'auto'` | Wo die Fahrzeuge liegen: `'auto'` (die Tabelle deines Frameworks, ohne Framework die eigene Tabelle) oder `'own'` (immer die eigene Tabelle). |
| `Config.Database.table` | `'di_garage_vehicles'` | Name der eigenen Tabelle. Nur Buchstaben, Ziffern und `_`. |
| `Config.CloseAfterParkOut` | `true` | Der Bildschirm schließt sich, nachdem ein Fahrzeug herausgekommen ist. |

## Der Garagen-Bildschirm

```lua
Config.Look = {
    accent = '#09A4FC',
    currency = '$',
    numberLocale = 'en-US',
    header = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe des Schalters und der Schaltfläche eines Fahrzeugs. |
| `currency` | Steht bei der Gebühr der Verwahrstelle. |
| `numberLocale` | Zahlenformat: `'en-US'` zeigt `1,250`, `'de-DE'` zeigt `1.250`. |
| `header` | Der Name der Garage und die Schaltfläche zum Schließen über dem Schalter. Ohne sie schließt `Esc` den Bildschirm. |

Eine Karte zeigt, was der Server über das Fahrzeug weiß:

| Kachel | Erscheint, wenn |
|--------|-----------------|
| Liter (oder Ladung) | das Fahrzeug einen Tank hat: der gespeicherte Füllstand als Liter des Tanks (siehe [Tankinhalt](#tankinhalt)) |
| Kilometer | `Open.GetMileage` eine Zahl zurückgibt (siehe [Anpassung](./customization.md#server-hooks)) |
| Fahrzeug-ID | die Fahrzeugtabelle eine Nummer pro Fahrzeug hat (Qbox, QBCore und die eigene Tabelle, nicht ESX) |
| Kennzeichen | immer |
| Fahrzeugnotiz | `Open.GetNote` einen Text zurückgibt |

## Einparken

```lua
Config.Park = {
    range = 30.0,
    sameGarage = 'auto',
    maxListed = 60,
    tuning = 'vehicle',
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um eine Garage (ihr Punkt, ihr Abgabepunkt und ihre Parkplätze), in denen ein Fahrzeug als an der Garage stehend gilt. Diese Fahrzeuge erscheinen unter **Einparken**. |
| `sameGarage` | Ob ein Fahrzeug nur aus der Garage herauskommt, in der es eingeparkt wurde. `'auto'` folgt deinem Garagen-Script: qbx_garages ja, qb-garages außer bei `Config.SharedGarages = true`, esx_garage dessen `Config.Settings.restrictToGarage`, `garages.lua` nein. `true` oder `false` erzwingt es. Gemeinsame Garagen und Verwahrstellen listen immer, was zu ihnen gehört. |
| `maxListed` | Die meisten Fahrzeuge, die eine Liste zeigt. |
| `tuning` | Woher Tuning, Farben und Felgen eines eingeparkten Fahrzeugs kommen. `'vehicle'`: so, wie das Fahrzeug dasteht, wie es qbx_garages, qb-garages und esx_garage machen. `'stored'`: so, wie die Fahrzeugtabelle sie hat, siehe unten. |

Mit `'vehicle'` arbeitet Garage mit jeder Tuning-Werkstatt, auch mit einer, die nicht selbst speichert. Der Preis: Tuning wird vom Spiel des Spielers angewendet, also behält ein Cheater, der ein Fahrzeug in seinem Spiel tunt, dieses Tuning, indem er es einparkt. Keine Garage kann so ein Fahrzeug von einem aus der Werkstatt unterscheiden.

Mit `'stored'` speichert das Einparken nur den Zustand des Fahrzeugs (Tank, Schaden, Schmutz, kaputte Türen, Scheiben und Reifen). Tuning, Farben und Felgen ändern sich nur, wenn deine Tuning-Werkstatt die Fahrzeugtabelle selbst schreibt (`mods` in `player_vehicles`, `vehicle` in `owned_vehicles`, oder `exports.di_garage:SetVehicleProperties` mit der eigenen Tabelle). Teste es mit deiner Werkstatt, bevor du umstellst: Mit einer Werkstatt, die nicht speichert, ist das Tuning nach dem nächsten Einparken weg.

## Ausparken

```lua
Config.Spawn = {
    clearance = 2.5,
    engineOn = false,
    warp = false,
    locked = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `clearance` | Meter um einen Parkplatz, die frei von Fahrzeugen sein müssen. Sind alle Plätze belegt, wird der Spieler gebeten zu warten. |
| `engineOn` | Der Motor läuft, wenn das Fahrzeug herauskommt. |
| `warp` | Der Spieler sitzt sofort auf dem Fahrersitz. |
| `locked` | Die Türen sind verschlossen, wenn das Fahrzeug herauskommt. |

## Die Verwahrstelle

```lua
Config.Impound = {
    fee = 'auto',
    default = 500,
    percent = 2,
    payment = { 'cash', 'bank' },
    returnOnStart = 'auto',
}
```

| Option | Bedeutung |
|--------|-----------|
| `fee` | `'auto'` nimmt den Preis, den dein Server schon hat (siehe unten). Eine Zahl legt eine Gebühr für jedes Fahrzeug an jeder Verwahrstelle fest. |
| `default` | Die Gebühr, wenn `'auto'` keinen Preis findet. |
| `percent` | Qbox und QBCore: Prozent des Listenpreises, für ein Fahrzeug, das draußen stehen gelassen wurde und keinen Depotpreis hat. |
| `payment` | Die Konten, von denen die Gebühr genommen wird, in dieser Reihenfolge. Das erste mit genug Geld zahlt. |
| `returnOnStart` | Qbox und QBCore: Draußen stehen gelassene Fahrzeuge kommen beim Serverstart kostenlos zurück in die Garage, in der sie zuletzt eingeparkt waren. `'auto'` folgt `Config.AutoRespawn` von qb-garages, wenn die Garagen aus qb-garages kommen, sonst ist es aus. `true` oder `false` erzwingen es. Siehe unten. |

Mit `'auto'` ist die Gebühr das Erste hiervon, das es gibt: der Depotpreis des Fahrzeugs (Qbox und QBCore `depotprice`, oder die Gebühr aus `exports.di_garage:ImpoundVehicle`), die Gebühr der Verwahrstelle selbst (`cost` in der Konfiguration von esx_garage, `fee` in der `garages.lua`), `percent` des Listenpreises (Qbox und QBCore) und `default`. `Open.GetImpoundFee` in der `server/open.lua` kann das Ergebnis pro Spieler und Fahrzeug ändern.

`returnOnStart` funktioniert nur mit `player_vehicles` (Qbox und QBCore). Es läuft nur, solange kein Spieler online ist, also beim Serverstart. Ein Neustart von `di_garage` auf einem laufenden Server macht nichts und sagt in der Konsole, warum. So wird nie ein Fahrzeug zurückgestellt, das noch jemand fährt. Fahrzeuge, die noch in der Welt stehen, Fahrzeuge in der Verwahrstelle (ein Depotpreis über 0), beschlagnahmte Fahrzeuge (`state = 2`) und Fahrzeuge ohne Garage bleiben, wo sie sind. Die Konsole zeigt, wie viele zurückgekommen sind:

```bash
[di_garage] 4 vehicle(s) left outside went back to their garage
```

## Tankinhalt

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.FuelSystem` | `'auto'` | Das Tank-Script, aus dem der Füllstand beim Einparken gelesen und in das er beim Ausparken geschrieben wird: `'ox_fuel'`, `'qb-fuel'`, `'LegacyFuel'`, `'cdn-fuel'`, `'ps-fuel'`, `'lj-fuel'`, `'qs-fuelstations'` oder `'native'` (der Füllstand des Spiels). `'auto'` nimmt das erste, das läuft. |
| `Config.Tanks` | siehe unten | Tankgröße in Litern pro Art von Fahrzeug. |
| `Config.TankSizes` | `{}` | Tankgröße einzelner Modelle, zum Beispiel `['adder'] = 70`. |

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
```

Der Füllstand wird in Prozent gespeichert. Die Kachel zeigt ihn als Liter des Tanks: 50 Prozent eines Tanks mit 60 Litern ergeben `30 / 60 l`. Fahrräder haben keine Kachel.

Ist [Gas Station](../gas-station/README.md) (`di_fuel`) installiert, liest Garage die Tankgrößen, die elektrischen Modelle und die Modelle ohne Kraftstoff stattdessen aus dessen Konfiguration. Die Garage zeigt dann dieselben Liter wie die Zapfsäule. Elektrische Fahrzeuge zeigen ihre Ladung in kWh.

Für ein anderes Tank-Script siehe `Open.GetFuel`, `Open.SetFuel` und die gleichnamigen Client-Hooks unter [Anpassung](./customization.md).

## An der Garage

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 2.0,
    vehicleRange = 5.0,
    inVehicle = true,
    targetIcon = 'fa-solid fa-warehouse',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | Zu Fuß: `'auto'` nutzt ein Target, wo die Garage einen Parkwächter hat und ox_target oder qb-target läuft, und überall sonst die Taste. `'key'` oder `'target'` erzwingt eines. Im Fahrzeug ist es immer die Taste. |
| `key`, `keyLabel` | Die Control-ID der Taste (38 = E) und der Buchstabe im Hinweis. |
| `range` | Meter um den Punkt der Garage, in denen sie sich zu Fuß öffnet. |
| `vehicleRange` | Meter um den Punkt oder den Abgabepunkt, in denen sie sich vom Fahrersitz aus öffnet. |
| `inVehicle` | `false`: Die Garage öffnet sich nur zu Fuß. Fahrzeuge werden dann eingeparkt, indem du neben ihnen stehst. |
| `targetIcon` | Das Symbol der Target-Option. |

```lua
Config.Marker = {
    enabled = true,
    type = 27,
    color = { 9, 164, 252, 140 },
    dropColor = { 244, 39, 40, 140 },
    size = 1.0,
    drawDistance = 25.0,
}
```

Die Markierung erscheint an jedem Garagenpunkt ohne Parkwächter, und an den Abgabepunkten, solange der Spieler fährt (in `dropColor`).

```lua
Config.Ped = {
    default = false,
    scenario = 'WORLD_HUMAN_CLIPBOARD',
    spawnDistance = 60.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `default` | Ein Ped-Modell für jeden Garagenpunkt, der keines nennt, zum Beispiel `'s_m_y_valet_01'`. `false` lässt diesen Punkten eine Markierung. Garagen, die einen Parkwächter nennen (esx_garage, `garages.lua`), bekommen immer ihren. |
| `scenario` | Was die Parkwächter tun, während sie warten. |
| `spawnDistance` | Meter, ab denen es einen Parkwächter gibt. |

## Blips

```lua
Config.Blips = {
    enabled = true,
    scale = 0.7,
    fallback = false,
    car = { sprite = 357, color = 3 },
    boat = { sprite = 356, color = 3 },
    air = { sprite = 360, color = 3 },
    impound = { sprite = 68, color = 3 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` zeigt gar keine Blips. |
| `scale` | Größe der Blips, die keine eigene mitbringen. |
| `fallback` | `true` gibt öffentlichen Garagen und Verwahrstellen ohne Blip den für ihre Art. Job- und Gang-Garagen zeigen nur einen Blip, den sie selbst festlegen. |
| `car`, `boat`, `air`, `impound` | Der Blip pro Art von Garage, genutzt von `fallback` und von `blip = true` in der `garages.lua`. |

Eine Garage, die ihren eigenen Blip mitbringt (qbx_garages, qb-garages, esx_garage, `garages.lua`), behält ihn. Ein Spieler sieht nur die Blips der Garagen, die er öffnen darf.

## Die eigene Garagenliste

Die `garages.lua` wird genutzt, wenn der Server weder qbx_garages noch qb-garages noch esx_garage hat, oder mit `Config.Source = 'config'`.

```lua
Garages = {
    pillbox = {
        label = 'Pillbox Garage',
        kind = 'public',
        vehicles = 'car',
        points = {
            {
                coords = vec4(218.66, -804.08, 30.75, 65.69),
                spawns = { vec4(229.33, -805.01, 30.54, 156.79) },
                ped = 's_m_y_valet_01',
                blip = true,
            },
        },
    },
    police = {
        label = 'Police Garage',
        kind = 'job',
        vehicles = 'car',
        groups = { police = 0 },
        shared = true,
        points = {
            { coords = vec4(454.6, -1017.4, 28.4, 0.0), spawns = { vec4(438.4, -1018.3, 27.7, 90.0) } },
        },
    },
    impound = {
        label = 'Impound Lot',
        kind = 'impound',
        vehicles = 'car',
        fee = 500,
        points = {
            { coords = vec4(400.45, -1630.87, 29.29, 228.88), spawns = { vec4(407.2, -1645.58, 29.31, 228.28) }, blip = true },
        },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| Schlüssel (`pillbox`) | Die ID der Garage. Fahrzeuge merken sie sich, benenne eine Garage in Gebrauch also nicht um. |
| `label` | Der Name auf dem Bildschirm, im Hinweis und am Blip. |
| `kind` | `'public'`, `'job'`, `'gang'` oder `'impound'`. |
| `vehicles` | `'car'` (alles auf Rädern), `'boat'` oder `'air'`. Lass es weg, um alles anzunehmen. |
| `groups` | Wer eine Job- oder Gang-Garage öffnet: ein Name (`'police'`), eine Liste von Namen (`{ 'police', 'sheriff' }`, jeder Rang) oder Namen mit Mindestrang (`{ police = 0, ambulance = 2 }`). Gangs gibt es nur auf Qbox und QBCore. |
| `shared` | `true`: Jeder, der die Garage öffnet, parkt jedes Fahrzeug aus, das darin steht (ein Fuhrpark). Ohne das sieht jeder nur seine eigenen Fahrzeuge. |
| `fee` | Der Preis einer Verwahrstelle pro Fahrzeug. |
| `points` | Ein oder mehrere Orte der Garage. |

Ein Punkt:

| Feld | Bedeutung |
|------|-----------|
| `coords` | `vec4`: wo sich der Bildschirm öffnet. Der Parkwächter steht hier und schaut in Richtung `w`. |
| `spawns` | Eine Liste von `vec4`: die Parkplätze. Ein Fahrzeug kommt auf dem ersten freien heraus. |
| `drop` | `vec3`: wo sich die Garage vom Fahrersitz aus öffnet. Standard: der erste Parkplatz. |
| `ped` | Ein Ped-Modell für den Parkwächter, oder `false` für eine Markierung. Standard: `Config.Ped.default`. |
| `blip` | `true` (der Blip aus `Config.Blips` für diese Art), `false` oder `{ sprite, color, scale, name }`. |

Boote brauchen einen Parkplatz auf dem Wasser und Luftfahrzeuge einen mit Platz ringsum. Die Verwahrstellen der Liste nehmen jeweils eine Art von Fahrzeug. Ein Boot, das draußen stehen gelassen wurde, kommt also an der Boots-Verwahrstelle zurück.

## Standalone

```lua
Config.Admin = {
    addCommand = 'addvehicle',
}
```

Mit der eigenen Tabelle sitzt ein Admin (`Config.AdminAce` von di_core) auf dem Fahrersitz eines Fahrzeugs und tippt `/addvehicle [Server-ID]`. Das Fahrzeug gehört dann diesem Spieler, ohne ID dem Admin. `addCommand = false` entfernt den Befehl. Auf Qbox, QBCore und ESX gibt es den Befehl nicht: Fahrzeuge kommen aus deinem Autohaus.

Verwahrgebühren brauchen ein Geldsystem: Binde auf Standalone deines in der `custom/server.lua` von di_core an (siehe [Standalone](../di_core/standalone.md)), oder setze `Config.Impound.fee = 0`.

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 3.0,
    maxProps = 65536,
    lockQbxGarages = true,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `rangeTolerance` | Meter, die der Server über die Reichweiten oben hinaus erlaubt, wegen Lag. |
| `maxProps` | Bytes: so viel darf der gespeicherte Zustand eines Fahrzeugs höchstens belegen. |
| `lockQbxGarages` | Qbox: Solange Garage die Liste von qbx_garages nutzt, lehnt qbx_garages sein eigenes Ein- und Ausparken ab, damit kein Fahrzeug über beide Scripts zweimal herauskommt. Braucht ein qbx_garages mit Hooks (`exports.qbx_garages:registerHook`); die Konsole meldet es, wenn deines keine hat. |
| `burst`, `perSecond` | Wie viele Anfragen ein Spieler auf einmal senden darf und wie viele pro Sekunde nachgefüllt werden. |
| `invalidLimit`, `invalidWindow` | Bei mehr fehlerhaften Anfragen als `invalidLimit` innerhalb von `invalidWindow` Sekunden werden die Anfragen des Spielers so lange ignoriert. Die Konsole nennt den Spieler. |

Ändere diese Werte nur, wenn du weißt, warum.
