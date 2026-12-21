---
order: 3
---

# Konfiguration

Alle Einstellungen von Meth Cooking stehen in der `config.lua`. Die Items, die die Config nennt, und `Config.Items` findest du unter [Items](./items.md).

Das Script kommt ohne Inhalt: `Config.Recipes`, die Verpackungsrezepte, die Waren der Abnehmer und ihre Orte sind leer, jeweils mit einem vollständigen auskommentierten Beispiel in der `config.lua`. Die Einstellungen (das Labor-Kit, die Fahrzeugmodelle, die Anzeigen, die Gefahr, die Cooldowns und der Rest) haben ihre Standardwerte. Ohne Rezept lassen sich Labore aufbauen und öffnen, aber es wird nichts gekocht, und die Konsole gibt beim Start einen Hinweis aus:

```bash
[di_methlab] no recipe to cook yet: the labs can be set up and opened, but nothing is cooked until Config.Recipes in config.lua has a recipe. config.lua holds a complete example, the documentation explains it.
```

Für das Beispiel entfernst du das `-- ` vor seinen Zeilen in `Config.Recipes`, `Config.Packing.recipes`, `Config.Buyers.goods`, `Config.Buyers.places` und vor den auskommentierten Items in `Config.Items`.

Ein Eintrag, mit dem das Script nichts anfangen kann (ein Rezept ohne Schritte, ein verdrehter Bereich, ein Abnehmer ohne Koordinaten), wird ausgelassen und in der Server-Konsole mit seiner Stelle in der Config genannt. Der Rest funktioniert weiter.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Kochbildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jedes Labor, jeden Kochvorgang, jeden Verkauf und jede fehlerhafte Anfrage in die Server-Konsole. |
| `Config.Database.table` | `'di_methlab'` | Name der Tabelle, die beim ersten Start angelegt wird. Nur Buchstaben, Ziffern und `_`. |

## Der Kochbildschirm

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    side = 'right',
}

