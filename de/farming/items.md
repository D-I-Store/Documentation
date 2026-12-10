---
order: 4
---

# Items

Es sind keine Routen und keine Items vorgegeben. Jedes Item, das deine Routen in `routes.lua` nennen (die Werkzeuge, was eine Sammelstelle gibt, was ein Arbeiter braucht und herstellt, was ein Ankäufer kauft, was ein Shop verkauft), muss es in deinem Inventar geben. Am einfachsten listest du sie in `items` ihrer Route, und di_farming gibt sie beim Start an dein Inventar.

```lua
items = {
    my_tool = { label = 'My tool', weight = 1500, description = 'Wears a little every round' },
    my_item = { label = 'My item', weight = 1000 },
},
```

[Items einer Route](./configuration.md#items-einer-route) erklärt jedes Feld. Items, die dein Server schon hat, brauchen keinen Eintrag: Nutze ihre Namen.

> [!IMPORTANT]
> Gib diesen Items keine Benutzen-Aktion. Farming zählt, nimmt, gibt und nutzt sie nur ab.

## Was beim Start passiert

di_farming gibt die `items` jeder Route über di_core an dein Inventar. Ein Item, das dein Inventar schon hat, wird nie geändert. Für die anderen:

| Inventar | Was passiert | Nutzbar |
|----------|--------------|---------|
| di_inventory | Hinzugefügt. | Sofort. |
| qb-inventory (QBCore) | Zu `QBCore.Shared.Items` hinzugefügt. | Sofort. |
| ESX-Standardinventar, ox_inventory auf ESX | In die Tabelle `items` deiner Datenbank geschrieben (`INSERT IGNORE`, nie ein Update). | Nach dem nächsten Serverneustart. |
| ox_inventory auf Qbox oder Standalone, qs-inventory | Die Konsole druckt einen Block zum Einfügen, einmal pro Start. | Sobald du ihn eingefügt und neu gestartet hast. |

Eine Konsolenzeile sagt, was passiert ist, zum Beispiel:

```bash
[di_core] di_farming: items written to the ESX items table, usable after the next server restart: my_item, my_tool
```

Für ox_inventory und qs-inventory nennt der Block seine Datei (`ox_inventory/data/items.lua` oder `qs-inventory/shared/items.lua`). Füge ihn dort ein und starte deinen Server neu. Das Script läuft in der Zwischenzeit weiter: Nur die Orte, die ein Item brauchen, das das Inventar noch nicht kennt, können es nicht ausgeben oder nehmen.

## Wenn ein Item fehlt

Items, die eine Route nutzt, aber nicht in `items` listet, muss es in deinem Inventar schon geben. Etwa 15 Sekunden nach dem Start nennt die Serverkonsole die, die es noch nicht kennt:

```bash
[di_farming] these items of routes.lua do not exist in your inventory yet: my_item. Add them to `items` of their route, or to your inventory (farming/items.md).
```

Füge sie in `items` ihrer Route ein, oder von Hand wie unten, und starte deinen Server danach neu. Die Zeile erscheint nur, wenn di_core die Item-Liste deines Inventars lesen kann.

Bis es ein Item gibt (eingefügt und neu gestartet, oder nach dem Neustart auf ESX), lesen Spieler "Dieses Item gibt es auf dem Server noch nicht", nie "Du hast keinen Platz mehr": an einer Sammelstelle, die nur solche Items gibt, bei einem Arbeiter, dessen Produkt eines ist, und bei einem Ankäufer, der mit einem bezahlt. Eine Sammelstelle, die auch bekannte Items gibt, gibt diese aus. di_farming fragt di_core höchstens einmal pro Minute erneut nach so einem Item, und sofort, wenn di_core oder dein Inventar neu startet: Ein Item, das es später gibt, funktioniert ohne Neustart von di_farming.

## Werkzeuge und Abnutzung

Ein Werkzeug ist ein Item wie jedes andere. Eine Route kann es in einem eigenen [Shop](./configuration.md#shops) verkaufen, oder Spieler kaufen es in einem Shop deines Servers. Eine Sammelstelle mit `toolWear = 2` nimmt dem Werkzeug 2 Punkte Haltbarkeit für jede Runde, die etwas ergeben hat: Ein neues Werkzeug hält 50 Runden. Bei 0 ist es kaputt, die Arbeit stoppt und der Spieler braucht ein neues. Ein Werkzeug, das eine Sammelstelle abnutzt, bekommt in `items` von selbst `durability = true` und damit einen eigenen Platz.

| Inventar | Haltbarkeit |
|----------|-------------|
| di_inventory, ox_inventory | `metadata.durability`, am Item angezeigt. |
| qb-inventory, qs-inventory | `info.quality`. |
| ESX-Standardinventar | Keine: Werkzeuge nutzen sich nie ab und gehen nie kaputt. |

## Items von Hand einfügen

Statt `items` in `routes.lua` kannst du die Items auch selbst in dein Inventar einfügen. `my_item` und `My item` sind Platzhalter: Kopiere den Eintrag einmal für jedes Item und ändere Namen, Bezeichnung, Gewicht und Beschreibung.

### ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['my_item'] = {
    label = 'My item',
    weight = 1000,
    stack = true,
    description = 'What it is',
},
```

Für ein Werkzeug setzt du `stack = false`. Enthält deine `items.lua` schon ein Item mit diesem Namen, behalte deinen Eintrag und lass den neuen weg.

### qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
my_item = { name = 'my_item', label = 'My item', weight = 1000, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = false, description = 'What it is' },
```

Für ein Werkzeug setzt du `unique = true`.

### QBCore

QBCore hält seine Items in `qb-core/shared/items.lua`. Füge deine Einträge in die Tabelle `QBCore.Shared.Items` ein und behalte die Einträge, die es schon hat (es bringt zum Beispiel `iron` und `steel` mit):

```lua
my_item = { name = 'my_item', label = 'My item', weight = 1000, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = false, description = 'What it is' },
```

Für ein Werkzeug setzt du `unique = true`. Starte den Server danach neu: QBCore liest seine Items beim Start.

QBCore mit ox_inventory nutzt stattdessen den Eintrag für ox_inventory oben.

### ESX

Das Standard-Inventar von ESX hält seine Items in der Datenbank. Seine Gewichte sind kleine ganze Zahlen (ein Spieler trägt im Standard 24):

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('my_item', 'My item', 1, 0, 1);
```

Füge eine Zeile pro Item hinzu, getrennt durch Kommas.

ESX mit ox_inventory nutzt stattdessen den Eintrag für ox_inventory oben.

### Andere Inventare

Füge die Items deiner Routen so hinzu, wie dein Inventar es beschreibt, ohne Benutzen-Aktion.

## Gewichte und Rezepte

Lass jedes Produkt eines Rezepts nicht schwerer sein als die Waren, aus denen es entsteht. Sonst kann ein Spieler mit vollen Taschen nicht verarbeiten: Das Produkt passt nicht, die Waren kommen zurück und die Arbeit stoppt.

## Bilder

Dem Script liegen keine Item-Bilder bei. `Config.ImagePath = 'auto'` (in `config.lua`) fragt di_core nach dem Bild deines Inventars für jedes Item: das von di_inventory, ox_inventory (`web/images/`), qs-inventory (`html/images/`) oder, mit qb-inventory, die Datei aus dem Feld `image` des Items (in `qb-inventory/html/images/`). Lege ein Bild dort ab, benannt nach dem Item (`my_item.png`) oder so, wie `image` in `items` es sagt.

Wo das Inventar keine Bilder hat (das ESX-Standardinventar), suchen die Bildschirme im Ordner `images/` von di_farming (`images/my_item.png`). Du kannst auch einen eigenen Pfad mit `%s` für den Item-Namen setzen, zum Beispiel `Config.ImagePath = 'nui://my_images/items/%s.webp'`. Ein Item ohne Bild zeigt ein Kisten-Symbol. Siehe [Bilder](./configuration.md#bilder).

## Markiertes Geld

Ein Ankäufer, der in Schwarzgeld zahlen soll, nutzt `pay = 'black'` in `routes.lua`. Das ist das Schwarzgeld-Konto von di_core: das Item `black_money` auf Qbox, markiertes Geld auf QBCore (das Item `markedbills`, jede Tasche trägt ihren Wert), das Schwarzgeld-Konto auf ESX. Dafür brauchst du kein zusätzliches Item.

Ein Ankäufer kann auch mit jedem anderen Item bezahlen (`pay = { item = 'marked_bills' }`), ein Item pro Geldeinheit. Dieses Item muss es in deinem Inventar geben. Nutze `markedbills` von QBCore nicht so: Der Ankäufer gäbe eine Tasche pro Dollar aus, und keine davon trüge einen Wert. Auf QBCore zahlst du Schwarzgeld mit `pay = 'black'`.
