---
order: 4
---

# Items

Die fertigen Routen nutzen zwölf Items. Füge sie vor dem ersten Start in dein Inventar ein, oder ändere die Namen in `routes.lua` auf Items, die du schon hast. Etwa 15 Sekunden nach dem Start nennt die Serverkonsole jedes Item der Routen, das dein Inventar nicht kennt.

| Item | Name | Wofür |
|------|------|-------|
| `axe` | Axt | Werkzeug des Holzplatzes. Wird nicht verbraucht. |
| `pickaxe` | Spitzhacke | Werkzeug des Steinbruchs und der Erzmine. Wird nicht verbraucht. |
| `log` | Holz | Am Holzplatz gesammelt. Wird zu Holzkohle. Verkauf an den Exporthändler. |
| `stone` | Stein | Im Steinbruch gesammelt. Verkauf an den Exporthändler. |
| `iron_ore` | Eisenerz | In der Erzmine gesammelt. Wird zu Eisen. |
| `sulfur_ore` | Schwefelerz | In der Erzmine in einer von vier Runden gefunden. Wird zu Schwefel. |
| `charcoal` | Holzkohle | Im Kohlenmeiler hergestellt. Nötig für Stahl. Verkauf an den Exporthändler. |
| `iron` | Eisen | In der Gießerei hergestellt. Nötig für Stahl. Verkauf an den Exporthändler. |
| `steel` | Stahl | In der Gießerei hergestellt. Verkauf an den Exporthändler. |
| `sulfur` | Schwefel | In der Schwefelraffinerie hergestellt. Verkauf an den Exporthändler. |
| `orange` | Orange | Im Orangenhain gepflückt. Wird zu Orangensaft. Verkauf an den Obstgroßhändler. |
| `orange_juice` | Orangensaft | An der Saftpresse hergestellt. Verkauf an den Obstgroßhändler. |

Das Script gibt keine Werkzeuge aus. Verkaufe `axe` und `pickaxe` in einem Shop deines Servers, zum Beispiel in einem Baumarkt.

> [!IMPORTANT]
> Gib diesen Items keine Benutzen-Aktion. Farming zählt, nimmt und gibt sie nur.

Dem Script liegen keine Item-Bilder bei. Lege deine eigenen in den Bilderordner deines Inventars, benannt nach dem Item (`log.png`). Ohne Bild zeigen die Bildschirme ein Kisten-Symbol.

Die Einträge unten haben englische Namen. Ändere die `label`-Werte auf die deutschen Namen aus der Tabelle, wenn dein Server deutsch ist.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['axe'] = {
    label = 'Axe',
    weight = 2500,
    stack = false,
    description = 'For chopping wood',
},
['pickaxe'] = {
    label = 'Pickaxe',
    weight = 3000,
    stack = false,
    description = 'For mining stone and ore',
},
['log'] = {
    label = 'Log',
    weight = 2000,
    stack = true,
},
['stone'] = {
    label = 'Stone',
    weight = 1500,
    stack = true,
},
['iron_ore'] = {
    label = 'Iron ore',
    weight = 1500,
    stack = true,
},
['sulfur_ore'] = {
    label = 'Sulfur ore',
    weight = 1000,
    stack = true,
},
['charcoal'] = {
    label = 'Charcoal',
    weight = 300,
    stack = true,
},
['iron'] = {
    label = 'Iron',
    weight = 1000,
    stack = true,
},
['steel'] = {
    label = 'Steel',
    weight = 1000,
    stack = true,
},
['sulfur'] = {
    label = 'Sulfur',
    weight = 500,
    stack = true,
},
['orange'] = {
    label = 'Orange',
    weight = 150,
    stack = true,
},
['orange_juice'] = {
    label = 'Orange juice',
    weight = 400,
    stack = true,
},
```

Deine `items.lua` enthält vielleicht schon einige dieser Namen (`iron` und `steel` sind verbreitet). Behalte dann deinen Eintrag und lass unseren weg.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
axe          = { name = 'axe', label = 'Axe', weight = 2500, type = 'item', image = 'axe.png', unique = true, useable = false, shouldClose = false, description = 'For chopping wood' },
pickaxe      = { name = 'pickaxe', label = 'Pickaxe', weight = 3000, type = 'item', image = 'pickaxe.png', unique = true, useable = false, shouldClose = false, description = 'For mining stone and ore' },
log          = { name = 'log', label = 'Log', weight = 2000, type = 'item', image = 'log.png', unique = false, useable = false, shouldClose = false, description = 'A log of wood' },
stone        = { name = 'stone', label = 'Stone', weight = 1500, type = 'item', image = 'stone.png', unique = false, useable = false, shouldClose = false, description = 'A block of stone' },
iron_ore     = { name = 'iron_ore', label = 'Iron ore', weight = 1500, type = 'item', image = 'iron_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to smelt into iron' },
sulfur_ore   = { name = 'sulfur_ore', label = 'Sulfur ore', weight = 1000, type = 'item', image = 'sulfur_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to refine into sulfur' },
charcoal     = { name = 'charcoal', label = 'Charcoal', weight = 300, type = 'item', image = 'charcoal.png', unique = false, useable = false, shouldClose = false, description = 'Burnt from logs' },
iron         = { name = 'iron', label = 'Iron', weight = 1000, type = 'item', image = 'iron.png', unique = false, useable = false, shouldClose = false, description = 'A bar of iron' },
steel        = { name = 'steel', label = 'Steel', weight = 1000, type = 'item', image = 'steel.png', unique = false, useable = false, shouldClose = false, description = 'A bar of steel' },
sulfur       = { name = 'sulfur', label = 'Sulfur', weight = 500, type = 'item', image = 'sulfur.png', unique = false, useable = false, shouldClose = false, description = 'Refined sulfur' },
orange       = { name = 'orange', label = 'Orange', weight = 150, type = 'item', image = 'orange.png', unique = false, useable = false, shouldClose = false, description = 'Fresh from the tree' },
orange_juice = { name = 'orange_juice', label = 'Orange juice', weight = 400, type = 'item', image = 'orange_juice.png', unique = false, useable = false, shouldClose = false, description = 'Pressed from oranges' },
```

