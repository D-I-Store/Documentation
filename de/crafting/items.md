---
order: 4
---

# Items

Crafting kommt ohne Items. Jedes Item, das deine Rezepte nennen (die Materialien, die Werkzeuge, die Baupläne, die Produkte und die Schlüssel-Items der Werkbänke), muss es in deinem Inventar geben. Dafür gibt es zwei Wege:

- Nutze Items, die dein Inventar schon hat: Nenne sie in deinen Rezepten, sonst ist nichts zu tun.
- Trag neue Items in `Config.Items` ein. Bei jedem Start gehen sie an di_core, das sie deinem Inventar hinzufügt, wo das Inventar es erlaubt. Wo nicht, schreibt die Serverkonsole einen fertigen Eintrag zum Einfügen.

Du kannst beides mischen. Einen Namen, den dein Inventar schon kennt, ändert es nie: Dein eigener Eintrag gewinnt immer.

## Config.Items

```lua
Config.Items = {
    my_material = { label = 'My Material', weight = 100 },
    my_tool = { label = 'My Tool', weight = 500, durability = true, description = 'Wears a little with every use.' },
    my_product = { label = 'My Product', weight = 250, description = 'Made at a workbench.' },
}
```

Das sind die drei Items des Beispiels in `config.lua`. Der Schlüssel ist der Name des Items: kleingeschrieben, höchstens 50 Zeichen.

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | der Name | Der Name im Inventar. |
| `weight` | `0` | Gramm. |
| `description` | keine | Eine Zeile unter dem Namen. |
| `stack` | `true` (`false` mit `durability = true`) | `false`: Jedes Stück bekommt einen eigenen Slot. |
| `close` | `true` | `false`: Das Inventar bleibt offen, wenn das Item benutzt wird. |
| `image` | `'<name>.png'` | Der Dateiname des Bildes, siehe [Bilder](#bilder). |
| `durability` | `false` | `true`: ein Werkzeug, das sich abnutzt, von 0 bis 100, neue bei 100. Nutze es für die Werkzeuge von Rezepten mit `wear`, siehe [Werkzeuge, die sich abnutzen](./configuration.md#werkzeuge-die-sich-abnutzen). |
| `usable` | `false` | `true` nur, wenn ein anderes Script deines Servers dem Item eine Benutzung gibt. Crafting gibt keine. |

Ein Eintrag, der diese Regeln bricht (ein Name mit Großbuchstaben, `usable`, das weder `true` noch `false` ist), wird mit einer Zeile in der Serverkonsole übersprungen.

## Was dein Inventar damit macht

| Inventar | Was passiert | Benutzbar |
|----------|--------------|-----------|
| di_inventory | Die Items werden hinzugefügt. | sofort |
| qb-inventory (QBCore) | qb-core nimmt sie in seine Item-Liste auf, während der Server läuft. | sofort |
| ESX-Standardinventar, ox_inventory auf ESX | Pro Item wird eine Zeile in die SQL-Tabelle `items` geschrieben (`INSERT IGNORE`, eine Zeile, die es schon gibt, bleibt also, wie sie ist). | nach dem nächsten Serverneustart |
| ox_inventory auf Qbox, QBCore und Standalone, qs-inventory | Es wird nichts geschrieben. Die Konsole zeigt die Einträge zum Einfügen und die Datei, in die sie gehören. | sobald du sie eingefügt und neu gestartet hast |

Jeder Fall ist eine Zeile in der Serverkonsole, zum Beispiel:

```bash
[di_core] di_crafting: items written to the ESX items table, usable after the next server restart: my_material, my_product, my_tool
```

Für ox_inventory und qs-inventory zeigt die Konsole den Block zum Einfügen, einmal pro Start:

```bash
[di_core] di_crafting: these items are missing in ox_inventory: my_material, my_product, my_tool. Add this block to ox_inventory/data/items.lua and restart the server:
['my_material'] = {
    label = 'My Material',
    weight = 100,
    stack = true,
    close = true,
},
...
```

Füg ihn ein, starte den Server neu, und beim nächsten Start sind die Items da.

Beim eigenen Inventar von ESX kommt das Gewicht als ganze Kilogramm in die Tabelle, aufgerundet, mindestens 1 (ein Spieler trägt standardmäßig 24). ox_inventory auf ESX nimmt die Gramm, wie sie sind. `Config.Items.writeEsx = false` von di_core schaltet das Schreiben aus: Die Konsole zeigt dann stattdessen die SQL-Zeilen, siehe [di_core: Items](../di_core/configuration.md#items).

Items deiner Rezepte, die dein Inventar nicht kennt und die nicht in `Config.Items` stehen, nennt die Konsole etwa 15 Sekunden nach dem Start:

```bash
[di_crafting] your inventory does not know these items of the recipes: my_blueprint
```

Füge sie in `Config.Items` oder in dein Inventar ein, oder korrigiere den Namen im Rezept.

> [!IMPORTANT]
> Lass `usable` aus. Crafting zählt, nimmt und gibt Items nur. Items, die auf deinem Server schon eine Benutzen-Aktion haben, behalten sie.

Das Script gibt keine Materialien, Werkzeuge oder Baupläne aus. Verkaufe sie in einem Shop deines Servers, oder lass die Spieler sie finden. Mit [D.I-Store Farming](../farming/README.md) kannst du eine eigene Route bauen, die deine Materialien herstellt, dann greifen die beiden Scripts ineinander.

> [!NOTE]
> Um einen Auftrag abzuholen, braucht der Spieler Platz für das ganze Produkt der Menge. Ein Auftrag, der nicht passt, bleibt an der Werkbank und wartet, bis der Spieler Platz gemacht hat.

## Einträge von Hand

Ohne `Config.Items` fügst du die Items so ein, wie es dein Inventar beschreibt. Eine Vorlage pro Inventar; `my_item` und `My Item` sind Platzhalter.

ox_inventory, in `ox_inventory/data/items.lua`:

```lua
['my_item'] = {
    label = 'My Item',
    weight = 100,
    description = 'What it is',
},
```

qs-inventory, in `qs-inventory/shared/items.lua`, und QBCore mit qb-inventory, in der Tabelle `QBCore.Shared.Items` von `qb-core/shared/items.lua`:

```lua
my_item = { name = 'my_item', label = 'My Item', weight = 100, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = true, description = 'What it is' },
```

ESX-Standardinventar, in der Datenbank:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('my_item', 'My Item', 1, 0, 1);
```

Gib einem Werkzeug einen eigenen Slot: `stack = false` bei ox_inventory, `unique = true` bei qs-inventory und QBCore. Starte den Server nach einer Änderung neu: Diese Inventare lesen ihre Items beim Start. QBCore und ESX mit ox_inventory nutzen den Eintrag für ox_inventory.

## Bilder

Der Bildschirm zeigt die Bilder deines Inventars (`Config.ImagePath = 'auto'`), so wie di_core sie findet: die von di_inventory, ox_inventory oder qs-inventory, oder mit qb-inventory die Datei aus dem Feld `image` des Items. Leg dort für jedes neue Item ein Bild ab, benannt nach dem Item (`my_product.png`) oder so, wie sein `image` sagt.

Das ESX-Standardinventar hat keine Bilder: Dann nutzt der Bildschirm den Ordner `images/` von di_crafting. Leg dort für jedes Item ein Bild ab, benannt nach ihm (`my_product.png`). Der Ordner liegt leer bei, mit einer kurzen README. Setze einen eigenen Pfad mit `%s` für den Item-Namen, siehe [Konfiguration](./configuration.md#bilder). Ein Item ohne Bild zeigt ein Kisten-Symbol.
