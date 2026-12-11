---
order: 1
---

# Inventar wechseln

`di_inventory` liest und schreibt deine Inventare in denselben Tabellen und im selben Format wie das Inventar, das es ersetzt. Auf Qbox und QBCore muss nichts umgewandelt werden. Auf ESX mit dem eigenen Inventar wird die Zeile jedes Spielers einmal umgewandelt. Willst du zurück, bereiten zwei Konsolenbefehle die Datenbank für dein altes Inventar vor.

> [!IMPORTANT]
> Mach ein Backup deiner Datenbank, bevor du wechselst, und ebenso, bevor du zurückwechselst.

## Wo die Daten bleiben

| Framework | Spieler | Stashes | Kofferräume und Handschuhfächer |
|-----------|---------|---------|---------------------------------|
| Qbox | `players.inventory` (Format von ox_inventory) | Tabelle `ox_inventory` (`owner`, `name`, `data`) | `player_vehicles.trunk` und `.glovebox` |
| ESX | `users.inventory` (Format von ox_inventory) | Tabelle `ox_inventory` | `owned_vehicles.trunk` und `.glovebox`, nach Kennzeichen |
| QBCore | `players.inventory` (Format von qb-inventory) | Tabelle `inventories` | `inventories`-Zeilen `trunk-<Kennzeichen>` und `glovebox-<Kennzeichen>` |
| Ohne Framework | Tabelle `di_inventory_players` | Tabelle `di_inventory_stashes` | Tabelle `di_inventory_stashes` |

Die drei Ausrüstungs-Slots werden als die drei Slots nach den Taschen gespeichert. Der Inhalt eines angelegten Rucksacks wird wie ein Stash gespeichert, unter der ID in `metadata.container` des Rucksacks. Ein leeres Inventar wird so geschrieben, wie es das alte Inventar schreibt: `NULL` auf Qbox und ohne Framework, `'[]'` auf ESX und QBCore.

Lädt ein Spieler, rutscht ein Item außerhalb der Taschen-Slots oder in einem Ausrüstungs-Slot, in den es nicht passt, in einen freien Taschen-Slot. Was keinen Platz findet, kommt in den Stash `returned_<Identifier>`. Das passiert zum Beispiel, wenn du die Zahl der Taschen-Slots verringerst.

Items, deren Namen dein Server (noch) nicht kennt, bleiben wie sie sind: Sie werden unverändert geladen und gespeichert, wiegen nichts, lassen sich weder benutzen noch verschieben und erscheinen als unbekannt. Sobald es eine Definition für den Namen gibt, sind sie wieder normale Items.

## Von ox_inventory (Qbox und ESX)

