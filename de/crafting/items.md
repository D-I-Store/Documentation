---
order: 4
---

# Items

Die fertigen Rezepte nutzen zwölf Items. Füge die, die dein Inventar nicht hat, vor dem ersten Start ein, oder ändere die Namen in `config.lua` auf Items, die du schon hast. Etwa 15 Sekunden nach dem Start nennt die Serverkonsole jedes Item der Rezepte, das dein Inventar nicht kennt.

| Item | Name | Wofür |
|------|------|-------|
| `steel` | Stahl | Material jedes Rezepts außer dem Verband. |
| `iron` | Eisen | Material des Lockpicks und des Reparaturkits. |
| `plastic` | Plastik | Material des Schraubendreher-Sets und des Advanced Lockpicks. |
| `rubber` | Gummi | Material beider Reparaturkits. |
| `cloth` | Stoff | Material des Verbands. |
| `lockpick` | Lockpick | An der Werkbank hergestellt. Material des Advanced Lockpicks. |
| `screwdriverset` | Schraubendreher-Set | An der Werkbank hergestellt. Werkzeug des Advanced Lockpicks und beider Reparaturkits. Wird nicht verbraucht. |
| `bandage` | Verband | An der Werkbank hergestellt. |
| `advancedlockpick` | Advanced Lockpick | An der Werkbank hergestellt. |
| `lockpick_blueprint` | Lockpick-Bauplan | Bauplan des Advanced Lockpicks. Wird nicht verbraucht. |
| `repairkit` | Reparaturkit | An der Mechaniker-Werkbank hergestellt. Material des erweiterten Reparaturkits. |
| `advancedrepairkit` | Erweitertes Reparaturkit | An der Mechaniker-Werkbank hergestellt. |

