---
order: 2
---

# Items

Meth Cooking arbeitet mit Items deines Inventars: dem Labor-Set, den Zutaten, dem Gas, einer Gasmaske, dem Blech, das eine Charge ergibt, und den Tüten, in die es verpackt wird. Lege sie einmal an, mit den Namen unten oder mit deinen eigenen. Alle sind erfundene Namen eines Spiels.

## Die Items

| Item | Label | Wofür | Benutzbar |
|------|-------|-------|-----------|
| `lab_kit` | Labor-Set | Wird einmal in ein Fahrzeug eingebaut und macht es zum Labor | ja |
| `lab_base` | Aschwurz-Basis | Zutat: 2 pro Charge, kommt im ersten Schritt dazu | nein |
| `lab_solvent` | Grauwasser-Lösung | Zutat: 1 pro Charge | nein |
| `lab_reagent` | Glut-Reagenz | Zutat: 1 pro Charge | nein |
| `lab_salt` | Tarnsalz | Zutat: 1 pro Charge, kommt im letzten Schritt dazu | nein |
| `lab_gas` | Gasflasche | Das Gas des Brenners: 1 pro Charge | nein |
| `gas_mask` | Gasmaske | Schützt vor den Dämpfen, solange du sie dabeihast, wird nicht verbraucht | nein |
| `meth_tray_low` | Kristallblech (niedrige Güte) | Eine Charge unter 50 % Reinheit | ja |
| `meth_tray_mid` | Kristallblech (mittlere Güte) | Eine Charge ab 50 % Reinheit | ja |
| `meth_tray_high` | Kristallblech (hohe Güte) | Eine Charge ab 80 % Reinheit | ja |
| `plastic_bag` | Plastiktüte | Verpacken: 1 Blech und 10 Tüten ergeben 10 abgepackte Tüten | nein |
| `meth_bag_low` | Kristalltüte (niedrige Güte) | Abgepackt, wird an die Abnehmer verkauft | nein |
| `meth_bag_mid` | Kristalltüte (mittlere Güte) | Abgepackt, wird an die Abnehmer verkauft | nein |
| `meth_bag_high` | Kristalltüte (hohe Güte) | Abgepackt, wird an die Abnehmer verkauft | nein |

"Benutzbar" heißt: Der Spieler benutzt es aus dem Inventar, das Set zum Einbauen, ein Blech zum Verpacken. Das Script meldet diese Items selbst bei deinem Framework an: Du legst sie nur an.

Jeder Name steht in der `config.lua`. Hat dein Server schon eine Plastiktüte, eine Gasflasche oder eine Gasmaske, trägst du den Namen dieses Items in die Config ein und lässt das Item oben weg. Siehe [Konfiguration](./configuration.md).

Zwei weitere Items gibt es nur mit bestimmten Einstellungen:

