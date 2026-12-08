---
order: 2
---

# Konfiguration

Jede Einstellung steht in `config.lua`: die Werkbänke, die Rezepte, die Grenze der Aufträge, die Fahrzeuge und wie sich eine Werkbank öffnet. Starte `di_crafting` nach einer Änderung neu.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. Oder nenne eine Datei aus `locales/`: `'en'`, `'de'`. |
| `Config.Debug` | `false` | Schreibt in die Serverkonsole, was das Script tut, und die Standard-Zeilen von `Open.Log`. Lass es auf einem Live-Server aus. |
| `Config.ImagePath` | `'auto'` | Wo der Bildschirm die Item-Bilder findet, siehe [Bilder](#bilder). |

## Interaktion

```lua
Config.Interaction = 'auto'
Config.Key = { control = 38, label = 'E' }
Config.TargetIcon = 'fa-solid fa-screwdriver-wrench'
```

| Option | Bedeutung |
|--------|-----------|
| `Config.Interaction` | `'auto'`: das Target von di_core (ox_target oder qb-target), wenn eines läuft, sonst der Tasten-Hinweis. `'target'`: nur das Target (der Tasten-Hinweis, wenn kein Target läuft). `'key'`: immer der Tasten-Hinweis. |
| `Config.Key` | Der Tasten-Hinweis: die Control-ID (`38` ist `E`) und der Buchstabe im Hinweis. |
| `Config.TargetIcon` | Das Symbol der Target-Option (Font Awesome). |

Der Hinweis lautet `[E] Workbench benutzen`. Er verschwindet, solange der Spieler in einem Fahrzeug sitzt.

## Entfernungen

```lua
Config.Distance = {
    interact = 2.0,
    use = 5.0,
    prop = 60.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `interact` | Meter von der Werkbank, ab denen der Tasten-Hinweis und das Target erscheinen. |
| `use` | Meter von der Werkbank, in denen der Bildschirm offen bleibt. Der Server prüft das bei jeder Anfrage. Geht ein Spieler weiter weg, wird sein Bildschirm geschlossen. |
| `prop` | Meter von der Werkbank, ab denen ihr Prop im Spiel des Spielers steht. |

## Bilder

`Config.ImagePath = 'auto'` zeigt die Bilder deines Inventars: `nui://ox_inventory/web/images/<item>.png`, `nui://qs-inventory/html/images/<item>.png` oder, mit qb-inventory, die Datei aus dem Feld `image` des Items in den Shared Items von qb-core (in `nui://qb-inventory/html/images/`). Läuft keines davon, nutzt es den Ordner `images/` von di_crafting: Lege deine Bilder dort als `<item>.png` ab (`lockpick.png`). Der Ordner liegt leer bei, mit einer kurzen README. Setze einen eigenen Pfad mit `%s` für den Item-Namen, zum Beispiel `'nui://my_inventory/html/images/%s.png'`. Ein Item ohne Bild zeigt ein Kisten-Symbol.

## Aufträge

```lua
Config.Orders = {
    max = 3,
    expireDays = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `max` | Wie viele Aufträge ein Spieler gleichzeitig haben darf, über alle Werkbänke zusammen, laufende und fertige. Von `1` bis `100`. Aufträge an einer Werkbank, die es gerade nicht gibt, zählen nicht. |
| `expireDays` | Fertige Aufträge, die niemand abholt, werden nach so vielen Tagen gelöscht, mit ihren Items. `false`: Sie bleiben für immer. |

> [!CAUTION]
> Ein Auftrag, den `expireDays` löscht, ist mit seinem Produkt und seinen Materialien weg. Der Spieler bekommt nichts zurück. Der Server sucht alle 10 Minuten nach alten Aufträgen.

So funktionieren Aufträge:

- Ein Auftrag ist ein Rezept an einer Werkbank, mit einer Menge. Ein Spieler hat höchstens einen Auftrag pro Rezept und Werkbank.
- Die Materialien der ganzen Menge werden beim Start des Auftrags genommen. Der Auftrag merkt sich, was genommen wurde und was er ergibt: Eine spätere Änderung am Rezept ändert nie einen laufenden Auftrag.
- Ein Auftrag läuft auf der Uhr des Servers (`os.time()`): bei geschlossenem Bildschirm, wenn der Spieler offline ist, und über einen Neustart hinweg.
- Ist ein Auftrag fertig, bekommt sein Besitzer eine Nachricht (`Dein Auftrag ist fertig: 2x Lockpick. Hol ihn hier ab: Workbench.`). Ein Spieler, der offline war, bekommt beim nächsten Login eine Nachricht: `An der Werkbank warten fertige Gegenstände auf dich.`
- Fertige Items warten an der Werkbank, bis der Spieler sie abholt. Der Spieler muss an dieser Werkbank stehen.
- Ein laufender Auftrag lässt sich abbrechen, dann kommt jedes Material zurück. Ein fertiger Auftrag lässt sich nur abholen.
- Gibt es das Produkt eines Auftrags beim Abholen in deinem Inventar nicht mehr (du hast das Item entfernt), bekommt der Spieler stattdessen die Materialien zurück.
- Aufträge an einer Werkbank, die es gerade nicht gibt (mit `RemoveStation` entfernt oder aus `config.lua` genommen), warten in der Tabelle. Sie zählen nicht zu `max`, zählen wieder, sobald die Werkbank zurück ist, oder laufen mit `expireDays` ab. Ist die Werkbank zurück, kann ein Spieler eine Zeit lang mehr Aufträge haben als `max`: Einen neuen startet er erst, wenn er wieder darunter ist.

## Fahrzeuge

```lua
Config.Vehicles = {
    enabled = true,
    radius = 25.0,
    max = 6,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | Lieferung in einen Kofferraum. `false` schaltet sie aus. |
| `radius` | Wie nah an der Werkbank das Fahrzeug stehen muss (Meter, höchstens `200`). |
| `max` | Höchstens so viele Fahrzeuge werden angeboten, die nächsten zuerst. Von `0` bis `20`; `0` schaltet die Lieferung aus. |

Die Lieferung in einen Kofferraum braucht ein Inventar mit Kofferräumen, die andere Scripts füllen können: ox_inventory. Mit jedem anderen Inventar werden keine Fahrzeuge angeboten (siehe `Open.TrunkSupported` in [Anpassung](./customization.md#server-hooks)).

Ist die Lieferung an, zeigt der Bildschirm eine Kachel für jedes eigene Fahrzeug, das gespawnt ist und im `radius` der Werkbank steht: den Namen des Fahrzeugs, sein Kennzeichen und, auf Qbox, QBCore und mit di_garage, seine Nummer (`# 519`). Der Spieler wählt eines vor dem Start. Beim Abholen kommt das Produkt in seinen Kofferraum. Ist das Fahrzeug weggefahren oder sein Kofferraum voll, wird das Abholen abgelehnt und **Ins Inventar holen** angeboten.

Ein Kofferraum hat 3 Sekunden für eine Antwort. Antwortet er zu spät, sieht der Spieler `Keine Antwort vom Server.` Der Auftrag wartet dann an seiner Werkbank, bis die Antwort kommt: Er zählt weiter zu `Config.Orders.max`, und Abholen oder Abbrechen wird mit `Deine letzte Lieferung ist noch unterwegs. Versuch es gleich noch einmal.` abgelehnt. Hat der Kofferraum geantwortet, ist das Produkt im Kofferraum, oder der Auftrag ist zurück an der Werkbank und lässt sich wieder abholen.

Welche Fahrzeuge als eigene zählen, entscheidet `Open.OwnedVehicles` (`server/open.lua`): `player_vehicles` von Qbox und QBCore, `owned_vehicles` von ESX und auf Standalone die Tabelle von di_garage, solange di_garage läuft.

## Sicherheit

```lua
Config.Security = {
    burst = 20,
    perSecond = 5,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `burst` | Anfragen, die ein Spieler auf einmal senden darf. |
| `perSecond` | Anfragen, die ein Spieler danach pro Sekunde senden darf. |
| `invalidLimit` | Fehlerhafte Anfragen (kein normales Spiel sendet sie), bevor der Spieler ignoriert wird. |
| `invalidWindow` | Sekunden, in denen die fehlerhaften Anfragen gezählt werden, und die Sekunden, für die der Spieler dann ignoriert wird. |

Die Standardwerte passen für jeden normalen Spieler. Die Seite sagt nur, was der Spieler will ("dieses Rezept, eine Menge von 4"). Den Rest macht der Server:

- Jede Anfrage prüft erneut, dass der Spieler an der Werkbank steht (`Config.Distance.use`), nicht tot ist, zu ihren Jobs oder Gangs gehört, ihr Schlüssel-Item trägt und deine eigene Regel erfüllt (`Open.CanUseStation`).
- Der Server zählt die Materialien, die Werkzeuge und den Bauplan selbst und nimmt die Materialien alle auf einmal oder gar nicht.
- Die Anfragen eines Spielers laufen nacheinander, nie nebeneinander. Ein Auftrag wird gelöscht, bevor seine Items ausgegeben werden, er wird also nur einmal abgeholt oder abgebrochen.
- Jedes ausgegebene Item wird vorher und nachher gezählt. Nimmt ein Inventar nur einen Teil an, wird dieser Teil zurückgenommen und der Auftrag neu geschrieben.
- Was sich nicht zurückgeben lässt, steht immer in Rot in der Serverkonsole, und `Open.Log` bekommt eine Zeile `'lost'`, damit du es von Hand zurückgeben kannst.

## Werkbänke

```lua
Config.Stations = {
    {
        id = 'workbench',
        label = 'Workbench',
        coords = vec4(896.10, -2121.40, 30.46, 85.0),
        prop = { model = 'prop_tool_bench02' },
        blip = { sprite = 446, color = 5, scale = 0.7 },
        recipes = { 'lockpick', 'screwdriverset', 'bandage', 'advancedlockpick' },
    },
}
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `id` | (Pflicht) | Ein eigener Name: Buchstaben, Ziffern, `_` und `-`. Aufträge werden darunter gespeichert, benenne eine Werkbank also nicht um, solange dort Aufträge warten. |
| `label` | die `id` | Der Name auf dem Bildschirm, im Hinweis und in den Nachrichten. |
| `coords` | (Pflicht) | `vec4(x, y, z, heading)` der Werkbank. |
| `prop` | `{ model = 'prop_tool_bench02' }` | Das Objekt, das an der Werkbank steht, solange ein Spieler in der Nähe ist (eingefroren, nicht vernetzt). `false`: kein Objekt, für eine Werkbank, die schon in der Karte steht. |
| `blip` | keiner | `{ sprite = 446, color = 5, scale = 0.7, label = nil }`, eine Markierung auf der Karte. Ohne `label` zeigt der Blip den Locale-Text `msg_blip` ("Werkbank"). `false` oder kein `blip`: keiner. |
| `recipes` | (Pflicht) | Die IDs aus `Config.Recipes`, die es hier gibt, in dieser Reihenfolge. |
| `jobs` | keine | Nur für diese Jobs, siehe [Jobs und Gangs](#jobs-und-gangs). |
| `gangs` | keine | Nur für diese Gangs (Qbox, QBCore). |
| `item` | keins | Ein Item, das der Spieler tragen muss, um die Werkbank zu benutzen: ein Schlüssel, eine Karte. Es wird nicht verbraucht. |

Ein Spieler außerhalb der Jobs und Gangs einer Werkbank sieht weder ihren Blip noch ihren Prop noch ihren Hinweis. Eine Werkbank mit `item` bleibt sichtbar: Der Spieler ohne das Item bekommt beim Öffnen `Das darfst du nicht benutzen.`

### Eine Werkbank hinzufügen

1. Kopiere einen Block aus `Config.Stations` und gib ihm eine neue `id`.
2. Setze `label`, `coords` (stell dich im Spiel an den Ort und lies deine Position ab) und die `recipes`.
3. Füge `jobs`, `gangs` oder `item` hinzu, wenn es keine öffentliche Werkbank ist.
4. Starte `di_crafting` neu.

Nennt eine Werkbank eine Rezept-ID, die es in `Config.Recipes` nicht gibt (oder die einen Fehler hat), wird dieses Rezept mit einer Zeile in der Konsole weggelassen. Eine Werkbank mit einem eigenen Fehler wird ganz weggelassen. Zwei Werkbänke mit derselben `id`: Die erste bleibt.

## Rezepte

Der Schlüssel eines Eintrags ist die ID des Rezepts: Buchstaben, Ziffern, `_` und `-`. Aufträge werden darunter gespeichert.

```lua
Config.Recipes = {
    advancedlockpick = {
        item = 'advancedlockpick',
        description = 'For the harder locks. Needs the blueprint.',
        time = 45,
        max = 5,
        ingredients = { { 'lockpick', 1 }, { 'steel', 2 }, { 'plastic', 1 } },
        tools = { { 'screwdriverset', 1 } },
        blueprint = 'lockpick_blueprint',
    },
}
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `item` | (Pflicht) | Das Item, das hergestellt wird. |
| `amount` | `1` | Wie viele davon ein Stück ergibt. Eine Menge von n ergibt `amount` mal n. |
| `label` | der Name des Items | Der Name auf dem Bildschirm. Ohne ihn der Name des Items in deinem Inventar. |
| `description` | `''` | Eine kurze Zeile unter dem Namen. `''` für keine. |
| `time` | (Pflicht) | Sekunden, die ein Stück dauert. Eine Menge von n dauert `time` mal n. |
| `max` | `1` | Die größte Menge, von `1` bis `1000`. |
| `ingredients` | (Pflicht) | `{ { 'item', amount }, ... }`: die Materialien, verbraucht, pro Stück. Mindestens eines. |
| `tools` | keine | `{ { 'item', amount }, ... }`: gebraucht, aber behalten, für die ganze Menge. |
| `blueprint` | keiner | Ein Item, das der Spieler tragen muss, um das Rezept zu starten. Es wird nicht verbraucht. |
| `jobs`, `gangs` | keine | Nur für diese Jobs oder Gangs an der Werkbank. Dieselben Formen wie bei einer Werkbank. |

Die Anzahlen sind ganze Zahlen. Eine Zeile lässt sich auch als `{ item = 'steel', amount = 2 }` schreiben, und dasselbe Item zweimal in einer Liste wird zusammengezählt. Ein Auftrag darf bei der größten Menge höchstens 30 Tage dauern (`time` mal `max`); ein Rezept, das länger dauert, wird weggelassen.

Ein Beispiel: `lockpick` hat `amount = 2`, `time = 20` und als Materialien 1 `steel` und 1 `iron`. Eine Menge von 5 nimmt 5 `steel` und 5 `iron`, läuft 100 Sekunden und ergibt 10 Lockpicks.

Werkzeuge zählen für die ganze Menge: Eine Menge von 5 Advanced Lockpicks braucht ein `screwdriverset`, nicht fünf. Ist dasselbe Item Material und Werkzeug (oder der Bauplan), braucht der Spieler beide Anzahlen zusammen.

Ein Rezept mit `jobs` oder `gangs` ist für andere Spieler an der Werkbank unsichtbar. Ein Rezept mit `blueprint` sehen alle, aber die Karte sagt `Dafür brauchst du den Bauplan.`, und der Start wird abgelehnt, bis der Spieler ihn trägt.

### Ein Rezept hinzufügen

1. Füge `Config.Recipes` einen Eintrag mit einer neuen ID hinzu: das `item`, die `time`, das `max` und die `ingredients`.
2. Trage die ID in die `recipes` einer oder mehrerer Werkbänke ein.
3. Füge die Items in dein Inventar ein, wenn sie neu sind (siehe [Items](./items.md)).
4. Starte `di_crafting` neu.

### Ein Rezept ändern oder entfernen

Ein laufender Auftrag behält, womit er gestartet wurde. Entfernst du ein Rezept von einer Werkbank (oder aus `Config.Recipes`), sieht ein Spieler mit einem Auftrag davon es an dieser Werkbank weiter mit `Dieses Rezept gibt es hier nicht mehr.` und kann den Auftrag abholen oder abbrechen. Ein neuer Auftrag davon startet nicht mehr.

## Jobs und Gangs

`jobs` und `gangs` an einer Werkbank oder einem Rezept nutzen den Filter von di_core (siehe den Abschnitt "Job- und Gang-Filter" in der [API](../di_core/api.md)):

```lua
jobs = 'mechanic'                    -- ein Job, jeder Rang
jobs = { 'mechanic', 'police' }      -- einer davon, jeder Rang
jobs = { mechanic = 2 }              -- Name = niedrigster Rang
gangs = { ballas = 2, vagos = 0 }    -- dasselbe für Gangs (Qbox, QBCore)
```

Ohne `jobs` und `gangs` darf jeder sie benutzen. Mit beiden reicht eines davon. Der Zugang folgt einem Wechsel von Job oder Gang sofort: Die Werkbank erscheint oder verschwindet, und ein offener Bildschirm einer Werkbank, die der Spieler nicht mehr benutzen darf, schließt sich.

## Die Gang-Werkbank als Beispiel

`config.lua` enthält eine Werkbank und ein Rezept als Kommentar: eine versteckte Werkbank in einer Scheune in Grapeseed, mit einem Pistolen-Rezept.

```lua
{
    id = 'ballas_bench',
    label = 'Hidden Bench',
    coords = vec4(2196.90, 5602.80, 53.70, 350.0),
    prop = { model = 'prop_tool_bench02' },
    blip = false,
    recipes = { 'pistol' },
    gangs = { ballas = 2 },
    item = 'workshop_key',
},
```

```lua
pistol = {
    item = 'weapon_pistol',
    description = 'Made by hand.',
    time = 300,
    max = 2,
    ingredients = { { 'steel', 6 }, { 'iron', 4 }, { 'plastic', 2 } },
    tools = { { 'screwdriverset', 1 } },
    blueprint = 'pistol_blueprint',
    gangs = { ballas = 2 },
},
```

Nur Mitglieder der Ballas ab Rang 2 sehen die Werkbank, und sie öffnen sie nur, solange sie das Item `workshop_key` tragen. Die Pistole braucht den Bauplan `pistol_blueprint`. Um das Beispiel zu nutzen, entferne die `--` vor beiden Blöcken und füge `workshop_key` und `pistol_blueprint` in dein Inventar ein. Prüfe, ob `weapon_pistol` der Name ist, den dein Inventar der Pistole gibt.