Config.Keys = {
    up   = { code = 'KeyW', label = 'W' },
    down = { code = 'KeyS', label = 'S' },
    vent = { code = 'KeyV', label = 'V' },
    stir = { code = 'KeyF', label = 'F' },
    add  = { code = 'KeyE', label = 'E' },
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe der Schaltflächen und der Nadel einer Anzeige. |
| `highlight` | Farbe des grünen Bereichs einer Anzeige und des Reinheitsbalkens. |
| `side` | Wo der Bildschirm steht: `'right'` oder `'left'`. Das Spiel bleibt daneben sichtbar. |
| `Config.Keys` | Die Taste jeder Steuerung, solange der Bildschirm offen ist. `code` ist die Taste, wie ein Browser sie nennt (`KeyW`, `Space`, `ArrowUp`), `label` ist, was die Schaltfläche zeigt. `Esc` verlässt den Bildschirm immer. |

## Das Labor

```lua
Config.Lab = {
    models = { 'journey', 'camper' },
    kit = 'lab_kit',
    kitBack = true,
    remove = 'owner',
    reach = 6.0,
    side = 3.0,
    rearOnly = true,
    leave = 2.5,
    maxSpeed = 0.5,
    moved = 2.0,
    max = 0,
    places = {},
}
```

| Option | Bedeutung |
|--------|-----------|
| `models` | Die Fahrzeugmodelle, in die ein Set eingebaut werden kann. Trage jeden Modellnamen ein, auch den eines Add-on-Fahrzeugs. |
| `kit` | Das Item, das eingebaut wird. Es wird beim Einbau genommen. |
| `kitBack` | `true` = Der Ausbau gibt das Set zurück. |
| `remove` | Wer das Set wieder ausbauen darf: `'owner'` (der Spieler, der es eingebaut hat) oder `'anyone'` (jeder am Labor). |
| `reach` | Meter ab der Fahrzeugmitte, in denen der Koch stehen darf. |
| `side` | Meter links und rechts der Mittellinie des Fahrzeugs, in denen der Koch stehen darf. |
| `rearOnly` | `true` = nur hinter der Fahrzeugmitte. `false` = überall um das Fahrzeug innerhalb von `reach`. |
| `leave` | Zusätzliche Meter, die ein Koch beim Kochen zurücktreten darf, bevor es als Verlassen zählt. |
| `maxSpeed` | Meter pro Sekunde. Ein schnelleres Fahrzeug gilt nicht als geparkt: Es wird kein Set eingebaut und kein Kochvorgang gestartet. |
| `moved` | Meter, die sich ein Fahrzeug beim Kochen verschieben darf, bevor es als weggefahren zählt. |
| `max` | Labore, die ein Spieler gleichzeitig eingebaut haben darf. `0` = keine Grenze. |
| `places` | Feste Labore, siehe unten. |

Welche Fahrzeuge ein Set haben, wird nach Kennzeichen gespeichert. Ein Fahrzeug, das ein anderes Kennzeichen bekommt, ist kein Labor mehr, und sein Eintrag bleibt, bis das Team ihn entfernt (siehe [Team](#team)).

Ein Labor ist nur über den Text des Kennzeichens bekannt. Zwei Fahrzeuge eines Labor-Modells mit demselben Kennzeichen sind dasselbe Labor, Labor-Fahrzeuge brauchen also eigene Kennzeichen. Ein Set in einem Fahrzeug, das später für immer verschwindet, etwa ein geparkter Camper der Spielwelt, behält seinen Eintrag und zählt bei `max` mit, bis das Team ihn entfernt. Um Sets nur in Fahrzeugen zu erlauben, die einem Spieler gehören, prüfe das Kennzeichen in `Open.CanInstall` (siehe [Anpassung](./customization.md)).

Der Koch steht zu Fuß am Heck des Fahrzeugs. Der Journey und der Camper haben keinen Innenraum, in den ein Spieler laufen kann, das Script hängt also nicht an Sitzen oder Türen, und jedes Modell, das du einträgst, funktioniert gleich. Der Motor muss aus sein, beim Einbau und während des ganzen Kochvorgangs.

### Feste Labore

Ein festes Labor ist ein Ort, der ohne Fahrzeug und ohne Set als Labor funktioniert, zum Beispiel ein Raum in einem Interior:

```lua
places = {
    { id = 'warehouse', label = 'Warehouse lab', coords = vec3(1005.8, -3200.4, -38.5), radius = 2.5 },
},
```

| Feld | Bedeutung |
|------|-----------|
| `id` | Buchstaben, Ziffern und `_`. Jeder Ort braucht eine eigene, und sie sollte sich später nie ändern. |
| `label` | Der Titel des Bildschirms. |
| `coords` | Wo der Koch steht. |
| `radius` | Meter darum, in denen sich das Labor öffnet und der Koch bleiben muss (plus `Config.Lab.leave`). |
| `bucket` | Optional. Der Routing-Bucket (die Instanz), in dem das Labor liegt: Nur Spieler darin können es nutzen. Standard `0`, die normale Welt. |

Ein festes Labor kann nicht ausgebaut werden und geht bei einem Brand nie verloren. Es hat seinen eigenen Cooldown, wie jedes Labor.

## Rezepte

`Config.Recipes` ist ab Werk leer. Das hier ist das Beispiel aus der `config.lua` ohne das `-- ` davor: fünf Schritte, etwa viereinhalb Minuten.

Ein Rezept ist ein Produkt. Der Schlüssel (`crystal`) wird nirgends angezeigt: Der Name auf dem Bildschirm ist der Text `recipe_<key>` der Sprachdateien, oder `label`.

```lua
Config.Recipes = {
    crystal = {
        label = 'Crystal',
        ingredients = {
            { item = 'lab_base', amount = 2 },
            { item = 'lab_solvent', amount = 1 },
            { item = 'lab_reagent', amount = 1 },
            { item = 'lab_salt', amount = 1 },
        },
        gas = { item = 'lab_gas', amount = 1 },
        output = { item = 'meth_tray', amount = 1 },
        steps = {
            { key = 'mix',         time = 40, temp = { 14, 34 }, pressure = { 0, 30 },  add = 'lab_base',    events = { 'foam' } },
            { key = 'heat',        time = 50, temp = { 52, 72 }, pressure = { 10, 50 }, add = 'lab_solvent', events = { 'pressure', 'flameout' } },
            { key = 'cook',        time = 80, temp = { 82, 96 }, pressure = { 40, 75 }, add = 'lab_reagent', events = { 'pressure', 'flameout', 'hotspot', 'foam' } },
            { key = 'cool',        time = 45, temp = { 30, 48 }, pressure = { 5, 40 },  events = { 'pressure', 'hotspot' } },
            { key = 'crystallise', time = 55, temp = { 6, 24 },  pressure = { 0, 20 },  add = 'lab_salt',    events = { 'clump', 'foam' } },
        },
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `ingredients` | Werden beim Start des Kochvorgangs genommen, alle auf einmal. |
| `gas` | Das Gas des Brenners, ebenfalls beim Start genommen. `false` = Dieses Rezept braucht keins. |
| `output.item`, `output.amount` | Was eine fertige Charge ergibt. Mit Güten ist das Item `item` plus `_low`, `_mid` oder `_high`. Für eigene Namen: `graded = { low = 'my_low', mid = 'my_mid', high = 'my_high' }` innerhalb von `output`. |
| `steps` | Laufen von oben nach unten. |

Jeder Schritt:

| Feld | Bedeutung |
|------|-----------|
| `key` | Benennt den Schritt: der Text `step_<key>` der Sprachdateien, oder `label` im Schritt. |
| `time` | Sekunden, die der Schritt läuft. |
| `temp` | `{ von, bis }`: der grüne Bereich der Temperaturanzeige, 0 bis 100. |
| `pressure` | `{ von, bis }`: der grüne Bereich der Druckanzeige, 0 bis 100. |
| `add` | Eine Zutat des Rezepts, die zu Beginn des Schritts dazukommt. Der Schritt wartet, bis der Koch **Dazugeben** drückt. Lass es weg für einen Schritt, der von selbst beginnt. |
| `events` | Die Ereignisse (Schlüssel aus `Config.Events.list`), die in diesem Schritt auftreten können. Lass es weg für keine. |

Alle Zutaten werden beim Start genommen, egal in welchem Schritt sie auftauchen. `add` legt nur fest, in welchem Schritt der Koch die Taste drücken muss, und gibt ihm Zeit, die Anzeigen vorher in den neuen Bereich zu bringen.

Ein zweites Rezept ist ein zweiter Eintrag. Der Bildschirm zeigt dann eine Auswahl. Sein Blech braucht ein Verpackungsrezept und seine Tüten einen Eintrag in den Waren der Abnehmer, siehe [Verpacken](#verpacken) und [Abnehmer](#abnehmer). Jedes Item, das ein Rezept nutzt, gehört auch in `Config.Items`, siehe [Items](./items.md).

## So funktionieren die Anzeigen

Beide Anzeigen laufen von 0 bis 100. Das Modell ist mit Absicht klein, damit sich das Kochen lernen lässt und du ein Rezept ausbalancieren kannst, indem du vier Zahlen liest.

```lua
Config.Gauges = {
    burner = { levels = 5, start = 0 },
    temp = { start = 12, up = 5.0, down = 4.0 },
    pressure = { start = 0, rise = 3.0, leak = 0.6 },
    vent = { drop = 20, danger = 4, cooldown = 3, smoke = 6 },
    stir = { pull = 5, cooldown = 3 },
}
```

**Die Temperatur** folgt dem Brenner. Jede Brennerstufe steht für eine Temperatur: Stufe x 100 / `levels`. Mit 5 Stufen sind das 0, 20, 40, 60, 80 und 100. Die Temperatur läuft auf diesen Wert zu, mit `up` Punkten pro Sekunde, wenn sie steigen muss, und mit `down` Punkten pro Sekunde, wenn sie fallen muss.

**Der Druck** folgt der Temperatur. Jede Sekunde ändert er sich um `rise` x Temperatur / 100, minus `leak`. Mit den Standardwerten steht er bei einer Temperatur von 20 still, fällt darunter und steigt bei 60 um 1,2 Punkte pro Sekunde und bei 90 um 2,1. Er steigt nie über 100 und fällt nie unter 0.

**Lüften** lässt mit einem Druck auf die Taste `drop` Punkte Druck ab und senkt die Gefahr um `danger` Punkte. Es macht `smoke` Sekunden lang Qualm, den jeder in der Nähe sieht. Danach ruht es `cooldown` Sekunden.

**Rühren** zieht die Temperatur sofort um bis zu `pull` Punkte zur Mitte des grünen Bereichs des Schritts. Auch das ruht danach `cooldown` Sekunden.

Was das für das Beispielrezept heißt:

| Schritt | Temperaturbereich | Was ihn hält |
|---------|-------------------|--------------|
| Mischen | 14 bis 34 | Brennerstufe 1 (20). Der Druck bleibt, wo er ist. |
| Erhitzen | 52 bis 72 | Stufe 3 (60). Der Druck steigt langsam: ab und zu lüften. |
| Kochen | 82 bis 96 | Keine Stufe liegt im Bereich: Stufe 4 ist 80, Stufe 5 ist 100. Der Koch wechselt zwischen beiden oder rührt und lüftet etwa alle zehn Sekunden. |
| Abkühlen | 30 bis 48 | Stufe 2 (40). Die Temperatur fällt um 4 Punkte pro Sekunde, der Bereich wird also spät erreicht: Hier hilft die Einpendelzeit. |
| Kristallisieren | 6 bis 24 | Stufe 1 (20), nah am oberen Ende. Der Druck muss unter 20 herunter. |

Ein Schritt, der eine Temperatur verlangt, die keine Brennerstufe erreicht, ist der schwere eines Rezepts. Um ein Rezept leichter zu machen, verbreiterst du seine Bereiche oder legst sie um eine Brennerstufe. Um es schwerer zu machen, verengst du sie, legst sie zwischen zwei Stufen oder erhöhst `Config.Gauges.pressure.rise`.

Die Anzeigen bewegen sich auch, während ein Schritt auf seine Zutat wartet. Ein Koch kann das nutzen, um den nächsten Bereich vorzubereiten, bevor er **Dazugeben** drückt.

## Reinheit

```lua
Config.Purity = {
    settle = 8,
    loss = 0.6,
    idleAfter = 10,
    idleLoss = 0.5,
    metadata = 'auto',
    step = 5,
    grades = {
        { key = 'high', from = 80 },
        { key = 'mid',  from = 50 },
        { key = 'low',  from = 0 },
    },
}
```

Die Reinheit läuft von 0 bis 100 %. Jede Sekunde, in der beide Anzeigen im grünen Bereich sind, erhöht sie, und zwar so, dass ein perfekter Kochvorgang bei genau 100 endet. Jede Sekunde mit einer Anzeige außerhalb senkt sie.

| Option | Bedeutung |
|--------|-----------|
| `settle` | Sekunden am Anfang jedes Schritts, die nicht zählen, weder dafür noch dagegen: die Zeit, um in den neuen Bereich zu kommen. |
| `loss` | Prozent Verlust pro Sekunde, für jede Anzeige außerhalb des grünen Bereichs. Beide außerhalb kosten doppelt. |
| `idleAfter` | Sekunden, die der Koch mit **Dazugeben** warten darf, bevor das Warten Reinheit kostet. |
| `idleLoss` | Prozent Verlust pro Sekunde danach. |
| `metadata` | `'auto'`: schreibt die Reinheit über di_core als Item-Metadaten auf das Blech und die Tüten, überall wo das Inventar Metadaten speichert und zwei Reinheiten getrennt hält, auch wenn ein Spieler einen Stapel auf einen anderen zieht: di_inventory und ox_inventory. Das ESX-Standardinventar speichert keine Metadaten, und in qs-inventory könnten Spieler zwei Reinheiten von Hand zusammenlegen: Dort werden die Güten genutzt, und nichts schlägt fehl. `false` = immer die Güten. `true` = wie `'auto'`, und die Konsole sagt es, wenn die Güten genutzt werden. Siehe [Items](./items.md#reinheit-auf-dem-item). |
| `step` | Mit Metadaten: Die Reinheit wird darauf gerundet, damit Items stapeln. |
| `grades` | Ohne Metadaten: Eine Charge wird zu einer dieser Güten. Von oben die erste Güte, deren `from` die Reinheit erreicht. Die Schlüssel sind Teil der Item-Namen (`meth_tray_high`). |

Beim Beispielrezept zählen 230 seiner 270 Sekunden (5 Schritte mit je 8 Sekunden Einpendeln). Eine Sekunde im grünen Bereich ist 0,43 % wert, eine Sekunde mit einer Anzeige außerhalb kostet 0,6 %.

In unseren simulierten Durchläufen des Beispielrezepts endet ein Koch, der die Anzeigen die ganze Zeit im Blick hat, bei 99 bis 100 %. Einer, der alle anderthalb Sekunden auf den Bildschirm schaut und für ein Ereignis drei Sekunden braucht, endet bei ungefähr 80 bis 95 %, je nachdem, wie gut er die Anzeigen nachregelt. Einer, der den Brenner nie anfasst, verliert das Labor innerhalb einer Minute.

## Gefahr

```lua
Config.Danger = {
    perSecond = 1.5,
    far = 20,
    farPerSecond = 3.0,
    smokeAt = 60,
    abandonAt = 60,
    outcome = 'fire',
    destroyLab = true,
    fire = { seconds = 40, radius = 5.0, damage = 8, interval = 2, engine = 50.0 },
    explosion = { type = 9, damage = 1.0 },
}
```

Die Gefahr läuft von 0 bis 100 und geht von selbst nur nach oben: Zeit außerhalb der Bereiche und verpasste Ereignisse erhöhen sie. Nur Lüften senkt sie.

| Option | Bedeutung |
|--------|-----------|
| `perSecond` | Gefahr pro Sekunde, für jede Anzeige außerhalb des grünen Bereichs. |
| `far`, `farPerSecond` | Eine Anzeige, die mehr als `far` Punkte außerhalb ihres Bereichs liegt, erhöht die Gefahr stattdessen um `farPerSecond`. |
| `smokeAt` | Ab dieser Gefahr qualmt das Labor die ganze Zeit. |
| `abandonAt` | Eine Charge, die allein gelassen wird (weggehen, losfahren, sterben, Verbindungsabbruch, die nächste Zutat nie dazugeben), brennt ab dieser Gefahr, als hätte sie 100 erreicht. Einen Schritt zurückzutreten ist also kein Weg am Brand vorbei. `false` = Eine verlassene Charge geht nur aus. |
| `outcome` | Was bei 100 passiert: `'fire'` (Brand) oder `'explosion'`. Die Charge und die Zutaten sind in beiden Fällen weg. |
| `destroyLab` | `true` = Das Labor-Set geht dabei verloren. Ein festes Labor geht nie verloren. |
| `fire.seconds` | Wie lange das Labor brennt. |
| `fire.radius`, `fire.damage`, `fire.interval` | Jeder innerhalb von `radius` Metern verliert alle `interval` Sekunden `damage` Gesundheit. Gegen Feuer hilft keine Gasmaske. |
| `fire.engine` | Die Motorgesundheit, mit der das Fahrzeug zurückbleibt (1000 = neu, 0 = tot). `false` = Das Fahrzeug wird nicht angefasst. |
| `explosion.type`, `explosion.damage` | Der Explosionstyp des Spiels (9 = ein Gaskanister) und sein Schadensfaktor. |

> [!NOTE]
> Eine Explosion wird vom Spiel des Kochs erzeugt, nachdem der Server sie entschieden hat. Ein Anticheat, das Explosionen aus Spielen blockiert, braucht diese Ressource auf seiner Erlaubnisliste. Mit `outcome = 'fire'` wird keine Explosion erzeugt.

## Ereignisse

```lua
Config.Events = {
    enabled = true,
    gap = { min = 14, max = 26 },
    quiet = 6,
    window = 5,
    miss = { purity = 6, danger = 14 },
    list = {
        pressure = { control = 'vent', effect = { pressure = 18 } },
        foam     = { control = 'stir' },
        flameout = { control = 'up',   effect = { burner = 0 } },
        hotspot  = { control = 'down', effect = { temp = 10 } },
        clump    = { control = 'stir' },
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` = gar keine Ereignisse. |
| `gap` | Sekunden zwischen zwei Ereignissen, jedes Mal neu gezogen. |
| `quiet` | Sekunden am Anfang eines Schritts ohne Ereignis. |
| `window` | Sekunden zum Reagieren. Kein Ereignis kommt so spät in einem Schritt, dass sein Zeitfenster über das Ende des Schritts hinausliefe. |
| `miss` | Was ein verpasstes Ereignis kostet: Prozent Reinheit und Punkte Gefahr. |
| `list` | Die Ereignisse. Ein Schritt nennt die, die in ihm auftreten können. |

Jedes Ereignis:

| Feld | Bedeutung |
|------|-----------|
| `control` | Die Steuerung, die es erledigt: `'up'`, `'down'`, `'vent'` oder `'stir'`. |
| `effect.temp`, `effect.pressure` | Wird auf die Anzeige addiert, wenn das Ereignis auftritt. |
| `effect.burner` | `0` löscht den Brenner. **Brenner hoch** rechtzeitig gedrückt zündet ihn wieder auf der Stufe, die er hatte. |
| `label` | Der Text des Ereignisses. Ein Text `event_<key>` der Sprachdateien hat Vorrang. |

Der Tastendruck, der ein Ereignis erledigt, tut auch, was die Steuerung immer tut: Lüften bei einem Druckstoß lässt Druck ab. Eine Steuerung, die gerade ruht, erledigt ihr Ereignis trotzdem, per Taste und per Schaltfläche, und tut sonst nichts.

## Der Kochvorgang

```lua
Config.Cook = {
    grace = 20,
    onLeave = 'lost',
    salvage = { factor = 0.5, max = 40 },
    idleEnd = 180,
    collectTime = 10,
    anim = { dict = 'anim@amb@clubhouse@tutorial@bkr_tut_ig3@', clip = 'machinic_loop_mechandplayer', flag = 1 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `grace` | `Esc` verlässt den Bildschirm. Der Kochvorgang läuft so viele Sekunden weiter und kann am Labor wieder aufgenommen werden. Danach zählt er als verlassen. |
| `onLeave` | Was Verlassen, Losfahren, Sterben oder ein Verbindungsabbruch mit der Charge macht: `'lost'` = Sie ist weg. `'salvage'` = Sie wird mit niedriger Reinheit fertig. |
| `salvage` | Mit `'salvage'`: die bisherige Reinheit mal `factor`, höchstens `max`. Eine Charge mit 0 % rettet nichts. |
| `idleEnd` | Sekunden, die ein Schritt auf seine Zutat warten darf ("Dazugeben"), bevor die Charge als verlassen zählt. So blockiert niemand ein Labor durch Warten. `0` = keine Grenze. |
| `collectTime` | Minuten, die ein fertiges Blech im Labor auf den Koch wartet. Danach ist es weg. |
| `anim` | Was der Koch und der Helfer tun, solange der Bildschirm offen ist: `{ dict, clip, flag }` oder `false`. |

Ein Kochvorgang endet, wenn der Koch weggeht (weiter als die Reichweite des Labors plus `Config.Lab.leave`), in ein Fahrzeug steigt, stirbt, den Charakter wechselt oder die Verbindung verliert, und wenn der Motor gestartet wird, das Fahrzeug bewegt wird oder das Fahrzeug verschwindet. Die Zutaten sind in jedem Fall weg. Eine Charge, die ab der Gefahr aus `Config.Danger.abandonAt` verlassen wird, brennt.

Ein Hänger des Servers geht nicht zu Lasten des Kochs: Nach einem Stillstand wird eine Charge höchstens drei Sekunden weitergezählt, und ein Ereignis, das gerade anstand, bleibt für seine restliche Zeit stehen.

## Der Helfer

```lua
Config.Helper = {
    enabled = true,
    controls = { 'vent', 'stir' },
    purityBonus = 1.2,
}
```

Ein zweiter Spieler, der ein Labor mit laufendem Kochvorgang öffnet, steigt als Helfer ein. Der Helfer kann die Steuerungen aus `controls` bedienen. Der Koch behält jede Steuerung, ein Helfer, der nichts tut, kostet den Koch also nichts. Solange ein Helfer dabei ist, steigt die Reinheit um `purityBonus` schneller (1.2 = 20 % schneller, 1.0 = kein Bonus). Das Blech gehört dem Koch: Wie die beiden teilen, ist ihre Sache.

Jeder, der am Labor steht, kann einsteigen. Der Bildschirm des Kochs hat eine Schaltfläche, die den Helfer wegschickt, und wer weggeschickt wurde, bleibt bei dieser Charge draußen. Um einzugrenzen, wer überhaupt helfen darf, zum Beispiel auf die Gang des Kochs, nutze `Open.CanHelp` (siehe [Anpassung](./customization.md)).

Ein Helfer, der den Bildschirm schließt, weggeht, stirbt oder die Verbindung verliert, ist raus. Der Kochvorgang läuft weiter.

## Cooldowns

```lua
Config.Cooldown = {
    player = 15,
    lab = 10,
    limit = 0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `player` | Minuten, bevor derselbe Spieler den nächsten Kochvorgang starten darf, in jedem Labor. `0` = keiner. |
| `lab` | Minuten, bevor im selben Labor der nächste Kochvorgang starten darf, egal von wem. `0` = keiner. |
| `limit` | Kochvorgänge, die ein Spieler pro Server-Neustart starten darf. `0` = keine Grenze. |

Beide Cooldowns beginnen, wenn ein Kochvorgang endet, ob fertig oder gescheitert. Sie und die Grenze liegen im Arbeitsspeicher: Ein Neustart des Servers oder der Ressource löscht sie.

## Qualm, Alarme und Dämpfe

```lua
Config.Smoke = {
    enabled = true,
    range = 250.0,
    asset = 'core',
    effect = 'exp_grd_bzgas_smoke',
    scale = 1.4,
    offset = vec3(0.0, -1.5, 1.6),
    fire = { asset = 'core', effect = 'ent_ray_heli_aprtmnt_l_fire', scale = 1.2, offset = vec3(0.0, -1.0, 0.6) },
}
```

Qualm ist ein Partikeleffekt des Spiels am Labor. Der Server startet und stoppt ihn, und jedes Spiel innerhalb von `range` Metern zeigt ihn. `asset` und `effect` benennen den Partikel, `offset` ist rechts, vorwärts und hoch ab der Fahrzeugmitte. `fire` ist der Effekt eines brennenden Labors. `enabled = false` schaltet den Qualm ab und die Dämpfe mit ihm. Ein Brand brennt trotzdem.

Ein Labor qualmt nach jedem Lüften ein paar Sekunden und ab `Config.Danger.smokeAt` die ganze Zeit.

```lua
Config.Alert = {
    vent = 4,
    smoke = 20,
    fire = 100,
    cooldown = 120,
}
```

Die Chance in Prozent, dass `Open.Dispatch` läuft: pro Druck auf **Lüften**, wenn das Labor beginnt, dauerhaft zu qualmen, und wenn es brennt oder explodiert. `cooldown` ist die Mindestzeit in Sekunden zwischen zwei Alarmen desselben Labors. Der Hook tut nichts, bis du dein Dispatch-Script anschließt, siehe [Anpassung](./customization.md#dispatch).

```lua
Config.Fumes = {
    enabled = true,
    radius = 6.0,
    interval = 4,
    damage = 3,
    mask = 'gas_mask',
    cough = true,
    blur = true,
}
```

Solange ein Labor qualmt, trifft es jeden innerhalb von `radius` Metern ohne Gasmaske alle `interval` Sekunden: `damage` Gesundheit, eine Husten-Animation und ein kurzer Schleier über dem Bildschirm. `mask` ist ein Item, das schützt, solange es dabei ist, `false` = Nichts schützt. `damage = 0` lässt nur den Effekt übrig. Auch der Koch atmet die Dämpfe ein.

Um stattdessen dein Kleidungs-Script zu fragen, ob eine Maske getragen wird, siehe `Open.HasMask` unter [Anpassung](./customization.md#server-hooks).

## Polizei

```lua
Config.Police = {
    jobs = { 'police', 'sheriff' },
}
```

Diese Jobs können nicht an die Abnehmer verkaufen (`Config.Buyers.noPolice`).

## Verpacken

Die Verpackungsrezepte sind ab Werk leer. Das hier ist das Beispiel aus der `config.lua`, das das Blech des Beispielrezepts verpackt:

```lua
Config.Packing = {
    enabled = true,
    recipes = {
        {
            tray = 'meth_tray',
            needs = { { item = 'plastic_bag', amount = 10 } },
            output = { item = 'meth_bag', amount = 10 },
            time = 8,
        },
    },
}
```

Ein Blech aus dem Inventar zu benutzen verpackt es dort, wo der Spieler steht. Die Reinheit des Blechs geht auf die Tüten über: Ein Blech hoher Güte ergibt Tüten hoher Güte, und mit Metadaten tragen die Tüten dieselbe Zahl.

| Option | Bedeutung |
|--------|-----------|
| `tray` | Das Ergebnis-Item eines Rezepts in `Config.Recipes`. Mit Güten steht `meth_tray` für alle drei Güte-Bleche. |
| `needs` | Was neben dem Blech verbraucht wird. |
| `output` | Die Tüten. Mit Güten ist das Item `item` plus `_low`, `_mid` oder `_high`, oder die Namen, die du in `graded` einträgst. |
| `time` | Sekunden. |

`enabled = false` schaltet das Verpacken ab: Die Bleche sind dann einfache Items für dein eigenes Script. Das Script macht jedes Blech eines Verpackungsrezepts von selbst benutzbar und setzt in `Config.Items` `usable`, wo du es weglässt.

## Abnehmer

Die Waren und die Orte sind ab Werk leer: Kein Abnehmer steht irgendwo, bis du Orte einträgst. Das hier ist das Beispiel aus der `config.lua` mit seinem einen Abnehmer:

```lua
Config.Buyers = {
    enabled = true,
    active = 3,
    account = 'cash',
    item = false,
    reroll = 60,
    maxPerSale = 0,
    noPolice = true,
    groups = nil,
    goods = {
        {
            item = 'meth_bag',
            low = { min = 60, max = 90 },
            mid = { min = 110, max = 150 },
            high = { min = 170, max = 220 },
            pure = { min = 190, max = 240 },
            atZero = 0.25,
        },
    },
    places = {
        { id = 'sandy_motel', label = 'Hank', ped = 'a_m_m_hillbilly_01', coords = vec4(1142.4, 2664.0, 38.16, 90.0) },
    },
    range = 2.0,
}
```

Ein Abnehmer nimmt jede Tüte aus `goods`, die der Spieler dabeihat, die besten zuerst, zu einem Preis, der der Reinheit folgt.

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` = keine Abnehmer, für einen Server, dessen eigenes Script die Tüten verkauft. |
| `active` | Wie viele der Orte bei jedem Start gezogen werden. `0` = alle. |
| `account` | Womit der Abnehmer zahlt: `'cash'`, `'bank'` oder `'black'`. |
| `item` | Ein Item, mit dem stattdessen gezahlt wird, ein Stück pro Dollar: `'marked_bills'`. `false` = das Konto. |
| `reroll` | Minuten, nach denen ein Abnehmer neue Preise würfelt. `0` = nur beim Start. |
| `maxPerSale` | Die meisten Tüten, die ein Abnehmer auf einmal nimmt. `0` = alles. |
| `noPolice` | Die Jobs aus `Config.Police` können nicht verkaufen. |
| `groups` | Wer verkaufen darf: `nil` = jeder. Jobs oder Gangs: `'ballas'`, `{ 'ballas', 'vagos' }` oder `{ ballas = 1 }` (Name = Mindestrang). |
| `range` | Meter vom Abnehmer. |

Jeder Eintrag in `goods`:

| Feld | Bedeutung |
|------|-----------|
| `item` | Die Tüte eines Verpackungsrezepts. Mit Güten steht sie für alle drei Güte-Tüten. |
| `low`, `mid`, `high` | Die Preisspanne pro Tüte für jede Güte. Jeder Abnehmer würfelt einen Preis darin. |
| `pure` | Mit Metadaten: die Spanne für eine Tüte mit 100 %. |
| `atZero` | Mit Metadaten: Eine Tüte mit weniger bringt weniger, bis hinunter zu diesem Anteil des Preises bei 0 % (0.25 = ein Viertel). Dazwischen folgt der Preis der Reinheit gleichmäßig. |

Jeder Eintrag in `places`: eine eigene `id`, ein `label` (der Name des Abnehmers), ein `ped`-Modell, `coords` als `vec4` (Position und Blickrichtung) und wahlweise ein `blip` als `{ sprite, color, scale }`. Ohne Blip spricht sich herum, wo die Abnehmer stehen.

Ein Spieler, der nichts zu verkaufen hat, erfährt, was der Abnehmer heute zahlt.

## Interaktion

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    labIcon = 'fa-solid fa-flask',
    sellIcon = 'fa-solid fa-hand-holding-dollar',
    pedDistance = 60.0,
    scenario = 'WORLD_HUMAN_SMOKING',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'auto'` folgt [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion): standardmäßig die Taste, solange di_interact installiert ist, sonst ein Target an den Laborfahrzeugen und den Abnehmern, wo ox_target läuft. `'key'` oder `'target'` erzwingt eins von beiden. |
| `key`, `keyLabel` | Die Control-ID der Taste (38 = E) und was der Hinweis zeigt. |
| `labIcon`, `sellIcon` | Die Symbole der Target-Optionen. |
| `pedDistance` | Meter, ab denen der Ped eines Abnehmers existiert. |
| `scenario` | Was die Abnehmer tun, während sie warten. |

Der Hinweis und die Target-Option erscheinen nur an einem Fahrzeug, das ein Set hat, und nur an seinem Heck.

## Arbeit

```lua
Config.Work = {
    install = { time = 8, anim = { dict = 'mini@repair', clip = 'fixing_a_ped', flag = 1 } },
    remove  = { time = 6, anim = { dict = 'mini@repair', clip = 'fixing_a_ped', flag = 1 } },
    pack    = { anim = { dict = 'anim@amb@clubhouse@tutorial@bkr_tut_ig3@', clip = 'machinic_loop_mechandplayer', flag = 1 } },
    sell    = { time = 2, anim = { dict = 'mp_common', clip = 'givetake1_a', flag = 49 } },
}
```

Wie lange jede Arbeit in Sekunden dauert und was der Spieler währenddessen tut. Die Animation hat das Progress-Format von ox_lib: `{ dict, clip, flag }` oder `{ scenario }`. Die Zeit des Verpackens ist die seines Rezepts.

## Team

```lua
Config.Admin = {
    list = 'methlabs',
    remove = 'methlabremove',
}
```

Für Admins (`Config.AdminAce` von di_core). `false` anstelle eines Namens schaltet den Befehl ab.

| Befehl | Was er tut |
|--------|------------|
| `/methlabs` | Listet die Fahrzeuglabore mit Kennzeichen, Besitzer und der Angabe, ob darin gekocht wird, mit einem Wegpunkt und einer Schaltfläche zum Entfernen (die ersten 60, nach Kennzeichen sortiert). In der Server-Konsole gibt er die ganze Liste aus. |
| `/methlabremove <Kennzeichen>` | Entfernt das Labor mit diesem Kennzeichen, ohne ein Set zurückzugeben. Ein Kochvorgang darin endet. Funktioniert auch in der Server-Konsole. Solange ein fertiges Blech im Labor wartet, lehnen der Befehl und die Schaltfläche von `/methlabs` mit einer Meldung ab: Sein Koch muss das Blech erst herausnehmen. |

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 1.5,
    workTolerance = 750,
    burst = 5,
    perSecond = 1,
    inputsPerSecond = 8,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `rangeTolerance` | Meter, die der Server über die Reichweiten oben hinaus erlaubt, wegen Lag. |
| `workTolerance` | Millisekunden, die eine Arbeit zu früh enden darf. |
| `burst`, `perSecond` | Anfragen, die ein Spieler auf einmal senden darf, und wie viele pro Sekunde nachgefüllt werden. |
| `inputsPerSecond` | Tastendrücke der Kochsteuerung pro Sekunde und Spieler. Mehr werden verworfen. |
| `invalidLimit`, `invalidWindow` | Fehlerhafte Anfragen innerhalb von `invalidWindow` Sekunden. Über der Grenze werden die Anfragen des Spielers so lange übergangen, und die Konsole nennt den Spieler. |

Ändere diese Werte nur, wenn du weißt, warum. Was der Server prüft und was er nicht prüfen kann, steht unter [Anpassung](./customization.md#was-ein-manipuliertes-spiel-trotzdem-kann).
