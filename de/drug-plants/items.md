---
order: 2
---

# Items

Drug Plants arbeitet mit Items deines Inventars: Samen, Wasser, Dünger, ein Erntewerkzeug, die Ernte selbst und das, worin sie verpackt wird. Du trägst sie einmal in `Config.Items` in der `config.lua` ein, und di_core legt sie beim Start des Scripts in deinem Inventar an.

## Config.Items

Jeder Eintrag ist ein Item-Name mit seinen Daten:

```lua
Config.Items = {
    plant_water = { label = 'Watering Can', weight = 500, description = 'Enough water for one plant.' },
    plant_fertilizer = { label = 'Fertiliser', weight = 500, description = 'Makes a plant grow faster for a while.' },
    plant_pot = { label = 'Plant Pot', weight = 800, description = 'A pot for one plant.' },
    garden_shears = { label = 'Garden Shears', weight = 300, description = 'For harvesting plants.' },
    packing_table = { label = 'Packing Table', weight = 5000, stack = false, description = 'Set it up anywhere to pack your harvest.' },
    -- seed_green_leaf = { label = 'Green Leaf Seed', weight = 10, usable = true, description = 'Plant it on soil and keep it watered.' },
    -- green_leaf = { label = 'Green Leaf', weight = 10, description = 'Freshly harvested.' },
    -- plastic_bag = { label = 'Plastic Bag', weight = 5, description = 'An empty bag.' },
    -- green_leaf_pack = { label = 'Green Leaf Pack', weight = 60, description = 'Five pieces, packed and ready to sell.' },
}
```

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name im Inventar. Auf einem deutschen Server schreibst du ihn einfach auf Deutsch, zum Beispiel `'Gießkanne'`. |
| `weight` | Gramm. |
| `description` | Optional: der Text unter dem Namen. |
| `stack` | Optional, standardmäßig `true`: viele in einem Platz. |
| `close` | Optional, standardmäßig `true`: Benutzen schließt das Inventar. |
| `image` | Optional: der Dateiname des Bildes, standardmäßig der Item-Name und `.png`. |
| `usable` | Optional. Das Script setzt es selbst für die Samen, das Wasser, den Dünger und den Packtisch, damit sie im Inventar "Benutzen" bekommen. |
| `separate` | Optional. Das Script setzt `{ 'potency', 'strain' }` selbst für die Ernte jeder Sorte und das Ergebnis jedes Rezepts, damit Spieler keine Stapel anderer Stärke oder Sorte zusammenziehen. Bei qs-inventory greift das nicht: Es hat keinen Hook, der das verweigert. |

