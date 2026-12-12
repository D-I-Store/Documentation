---
order: 2
---

# Konfiguration

Die Einstellungen von Vehicle Shop stehen in der `config.lua`, die Händler in der `shops.lua` und die eigene Fahrzeugliste in der `vehicles.lua`.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Händler-Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jeden Kauf und jede fehlerhafte Anfrage in die Serverkonsole. |
| `Config.Source` | `'auto'` | Woher die Fahrzeuge und Preise kommen, siehe [Die Fahrzeugliste](#die-fahrzeugliste). |
| `Config.Storage` | `'auto'` | Wohin ein gekauftes Fahrzeug geschrieben wird, siehe [Wo ein Fahrzeug angemeldet wird](#wo-ein-fahrzeug-angemeldet-wird). |
| `Config.Payment` | `{ 'bank', 'cash' }` | Die Konten, von denen ein Fahrzeug bezahlt wird, in dieser Reihenfolge versucht. |
| `Config.Plate` | `'AAA 111'` | Das Muster eines neuen Kennzeichens. |
| `Config.CloseAfterBuy` | `true` | Der Bildschirm schließt sich nach einem Kauf. Er schließt sich immer, wenn der Käufer ins Fahrzeug gesetzt wird (`Config.Delivery.warp`). |

## Die Fahrzeugliste

`Config.Source` legt fest, aus welcher Liste die Händler verkaufen:

| Wert | Die Liste |
|------|-----------|
| `'auto'` | Die Liste deines Frameworks: `'qbox'`, `'qbcore'` oder `'esx'`. Ohne Framework `'config'`. |
| `'qbox'` | Die Fahrzeuge von qbx_core (seine `shared/vehicles.lua`): Name, Marke, Preis, Kategorie und Typ. |
| `'qbcore'` | Die Fahrzeuge von qb-core (seine `shared/vehicles.lua`): Name, Marke, Preis, Kategorie und der `shop`, zu dem sie gehören. |
| `'esx'` | Die Tabelle `vehicles`, wie esx_vehicleshop sie füllt: Name, Modell, Preis und Kategorie. |
| `'config'` | Die Liste in der `vehicles.lua` dieser Ressource. |

Ein Fahrzeug ohne Preis wird ausgelassen. Kann die Liste deines Frameworks nicht gelesen werden, sagt es die Konsole, und die `vehicles.lua` wird genutzt.

Hast du einen Preis in der Liste deines Frameworks geändert, starte Vehicle Shop neu oder rufe `exports.di_vehicleshop:Reload()` auf.

### Die eigene Fahrzeugliste

Die `vehicles.lua` ist bei der Auslieferung leer. Sie wird ohne Framework genutzt, oder mit `Config.Source = 'config'`:

```lua
Vehicles = {
    { model = 'sultan', label = 'Sultan', brand = 'Karin', price = 25000, category = 'sedans' },
    { model = 'bati', label = 'Bati 801', brand = 'Pegassi', price = 24000, category = 'motorcycles' },
    { model = 'dinghy', label = 'Dinghy', brand = 'Nagasaki', price = 125000, category = 'boats', type = 'boat' },
}
```

| Feld | Bedeutung |
|------|-----------|
| `model` | Der Spawn-Name des Fahrzeugs. |
| `label` | Der Name in der Liste. Ohne ihn der Name, den das Spiel dem Modell gibt. |
| `brand` | Optional. Steht vor dem Namen, wenn `Config.Look.brand` an ist. |
| `price` | Was es kostet. |
| `category` | Ein beliebiger eigener Name. Händler wählen ihre Fahrzeuge danach aus. |
| `type` | Optional: `'automobile'`, `'bike'`, `'boat'`, `'heli'`, `'plane'`, `'submarine'` oder `'trailer'`. Ohne ihn sagt das Spiel des Käufers, was das Modell ist. |

Ein Modell, das auf dem Server nicht installiert ist, erscheint nicht in der Liste.

## Die Händler

Die `shops.lua` enthält die Händler. Der Schlüssel ist die ID des Händlers:

```lua
Shops = {
    showroom = {
        coords = vec4(-33.7, -1102.0, 26.42, 70.0),
        preview = vec4(-47.5, -1097.2, 25.9, 340.0),
        delivery = {
            vec4(-28.6, -1085.6, 26.0, 330.0),
            vec4(-56.79, -1109.85, 26.43, 71.5),
        },
        blip = true,
        vehicles = {
            models = { 'blista', 'futo', 'sultan', 'buffalo', 'dominator', 'elegy2', 'comet2', 'granger', 'bati', 'zentorno' },
            except = { 'boats', 'helicopters', 'planes', 'cycles' },
        },
    },
}
```

Der Showroom startet mit zehn Modellen. Nimm die Zeile `models` heraus, dann verkauft er jedes Fahrzeug deines Frameworks außer den Kategorien in `except`.

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name im Kopf des Bildschirms, in der Tastenanzeige und am Blip. Ohne ihn der Text `title` der Sprachdatei ("Fahrzeughändler"). |
| `coords` | `vec4`: wo sich der Bildschirm öffnet und der Verkäufer steht. `w` ist seine Blickrichtung. |
| `preview` | `vec4`: wo das gewählte Fahrzeug gezeigt wird, solange der Bildschirm offen ist. Ohne ihn vier Meter vor dem Verkäufer. |
| `camera` | Optional, der Blick auf das gezeigte Fahrzeug. `vec3(x, y, z)` ist ein fester Ort in der Welt, von dem die Kamera schaut. `{ offset = vec3(...), fov = 40.0 }` ist vom Fahrzeug aus gesehen, wie `Config.Preview.offset`. |
| `delivery` | Eine Liste von `vec4`: die Plätze, auf denen ein gekauftes Fahrzeug übergeben wird. Der erste freie wird genutzt. Ohne sie geht jedes Fahrzeug dieses Händlers in die Garage. |
| `garage` | Optional: die Garage, in der ein Fahrzeug wartet, wenn kein Platz frei ist. Standard: `Config.Delivery.garage`. |
| `ped` | Das Modell des Verkäufers, oder `false` für niemanden. Standard: `Config.Ped.default`. |
| `blip` | `true` (der Stil von `Config.Blip`), `false` oder `{ sprite, color, scale, name }`. |
| `groups` | Optional: Nur diese Jobs oder Gangs kaufen hier. `'police'`, `{ 'police', 'sheriff' }` (jeder Rang) oder `{ police = 2, ambulance = 0 }` (Name = Mindestrang). |
| `payment` | Optional: die Konten, die dieser Händler annimmt. Standard: `Config.Payment`. |
| `vehicles` | Was dieser Händler aus der Fahrzeugliste verkauft. Lass es weg, um alles zu verkaufen. |

Der Filter `vehicles` kennt diese Felder. Ein Fahrzeug muss jedes gesetzte erfüllen:

| Feld | Bedeutung |
|------|-----------|
| `categories` | Nur diese Kategorien: `{ 'compacts', 'sedans' }`. |
| `except` | Jede Kategorie außer diesen: `{ 'boats', 'helicopters', 'planes' }`. |
| `models` | Nur diese Modelle, egal welche Kategorie: `{ 'sultan', 'adder' }`. |
| `shop` | QBCore: nur die Fahrzeuge, deren `shop` in der `shared/vehicles.lua` diesen nennt, zum Beispiel `'pdm'` oder `'luxury'`. |
| `minPrice`, `maxPrice` | Nichts Günstigeres, nichts Teureres. |

Ein zweiter Händler, hier für Boote und nur für einen Job:

```lua
marina = {
    label = 'Bootshändler',
    coords = vec4(-738.25, -1334.38, 1.6, 48.0),
    preview = vec4(-727.05, -1326.59, 0.5, 229.5),
    camera = { offset = vec3(4.5, 9.0, 2.2), fov = 45.0 },
    delivery = { vec4(-714.34, -1343.31, 0.5, 138.0) },
    ped = 's_m_y_dockwork_01',
    blip = { sprite = 410, color = 46, scale = 0.75 },
    groups = { 'fisher' },
    vehicles = { categories = { 'boats' } },
},
```

> [!TIP]
> Stell dich dorthin, wo das Fahrzeug gezeigt werden soll, mit Blick in die Richtung, in die seine Front zeigen soll, und nimm die Position mit dem Koordinaten-Befehl deines Frameworks. Das ist der Punkt `preview`.

## Der Händler-Bildschirm

```lua
Config.Look = {
    accent = '#D8AD5A',
    currency = '$',
    numberLocale = 'en-US',
    side = 'left',
    scale = 1.0,
    animate = true,
    brand = true,
    sort = 'price',
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe des Streifens im Kopf, der Preise, des gewählten Fahrzeugs und der Schaltfläche. |
| `currency` | Steht vor jedem Preis. |
| `numberLocale` | Zahlenformat: `'en-US'` zeigt `1,250`, `'de-DE'` zeigt `1.250`. |
| `side` | Die Bildschirmseite, auf der das Panel steht: `'left'` oder `'right'`. Die Abdunklung dahinter wird mitgespiegelt. |
| `scale` | Größe des Panels. `1.0` ist auf einem 1080p-Bildschirm 282 Pixel breit. Mit der Auflösung wächst das Panel von selbst. |
| `animate` | Das Panel gleitet beim Öffnen herein, und die Markierung gleitet zum gewählten Fahrzeug. `false` zeigt alles sofort. |
| `brand` | Die Liste zeigt die Marke vor dem Namen ("Karin Sultan"). |
| `sort` | Reihenfolge der Liste: `'price'` (günstigstes zuerst), `'priceDesc'` (teuerstes zuerst) oder `'name'`. |

### Farben

```lua
Config.Colors = {
    { hex = '#FFFFFF', index = 111 },  -- weiß
    { hex = '#000000', index = 0 },    -- schwarz
    { hex = '#FFC701', index = 88 },   -- gelb
    -- ...
}
```

`hex` ist der Punkt auf dem Bildschirm, `index` die Farbnummer des Spiels, mit der das Fahrzeug lackiert wird (siehe die [Farbliste](https://wiki.rage.mp/wiki/Vehicle_Colors)). Die erste Farbe ist gewählt, wenn sich der Bildschirm öffnet. Bis zu 9 Punkte passen in die Reihe.

## Die Vorschau

```lua
Config.Preview = {
    offset = vec3(2.9, 5.4, 0.9),
    fov = 42.0,
    ease = 600,
    rotate = true,
    fade = 250,
    plate = 'DEALER',
    hideRadar = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `offset` | Wo die Kamera steht, vom Vorschau-Punkt aus gesehen: Meter nach rechts, nach vorn und nach oben. Bei großen Modellen fährt die Kamera von selbst weiter weg. |
| `fov` | Sichtfeld der Kamera. |
| `ease` | Millisekunden, die der Blick vom Spieler zum Fahrzeug braucht. |
| `rotate` | Das Fahrzeug dreht sich, wenn die Maus über den freien Teil des Bildschirms gezogen wird. |
| `fade` | Millisekunden, in denen ein gewähltes Fahrzeug erscheint. `0` zeigt es sofort. |
| `plate` | Das Kennzeichen des gezeigten Fahrzeugs. |
| `hideRadar` | Die Minimap ist ausgeblendet, solange der Bildschirm offen ist. |

Das gezeigte Fahrzeug gibt es nur im Spiel des Spielers, der es ansieht. Man kann nicht einsteigen, es nicht verschieben und nicht beschädigen.

## Bezahlung und Kennzeichen

`Config.Payment` listet die Konten, von denen ein Fahrzeug bezahlt wird. Das erste mit genug Geld zahlt, der Spieler wählt nicht:

```lua
Config.Payment = { 'bank', 'cash' }   -- { 'cash' } = nur bar
```

`Config.Plate` ist das Muster eines neuen Kennzeichens: `A` ist ein Buchstabe, `1` eine Ziffer, alles andere bleibt, wie es ist. Bis zu 8 Zeichen. Jedes Kennzeichen wird gegen die vorhandenen Fahrzeuge geprüft.

```lua
Config.Plate = 'AAA 111'    -- 'DI 1111', '11AAA111'
```

## Übergabe

```lua
Config.Delivery = {
    mode = 'spawn',
    garage = 'auto',
    clearance = 2.5,
    fuel = 100,
    secondary = true,
    locked = false,
    warp = true,
    engineOn = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `mode` | `'spawn'`: Das Fahrzeug steht auf dem ersten freien `delivery`-Platz des Händlers. Ist kein Platz frei oder hat der Händler keinen, wartet es in der Garage. `'garage'`: Jedes Fahrzeug geht direkt in die Garage. |
| `garage` | Die Garage, in der ein Fahrzeug wartet. `'auto'`: mit [Garage](../garage/README.md) die öffentliche Garage, die dem Händler am nächsten ist und diese Art Fahrzeug annimmt, sonst `'pillboxgarage'` auf Qbox und QBCore und keine feste Garage auf ESX. Oder die ID einer Garage deines Garagen-Scripts. |
| `clearance` | Meter um einen Übergabeplatz, die frei von Fahrzeugen sein müssen. |
| `fuel` | Prozent im Tank eines neuen Fahrzeugs. |
| `secondary` | Die gewählte Farbe lackiert auch die Zweitfarbe des Fahrzeugs. |
| `locked` | Die Türen sind bei der Übergabe abgeschlossen. |
| `warp` | Der Käufer sitzt sofort auf dem Fahrersitz, und der Bildschirm schließt sich. Mit `false` wartet das Fahrzeug auf seinem Platz. |
| `engineOn` | Der Motor läuft bei der Übergabe. |

### Wo ein Fahrzeug angemeldet wird

`Config.Storage` legt fest, wohin ein gekauftes Fahrzeug geschrieben wird:

| Wert | Wohin |
|------|-------|
| `'auto'` | Dorthin, wo dein Server seine Fahrzeuge hält: in die Tabelle deines Frameworks oder in die eigene Tabelle von Garage (ohne Framework, oder wenn Garage mit seinem `Config.Storage = 'own'` läuft). |
| `'qbox'` | `player_vehicles`, über qbx_vehicles. |
| `'qbcore'` | `player_vehicles`. |
| `'esx'` | `owned_vehicles`. |
| `'di_garage'` | Die eigene Tabelle von Garage. |
| `'custom'` | `Open.StoreVehicle` in der `server/open.lua`: deine eigene Tabelle oder ein Export, siehe [Deine eigene Fahrzeugtabelle](./customization.md#deine-eigene-fahrzeugtabelle). |

Ohne Framework und ohne Garage gibt es keinen Ort, an den ein Fahrzeug geschrieben werden kann: Die Konsole nennt es, und Käufe laufen über `Open.StoreVehicle`.

## Am Händler

```lua
Config.Interaction = {
    method = 'key',
    key = 38,
    keyLabel = 'E',
    range = 2.5,
    targetRadius = 1.0,
    icon = 'fa-solid fa-car',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'key'`: eine Taste am Händler drücken. `'target'`: ox_target oder qb-target. Läuft keines von beiden, wird die Taste genutzt. |
| `key`, `keyLabel` | Die [Control-ID](https://docs.fivem.net/docs/game-references/controls/) und was die Tastenanzeige zeigt. `38` ist `E`. |
| `range` | Meter vom Punkt des Händlers, in denen sich der Bildschirm öffnet. Wer weiter weggeht, schließt ihn. |
| `targetRadius`, `icon` | Target-Modus: die Größe der Zone, auf die du zielst, und das Icon der Option. |

Der Bildschirm öffnet sich nicht in einem Fahrzeug, und er schließt sich, wenn der Spieler stirbt.

```lua
Config.Ped = {
    default = 's_m_m_autoshop_01',
    scenario = 'WORLD_HUMAN_CLIPBOARD',
    spawnDistance = 60.0,
}

Config.Blip = {
    enabled = true,
    sprite = 326,
    color = 46,
    scale = 0.75,
    shortRange = true,
}
```

`Config.Ped` ist der Verkäufer: das Modell, was er tut und ab wie vielen Metern es ihn gibt. `Config.Blip` ist der Blip jedes Händlers mit `blip = true`.

## Server-Prüfungen

```lua
Config.Security = {
    rangeTolerance = 2.0,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `rangeTolerance` | Meter, die der Server über `Config.Interaction.range` hinaus erlaubt, weil die synchronisierte Position nachhängt. |
| `burst`, `perSecond` | Wie viele Anfragen ein Spieler auf einmal schicken darf und wie viele pro Sekunde nachgefüllt werden. |
| `invalidLimit`, `invalidWindow` | Fehlerhafte Anfragen innerhalb so vieler Sekunden. Über dem Limit werden die Anfragen des Spielers so lange ignoriert, und die Konsole nennt ihn. |

Ändere diese nur, wenn du weißt, warum.
