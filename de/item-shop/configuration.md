---
order: 2
---

# Konfiguration

Alle Einstellungen von Item Shop stehen in der `config.lua`. Woher die Shops kommen, steht unter [Deine Shops](./your-shops.md).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und im Shop-Fenster. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jeden Kauf in die Serverkonsole. |
| `Config.Source` | `'auto'` | Woher die Shops kommen: `'auto'`, `'ox_inventory'`, `'esx_shops'`, `'qb-shops'` oder `'config'`. |

## Das Shop-Fenster

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
    animate = true,
    categories = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe der Schaltfläche **Bezahlen** und von gedrücktem Plus und Minus. |
| `highlight` | Farbe der Preise und der Summe. |
| `currency` | Steht bei jedem Preis in Geld. |
| `numberLocale` | Zahlenformat: `'en-US'` zeigt `1,250`, `'de-DE'` zeigt `1.250`. |
| `scale` | Größe des Fensters. `1.0` ist die Größe, in der es für 1080p gestaltet wurde. Mit der Auflösung wächst es von selbst. |
| `animate` | `false`: das Fenster erscheint und ändert sich sofort, ohne Bewegung. |
| `categories` | `true` zeigt neben **Produkte** einen Knopf pro Kategorie, bei Shops, deren Quelle Kategorien hat. `false` zeigt alle Produkte in einer Liste. |

Das Fenster steht in der Mitte des Bildschirms: die Produkte allein, oder die Produkte zusammen mit dem Warenkorb, sobald das erste Item darin liegt.

## Bezahlung und Warenkorb

```lua
Config.Payment = { cash = true, bank = true }
Config.MaxQuantity = 100
Config.MaxLines = 20
Config.CloseAfterBuy = true
```

| Option | Bedeutung |
|--------|-----------|
| `Config.Payment` | Wie Items mit einem Preis in Geld bezahlt werden. `false` blendet eine Zahlungsart aus. Mit beiden wählt der Spieler links neben **Bezahlen**, Bargeld ist vorausgewählt. Mit einer steht die Schaltfläche allein. Items mit einem Preis in Schwarzgeld oder einem Item werden damit bezahlt. |
| `Config.MaxQuantity` | Die Höchstmenge eines Items pro Kauf. |
| `Config.MaxLines` | Die Höchstzahl verschiedener Items pro Kauf. |
| `Config.CloseAfterBuy` | Das Fenster schließt sich nach dem Bezahlen. Die Benachrichtigung zeigt weiterhin, was bezahlt wurde. |

## Bilder

```lua
Config.ImagePath = 'auto'
```

`'auto'` zeigt das Bild des Inventars zu jedem Item, so wie di_core es findet: das von ox_inventory (sein `inventory:imagepath` oder das eigene `client.image` eines Items), das von qs-inventory (`nui://qs-inventory/html/images/<item>.png`), mit qb-inventory die Datei aus dem Feld `image` des Items in den Shared Items von qb-core (in `nui://qb-inventory/html/images/`) oder das von di_inventory. Ein Item, zu dem das Inventar kein Bild hat (das ESX-Inventar hat keine), kommt aus `images/` von di_shops. Setze einen eigenen Pfad mit `%s` für den Item-Namen, zum Beispiel `'nui://my_images/items/%s.webp'`. Ein Item ohne Bild zeigt ein Warenkorb-Symbol.

## Ankauf

```lua
Config.BuyBack = {
    Ammunation = 0.5,
}
```

