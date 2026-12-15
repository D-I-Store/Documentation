---
order: 2
---

# Konfiguration

Jede Einstellung steht in `config.lua`: die Orte, wer sie benutzen darf, das Geld, die Gebühren, die Preisgrenzen und die Sperrliste. Starte `di_marketplace` nach einer Änderung neu.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Bildschirm. `'auto'` nimmt di_cores `Config.Locale`. Oder nenne eine Datei aus `locales/`: `'en'`, `'de'`. |
| `Config.Debug` | `false` | Schreibt in die Server-Konsole, was das Script tut, und die Standardzeilen von `Open.Log`. Lass es auf einem Live-Server aus. |
| `Config.ImagePath` | `'auto'` | Wo der Bildschirm die Bilder der Items findet, siehe [Bilder](#bilder). |

## Das Aussehen

```lua
Config.Look = {
    currency = '$',
}
```

| Option | Bedeutung |
|--------|-----------|
| `currency` | Das Zeichen vor jedem Preis, auf dem Bildschirm und in den Nachrichten: `'$'`, `'€'`, ... `''` zeigt keins. |

## Bedienung

```lua
Config.Interaction = 'auto'
Config.Key = { control = 38, label = 'E' }
Config.TargetIcon = 'fa-solid fa-store'
```

| Option | Bedeutung |
|--------|-----------|
| `Config.Interaction` | `'auto'`: wie [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion) es sagt. Standard: der Tasten-Hinweis, solange di_interact installiert ist, sonst das Target von di_core (ox_target), wenn eines läuft. `'target'`: nur das Target (der Tasten-Hinweis, wenn kein Target läuft). `'key'`: immer der Tasten-Hinweis. |
| `Config.Key` | Der Tasten-Hinweis: die Control-ID (`38` ist `E`) und der Buchstabe im Hinweis. |
| `Config.TargetIcon` | Das Icon der Target-Option (Font Awesome). |

Der Hinweis lautet `[E] <label> öffnen`, mit dem Beispiel `[E] Marketplace öffnen`. Er verschwindet, solange der Spieler in einem Fahrzeug sitzt. Mit einem Target sitzt die Option am Händler; ein Ort ohne Händler bekommt stattdessen eine kleine Zone.

## Entfernungen

```lua
Config.Distance = {
    interact = 2.0,
    use = 5.0,
    spawn = 60.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `interact` | Meter vom Ort, ab denen der Tasten-Hinweis und das Target erscheinen. |
| `use` | Meter vom Ort, in denen der Bildschirm offen bleibt. Der Server prüft das bei jeder Anfrage. Wer weiter weggeht, dem wird der Bildschirm geschlossen. |
| `spawn` | Meter vom Ort, ab denen sein Händler (Ped oder Prop) im Spiel des Spielers steht. |

## Der Befehl

```lua
Config.Command = {
    enabled = false,
    name = 'marketplace',
}
```

Mit `enabled = true` öffnet `/marketplace` den Marktplatz überall, wo der Spieler steht. `Config.Access` entscheidet weiter, wer ihn benutzen darf. Standardmäßig aus: Der Marktplatz öffnet sich an seinen Orten.

## Zugang

```lua
Config.Access = {
    jobs = nil,
    gangs = nil,
    ace = nil,
}
```

Wer den Marktplatz überhaupt benutzen darf, an jedem Ort und mit dem Befehl. Überall `nil`: alle.

| Option | Bedeutung |
|--------|-----------|
| `jobs` | Ein Job-Filter von di_core: `'police'`, `{ 'police', 'ambulance' }` oder `{ police = 2 }` (Name = niedrigster Rang). |
| `gangs` | Ein Gang-Filter in denselben Formen (Qbox). Mit `jobs` und `gangs` reicht eins von beiden. |
| `ace` | Eine Ace-Berechtigung, zum Beispiel `'marketplace.use'`. Mit `jobs` oder `gangs` braucht es das Ace zusätzlich. |

Ein Filter mit einem Fehler öffnet den Marktplatz nie für alle: Niemand besteht ihn, bis er korrigiert ist, und die Konsole sagt es.

## Orte

```lua
Config.Locations = {
    {
        id = 'legion',
        label = 'Marketplace',
        coords = vec4(195.17, -933.77, 30.69, 144.5),
        ped = { model = 'a_m_y_business_03' },
        prop = false,
        blip = { sprite = 605, color = 2, scale = 0.7 },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `id` | Ein eigener Name: Buchstaben, Ziffern, `_` und `-`. Nicht `command`. |
| `label` | Der Name im Hinweis und am Blip. |
| `coords` | `vec4(x, y, z, heading)` des Ortes. Ein Ped steht dort mit Blick nach `heading`. |
| `ped` | `{ model = '...' }`: eine Person, die dort steht, eingefroren und unverwundbar, nur solange ein Spieler in der Nähe ist. `false`: keine. |
| `prop` | `{ model = '...' }`: ein Objekt statt einer Person. `false`: keins. Ein Ort hat ein Ped oder ein Prop, nicht beides. |
| `blip` | `{ sprite, color, scale, label }`: eine Markierung auf der Karte. Ohne `label` das `label` des Ortes. `false`: keine. |
| `jobs`, `gangs`, `ace` | Optional: dieselben Filter wie `Config.Access`, nur für diesen Ort. Wer sie nicht besteht, sieht den Ort gar nicht. |

Alle Orte teilen sich denselben Markt: Ein Angebot von einem Ort ist an allen im Verkauf.

> [!IMPORTANT]
> Stell dich im Spiel an den Ort und nimm die Koordinaten deines Charakters für `coords`. Der Ort im Beispiel ist ein Anfang: Prüf, dass der Händler auf deiner Karte gut steht.

## Geld

```lua
Config.Money = {
    account = 'bank',
    payout = 'bank',
}
```

| Option | Bedeutung |
|--------|-----------|
| `account` | Womit ein Käufer bezahlt, und wovon die Angebotsgebühr genommen wird. Ein Name aus di_cores `Config.Accounts`: `'cash'`, `'bank'`, `'black'`. |
| `payout` | Wohin das Geld des Verkäufers geht. |

## Gebühren

```lua
Config.Fee = {
    percent = 5,
    listing = 0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `percent` | Der Teil jedes Verkaufs, den der Marktplatz behält, genommen vom Geld des Verkäufers. Kommazahlen gehen (`2.5`). Die Gebühr wird auf eine ganze Zahl abgerundet: Ein Verkauf über 19 bei 5 % zahlt dem Verkäufer 19. `0`: keine. |
| `listing` | Ein fester Betrag, den der Verkäufer beim Erstellen eines Angebots zahlt. Er wird beim Zurückziehen nicht erstattet. `0`: keiner. |

Der Käufer zahlt immer den Preis des Angebots. Der Verkäufer bekommt diesen Preis minus die Gebühr.

## Preise

```lua
Config.Prices = {
    min = 1,
    max = 1000000,
    items = {},
}
```

Der Preis pro Stück, den ein Verkäufer verlangen darf: ganze Zahlen von `min` bis `max` (höchstens 1.000.000.000). Unter `items` kann ein Item eigene Grenzen haben:

```lua
items = {
    water = { min = 5, max = 50 },
},
```

Das Beispiel steht als Kommentar in `config.lua`. Kopiere es zwischen die Klammern von `items` und entferne das `-- `.

## Angebote

```lua
Config.Listings = {
    max = 20,
    maxQuantity = 1000,
}
```

| Option | Bedeutung |
|--------|-----------|
| `max` | Angebote, die ein Spieler gleichzeitig haben darf (1 bis 1000). |
| `maxQuantity` | Stück, die ein Angebot haben und ein Kauf nehmen darf (1 bis 10000). |

## Die Marktdaten

```lua
Config.Market = {
    historyDays = 7,
    keepDays = 90,
    historyRows = 50,
    maxOffers = 100,
}
```

| Option | Bedeutung |
|--------|-----------|
| `historyDays` | Wie viele Tage die Diagramme zeigen: **Marktwert des Items** und **Dein Handel** (1 bis 90). |
| `keepDays` | Verkäufe, die älter sind, werden bei jedem Start gelöscht. Der Tab Verlauf und die Diagramme lesen sie. `false`: für immer behalten. Nie weniger als `historyDays`. |
| `historyRows` | Wie viele Verkäufe und Käufe der Tab Verlauf listet. |
| `maxOffers` | Wie viele Angebote eines Items der Tab Marktplatz listet, das günstigste zuerst. |

Ein Tag ist ein Tag auf der Uhr des Servers.

## Sperrliste

```lua
Config.Blacklist = {}
```

Items, die nie angeboten werden können: `{ [name] = true }`. Sie erscheinen nicht im Feld Inventar des Bildschirms. Standardmäßig leer: Jedes Item kann angeboten werden. Das Beispiel unter der Tabelle in `config.lua`:

```lua
Config.Blacklist = {
    id_card = true,
}
```

Für eine Regel, die von mehr als dem Namen abhängt (gestohlene Items, ein Feld der Metadaten), nimm `Open.CanList`, siehe [Anpassung](./customization.md#server-hooks).

## Kategorien

```lua
Config.Categories = {
    { id = 'weapons', prefixes = { 'weapon_' } },
    { id = 'ammo', prefixes = { 'ammo' } },
    { id = 'items' },
}
```

Die Arten der Liste **Alle Items** und der Spalte **Typ**, in dieser Reihenfolge. Ein Item bekommt die erste Kategorie, zu der es passt.

| Feld | Bedeutung |
|------|-----------|
| `id` | Ein eigener Name. Der Name auf dem Bildschirm ist der Text `category_<id>` der Sprachdateien. |
| `label` | Optional: ein Name auf dem Bildschirm, der den Text der Sprachdateien ersetzt, in jeder Sprache. |
| `items` | Eine Liste von Item-Namen. |
| `prefixes` | Eine Liste von Namensanfängen, zum Beispiel `'weapon_'` für jede Waffe. |

Eine Kategorie ohne `items` und `prefixes` nimmt jedes Item, das keine Kategorie davor genommen hat. Ein Item, das zu keiner passt, bekommt die letzte Kategorie.

## Bilder

`Config.ImagePath = 'auto'` zeigt die eigenen Bilder deines Inventars, so wie di_core sie findet: die von di_inventory, ox_inventory oder qs-inventory. Das ESX-Standardinventar hat keine Bilder: Dann nimmt der Bildschirm den Ordner `images/` von di_marketplace. Leg deine Bilder dort als `<item>.png` ab. Setz einen eigenen Pfad mit `%s` für den Item-Namen, zum Beispiel `'nui://my_inventory/html/images/%s.png'`: Er gilt dann für jedes Item. Ein Item ohne Bild zeigt ein Kisten-Symbol.

## Sicherheit

```lua
Config.Security = {
    burst = 20,
    perSecond = 5,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `burst` | Anfragen, die ein Spieler auf einmal senden darf. |
| `perSecond` | Anfragen, die ein Spieler danach pro Sekunde senden darf. |
| `invalidLimit` | Fehlerhafte Anfragen (ein unverändertes Spiel sendet sie nie), bevor der Spieler ignoriert wird. |
| `invalidWindow` | Sekunden, in denen die fehlerhaften Anfragen gezählt werden, und wie lange der Spieler ignoriert wird. |

Die Standardwerte passen für jeden normalen Spieler.
