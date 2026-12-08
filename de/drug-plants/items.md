---
order: 2
---

# Items

Drug Plants arbeitet mit Items deines Inventars: Samen, Wasser, Dünger, ein Erntewerkzeug, die Ernte selbst und das, worin sie verpackt wird. Lege sie einmal an, mit den Namen unten oder mit deinen eigenen.

## Die Items

| Item | Label | Wofür | Benutzbar |
|------|-------|-------|-----------|
| `seed_meadow_green` | Wiesengrün-Samen | Pflanzt eine Wiesengrün-Pflanze | ja |
| `seed_harbour_blue` | Hafenblau-Samen | Pflanzt eine Hafenblau-Pflanze | ja |
| `seed_amber_field` | Bernsteinfeld-Samen | Pflanzt eine Bernsteinfeld-Pflanze | ja |
| `seed_citrus_hill` | Zitrushügel-Samen | Pflanzt eine Zitrushügel-Pflanze | ja |
| `seed_dusk_violet` | Abendviolett-Samen | Pflanzt eine Abendviolett-Pflanze | ja |
| `plant_water` | Gießkanne | Einmal Gießen, wird verbraucht | ja |
| `plant_fertilizer` | Dünger | Eine Portion, wird verbraucht | ja |
| `plant_pot` | Pflanztopf | Nur mit `Config.Planting.pot.required = true` | nein |
| `garden_shears` | Gartenschere | Das Erntewerkzeug, wird nicht verbraucht | nein |
| `weed_bud` | Blüte | Was die fünf Sorten geben | nein |
| `plastic_bag` | Plastiktüte | Verpacken: 5 Blüten und 1 Tüte ergeben 1 abgepackte Tüte | nein |
| `weed_bag` | Abgepackte Tüte | Die verpackte Ernte, die die Abnehmer kaufen | nein |
| `packing_table` | Packtisch | Verpackt überall, wo der Spieler steht, wird nicht verbraucht | ja |

"Benutzbar" heißt: Der Spieler benutzt es aus dem Inventar. Diese Items meldet das Script selbst bei deinem Framework an, du legst sie nur an.

Jeder Name steht in der `config.lua`. Hat dein Server schon eine Wasserflasche, eine Plastiktüte oder eine Schere, trägst du den Namen dieses Items in die Config ein und lässt das Item von oben weg. Siehe [Konfiguration](./configuration.md).

Etwa 15 Sekunden nach dem Start nennt die Serverkonsole jedes Item aus der Config, das dein Inventar nicht kennt.