Die auskommentierte Gang-Werkbank in `config.lua` bringt drei weitere mit: `workshop_key` (ihr Schlüssel-Item), `pistol_blueprint` und `weapon_pistol`, siehe [Konfiguration](./configuration.md#die-gang-werkbank-als-beispiel).

Das Script gibt keine Materialien, Werkzeuge oder Baupläne aus. Verkaufe sie in einem Shop deines Servers, oder lass die Spieler sie finden. `steel` und `iron` entstehen in [D-I Farming](../farming/README.md) in der Gießerei, die beiden Scripts greifen also ineinander.

Crafting zählt, nimmt und gibt diese Items nur. Items, die auf deinem Server schon eine Benutzen-Aktion haben (`bandage`, `lockpick`, `repairkit`), behalten sie.

> [!NOTE]
> Um einen Auftrag abzuholen, braucht der Spieler Platz für das ganze Produkt der Menge. Ein Auftrag, der nicht passt, bleibt an der Werkbank und wartet, bis der Spieler Platz gemacht hat.

## Bilder

Der Bildschirm zeigt die Bilder deines Inventars (`Config.ImagePath = 'auto'`): die von ox_inventory, qs-inventory oder qb-inventory, benannt nach dem Item (`lockpick.png`). Läuft keines davon, nutzt er den Ordner `images/` von di_crafting: Lege dort für jedes Item ein Bild ab, benannt nach dem Item (`lockpick.png`). Der Ordner liegt leer bei, mit einer kurzen README. Setze einen eigenen Pfad mit `%s` für den Item-Namen, siehe [Konfiguration](./configuration.md#bilder). Ein Item ohne Bild zeigt ein Kisten-Symbol.

Die Einträge unten haben englische Namen. Ändere die `label`-Werte auf die deutschen Namen aus der Tabelle, wenn dein Server deutsch ist.

## ox_inventory

Das ox_inventory von Qbox hat zehn der zwölf Items schon. Es fehlen nur `cloth` und `lockpick_blueprint`. In `ox_inventory/data/items.lua`:

```lua
['cloth'] = {
    label = 'Cloth',
    weight = 100,
},
['lockpick_blueprint'] = {
    label = 'Lockpick Blueprint',
    weight = 50,
    description = 'Unlocks the advanced lockpick at a workbench',
},
```

Fehlen in deiner `items.lua` noch andere, füge sie hinzu:

```lua
['steel'] = {
    label = 'Steel',
    weight = 100,
},
['iron'] = {
    label = 'Iron',
    weight = 100,
},
['plastic'] = {
    label = 'Plastic',
    weight = 100,
},
['rubber'] = {
    label = 'Rubber',
    weight = 100,
},
['lockpick'] = {
    label = 'Lockpick',
    weight = 160,
},
['screwdriverset'] = {
    label = 'Screwdriver Set',
    weight = 500,
},
['bandage'] = {
    label = 'Bandage',
    weight = 115,
},
['advancedlockpick'] = {
    label = 'Advanced Lockpick',
    weight = 500,
},
['repairkit'] = {
    label = 'Repair Kit',
    weight = 2500,
},
['advancedrepairkit'] = {
    label = 'Advanced Repair Kit',
    weight = 4000,
},
```

Die Einträge von D-I Farming für `steel` und `iron` sind schwerer (je 1000). Behalte einen Eintrag pro Name: den, den du schon hast.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
steel              = { name = 'steel', label = 'Steel', weight = 100, type = 'item', image = 'steel.png', unique = false, useable = false, shouldClose = false, description = 'A bar of steel' },
iron               = { name = 'iron', label = 'Iron', weight = 100, type = 'item', image = 'iron.png', unique = false, useable = false, shouldClose = false, description = 'A bar of iron' },
plastic            = { name = 'plastic', label = 'Plastic', weight = 100, type = 'item', image = 'plastic.png', unique = false, useable = false, shouldClose = false, description = 'Plastic for crafting' },
rubber             = { name = 'rubber', label = 'Rubber', weight = 100, type = 'item', image = 'rubber.png', unique = false, useable = false, shouldClose = false, description = 'Rubber for crafting' },
cloth              = { name = 'cloth', label = 'Cloth', weight = 100, type = 'item', image = 'cloth.png', unique = false, useable = false, shouldClose = false, description = 'A piece of cloth' },
lockpick           = { name = 'lockpick', label = 'Lockpick', weight = 160, type = 'item', image = 'lockpick.png', unique = false, useable = false, shouldClose = false, description = 'Opens simple locks' },
screwdriverset     = { name = 'screwdriverset', label = 'Screwdriver Set', weight = 500, type = 'item', image = 'screwdriverset.png', unique = false, useable = false, shouldClose = false, description = 'The tool for finer work' },
bandage            = { name = 'bandage', label = 'Bandage', weight = 115, type = 'item', image = 'bandage.png', unique = false, useable = false, shouldClose = false, description = 'Stops the bleeding' },
advancedlockpick   = { name = 'advancedlockpick', label = 'Advanced Lockpick', weight = 500, type = 'item', image = 'advancedlockpick.png', unique = false, useable = false, shouldClose = false, description = 'For the harder locks' },
lockpick_blueprint = { name = 'lockpick_blueprint', label = 'Lockpick Blueprint', weight = 50, type = 'item', image = 'lockpick_blueprint.png', unique = false, useable = false, shouldClose = false, description = 'Unlocks the advanced lockpick at a workbench' },
repairkit          = { name = 'repairkit', label = 'Repair Kit', weight = 2500, type = 'item', image = 'repairkit.png', unique = false, useable = false, shouldClose = false, description = 'Gets a damaged vehicle going again' },
advancedrepairkit  = { name = 'advancedrepairkit', label = 'Advanced Repair Kit', weight = 4000, type = 'item', image = 'advancedrepairkit.png', unique = false, useable = false, shouldClose = false, description = 'Repairs the engine and the body' },
```

Deine `items.lua` enthält vielleicht schon einige dieser Namen. Behalte dann deinen Eintrag und lass unseren weg, vor allem bei Items, die ein anderes Script nutzt (ein Lockpick für deine Fahrzeugschlüssel, ein Verband für dein Medizin-Script).

## QBCore

`qb-core/shared/items.lua` von QBCore hat zehn der zwölf Items schon. Es fehlen nur `cloth` und `lockpick_blueprint`. Füge sie in die Tabelle `QBCore.Shared.Items` ein:

```lua
cloth              = { name = 'cloth', label = 'Cloth', weight = 100, type = 'item', image = 'cloth.png', unique = false, useable = false, shouldClose = false, description = 'A piece of cloth' },
lockpick_blueprint = { name = 'lockpick_blueprint', label = 'Lockpick Blueprint', weight = 50, type = 'item', image = 'lockpick_blueprint.png', unique = false, useable = false, shouldClose = false, description = 'Unlocks the advanced lockpick at a workbench' },
```

Lege ihre Bilder in `qb-inventory/html/images/` (`cloth.png`, `lockpick_blueprint.png`). Die anderen zehn bringen Bilder mit. Der Bildschirm nimmt jedes Bild aus dem Feld `image` des Items. Starte den Server danach neu: QBCore liest seine Items beim Start.

QBCore mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

## ESX

Das Standard-Inventar von ESX hält seine Items in der Datenbank. Seine Gewichte sind kleine ganze Zahlen (ein Spieler trägt im Standard 24). `INSERT IGNORE` überspringt jeden Namen, den deine Tabelle schon hat:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('steel', 'Steel', 1, 0, 1),
    ('iron', 'Iron', 1, 0, 1),
    ('plastic', 'Plastic', 1, 0, 1),
    ('rubber', 'Rubber', 1, 0, 1),
    ('cloth', 'Cloth', 1, 0, 1),
    ('lockpick', 'Lockpick', 1, 0, 1),
    ('screwdriverset', 'Screwdriver Set', 1, 0, 1),
    ('bandage', 'Bandage', 1, 0, 1),
    ('advancedlockpick', 'Advanced Lockpick', 1, 0, 1),
    ('lockpick_blueprint', 'Lockpick Blueprint', 1, 0, 1),
    ('repairkit', 'Repair Kit', 3, 0, 1),
    ('advancedrepairkit', 'Advanced Repair Kit', 4, 0, 1);
```

Starte den Server danach neu: ESX liest seine Items beim Start. ESX mit ox_inventory nutzt stattdessen die Einträge für ox_inventory oben.

## Andere Inventare

Füge die zwölf Items so hinzu, wie dein Inventar es beschreibt.