| Item | Label | Wann |
|------|-------|------|
| `meth_tray`, `meth_bag` | Kristallblech, Kristalltüte | Mit `Config.Purity.metadata = true` (ox_inventory): Ein Blech-Item und ein Tüten-Item tragen die Reinheit, und die sechs Güte-Items oben werden nicht gebraucht. Siehe [Reinheit auf dem Item](#reinheit-auf-dem-item). |
| `marked_bills` | Markierte Scheine | Nur wenn die Abnehmer mit einem Item zahlen (`Config.Buyers.item`). Nicht auf QBCore, siehe [QBCore](#qbcore). |

Etwa 15 Sekunden nach dem Start nennt die Server-Konsole jedes Item, das die Config nutzt und dein Inventar nicht kennt.

> [!NOTE]
> Das Script liefert keine Item-Bilder mit. Lege eigene Bilder unter den Item-Namen ab, so wie dein Inventar es dokumentiert.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['lab_kit'] = {
    label = 'Labor-Set',
    weight = 8000,
    stack = false,
    close = true,
    description = 'Brenner, Glasgeräte und Schläuche. Passt ins Heck eines Campers.',
},
['lab_base'] = {
    label = 'Aschwurz-Basis',
    weight = 500,
    stack = true,
    close = true,
    description = 'Ein graues Pulver. Der Anfang jeder Charge.',
},
['lab_solvent'] = {
    label = 'Grauwasser-Lösung',
    weight = 800,
    stack = true,
    close = true,
    description = 'Ein Kanister mit trüber Flüssigkeit.',
},
['lab_reagent'] = {
    label = 'Glut-Reagenz',
    weight = 300,
    stack = true,
    close = true,
    description = 'Glimmt schwach. Halte es von Hitze fern, bis es so weit ist.',
},
['lab_salt'] = {
    label = 'Tarnsalz',
    weight = 300,
    stack = true,
    close = true,
    description = 'Lässt die Kristalle wachsen.',
},
['lab_gas'] = {
    label = 'Gasflasche',
    weight = 2000,
    stack = true,
    close = true,
    description = 'Genug Gas für eine Charge.',
},
['gas_mask'] = {
    label = 'Gasmaske',
    weight = 600,
    stack = false,
    close = true,
    description = 'Hält die Dämpfe eines Labors ab.',
},
['meth_tray_low'] = {
    label = 'Kristallblech (niedrige Güte)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'Eine trübe Charge. Zerbrich sie und verpacke sie.',
},
['meth_tray_mid'] = {
    label = 'Kristallblech (mittlere Güte)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'Eine ordentliche Charge. Zerbrich sie und verpacke sie.',
},
['meth_tray_high'] = {
    label = 'Kristallblech (hohe Güte)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'Eine klare Charge. Zerbrich sie und verpacke sie.',
},
['plastic_bag'] = {
    label = 'Plastiktüte',
    weight = 5,
    stack = true,
    close = true,
    description = 'Eine leere Tüte.',
},
['meth_bag_low'] = {
    label = 'Kristalltüte (niedrige Güte)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Verpackt und bereit zum Verkauf.',
},
['meth_bag_mid'] = {
    label = 'Kristalltüte (mittlere Güte)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Verpackt und bereit zum Verkauf.',
},
['meth_bag_high'] = {
    label = 'Kristalltüte (hohe Güte)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Verpackt und bereit zum Verkauf.',
},
```

> [!IMPORTANT]
> Gib diesen Items in ox_inventory keinen `client`- oder `server`-Block. Das Benutzen muss beim Framework ankommen, wo Meth Cooking es anmeldet.

### Reinheit auf dem Item

Mit ox_inventory kann die Reinheit einer Charge auf dem Blech und auf den Tüten stehen:

```lua
Config.Purity.metadata = true
```

Eine Charge ergibt dann das einfache Item `meth_tray` mit `purity` (gerundet auf `Config.Purity.step`) und einer `description` wie `Reinheit: 85 %`, die ox_inventory am Item anzeigt. Das Verpacken gibt die Reinheit an `meth_bag` weiter, und die Abnehmer zahlen danach. Items unterschiedlicher Reinheit stapeln nicht. Lege diese zwei Items an statt der sechs Güte-Items:

```lua
['meth_tray'] = {
    label = 'Kristallblech',
    weight = 1000,
    stack = true,
    close = true,
    description = 'Zerbrich es und verpacke es.',
},
['meth_bag'] = {
    label = 'Kristalltüte',
    weight = 100,
    stack = true,
    close = true,
    description = 'Verpackt und bereit zum Verkauf.',
},
```

Mit jedem anderen Inventar wird die Einstellung übergangen, die drei Güten werden genutzt, und die Konsole sagt das beim Start.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
lab_kit = { name = 'lab_kit', label = 'Labor-Set', weight = 8000, type = 'item', image = 'lab_kit.png', unique = true, useable = true, shouldClose = true, description = 'Brenner, Glasgeräte und Schläuche. Passt ins Heck eines Campers.' },
lab_base = { name = 'lab_base', label = 'Aschwurz-Basis', weight = 500, type = 'item', image = 'lab_base.png', unique = false, useable = false, shouldClose = true, description = 'Ein graues Pulver. Der Anfang jeder Charge.' },
lab_solvent = { name = 'lab_solvent', label = 'Grauwasser-Lösung', weight = 800, type = 'item', image = 'lab_solvent.png', unique = false, useable = false, shouldClose = true, description = 'Ein Kanister mit trüber Flüssigkeit.' },
lab_reagent = { name = 'lab_reagent', label = 'Glut-Reagenz', weight = 300, type = 'item', image = 'lab_reagent.png', unique = false, useable = false, shouldClose = true, description = 'Glimmt schwach. Halte es von Hitze fern, bis es so weit ist.' },
lab_salt = { name = 'lab_salt', label = 'Tarnsalz', weight = 300, type = 'item', image = 'lab_salt.png', unique = false, useable = false, shouldClose = true, description = 'Lässt die Kristalle wachsen.' },
lab_gas = { name = 'lab_gas', label = 'Gasflasche', weight = 2000, type = 'item', image = 'lab_gas.png', unique = false, useable = false, shouldClose = true, description = 'Genug Gas für eine Charge.' },
gas_mask = { name = 'gas_mask', label = 'Gasmaske', weight = 600, type = 'item', image = 'gas_mask.png', unique = true, useable = false, shouldClose = true, description = 'Hält die Dämpfe eines Labors ab.' },
meth_tray_low = { name = 'meth_tray_low', label = 'Kristallblech (niedrige Güte)', weight = 1000, type = 'item', image = 'meth_tray_low.png', unique = false, useable = true, shouldClose = true, description = 'Eine trübe Charge. Zerbrich sie und verpacke sie.' },
meth_tray_mid = { name = 'meth_tray_mid', label = 'Kristallblech (mittlere Güte)', weight = 1000, type = 'item', image = 'meth_tray_mid.png', unique = false, useable = true, shouldClose = true, description = 'Eine ordentliche Charge. Zerbrich sie und verpacke sie.' },
meth_tray_high = { name = 'meth_tray_high', label = 'Kristallblech (hohe Güte)', weight = 1000, type = 'item', image = 'meth_tray_high.png', unique = false, useable = true, shouldClose = true, description = 'Eine klare Charge. Zerbrich sie und verpacke sie.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastiktüte', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'Eine leere Tüte.' },
meth_bag_low = { name = 'meth_bag_low', label = 'Kristalltüte (niedrige Güte)', weight = 100, type = 'item', image = 'meth_bag_low.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
meth_bag_mid = { name = 'meth_bag_mid', label = 'Kristalltüte (mittlere Güte)', weight = 100, type = 'item', image = 'meth_bag_mid.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
meth_bag_high = { name = 'meth_bag_high', label = 'Kristalltüte (hohe Güte)', weight = 100, type = 'item', image = 'meth_bag_high.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
```

## QBCore

QBCore bringt keines dieser Items mit. Füge sie in die Tabelle `QBCore.Shared.Items` in `qb-core/shared/items.lua` ein:

```lua
lab_kit = { name = 'lab_kit', label = 'Labor-Set', weight = 8000, type = 'item', image = 'lab_kit.png', unique = true, useable = true, shouldClose = true, description = 'Brenner, Glasgeräte und Schläuche. Passt ins Heck eines Campers.' },
lab_base = { name = 'lab_base', label = 'Aschwurz-Basis', weight = 500, type = 'item', image = 'lab_base.png', unique = false, useable = false, shouldClose = true, description = 'Ein graues Pulver. Der Anfang jeder Charge.' },
lab_solvent = { name = 'lab_solvent', label = 'Grauwasser-Lösung', weight = 800, type = 'item', image = 'lab_solvent.png', unique = false, useable = false, shouldClose = true, description = 'Ein Kanister mit trüber Flüssigkeit.' },
lab_reagent = { name = 'lab_reagent', label = 'Glut-Reagenz', weight = 300, type = 'item', image = 'lab_reagent.png', unique = false, useable = false, shouldClose = true, description = 'Glimmt schwach. Halte es von Hitze fern, bis es so weit ist.' },
lab_salt = { name = 'lab_salt', label = 'Tarnsalz', weight = 300, type = 'item', image = 'lab_salt.png', unique = false, useable = false, shouldClose = true, description = 'Lässt die Kristalle wachsen.' },
lab_gas = { name = 'lab_gas', label = 'Gasflasche', weight = 2000, type = 'item', image = 'lab_gas.png', unique = false, useable = false, shouldClose = true, description = 'Genug Gas für eine Charge.' },
gas_mask = { name = 'gas_mask', label = 'Gasmaske', weight = 600, type = 'item', image = 'gas_mask.png', unique = true, useable = false, shouldClose = true, description = 'Hält die Dämpfe eines Labors ab.' },
meth_tray_low = { name = 'meth_tray_low', label = 'Kristallblech (niedrige Güte)', weight = 1000, type = 'item', image = 'meth_tray_low.png', unique = false, useable = true, shouldClose = true, description = 'Eine trübe Charge. Zerbrich sie und verpacke sie.' },
meth_tray_mid = { name = 'meth_tray_mid', label = 'Kristallblech (mittlere Güte)', weight = 1000, type = 'item', image = 'meth_tray_mid.png', unique = false, useable = true, shouldClose = true, description = 'Eine ordentliche Charge. Zerbrich sie und verpacke sie.' },
meth_tray_high = { name = 'meth_tray_high', label = 'Kristallblech (hohe Güte)', weight = 1000, type = 'item', image = 'meth_tray_high.png', unique = false, useable = true, shouldClose = true, description = 'Eine klare Charge. Zerbrich sie und verpacke sie.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastiktüte', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'Eine leere Tüte.' },
meth_bag_low = { name = 'meth_bag_low', label = 'Kristalltüte (niedrige Güte)', weight = 100, type = 'item', image = 'meth_bag_low.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
meth_bag_mid = { name = 'meth_bag_mid', label = 'Kristalltüte (mittlere Güte)', weight = 100, type = 'item', image = 'meth_bag_mid.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
meth_bag_high = { name = 'meth_bag_high', label = 'Kristalltüte (hohe Güte)', weight = 100, type = 'item', image = 'meth_bag_high.png', unique = false, useable = false, shouldClose = true, description = 'Verpackt und bereit zum Verkauf.' },
```

Lege die Bilder in `qb-inventory/html/images/`, benannt wie in `image` (`lab_kit.png`). Starte danach den Server neu: QBCore liest seine Items beim Start. QBCore mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

Abnehmer, die auf QBCore in Schwarzgeld zahlen: Lass `Config.Buyers.item = false` und setze `account = 'black'`. di_core zahlt dieses Konto in den markierten Scheinen von QBCore (`markedbills`) aus. Setze nicht `item = 'markedbills'`: Der Abnehmer gäbe eine Tasche pro Dollar aus, und keine davon trüge einen Wert.

## ESX-Standardinventar

In deiner Datenbank:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('lab_kit', 'Labor-Set', 8, 0, 1),
    ('lab_base', 'Aschwurz-Basis', 1, 0, 1),
    ('lab_solvent', 'Grauwasser-Lösung', 1, 0, 1),
    ('lab_reagent', 'Glut-Reagenz', 1, 0, 1),
    ('lab_salt', 'Tarnsalz', 1, 0, 1),
    ('lab_gas', 'Gasflasche', 2, 0, 1),
    ('gas_mask', 'Gasmaske', 1, 0, 1),
    ('meth_tray_low', 'Kristallblech (niedrige Güte)', 1, 0, 1),
    ('meth_tray_mid', 'Kristallblech (mittlere Güte)', 1, 0, 1),
    ('meth_tray_high', 'Kristallblech (hohe Güte)', 1, 0, 1),
    ('plastic_bag', 'Plastiktüte', 1, 0, 1),
    ('meth_bag_low', 'Kristalltüte (niedrige Güte)', 1, 0, 1),
    ('meth_bag_mid', 'Kristalltüte (mittlere Güte)', 1, 0, 1),
    ('meth_bag_high', 'Kristalltüte (hohe Güte)', 1, 0, 1);
```

Starte danach den Server neu: ESX liest seine Items beim Start.

## Andere Inventare und Standalone

Lege die Items so an, wie dein Inventar es dokumentiert, ohne eigene Benutzen-Aktion.

Auf Standalone hat di_core kein Framework, das benutzbare Items anmeldet. Fülle entweder den Hook `registerUsableItem` in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md#benutzbare-items)), oder rufe den Export aus der Benutzen-Aktion deines Inventars auf:

```lua
-- Server: benutzt ein Item des Scripts für einen Spieler. True, wenn das Item eines des Scripts ist.
exports.di_methlab:UseItem(source, 'lab_kit')
exports.di_methlab:UseItem(source, 'meth_tray_high')
```

## Woher die Zutaten kommen

Das Script nutzt die Items nur. Woher Spieler das Set, die Zutaten, das Gas und die Tüten bekommen, entscheidet dein Server, und damit auch, wie schwer eine Charge zu bekommen ist. Drei übliche Wege, die sich mischen lassen:

### Ein Shop

Ein Shop, der die Teile verkauft, nach denen niemand fragen würde. Mit [Item Shop](../item-shop/README.md) (`di_shops`) ist das ein weiterer Eintrag in der `shops.lua`:

```lua
FarmSupply = {
    name = 'Landhandel',
    blip = false,
    inventory = {
        { name = 'lab_solvent', price = 180 },
        { name = 'lab_gas', price = 250 },
        { name = 'plastic_bag', price = 2 },
        { name = 'gas_mask', price = 900 },
    },
    locations = {
        vec3(2748.0, 3473.0, 55.67),
    },
},
```

Das Format ist das der `data/shops.lua` von ox_inventory, derselbe Eintrag funktioniert also auch dort.

### Eine Route

Zutaten, die erst gesammelt und verarbeitet werden müssen. Mit [Farming](../farming/README.md) (`di_farming`) ist das eine weitere Route in der `routes.lua`: ein Feld, auf dem die Basis gepflückt wird, und ein Arbeiter, der Salz aus Stein kocht.

```lua
ashroot = {
    label = 'Aschwurz-Feld',
    spots = {
        {
            label = 'Aschwurz',
            tool = false,
            style = 'pick',
            gives = { { item = 'lab_base', min = 1, max = 2 } },
            stock = 12,
            seconds = 5,
            respawn = { 10, 15 },
            model = false,
            points = {
                vec3(2220.0, 5577.0, 53.8),
                vec3(2226.5, 5581.2, 53.9),
            },
        },
    },
    workers = {
        {
            label = 'Salzsieder',
            ped = 'a_m_m_hillbilly_01',
            coords = vec4(1392.5, 3606.7, 38.94, 200.0),
            recipes = {
                { needs = { { item = 'stone', amount = 3 } }, gives = { item = 'lab_salt', amount = 1 }, seconds = 8 },
            },
        },
    },
},
```

Die Koordinaten sind Beispiele: Setze die Punkte dorthin, wo deine Karte einen passenden Ort hat.

### Beute, Jobs und andere Scripts

Das Reagenz und das Set eignen sich gut für etwas Seltenes: Beute aus einem Raub, die Belohnung einer Gang-Mission, ein eigener Dealer. Jedes Script, das Items ausgibt, kann das, zum Beispiel auf dem Server:

```lua
DI.AddItem(source, 'lab_reagent', 1)
```

## Die Items für einen Test ausgeben

Gib sie dir mit dem Give-Befehl deines Inventars, zum Beispiel in ox_inventory:

```bash
/giveitem 1 lab_kit 1
/giveitem 1 lab_base 2
/giveitem 1 lab_solvent 1
/giveitem 1 lab_reagent 1
/giveitem 1 lab_salt 1
/giveitem 1 lab_gas 1
/giveitem 1 plastic_bag 10
```
