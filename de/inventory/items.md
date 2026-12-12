---
order: 2
---

# Items

`di_inventory` hält jede Item-Definition im Format von ox_inventory. Gewichte sind überall in Gramm.

## Woher die Items kommen

| Framework | Item-Liste |
|-----------|------------|
| Qbox und ESX | `ox_inventory/data/items.lua` und `ox_inventory/data/weapons.lua` in der Compat-Ressource. Ohne `items.lua` gilt die eigene Liste in `di_inventory/data`, mit einer Warnung in der Konsole. |
| ESX, zusätzlich | Die Zeilen der SQL-Tabelle `items` von ESX, die die Item-Datei nicht definiert. Das Gewicht wird übernommen, wie es ist (ox_inventory macht es genauso), ein ESX-Gewicht von `1` heißt also 1 g. Trag echte Gewichte in `items.lua` ein. |
| QBCore | `shared/items.lua` von qb-core. `unique = true` wird zu `stack = false`, `shouldClose` zu `close`. Die Ausrüstungsfelder `backpack`, `vest` und `long` werden übernommen, wenn du sie dort an einem Item ergänzt (siehe unten). |
| Ohne Framework | `di_inventory/data/items.lua` und `di_inventory/data/weapons.lua`. |

Andere Scripts legen ihre Items über den Item-Hub von di_core an (`DI.RegisterItems`, siehe [di_core](../di_core/api.md)) oder über den Export `RegisterItems` von `di_inventory`. Ein Name, den es schon gibt, wird nie geändert. Ein so angelegtes Item zeigt **Benutzen** auf dem Bildschirm, wenn seine Angaben `usable = true` enthalten.

Groß- und Kleinschreibung spielen bei Namen keine Rolle: `Water`, `water` und ` water ` sind dasselbe Item. Scripts bekommen den Namen immer so, wie er in der Definition steht.

Die eigene Startliste in `di_inventory/data/items.lua` enthält Essen und Trinken, `money` und `black_money`, einen `backpack`, eine `vest` und die Items `phone`, `tablet`, `radio` und `lockpick_blueprint`. `di_inventory/data/weapons.lua` enthält jede GTA-Waffe mit ihrer Munition. Beide Dateien bleiben bearbeitbar, auch wenn die Ressource verschlüsselt ist.

## Das Item-Format