## QBCore

QBCore hält seine Items in `qb-core/shared/items.lua`. `iron` und `steel` bringt es schon mit: Behalte diese. Füge die anderen zehn in die Tabelle `QBCore.Shared.Items` ein:

```lua
axe          = { name = 'axe', label = 'Axe', weight = 2500, type = 'item', image = 'axe.png', unique = true, useable = false, shouldClose = false, description = 'For chopping wood' },
pickaxe      = { name = 'pickaxe', label = 'Pickaxe', weight = 3000, type = 'item', image = 'pickaxe.png', unique = true, useable = false, shouldClose = false, description = 'For mining stone and ore' },
log          = { name = 'log', label = 'Log', weight = 2000, type = 'item', image = 'log.png', unique = false, useable = false, shouldClose = false, description = 'A log of wood' },
stone        = { name = 'stone', label = 'Stone', weight = 1500, type = 'item', image = 'stone.png', unique = false, useable = false, shouldClose = false, description = 'A block of stone' },
iron_ore     = { name = 'iron_ore', label = 'Iron ore', weight = 1500, type = 'item', image = 'iron_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to smelt into iron' },
sulfur_ore   = { name = 'sulfur_ore', label = 'Sulfur ore', weight = 1000, type = 'item', image = 'sulfur_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to refine into sulfur' },
charcoal     = { name = 'charcoal', label = 'Charcoal', weight = 300, type = 'item', image = 'charcoal.png', unique = false, useable = false, shouldClose = false, description = 'Burnt from logs' },
sulfur       = { name = 'sulfur', label = 'Sulfur', weight = 500, type = 'item', image = 'sulfur.png', unique = false, useable = false, shouldClose = false, description = 'Refined sulfur' },
orange       = { name = 'orange', label = 'Orange', weight = 150, type = 'item', image = 'orange.png', unique = false, useable = false, shouldClose = false, description = 'Fresh from the tree' },
orange_juice = { name = 'orange_juice', label = 'Orange juice', weight = 400, type = 'item', image = 'orange_juice.png', unique = false, useable = false, shouldClose = false, description = 'Pressed from oranges' },
```

Lege die Bilder in `qb-inventory/html/images/`, benannt wie in `image` (`log.png`). Die Bildschirme von Farming zeigen sie auch von dort. Starte den Server danach neu: QBCore liest seine Items beim Start.

QBCore mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

## ESX

Das Standard-Inventar von ESX hält seine Items in der Datenbank. Seine Gewichte sind kleine ganze Zahlen (ein Spieler trägt im Standard 24):

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('axe', 'Axe', 2, 0, 1),
    ('pickaxe', 'Pickaxe', 3, 0, 1),
    ('log', 'Log', 2, 0, 1),
    ('stone', 'Stone', 1, 0, 1),
    ('iron_ore', 'Iron ore', 1, 0, 1),
    ('sulfur_ore', 'Sulfur ore', 1, 0, 1),
    ('charcoal', 'Charcoal', 1, 0, 1),
    ('iron', 'Iron', 1, 0, 1),
    ('steel', 'Steel', 1, 0, 1),
    ('sulfur', 'Sulfur', 1, 0, 1),
    ('orange', 'Orange', 1, 0, 1),
    ('orange_juice', 'Orange juice', 1, 0, 1);
```

Mit diesen Gewichten werden aus 2 Holz (Gewicht 4) 3 Holzkohle (Gewicht 3), eine Runde passt also immer. Wenn du die Gewichte änderst, lass jedes Produkt eines Rezepts nicht schwerer sein als die Waren, aus denen es entsteht. Sonst kann ein Spieler mit vollen Taschen nicht verarbeiten: Das Produkt passt nicht, die Waren kommen zurück und die Arbeit stoppt.

ESX mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

## Andere Inventare

Füge die zwölf Items so hinzu, wie dein Inventar es beschreibt, ohne Benutzen-Aktion.

## Markiertes Geld

Ein Ankäufer, der in Schwarzgeld zahlen soll, nutzt `pay = 'black'` in `routes.lua`. Das ist das Schwarzgeld-Konto von di_core: das Item `black_money` auf Qbox, markiertes Geld auf QBCore (das Item `markedbills`, jede Tasche trägt ihren Wert), das Schwarzgeld-Konto auf ESX. Dafür brauchst du kein zusätzliches Item.

Ein Ankäufer kann auch mit jedem anderen Item bezahlen (`pay = { item = 'marked_bills' }`), ein Item pro Geldeinheit. Dieses Item muss es in deinem Inventar geben. Nutze `markedbills` von QBCore nicht so: Der Ankäufer gäbe eine Tasche pro Dollar aus, und keine davon trüge einen Wert. Auf QBCore zahlst du Schwarzgeld mit `pay = 'black'`.