Ein Shop in dieser Liste kauft seine eigenen Waren zurück, hier für die Hälfte des Preises, ausgezahlt in bar. Die Liste ist im Standard leer, der Eintrag oben ist ein Beispiel. Der Schlüssel ist der Name des Shops in seiner Quelle: der Schlüssel in der `shops.lua` bei ox_inventory und `config`, die Zone bei esx_shops (`TwentyFourSeven`), bei qb-shops der erste Schlüssel der Orte, die einen Shop bilden (`247supermarket`, siehe [Deine Shops](./your-shops.md#qb-shops)). Das Fenster zeigt dann eine Liste **Ankauf** mit dem, was der Spieler dabeihat. **Verkaufen** verkauft alle Stücke eines Items. Ein Verkauf lässt den Warenkorb unverändert.

## Interaktion

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 2.0,
    targetIcon = 'fa-solid fa-basket-shopping',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'auto'` nutzt ox_target oder qb-target, wo der Shop Target-Zonen, einen Verkäufer oder Verkaufsautomaten hat, und überall sonst die Taste. `'key'` oder `'target'` erzwingt eines davon. |
| `key`, `keyLabel` | Control-ID der Taste (`38` ist `E`) und ihr Name im Hinweis. |
| `range` | Wie nah der Spieler an einem Tastenpunkt oder Verkaufsautomaten stehen muss. Auch die Reichweite des Targets an einem Verkaufsautomaten. |
| `targetIcon` | Icon der Target-Option. |

```lua
Config.Marker = {
    enabled = true,
    type = 27, color = { 9, 164, 252, 140 }, size = 0.8, drawDistance = 12.0,
}
```

Die Bodenmarkierung an jedem Tastenpunkt. Zonen von esx_shops mit `ShowMarker = false` haben keine.

## Die eigene Shop-Liste

Die `shops.lua` enthält die Shops für `Config.Source = 'config'`. Sie nutzt das Format von ox_inventory, du kannst also einen Shop aus ox_inventory einfügen:

```lua
Shops = {
    General = {
        name = '24/7 Supermarket',
        blip = { id = 59, colour = 69, scale = 0.8 },
        inventory = {
            { name = 'water', price = 10 },
            { name = 'lockpick', price = 150, currency = 'black_money' },
            { name = 'WEAPON_PISTOL', price = 1000, license = 'weapon' },
        },
        locations = {
            vec3(25.7, -1347.3, 29.49),
        },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `name` | Der Titel des Fensters und des Blips. |
| `blip` | `id` (Sprite), `colour`, `scale`; lass es weg für keinen Blip. |
| `inventory` | Die Items: `name`, `price` und optional `currency` (`'black_money'`, das Schwarzgeld von di_core, auf QBCore die Marked Bills, oder ein Item), `license`, `grade` (Mindestrang im Job), `metadata`, `count` (Bestand), `category`. Wo die Frameworks ein Item verschieden nennen, nimmt `name` einen Namen pro Framework und ein `default` für den Rest: `{ qbcore = 'water_bottle', default = 'water' }` (Schlüssel `qbox`, `qbcore`, `esx`, `standalone`). |
| `locations` | Wo der Shop mit der Taste öffnet. |
| `targets` | Optionale Target-Zonen, wie in ox_inventory: `loc`, `length`, `width`, `heading`, `minZ`, `maxZ`, `distance`, dazu `ped` und `scenario` für einen Verkäufer. |
| `model` | Optionale Verkaufsautomaten: Jedes Prop dieser Modelle ist der Shop, zum Beispiel ``{ `prop_vend_soda_01`, `prop_vend_water_01` }``. Siehe [Verkaufsautomaten](./your-shops.md#verkaufsautomaten). |
| `groups` | Nur diese Jobs oder Gangs: ein Name (`'police'`), eine Liste von Namen (`{ 'police', 'sheriff' }`, jeder Rang) oder Namen mit Mindestrang (`{ police = 0, ambulance = 2 }`). Gangs gibt es nur auf Qbox und QBCore. |

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 3.0,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Der Client nennt nur den Shop, die Items nach ihrer Stelle darin, die Menge und die Zahlungsart. Den Rest erledigt der Server:

- Er berechnet den Warenkorb aus der Liste des Shops, nie aus dem Fenster.
- Er prüft noch einmal, dass der Spieler an der Theke dieses Shops steht (`range` plus `rangeTolerance`), zu dessen Job-Gruppe gehört und Rang und Lizenz hat, die ein Item braucht.
- Er prüft Bestand, Geld und Platz in den Taschen, bevor sich etwas bewegt. Direkt bevor er das Geld nimmt, reserviert er den Bestand, damit nicht zwei Spieler das letzte Stück kaufen.
- Er übergibt die Items Zeile für Zeile und zählt, was angekommen ist. Angekommene Items werden nie zurückgenommen. Was nicht gepasst hat (die Taschen wurden mittendrin voll, oder das Inventar nahm nur einen Teil einer Zeile), wird mit derselben Zahlungsart erstattet und geht zurück in den Bestand. Der Spieler bekommt eine Meldung mit dem, was nicht gepasst hat und was zurückkam. Hat gar nichts gepasst, bleibt das Fenster mit dem Warenkorb offen.
- Eine fehlgeschlagene Erstattung steht immer in Rot in der Serverkonsole, mit Name, Server-ID und Identifier des Spielers und dem Betrag, damit du ihn von Hand zurückgeben kannst. Der Spieler wird gebeten, sich an dein Team zu wenden.
- An einem Verkaufsautomaten kommt dessen Position aus dem Spiel des Spielers (siehe [Verkaufsautomaten](./your-shops.md#verkaufsautomaten)). Der Server prüft das Modell und bindet den Spieler an diese Position.
- Ein Fenster, das 5 Minuten niemand nutzt, wird vergessen. Jeder Kauf oder Verkauf zählt als Nutzung. Danach schließt der nächste Klick das Fenster mit der Meldung, es noch einmal zu öffnen.
- Höchstens `Config.MaxLines` Items und `Config.MaxQuantity` von jedem pro Kauf.
- Eine Anfrage zur selben Zeit. `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde. Fehlerhafte Anfragen über `invalidLimit` innerhalb von `invalidWindow` Sekunden werden so lange ignoriert.