Die fünf Hilfsmittel sind fertig eingetragen: Die Einstellungen nennen sie (`Config.Water.item`, `Config.Fertilizer.item`, `Config.Planting.pot.item`, `Config.Harvest.tool`, `Config.Packing.table.item`). Die Items deiner Inhalte trägst du selbst ein: den Samen und die Ernte jeder Sorte, die Zutaten und Ergebnisse deiner Verpackungsrezepte und das, was deine Abnehmer nehmen. Die auskommentierten Zeilen sind die Items der Beispielsorte aus [Konfiguration](./configuration.md#sorten).

Ein Item, das dein Server schon hat, braucht keinen Eintrag: Trag seinen Namen stattdessen in die Config ein (zum Beispiel eine Wasserflasche als `Config.Water.item`). Einen Namen, den dein Inventar schon kennt, ändert di_core nie.

## Wie die Items in dein Inventar kommen

| Inventar | Was di_core macht | Benutzbar |
|----------|-------------------|-----------|
| di_inventory | Legt sie an. | sofort |
| qb-inventory (QBCore) | Legt sie in `QBCore.Shared.Items` an. | sofort |
| ESX-Standardinventar, ox_inventory auf ESX | Schreibt pro Item eine Zeile in die SQL-Tabelle `items` (ändert nie eine Zeile). | nach dem nächsten Server-Neustart |
| ox_inventory auf Qbox, QBCore oder Standalone, qs-inventory | Gibt die Einträge zum Einfügen aus, mit der Datei, in die sie gehören. | sobald du sie einfügst und neu startest |

di_core nennt den Fall in der Konsole. Auf ESX zum Beispiel:

```bash
[di_core] di_drugplants: items written to the ESX items table, usable after the next server restart: garden_shears, packing_table, plant_fertilizer, plant_pot, plant_water
```

Mit ox_inventory auf Qbox gibt die Konsole einen Block für `ox_inventory/data/items.lua` aus. Füge ihn dort ein und starte den Server neu. Jedes Item steht einmal pro Start da.

Etwa 15 Sekunden nach dem Start nennt die Konsole außerdem jedes Item, das die Config nutzt, das aber weder in deinem Inventar noch in `Config.Items` steht:

```bash
[di_drugplants] these items are used in config.lua, but are neither in your inventory nor in Config.Items: plastic_bag. Add them to Config.Items (Drug Plants, Items).
```

> [!IMPORTANT]
> Gib diesen Items in ox_inventory keinen `server`-Block und keinen `client`-Block mit `event` oder `export`. Die Benutzung muss beim Framework ankommen, wo Drug Plants sie registriert. Ein `client = { image = ... }`, das di_core für einen Eintrag mit eigenem `image` ausgibt, ist in Ordnung.

## Qualität auf dem Item

Mit `Config.Quality.metadata = true` (der Standard) trägt ein geerntetes Item die Qualität der Pflanze als seine Stärke (`potency`):

| Daten | Beispiel |
|-------|----------|
| `potency` | `80`, die Qualität gerundet auf `Config.Quality.step` |
| `strain` | `green_leaf`, der Schlüssel der Sorte |
| `description` | `Green Leaf, Qualität 80 %`, der Text mit dem Namen der Sorte |

Die Stärke hat einen eigenen Schlüssel, weil `quality` bei qb-inventory und qs-inventory die Haltbarkeit ist: Eine Blüte mit 0 % würde dort als kaputt gelten. Die Sorte wird mit ihrem Schlüssel gespeichert, so bleiben ihre Items in einem Stapel, wenn du die Sorte umbenennst oder die Sprache wechselst.

Das Verpacken gibt sie weiter: Das verpackte Item übernimmt die Stärke und die Sorte dessen, woraus es gemacht ist. Items gleicher Stärke und Sorte werden zusammen genommen, die besten zuerst, und das verpackte Item bekommt ihre durchschnittliche Stärke. Ein Ernte-Item ohne Stärke (eines von vor 1.1 oder von einem Hook, der keine schreibt) zählt mit `Config.Quality.unknown` (standardmäßig 50). Trägt keine Zutat eine Stärke, ist das verpackte Item schlicht. Passt das verpackte Item nicht ins Inventar, kommen die Zutaten mit allen Daten zurück, die sie hatten.

Items von vor 1.1 tragen `quality` und den Namen der Sorte. Mit ox_inventory und di_inventory liest das Verpacken sie als Stärke und Sorte. Mit qb-inventory und qs-inventory ist `quality` die Haltbarkeit, diese Items zählen dort also als schlicht.

Das läuft über di_core mit jedem Inventar, das Item-Daten speichert:

| Inventar | Stärke auf dem Item |
|----------|---------------------|
| di_inventory, ox_inventory | Ja. Items anderer Stärke oder Sorte bekommen einen eigenen Platz. |
| qs-inventory | Ja, in `info`. Items anderer Stärke oder Sorte bekommen einen eigenen Platz, und das Verpacken nimmt genau die Items, die es gezählt hat. Von Hand können Spieler Stapel anderer Stärke oder Sorte trotzdem zusammenziehen: qs-inventory hat keinen Hook, der das verweigert. |
| qb-inventory (QBCore) | Ja, in `info`. Items anderer Stärke oder Sorte bekommen einen eigenen Platz, das Verpacken nimmt genau die Items, die es gezählt hat, und di_core verweigert, einen Stapel auf einen Stapel anderer Stärke oder Sorte zu ziehen. qb-inventory zeigt die Beschreibung des Items aus `QBCore.Shared.Items`, nicht die mit der Stärke. |
| ESX-Standardinventar | Nein: Es speichert keine Item-Daten. Die Items sind schlicht, und alles andere läuft genauso. |

Ein größerer `Config.Quality.step` heißt weniger Stapel: Bei `10` macht eine Sorte bis zu 11, bei `25` bis zu 5.

Die Abnehmer zählen Items nach ihrem Namen, sie nehmen also jede Stärke zum selben Preis. Um andere Daten auf die Ernte zu schreiben, nutze den Hook `Open.GetHarvestMetadata`, siehe [Anpassung](./customization.md#server-hooks).

## Bilder

Die Pflanzenkarte zeigt das Bild des Erntewerkzeugs neben dem Hinweis "Zum Ernten brauchst du". Es kommt über di_core aus deinem Inventar: der eigene Pfad von di_inventory, `web/images/` von ox_inventory, das `image` des qb-core-Items in `qb-inventory/html/images/` oder `html/images/` von qs-inventory. Das ESX-Standardinventar hat keine Bilder: Die Karte zeigt dann nur den Text.

> [!NOTE]
> Das Script liefert keine Item-Bilder mit. Lege eigene Bilder unter den Item-Namen ab (oder unter dem `image` des Eintrags), so wie dein Inventar es dokumentiert.

## Andere Inventare und Standalone

Lege die Items so an, wie dein Inventar es dokumentiert, ohne eigene Benutzen-Aktion.

Auf Standalone hat di_core kein Framework, das benutzbare Items anmeldet. Fülle entweder den Hook `registerUsableItem` in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md#benutzbare-items)), oder rufe den Export aus der Benutzen-Aktion deines Inventars auf:

```lua
-- Server: benutzt ein Item des Scripts für einen Spieler. True, wenn das Item eines des Scripts ist.
exports.di_drugplants:UseItem(source, 'seed_green_leaf')
```

## Die Items ausgeben

Woher Spieler Samen, Wasser und Tüten bekommen, entscheidet dein Server: ein Shop, ein Job, Beute. Das Script nutzt die Items nur. Für einen ersten Test gibst du sie dir mit dem Give-Befehl deines Inventars, zum Beispiel in ox_inventory:

```bash
/giveitem 1 seed_green_leaf 5
/giveitem 1 plant_water 5
/giveitem 1 garden_shears 1
```
