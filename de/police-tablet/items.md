---
order: 1
---

# Items

Standardmäßig braucht ein Mitglied einer Abteilung ein Item namens `tablet` (`Config.Open.item`). Benutzt es das Item, öffnet sich das Tablet. Der Server prüft das Item bei jeder Anfrage, wer es fallen lässt, kann mit einem offenen Tablet also nicht weiterarbeiten.

`Config.Open.item = false` lässt jedes Mitglied einer Abteilung das Tablet ohne Item benutzen. Es öffnet das Tablet dann mit dem Befehl oder der Taste.

## Das Item

| Item | Name | Benutzbar |
|------|------|-----------|
| `tablet` | Tablet | ja |

Das Script meldet das Item über di_core bei deinem Framework als benutzbar an: Du legst es nur an. Hat dein Server schon ein Item namens `tablet` (zum Beispiel von einem anderen MDT), sorge dafür, dass es keine eigene Benutzen-Aktion hat, oder trage einen anderen Namen in `Config.Open.item` ein.

> [!NOTE]
> Das Script bringt kein Item-Bild mit. Lege dein eigenes Bild unter dem Item-Namen ab, so wie es dein Inventar beschreibt.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['tablet'] = {
    label = 'Tablet',
    weight = 500,
    stack = false,
    close = true,
    description = 'Das Tablet deiner Abteilung.',
},
```

> [!IMPORTANT]
> Gib dem Item in ox_inventory keinen `client`- oder `server`-Block. Das Benutzen muss beim Framework ankommen, wo das Tablet es anmeldet.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
tablet = { name = 'tablet', label = 'Tablet', weight = 500, type = 'item', image = 'tablet.png', unique = true, useable = true, shouldClose = true, description = 'Das Tablet deiner Abteilung.' },
```

## QBCore

QBCore bringt ein Item `tablet` mit, markiert es aber als nicht benutzbar, deshalb bietet qb-inventory dafür kein Benutzen an. Ersetze in `qb-core/shared/items.lua` seine Zeile durch:

```lua
tablet = { name = 'tablet', label = 'Tablet', weight = 500, type = 'item', image = 'tablet.png', unique = true, useable = true, shouldClose = true, description = 'Das Tablet deiner Abteilung.' },
```

qb-inventory hat das Bild `tablet.png` schon. Starte den Server danach neu: qb-core liest seine Items beim Start.

## ESX-Standardinventar

In deiner Datenbank:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('tablet', 'Tablet', 1, 0, 1);
```

Starte den Server danach neu: ESX liest seine Items beim Start.

## Standalone

Auf Standalone hat di_core kein Framework, das benutzbare Items anmeldet, und ohne Inventar hält niemand ein Item. Setze `Config.Open.item = false` und lass die Mitglieder den Befehl oder die Taste nutzen. Mit einem Inventar fülle entweder den Hook `registerUsableItem` in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md#benutzbare-items)), oder öffne das Tablet aus der Benutzen-Aktion deines Inventars mit dem Server-Export:

```lua
exports.di_tablet:OpenTablet(source)
```

## Andere Regeln

Um etwas anderes als ein Item zu prüfen (ein Item mit Metadaten, ein Tablet im Fahrzeug), ändere `Open.HasTablet` in `server/open.lua`, siehe [Anpassung](./customization.md#server-hooks).