```lua
water = {
    label = 'Water',
    weight = 500,                -- Gramm
    stack = true,                -- Standard true; false: jedes Item bekommt einen eigenen Slot
    close = true,                -- Standard true: Benutzen schließt das Fenster
    description = 'A bottle of water.',
    consume = 1,                 -- wie viele eine Benutzung verbraucht; 0.2 senkt stattdessen die Haltbarkeit um 20
    client = {
        status = { thirst = 200000 },
        anim = 'drinking', prop = 'water', usetime = 2500,
    },
    server = { export = 'myresource.water' },
    buttons = { { label = 'Pour out', action = function(slot) end } },
},
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | der Name | Der Name, den Spieler sehen. |
| `weight` | `0` | Gewicht eines Items in Gramm. |
| `stack` | `true` | `false` gibt jedem Item einen eigenen Slot. Waffen, Rucksäcke und Container stapeln nie. |
| `close` | `true` | Das Benutzen schließt das Fenster. |
| `description` | keine | Text im Tooltip. |
| `consume` | siehe unten | Eine ganze Zahl verbraucht so viele Items pro Benutzung. Ein Bruch (zum Beispiel `0.2`) senkt die Haltbarkeit um diesen Anteil von 100, bei 0 verschwindet das Item. `0` verbraucht nichts. |
| `degrade` | keine | Minuten, bis das Item abläuft, gezählt ab seiner Herstellung. |
| `decay` | keine | `true`: Ein Item, das abgelaufen ist oder Haltbarkeit 0 erreicht, wird entfernt. |
| `client` | keine | Der Client-Block von ox_inventory: `status`, `anim`, `prop`, `usetime`, `cancel`, `export`, `image`, `useWhileDead` und der Rest. |
| `server.export` | keine | `'resource.function'`, wird beim Benutzen aufgerufen wie in ox_inventory. |
| `buttons` | keine | Zusätzliche Zeilen im Kontextmenü. |
| `image` | `name .. '.png'` | Die Bilddatei oder eine volle Adresse. `client.image` geht auch. |
| `backpack` | keine | Macht das Item zum Rucksack, siehe unten. |
| `container` | keine | `{ slots, maxWeight }`: Das Item öffnet sich wie ein kleiner Stash (paperbag und pizzabox von ox_inventory). |
| `vest` | keine | `true` macht das Item zur Weste, siehe unten. |
| `long` | keine | `true` an einer Waffe erlaubt ihr den Langwaffen-Slot, siehe unten. |

Ohne `consume` bekommt ein Item `consume = 1`, wenn es einen Client-Block mit `status`, `usetime` oder `export` hat oder einen `server.export`. Ein Item, das ein Usable-Item-Callback deines Frameworks behandelt und das selbst kein `consume` setzt, bekommt `0`: Dann entfernt es der Callback, nicht das Inventar. Ein QBCore-Item bekommt aus einem kopierten Client-Block nie ein `consume` oder einen Status, das erledigt sein Usable-Callback.

### Waffen

Die Waffen-Datei hat die Tabellen `Weapons`, `Components`, `Ammo` und `Tints`, wie bei ox_inventory. An einer Waffe ist `durability` der Verschleiß pro Schuss, `ammoname` das Munitions-Item, und `throwable = true` lässt sie stapeln, ohne Seriennummer. Eine neue Waffe bekommt `durability` 100, `ammo` 0, `components` und, wenn sie keine Wurfwaffe ist, eine Seriennummer und den Namen des Spielers, der sie bekommen hat (`registered`). Auf QBCore bekommen Waffen stattdessen `serie` und `quality` von qb.

Beim Nachladen nimmt die Waffe Munitions-Items vom Spieler: so viele Schuss, wie noch hineinpassen, höchstens den Stapel und nie mehr als 250 auf einmal.

## Ein Item benutzen

Eine Benutzung läuft in dieser Reihenfolge, wie bei ox_inventory: die `usingItem`-Hooks, der `server.export` des Items, der Client-Block (Animation, Prop, Fortschrittsbalken), der Usable-Item-Callback deines Frameworks, das `consume` und zuletzt das Event der Benutzung (`ox_inventory:usedItem` auf Qbox und ESX). Ein Spieler benutzt immer nur ein Item auf einmal, und der Slot ist gesperrt, solange die Benutzung läuft. Kehrt ein Usable-Item-Callback nie zurück, bleiben diese Benutzung und ihr Slot gesperrt, bis er zurückkehrt oder der Spieler geht, und die Konsole meldet das mit einer Zeile.

## Bilder

Mit `Config.ImagePath = 'auto'` kommen die Bilder vom ersten Treffer aus:

1. der Convar `inventory:imagepath`;
2. dem Ordner `web/images` der Compat-Ressource `ox_inventory`;
3. dem Ordner `html/images` der Compat-Ressource `qb-inventory`;
4. dem Ordner `web/images` von `di_inventory`, der bei Auslieferung leer ist.

Nach einem Wechsel werden also die Bilder genutzt, die du in die Compat-Ressource kopiert hast. Ein Item ohne Bild zeigt einen Platzhalter. Nennt `metadata.image` eines Slots eine Datei oder Adresse, zeigt der Slot stattdessen dieses Bild.

`metadata.imageurl` zeigt ein Bild aus dem Netz, wie bei ox_inventory. Die Adresse muss mit `http://` oder `https://` beginnen, ihr Host muss in der Convar `inventory:validhosts` stehen, und die Datei muss auf `.png`, `.apng` oder `.webp` enden. Ohne die Convar sind die Hosts `r2.fivemanage.com` und `i.fmfile.com` erlaubt. Die Convar ist eine JSON-Liste (`["r2.fivemanage.com"]`) oder ein JSON-Objekt (`{"r2.fivemanage.com": true}`). Eine Adresse, die eine Prüfung nicht besteht, wird ignoriert: Dann gilt `metadata.image`, danach das Bild des Items. Setz `Config.ImagePath` auf einen eigenen Ordner oder eine eigene Adresse, um einen anderen Ort zu nutzen.

## Rucksäcke

```lua
backpack = {
    label = 'Backpack', weight = 900, stack = false, close = false,
    backpack = { slots = 20, maxWeight = 25000, prop = 'p_michael_backpack_s' },
},
```

- Ein Rucksack wird im Rucksack-Slot der Ausrüstung getragen. Dann erscheinen seine Slots im Fenster, und das Prop hängt auf dem Rücken des Spielers (`backpack.prop`, sonst `Config.Equipment.backpackModel`).
- Der Inhalt wird wie ein Stash gespeichert, unter der ID in `metadata.container` des Items. Er bleibt im Rucksack, wenn der abgelegt, auf den Boden gelegt oder weitergegeben wird.
- Scripts sprechen die Slots des getragenen Rucksacks in jedem Export und in der Item-Liste des Spielers als `Config.Backpack.slotOffset + n` an (1001, 1002, ...).
- Ist `Config.Backpack.addOverflow` an, füllt `AddItem` zuerst die Taschen und dann den Rucksack.
- Ein Rucksack kommt nie in einen anderen Rucksack oder Container, und ein Container nie in sich selbst.
- Weder die Ausrüstungs-Slots noch der Inhalt des Rucksacks zählen zum Gewicht der Taschen.