> [!NOTE]
> Das Script liefert keine Item-Bilder mit. Lege eigene Bilder unter den Item-Namen ab, so wie dein Inventar es dokumentiert.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['seed_meadow_green'] = {
    label = 'Wiesengrün-Samen',
    weight = 10,
    stack = true,
    close = true,
    description = 'Auf Erde pflanzen und feucht halten.',
},
['seed_harbour_blue'] = {
    label = 'Hafenblau-Samen',
    weight = 10,
    stack = true,
    close = true,
    description = 'Auf Erde pflanzen und feucht halten.',
},
['seed_amber_field'] = {
    label = 'Bernsteinfeld-Samen',
    weight = 10,
    stack = true,
    close = true,
    description = 'Auf Erde pflanzen und feucht halten.',
},
['seed_citrus_hill'] = {
    label = 'Zitrushügel-Samen',
    weight = 10,
    stack = true,
    close = true,
    description = 'Auf Erde pflanzen und feucht halten.',
},
['seed_dusk_violet'] = {
    label = 'Abendviolett-Samen',
    weight = 10,
    stack = true,
    close = true,
    description = 'Auf Erde pflanzen und feucht halten.',
},
['plant_water'] = {
    label = 'Gießkanne',
    weight = 500,
    stack = true,
    close = true,
    description = 'Genug Wasser für eine Pflanze.',
},
['plant_fertilizer'] = {
    label = 'Dünger',
    weight = 500,
    stack = true,
    close = true,
    description = 'Lässt eine Pflanze eine Weile schneller wachsen.',
},
['plant_pot'] = {
    label = 'Pflanztopf',
    weight = 800,
    stack = true,
    close = true,
    description = 'Ein Topf für eine Pflanze.',
},
['garden_shears'] = {
    label = 'Gartenschere',
    weight = 300,
    stack = true,
    close = true,
    description = 'Zum Ernten von Pflanzen.',
},
['weed_bud'] = {
    label = 'Blüte',
    weight = 10,
    stack = true,
    close = true,
    description = 'Frisch geerntet.',
},
['plastic_bag'] = {
    label = 'Plastiktüte',
    weight = 5,
    stack = true,
    close = true,
    description = 'Eine leere Tüte.',
},
['weed_bag'] = {
    label = 'Abgepackte Tüte',
    weight = 60,
    stack = true,
    close = true,
    description = 'Fünf Blüten, verpackt und bereit zum Verkauf.',
},
['packing_table'] = {
    label = 'Packtisch',
    weight = 5000,
    stack = false,
    close = true,
    description = 'Stell ihn irgendwo auf und verpacke deine Ernte.',
},
```

> [!IMPORTANT]
> Gib diesen Items in ox_inventory keinen `client`- oder `server`-Block. Die Benutzung muss beim Framework ankommen, wo Drug Plants sie registriert.

### Qualität auf dem Item

Mit ox_inventory kann die Qualität einer Pflanze auf dem geernteten Item stehen:

```lua
Config.Quality.metadata = true
```

Eine geerntete Blüte trägt dann `quality` (gerundet auf `Config.Quality.step`), `strain` und eine `description` wie `Wiesengrün, Qualität 80 %`, die ox_inventory am Item anzeigt. Items unterschiedlicher Qualität oder Sorte stapeln nicht. Die Verpackungsrezepte und die Abnehmer zählen Items nach ihrem Namen, sie nehmen also jede Qualität.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
seed_meadow_green = { name = 'seed_meadow_green', label = 'Wiesengrün-Samen', weight = 10, type = 'item', image = 'seed_meadow_green.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_harbour_blue = { name = 'seed_harbour_blue', label = 'Hafenblau-Samen', weight = 10, type = 'item', image = 'seed_harbour_blue.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_amber_field = { name = 'seed_amber_field', label = 'Bernsteinfeld-Samen', weight = 10, type = 'item', image = 'seed_amber_field.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_citrus_hill = { name = 'seed_citrus_hill', label = 'Zitrushügel-Samen', weight = 10, type = 'item', image = 'seed_citrus_hill.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_dusk_violet = { name = 'seed_dusk_violet', label = 'Abendviolett-Samen', weight = 10, type = 'item', image = 'seed_dusk_violet.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
plant_water = { name = 'plant_water', label = 'Gießkanne', weight = 500, type = 'item', image = 'plant_water.png', unique = false, useable = true, shouldClose = true, description = 'Genug Wasser für eine Pflanze.' },
plant_fertilizer = { name = 'plant_fertilizer', label = 'Dünger', weight = 500, type = 'item', image = 'plant_fertilizer.png', unique = false, useable = true, shouldClose = true, description = 'Lässt eine Pflanze eine Weile schneller wachsen.' },
plant_pot = { name = 'plant_pot', label = 'Pflanztopf', weight = 800, type = 'item', image = 'plant_pot.png', unique = false, useable = false, shouldClose = true, description = 'Ein Topf für eine Pflanze.' },
garden_shears = { name = 'garden_shears', label = 'Gartenschere', weight = 300, type = 'item', image = 'garden_shears.png', unique = false, useable = false, shouldClose = true, description = 'Zum Ernten von Pflanzen.' },
weed_bud = { name = 'weed_bud', label = 'Blüte', weight = 10, type = 'item', image = 'weed_bud.png', unique = false, useable = false, shouldClose = true, description = 'Frisch geerntet.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastiktüte', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'Eine leere Tüte.' },
weed_bag = { name = 'weed_bag', label = 'Abgepackte Tüte', weight = 60, type = 'item', image = 'weed_bag.png', unique = false, useable = false, shouldClose = true, description = 'Fünf Blüten, verpackt und bereit zum Verkauf.' },
packing_table = { name = 'packing_table', label = 'Packtisch', weight = 5000, type = 'item', image = 'packing_table.png', unique = true, useable = true, shouldClose = true, description = 'Stell ihn irgendwo auf und verpacke deine Ernte.' },
```

## QBCore

QBCore bringt keines dieser Items mit. Füge sie in die Tabelle `QBCore.Shared.Items` in `qb-core/shared/items.lua` ein:

```lua
seed_meadow_green = { name = 'seed_meadow_green', label = 'Wiesengrün-Samen', weight = 10, type = 'item', image = 'seed_meadow_green.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_harbour_blue = { name = 'seed_harbour_blue', label = 'Hafenblau-Samen', weight = 10, type = 'item', image = 'seed_harbour_blue.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_amber_field = { name = 'seed_amber_field', label = 'Bernsteinfeld-Samen', weight = 10, type = 'item', image = 'seed_amber_field.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_citrus_hill = { name = 'seed_citrus_hill', label = 'Zitrushügel-Samen', weight = 10, type = 'item', image = 'seed_citrus_hill.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
seed_dusk_violet = { name = 'seed_dusk_violet', label = 'Abendviolett-Samen', weight = 10, type = 'item', image = 'seed_dusk_violet.png', unique = false, useable = true, shouldClose = true, description = 'Auf Erde pflanzen und feucht halten.' },
plant_water = { name = 'plant_water', label = 'Gießkanne', weight = 500, type = 'item', image = 'plant_water.png', unique = false, useable = true, shouldClose = true, description = 'Genug Wasser für eine Pflanze.' },
plant_fertilizer = { name = 'plant_fertilizer', label = 'Dünger', weight = 500, type = 'item', image = 'plant_fertilizer.png', unique = false, useable = true, shouldClose = true, description = 'Lässt eine Pflanze eine Weile schneller wachsen.' },
plant_pot = { name = 'plant_pot', label = 'Pflanztopf', weight = 800, type = 'item', image = 'plant_pot.png', unique = false, useable = false, shouldClose = true, description = 'Ein Topf für eine Pflanze.' },
garden_shears = { name = 'garden_shears', label = 'Gartenschere', weight = 300, type = 'item', image = 'garden_shears.png', unique = false, useable = false, shouldClose = true, description = 'Zum Ernten von Pflanzen.' },
weed_bud = { name = 'weed_bud', label = 'Blüte', weight = 10, type = 'item', image = 'weed_bud.png', unique = false, useable = false, shouldClose = true, description = 'Frisch geerntet.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastiktüte', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'Eine leere Tüte.' },
weed_bag = { name = 'weed_bag', label = 'Abgepackte Tüte', weight = 60, type = 'item', image = 'weed_bag.png', unique = false, useable = false, shouldClose = true, description = 'Fünf Blüten, verpackt und bereit zum Verkauf.' },
packing_table = { name = 'packing_table', label = 'Packtisch', weight = 5000, type = 'item', image = 'packing_table.png', unique = true, useable = true, shouldClose = true, description = 'Stell ihn irgendwo auf und verpacke deine Ernte.' },
```

Lege die Bilder in `qb-inventory/html/images/`, benannt wie in `image` (`weed_bud.png`). Starte danach den Server neu: QBCore liest seine Items beim Start.

Lass `Config.Quality.metadata` mit qb-inventory aus. Es stapelt Items mit gleichem Namen und behält die Daten des ersten, eine Blüte zeigt dann die Qualität einer älteren Ernte. Ist es an, warnt die Konsole einmal beim Start:

```bash
[di_drugplants] Config.Quality.metadata is on, but qb-inventory keeps one quality per stack: buds of another quality join the first stack and take its quality, so the quality is not kept per bag. See the documentation (Drug plants, Configuration).
```

QBCore mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

## ESX-Standardinventar

In deiner Datenbank:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('seed_meadow_green', 'Wiesengrün-Samen', 1, 0, 1),
    ('seed_harbour_blue', 'Hafenblau-Samen', 1, 0, 1),
    ('seed_amber_field', 'Bernsteinfeld-Samen', 1, 0, 1),
    ('seed_citrus_hill', 'Zitrushügel-Samen', 1, 0, 1),
    ('seed_dusk_violet', 'Abendviolett-Samen', 1, 0, 1),
    ('plant_water', 'Gießkanne', 1, 0, 1),
    ('plant_fertilizer', 'Dünger', 1, 0, 1),
    ('plant_pot', 'Pflanztopf', 1, 0, 1),
    ('garden_shears', 'Gartenschere', 1, 0, 1),
    ('weed_bud', 'Blüte', 1, 0, 1),
    ('plastic_bag', 'Plastiktüte', 1, 0, 1),
    ('weed_bag', 'Abgepackte Tüte', 1, 0, 1),
    ('packing_table', 'Packtisch', 5, 0, 1);
```

Starte danach den Server neu: ESX liest seine Items beim Start.

## Andere Inventare und Standalone

Lege die Items so an, wie dein Inventar es dokumentiert, ohne eigene Benutzen-Aktion.

Auf Standalone hat di_core kein Framework, das benutzbare Items anmeldet. Fülle entweder den Hook `registerUsableItem` in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md#benutzbare-items)), oder rufe den Export aus der Benutzen-Aktion deines Inventars auf:

```lua
-- Server: benutzt ein Item des Scripts für einen Spieler. True, wenn das Item eines des Scripts ist.
exports.di_drugplants:UseItem(source, 'seed_meadow_green')
```

## Die Items ausgeben

Woher Spieler Samen, Wasser und Tüten bekommen, entscheidet dein Server: ein Shop, ein Job, Beute. Das Script nutzt die Items nur. Für einen ersten Test gibst du sie dir mit dem Give-Befehl deines Inventars, zum Beispiel in ox_inventory:

```bash
/giveitem 1 seed_meadow_green 5
/giveitem 1 plant_water 5
/giveitem 1 garden_shears 1
```