1. Stoppe den Server und nimm den alten `ox_inventory`-Ordner aus `resources`. Behalte seinen `data`-Ordner und seine Bilder aus `web/images`.
2. Lege `di_inventory` und die Compat-Ressource `ox_inventory` in `resources`.
3. Kopiere die alten `data/*.lua`-Dateien nach `ox_inventory/data` und die alten Bilder nach `ox_inventory/web/images`. `di_inventory` liest dort `items.lua`, `weapons.lua`, `shops.lua`, `stashes.lua`, `crafting.lua`, `vehicles.lua`, `licenses.lua` und `evidence.lua`.
4. Starte den Framework-Kern, dann `di_core`, dann `di_inventory`, dann `ox_inventory`, siehe [Installation](./README.md#installation).

Fehlt `ox_inventory/data/items.lua`, nutzt `di_inventory` seine eigene Startliste aus `di_inventory/data` und schreibt eine Warnung in die Konsole.

Deine Convars (`inventory:slots`, `inventory:weight`, `inventory:keys`, `inventory:imagepath` und die anderen) gelten weiter. Ein Wert, den du in `config.lua` setzt, hat Vorrang vor der Convar. Sie gelten auch für `di_inventory export` und `convertinventory esx`: Mit `Config.Pockets.slots = 'auto'` nutzen beide die Taschenzahl aus `inventory:slots`.

## Von qb-inventory (QBCore)

1. Stoppe den Server und nimm den alten `qb-inventory`-Ordner aus `resources`. Behalte seine Bilder aus `html/images`.
2. Lege `di_inventory` und die Compat-Ressource `qb-inventory` in `resources`.
3. Kopiere die alten Bilder nach `qb-inventory/html/images`. Deine Items bleiben in `shared/items.lua` von qb-core.
4. Starte `qb-core`, dann `di_core`, dann `di_inventory`, dann `qb-inventory`.

Hat deine Datenbank noch die Tabellen von qb-inventory 1.x (`stashitems`, `trunkitems`, `gloveboxitems`), werden ihre Zeilen beim ersten Start einmal nach `inventories` kopiert.

## Vom eigenen Inventar von ESX

1. Stoppe `esx_inventory` und nimm es aus deiner `server.cfg`.
2. Lege `di_inventory` und die Compat-Ressource `ox_inventory` in `resources`. es_extended schaltet in seinen ox_inventory-Modus, sobald es eine Ressource mit diesem Namen gibt.
3. Lass `Config.CustomInventory` von es_extended auf `'ox'` oder ungesetzt. Bei jedem anderen Wert startet `di_inventory` nicht.
4. Starte `es_extended`, dann `di_core`, dann `di_inventory`, dann `ox_inventory`.

Zwei Konsolenzeilen beim Start sind auf ESX normal:

- `ox_inventory/data/items.lua is missing, the own item list is used`: ESX hat keine Datendateien von ox. Die Items kommen aus der Tabelle `items` deiner Datenbank und aus der eigenen Liste von `di_inventory`.
- `[es_extended] ox_inventory: using direct export proxy`: es_extended ruft dann die Exporte von `ox_inventory` einzeln auf. Alles funktioniert gleich; es_extended zeigt diese Zeile auch mit dem originalen ox_inventory, weil Funktionen, die zwischen zwei Ressourcen übergeben werden, seine Prüfung nie bestehen.

Das eigene Format von ESX hält Anzahlen pro Item in `users.inventory`, Waffen in `users.loadout` und Geld in `users.accounts`. Eine Zeile in diesem Format wird umgewandelt, wenn der Spieler zum ersten Mal lädt:

- Bargeld wird zum Item `money`, Schwarzgeld zum Item `black_money`. Die Bank bleibt ein Konto.
- Jede Waffe aus dem Loadout wird ein Waffen-Item mit Munition und Tint.
- ESX benennt seine Aufsätze anders als die Komponenten-Items. Ein Aufsatz kommt auf die Waffe, wenn er schon ein Komponenten-Item ist oder wenn `Config.Convert.esxComponents` seinen Namen einem zuordnet (siehe [Konfiguration](./configuration.md#von-esx-umstellen)). Jeder andere Aufsatz bleibt in `metadata.esxComponents` bei der Waffe, wirkt im Spiel nicht und wird von `esxexport` zurückgeschrieben. Die Konsole nennt jeden solchen Aufsatz einmal.
- Eine Wurfwaffe wird zu so vielen Items, wie ihre Munition angibt. Das ist unsere Entscheidung: ESX legt nicht fest, wie Wurfwaffen gezählt werden.
- Alles kommt in die Taschen. Was nicht passt, landet im Stash `returned_<Identifier>`, den der Spieler unter dem Titel "Zurückgelegte Items" öffnet.
- Vorher wird die alte Zeile in die Tabelle `di_inventory_esx_backup` kopiert, und `users.loadout` wird geleert.

Um alle Zeilen auf einmal umzuwandeln statt beim ersten Laden jedes Spielers, gib `convertinventory esx` in die Server-Konsole ein. Ein Charakter, der online ist, gerade lädt oder aufs Speichern wartet, wird mit einer Konsolenzeile übersprungen und beim nächsten Laden umgewandelt. So holst du die alten Spalten aus dem Backup zurück:

```sql
UPDATE users u JOIN di_inventory_esx_backup b ON b.identifier = u.identifier
SET u.inventory = b.inventory, u.loadout = b.loadout, u.accounts = b.accounts
```

## Zurückwechseln

Gib diese Befehle in die Server-Konsole ein, während kein Spieler online ist. Sie werden abgelehnt, solange Spieler online sind oder Inventare noch aufs Speichern warten. Während einer läuft, kann niemand beitreten, und es läuft immer nur einer. Beide speichern zuerst jedes geänderte Inventar. Sie funktionieren auch, wenn `di_inventory` den Start verweigert hat (zum Beispiel wegen `Config.CustomInventory`).

### `di_inventory export`

Bereitet die Datenbank für ox_inventory oder qb-inventory vor:

- Items in den drei Ausrüstungs-Slots und der Inhalt jedes Rucksacks, den ein Spieler trägt, wandern in freie Taschen-Slots. Die Rucksack-Stashes werden geleert.
- Ein Rucksack, der in einem Stash, einem Kofferraum, einem Handschuhfach oder einem `returned_`-Stash liegt, wird ebenfalls ausgepackt: Sein Inhalt kommt in die niedrigsten freien Slots desselben Stashs oder Fahrzeugs, und der Rucksack bleibt leer dort liegen.
- Was nicht passt, kommt in den Stash `returned_<Identifier>`, gespeichert in der alten Stash-Tabelle: auf Qbox und ESX in `ox_inventory` mit leerem Besitzer und dem Namen `returned_<Identifier>`, auf QBCore als `inventories`-Zeile `returned_<citizenid>`.
- Die `container`-Items von ox_inventory (paperbag, pizzabox und deine eigenen) bleiben, wie sie sind.

Grenzen des Exports:

- Der Export kennt die Slot-Zahl eines Stashs oder Kofferraums nicht. In einem vollen Stash können ausgepackte Items in Slots oberhalb der Zahl landen, die dein altes Inventar ihm gibt. Sie sind gespeichert, aber das alte Inventar zeigt sie vielleicht erst, wenn du den Stash größer machst.
- Ein Rucksack in einem anderen Rucksack wird nicht ausgepackt.
- Ablagen auf dem Boden bleiben nicht erhalten: Sie enden mit dem Neustart ohnehin.
- Zeilen der Tabelle `ox_inventory` ohne Besitzer (`NULL`) werden übersprungen. `di_inventory` schreibt einen leeren Besitzer, solche Zeilen enthalten also keinen seiner Rucksäcke.

Die Konsole zeigt, wie viele Items in die Taschen gewandert und wie viele in `returned_`-Stashes gelandet sind. Danach stoppst du den Server, entfernst `di_inventory` und die Compat-Ressource und setzt dein altes Inventar wieder ein.

Um einem Spieler seinen `returned_`-Stash im alten Inventar zu geben, öffnest du ihn mit den Exports dieses Inventars. Bei qb-inventory zum Beispiel:

```lua
exports['qb-inventory']:OpenInventory(source, 'returned_' .. citizenid, { label = 'Zurückgelegte Items', maxweight = 1000000, slots = 50 })
```

Bei ox_inventory registrierst du mit `RegisterStash` einen Stash mit dem Namen `returned_<Identifier>` ohne Besitzer und öffnest ihn dann für den Spieler.

### `di_inventory esxexport`

Nur auf ESX. Schreibt jeden Spieler in das eigene Format von ESX zurück, für einen Server, der wieder zu `esx_inventory` geht:

- Items werden zu Anzahlen pro Name in `users.inventory`. Slot-Positionen und alle Metadaten gehen verloren, außer den Waffendaten unten.
- Waffen kommen mit Munition, Aufsätzen und Tint in `users.loadout`. Aufsätze, die bei der Umstellung beiseitegelegt wurden, gehen unter ihrem ESX-Namen zurück. Ein Komponenten-Item geht unter dem ESX-Namen zurück, den `Config.Convert.esxComponents` ihm gibt, sonst unter seinem Item-Namen, den ESX nicht kennt: In `di_inventory` angebrachte Aufsätze gehen nur zurück, wenn die Zuordnung sie nennt. Eine Wurfwaffe wird mit ihrer Item-Anzahl als Munition zurückgeschrieben.
- Die Items `money` und `black_money` werden zu den Konten `money` und `black_money`.
- Der Inhalt von Rucksäcken und Containern wird mit dem Spieler zurückgeschrieben, die Container-Stashes werden geleert.
- ESX hält eine Waffe pro Name. Eine zweite Waffe mit demselben Namen kommt in den Stash `returned_<Identifier>`, mit einer Konsolenzeile.

Entferne danach auch die Compat-Ressource `ox_inventory`, damit es_extended wieder sein eigenes Inventar nutzt.