## Westen

```lua
vest = { label = 'Body Armour', weight = 3000, stack = false, close = false, vest = true },
```

- Eine Weste wird im Westen-Slot der Ausrüstung getragen. Solange sie an ist, bestimmt `di_inventory` die Panzerung des Spielers: Sie entspricht `metadata.armour` der Weste (0 bis 100), und das Westen-Teil aus `Config.Equipment.vest.drawable` wird angezogen.
- Eine neue Weste beginnt mit voller Panzerung (`100`). Einen anderen Wert gibst du beim Hinzufügen mit, zum Beispiel `AddItem(source, 'vest', 1, { armour = 50 })`.
- Die Panzerung sinkt nur. Erreicht sie 0, wird die Weste entfernt, oder sie bleibt als kaputte Weste, wenn `Config.Equipment.vest.brokenKeep` an ist. Eine kaputte Weste gibt weder Panzerung noch Aussehen.

## Langwaffen

Eine Waffe mit `long = true` darf in den Langwaffen-Slot. Solange sie nicht gezogen ist, hängt sie auf dem Rücken (`Config.Equipment.weaponOnBack`), und die Hauptwaffen-Taste (`6`) zieht sie oder steckt sie weg. Die eigene `di_inventory/data/weapons.lua` setzt `long = true` bei Gewehren, Schrotflinten, Maschinengewehren, Scharfschützengewehren und Werfern. Die originale Waffen-Datei von ox_inventory kennt `long` nicht: Ergänze `long = true` in deiner `ox_inventory/data/weapons.lua` bei den Waffen, die in diesen Slot passen sollen.

## Ausrüstungs-Items auf QBCore

Die Items von qb-core haben kein Feld `backpack`, `vest` oder `long`. Auf QBCore bleiben die Ausrüstungs-Slots deshalb leer, bis du Items markierst. Ergänze die Felder an den Items in `shared/items.lua` von qb-core:

```lua
backpack = {
    name = 'backpack', label = 'Backpack', weight = 900, type = 'item', image = 'backpack.png', unique = true,
    backpack = { slots = 20, maxWeight = 25000 },
},
vest = {
    name = 'vest', label = 'Body Armour', weight = 3000, type = 'item', image = 'vest.png', unique = true,
    vest = true,
},
weapon_carbinerifle = {
    -- die Felder, die qb-core schon hat, plus:
    long = true,
},
```

`backpack` muss eine Tabelle sein, `vest` muss `true` sein, und `long` zählt nur bei Items mit `type = 'weapon'`.

## Status

`client.status` von ox_inventory (zum Beispiel `{ hunger = 200000 }`) wendet der Server an, einmal pro erfolgreicher Benutzung und bevor das Item verbraucht wird:

- **Qbox:** nur `hunger`, `thirst` und `stress`, andere Schlüssel werden ignoriert. Ein Wert jenseits von plus oder minus 100 wird mit 0.0001 multipliziert (aus 200000 wird 20), ein Wert von -100 bis 100 gilt, wie er ist. Der neue Wert ist der aktuelle plus dieser, gehalten zwischen 0 und 100, geschrieben mit `SetMetadata` von qbx_core.
- **ESX:** nur solange esx_status läuft. Jeder Schlüssel geht mit unverändertem Wert an esx_status, also funktionieren alle Status von esx_status.
- **QBCore und ohne Framework:** nichts. Auf QBCore übernimmt das wie bisher der Usable-Callback des Items.

## Haltbarkeit

`metadata.durability` von 0 bis 100 ist ein Prozentwert. Ein Wert über 100 ist ein Zeitpunkt (Unix-Sekunden), zu dem das Item abläuft, gesetzt durch `degrade`.

- Ein Item mit Haltbarkeit 0 lässt sich nicht benutzen, außer es hat `degrade`.
- Ein Item mit `decay` wird entfernt, wenn es 0 erreicht oder abläuft.
- Ein abgelaufenes Item ohne `decay` fällt auf Haltbarkeit 0 und bleibt.
- Neue Waffen und Items mit `degrade` oder einem gebrochenen `consume` bekommen bei ihrer Herstellung eine Haltbarkeit.
- Items, die Scripts über di_core mit `durability = true` anlegen, sind Werkzeuge: Sie stapeln nie und starten bei 100.

## Unbekannte Items

Ein gespeichertes Item, zu dessen Namen es keine Definition gibt, bleibt erhalten: Es wird unverändert geladen und gespeichert, wiegt nichts, lässt sich weder benutzen noch verschieben und erscheint als unbekannt. Startet später eine Ressource, die das Item anlegt, wird es ein normales Item.
