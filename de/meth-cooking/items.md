---
order: 2
---

# Items

Meth Cooking arbeitet mit Items deines Inventars: dem Labor-Set, den Zutaten, dem Gas, einer Gasmaske, dem Blech, das eine Charge ergibt, und den Tüten, in die es verpackt wird. Du trägst sie einmal in `Config.Items` in der `config.lua` ein, und di_core meldet sie bei jedem Start in deinem Inventar an. Alle sind erfundene Namen eines Spiels.

## Config.Items

Ab Werk steht in `Config.Items` das, was die Einstellungen nennen: das Labor-Set (`Config.Lab.kit`) und die Gasmaske (`Config.Fumes.mask`). Die Items des Beispielrezepts stehen auskommentiert dabei: Entferne das `-- ` davor zusammen mit dem Rezept.

```lua
Config.Items = {
    lab_kit  = { label = 'Lab Kit',  weight = 8000, stack = false, usable = true, description = 'Burner, glassware and hoses. Fits into the back of a camper.' },
    gas_mask = { label = 'Gas Mask', weight = 600,  stack = false, description = 'Keeps the fumes of a lab out.' },
    -- lab_base    = { label = 'Ashroot Base',      weight = 500,  description = 'A grey powder. The start of every batch.' },
    -- lab_solvent = { label = 'Greywater Solvent', weight = 800,  description = 'A canister of cloudy liquid.' },
    -- lab_reagent = { label = 'Ember Reagent',     weight = 300,  description = 'Glows faintly. Keep it away from heat until it is time.' },
    -- lab_salt    = { label = 'Tarn Salt',         weight = 300,  description = 'Makes the crystals form.' },
    -- lab_gas     = { label = 'Gas Bottle',        weight = 2000, description = 'Enough gas for one batch.' },
    -- meth_tray   = { label = 'Crystal Tray',      weight = 1000, usable = true, description = 'A finished batch. Use it with plastic bags to pack it.' },
    -- plastic_bag = { label = 'Plastic Bag',       weight = 5,    description = 'An empty bag.' },
    -- meth_bag    = { label = 'Crystal Bag',       weight = 100,  description = 'Packed and ready to sell.' },
}
```

Die Labels und Beschreibungen sind auf Englisch. Für einen deutschen Server änderst du sie, zum Beispiel `label = 'Labor-Set'`, `description = 'Brenner, Glasgeräte und Schläuche. Passt ins Heck eines Campers.'`.

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name im Inventar. |
| `weight` | Gramm. |
| `description` | Optional. |
| `stack` | Optional, Standard `true`. |
| `image` | Optional: der Dateiname des Bildes. Standard: der Item-Name plus `.png`. |
| `usable` | `true` für ein Item, das der Spieler aus dem Inventar benutzt: das Set und jedes Blech eines Verpackungsrezepts. Das Script setzt es von selbst, wo du es weglässt. Auf QBCore zeigt es den Knopf "Benutzen". |

Jedes Item, das ein Rezept, ein Verpackungsrezept oder ein Abnehmer nutzt, gehört in diese Liste. Hat dein Server schon eine Plastiktüte, eine Gasflasche oder eine Gasmaske, trägst du den Namen dieses Items in die Config ein und lässt den Eintrag weg: Ein Item, das dein Inventar schon hat, wird nie verändert.

## So bekommt dein Inventar die Items

Beim Start gibt das Script `Config.Items` an di_core (`DI.RegisterItems`). Was passiert, hängt vom Inventar ab:

| Inventar | Was passiert | Benutzbar |
|----------|--------------|-----------|
| di_inventory | Die Items werden hinzugefügt. | sofort |
| qb-inventory (QBCore) | qb-core fügt sie zu `QBCore.Shared.Items` hinzu. | sofort |
| ESX-Standardinventar, ox_inventory auf ESX | di_core schreibt sie in die SQL-Tabelle `items`. | nach dem nächsten Server-Neustart |
| ox_inventory auf Qbox, QBCore oder Standalone | Die Konsole gibt einen Block für `ox_inventory/data/items.lua` aus. Füge ihn dort ein. | nach dem nächsten Server-Neustart |
| qs-inventory | Die Konsole gibt einen Block für `qs-inventory/shared/items.lua` aus. Füge ihn dort ein. | nach dem nächsten Server-Neustart |

di_core schreibt eine Zeile pro Fall, zum Beispiel:

```bash
[di_core] di_methlab: items written to the ESX items table, usable after the next server restart: gas_mask, lab_kit
```

Ein Item, das die Config nutzt (eine Zutat, ein Blech, eine Tüte), das aber weder in deinem Inventar noch in `Config.Items` steht, wird etwa 15 Sekunden nach dem Start einmal genannt. Mit den Güten wird ein fehlendes Blech oder eine fehlende Tüte mit dem einfachen Item genannt, die Güten dahinter in Klammern: Ein Eintrag des einfachen Items in `Config.Items` macht sie alle.

```bash
[di_methlab] these items are not in your inventory yet and not in Config.Items: plastic_bag. Add them to Config.Items in config.lua (the documentation has ready entries).
```

Das Script arbeitet derweil mit den Items, die es gibt: Das Set lässt sich einbauen, sobald dein Inventar es kennt.

> [!IMPORTANT]
> Gib diesen Items in ox_inventory keinen `client`- oder `server`-Block. Das Benutzen muss beim Framework ankommen, wo Meth Cooking es anmeldet.

## Die Items des Beispiels

| Item | Label | Wofür | Benutzbar |
|------|-------|-------|-----------|
| `lab_kit` | Lab Kit | Wird einmal in ein Fahrzeug eingebaut und macht es zum Labor | ja |
| `gas_mask` | Gas Mask | Schützt vor den Dämpfen, solange du sie dabeihast, wird nicht verbraucht | nein |
| `lab_base` | Ashroot Base | Zutat: 2 pro Charge, kommt im ersten Schritt dazu | nein |
| `lab_solvent` | Greywater Solvent | Zutat: 1 pro Charge | nein |
| `lab_reagent` | Ember Reagent | Zutat: 1 pro Charge | nein |
| `lab_salt` | Tarn Salt | Zutat: 1 pro Charge, kommt im letzten Schritt dazu | nein |
| `lab_gas` | Gas Bottle | Das Gas des Brenners: 1 pro Charge | nein |
| `meth_tray` | Crystal Tray | Eine fertige Charge | ja |
| `plastic_bag` | Plastic Bag | Verpacken: 1 Blech und 10 Tüten ergeben 10 abgepackte Tüten | nein |
| `meth_bag` | Crystal Bag | Abgepackt, wird an die Abnehmer verkauft | nein |
| `marked_bills` | Marked Bills | Nur wenn die Abnehmer mit einem Item zahlen (`Config.Buyers.item`). Nicht auf QBCore, siehe [QBCore](#qbcore). | nein |

### Reinheit auf dem Item

Mit `Config.Purity.metadata = 'auto'` (dem Standard) steht die Reinheit einer Charge als Item-Metadaten auf dem Blech und auf den Tüten, über di_core, in jedem Inventar, das Metadaten speichert und zwei Reinheiten getrennt hält: di_inventory, ox_inventory und qb-inventory. Eine Charge ergibt das einfache Item `meth_tray` mit `purity` (gerundet auf `Config.Purity.step`) und einer `description` wie `Reinheit: 85 %`. Das Verpacken gibt die Reinheit an `meth_bag` weiter, und die Abnehmer zahlen danach. Items unterschiedlicher Reinheit stapeln nicht. Das Script meldet das einfache `meth_tray` und `meth_bag` mit `separate = { 'purity' }` an, damit di_core auch einen Spieler abweist, der einen Stapel auf einen Stapel anderer Reinheit zieht (wo das Inventar di_core das prüfen lässt; ein älterer di_core übergeht das Feld).

Das ESX-Standardinventar speichert keine Metadaten, und in qs-inventory könnten Spieler zwei Reinheiten von Hand zusammenlegen. Dort wird eine Charge stattdessen zu einem Item pro Güte (`Config.Purity.grades`): `meth_tray_low`, `meth_tray_mid`, `meth_tray_high`, und genauso bei den Tüten. Du trägst sie nicht ein: Das Script macht sie aus dem Eintrag des einfachen Items, mit dessen Gewicht und Bild und einem Label wie `Crystal Tray (hoch)`, und lässt im ESX-Standardinventar das einfache Item selbst weg, weil es dort nie ausgegeben wird. Das Wort der Güte kommt aus den Sprachdateien (`grade_low`, `grade_mid`, `grade_high`) der Sprache bei diesem Start. ESX behält das Label, das es zuerst geschrieben hat: Eine spätere Änderung der Sprache benennt die Items in der Tabelle nicht um. Willst du einem Güte-Item einen eigenen Eintrag geben, trägst du es selbst in `Config.Items` ein. Dort schlägt nichts fehl: Das Script schickt diesen Inventaren nie Metadaten.

`Config.Purity.metadata = false` nutzt die Güten in jedem Inventar. Außerhalb des ESX-Standardinventars bleiben das einfache `meth_tray` und `meth_bag` dann angemeldet, damit die einfachen Items, die deine Spieler mit Metadaten hergestellt haben, erhalten bleiben.

### Update von einer früheren Version

Frühere Versionen schrieben die Reinheit nur mit ox_inventory auf das Item und nutzten überall sonst die Güte-Items (`meth_tray_high`, `meth_bag_mid` und so weiter). Jetzt ist der Standard `'auto'`: In di_inventory, ox_inventory und qb-inventory ergibt eine neue Charge das einfache `meth_tray` und `meth_bag` mit der Reinheit darauf.

- Die Güte-Items, die deine Spieler schon haben, funktionieren weiter, solange ihre Einträge in der Item-Liste deines Inventars bleiben: Ein Güte-Blech lässt sich weiter benutzen und verpacken (seine Tüten tragen die Reinheit seiner Güte), und Güte-Tüten verkaufen sich weiter zum Preis ihrer Güte. Nichts geht verloren.
- Willst du weiter Güte-Items herstellen, setze `Config.Purity.metadata = false`.
- Sonst trägst du `meth_tray` und `meth_bag` in `Config.Items` ein. Mit ox_inventory auf Qbox, QBCore oder Standalone fügst du den Block ein, den die Konsole ausgibt, und startest den Server neu: Bis dahin lässt sich ein fertiges Blech nicht mitnehmen.
- Ein eigenes Verkaufs-Script, das die Güte-Namen liest (`meth_bag_high`), muss für die neuen Tüten `purity` aus den Daten des Items lesen, siehe [Anpassung](./customization.md).
- qs-inventory behält die Güten wie bisher.
- Die Datenbank enthält nur die Labore, dort ändert sich nichts.

### Bilder

Das Script liefert keine Item-Bilder mit. Lege eigene Bilder unter den Item-Namen ab, so wie dein Inventar es dokumentiert (oder setze `image` in `Config.Items`). Der Kochbildschirm zeigt die Zutaten mit dem Bild, das dein Inventar für sie hat, und di_core findet es (`DI.GetItemImage`). Eine Zutat ohne Bild erscheint nur mit ihrem Namen.

## QBCore

Abnehmer, die auf QBCore in Schwarzgeld zahlen: Lass `Config.Buyers.item = false` und setze `account = 'black'`. di_core zahlt dieses Konto in den markierten Scheinen von QBCore (`markedbills`) aus. Setze nicht `item = 'markedbills'`: Der Abnehmer gäbe eine Tasche pro Dollar aus, und keine davon trüge einen Wert.

## Standalone

Auf Standalone hat di_core kein Framework, das benutzbare Items anmeldet. Fülle entweder den Hook `registerUsableItem` in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md#benutzbare-items)), oder rufe den Export aus der Benutzen-Aktion deines Inventars auf:

```lua
-- Server: benutzt ein Item des Scripts für einen Spieler. True, wenn das Item eines des Scripts ist.
exports.di_methlab:UseItem(source, 'lab_kit')
exports.di_methlab:UseItem(source, 'meth_tray')
```

## Woher die Zutaten kommen

Das Script nutzt die Items nur. Woher Spieler das Set, die Zutaten, das Gas und die Tüten bekommen, entscheidet dein Server, und damit auch, wie schwer eine Charge zu bekommen ist. Drei übliche Wege, die sich mischen lassen:

- **Ein Shop**, der die Teile verkauft, nach denen niemand fragen würde, zum Beispiel mit [Item Shop](../item-shop/README.md) (`di_shops`): die Lösung, das Gas, die Plastiktüten und die Gasmaske.
- **Eine Route** mit [Farming](../farming/README.md) (`di_farming`): ein Feld, auf dem die Basis gepflückt wird, ein Arbeiter, der Salz aus Stein kocht.
- **Beute, Jobs und andere Scripts**: Das Reagenz und das Set eignen sich gut für etwas Seltenes, aus einem Raub, einer Gang-Mission oder von einem eigenen Dealer. Jedes Script, das Items ausgibt, kann das, zum Beispiel auf dem Server:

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
