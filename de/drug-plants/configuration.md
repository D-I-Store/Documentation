---
order: 3
---

# Konfiguration

Alle Einstellungen von Drug Plants stehen in der `config.lua`. Zu den Items siehe [Items](./items.md).

Es sind keine Inhalte vorgegeben. `Config.Strains`, `Config.Packing.recipes`, `Config.Packing.places`, `Config.Buyers.goods` und `Config.Buyers.places` kommen leer, jede mit einem vollständigen auskommentierten Beispiel in der `config.lua`: Kopiere es, nimm das `-- ` vor seinen Zeilen weg und passe es an. Die Einstellungen (Wasser, Dünger, Qualität, Rechte, Polizei, Arbeit, Sicherheit und der Rest) behalten ihre Standardwerte. Solange eine Inhaltsliste leer ist, sagt die Konsole das einmal beim Start:

```bash
[di_drugplants] Config.Strains, Config.Packing.recipes, Config.Buyers.goods, Config.Buyers.places are empty: config.lua has one commented example each, the documentation explains every field (Drug Plants, Configuration).
```

Der Code auf dieser Seite zeigt Beispiele, nicht das, was mitkommt.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf der Pflanzenkarte. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jedes Pflanzen, jede Ernte und jede fehlerhafte Anfrage in die Serverkonsole. Solange es an ist, zeigt die Pflanzvorschau auch den Namen des Bodens unter ihr. |
| `Config.Database.table` | `'di_drugplants'` | Name der Tabelle, wird beim ersten Start angelegt. Nur Buchstaben, Ziffern und `_`. |

## Die Pflanzenkarte

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    side = 'right',
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe des Wasserbalkens und der Schaltflächen. |
| `highlight` | Farbe des Qualitätsbalkens, von **Erntereif** und der Ernte-Schaltfläche. |
| `side` | Wo die Karte steht: `'right'` oder `'left'`. |

## Sorten

Eine Sorte ist irgendeine Pflanze. Jeder Eintrag in `Config.Strains` hat einen Schlüssel, der mit jeder Pflanze dieser Sorte gespeichert wird. Die Liste kommt leer; das hier ist das auskommentierte Beispiel aus der `config.lua`:

```lua
Config.Strains = {
    green_leaf = {
        label = 'Green Leaf',
        seed = 'seed_green_leaf',
        harvest = { item = 'green_leaf', min = 3, max = 5 },
        stages = { 'bkr_prop_weed_01_small_01c', 'bkr_prop_weed_med_01a', 'bkr_prop_weed_lrg_01a' },
        growTime = 60,
        waterLasts = 100,
        regrow = false,
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `label` | Der Name auf der Karte. Ein Text `strain_<Schlüssel>` in den Sprachdateien hat Vorrang, der Name kann also je Sprache anders sein. |
| `seed` | Das Item, das sie pflanzt. Jede Sorte braucht einen eigenen Samen. |
| `harvest.item` | Was eine Ernte gibt. Sorten dürfen sich ein Item teilen. |
| `harvest.min`, `harvest.max` | Wie viele, beide Werte eingeschlossen. Der Server zieht eine Zahl dazwischen, dann verändern Qualität und Dünger sie (siehe [Qualität](#qualität)). |
| `stages` | Ein Modell pro Stufe, so viele du willst. Das letzte zeigt die reife Pflanze, die anderen teilen sich die Wachstumszeit gleichmäßig. |
| `growTime` | Minuten vom Samen bis zur Ernte, gezählt nur, solange die Pflanze Wasser hat. |
| `waterLasts` | Minuten, die ein voller Wasserstand (100 %) reicht, während die Pflanze wächst. `0` = die Sorte braucht kein Wasser. |
| `regrow` | `false` = eine Ernte, dann ist die Pflanze weg. `true` = sie wächst nach jeder Ernte nach. Eine Zahl = sie wächst so oft nach. |

Trage den Samen und das Ernte-Item jeder Sorte in `Config.Items` ein, siehe [Items](./items.md). Das Beispiel nennt `seed_green_leaf` und `green_leaf`, und seine auskommentierten Einträge stehen auch in `Config.Items`.

> [!IMPORTANT]
> Benenne den Schlüssel einer Sorte nicht um, von der irgendwo Pflanzen stehen. Pflanzen eines Schlüssels, den es in der Config nicht mehr gibt, bleiben in der Datenbank, werden aber nicht gezeigt, und die Konsole meldet das beim Start. Sie sind wieder da, sobald der Schlüssel es ist.

Eine unvollständige Sorte (kein Samen, kein Modell, ein Samen, den schon eine andere Sorte nutzt) wird weggelassen und in der Konsole genannt.

### Eigene Pflanzenmodelle

> [!TIP]
> [Drug Plants Props](../drug-plants-props/README.md) ist ein fertiges Paket dafür: sechs Farben in je drei Stufen.

Das Script liefert keine Modelle mit: Das Beispiel steht auf drei Pflanzenmodellen des Spiels. Besitzt dein Server ein Pflanzenpaket, startest du das Paket als eigene Ressource und trägst seine Modellnamen in `stages` ein. Ein Paket mit fünf Wachstumsstufen pro Pflanze als Beispiel (nimm die Modellnamen aus deinem Paket):

```lua
Config.Strains.green_leaf.stages = {
    'yourpack_plant_green_stage1',
    'yourpack_plant_green_stage2',
    'yourpack_plant_green_stage3',
    'yourpack_plant_green_stage4',
    'yourpack_plant_green_stage5',
}
```

Die Zahl der Stufen ist frei und darf je Sorte anders sein. Ein Modell, das zu hoch oder zu tief sitzt, bekommt eine eigene Höhe:

```lua
stages = {
    'yourpack_plant_green_stage1',
    { model = 'yourpack_plant_green_stage2', z = -0.15 },   -- 15 cm tiefer
    { model = 'yourpack_plant_green_stage3', z = 0.05 },
},
```

Einen Modellnamen, den es in den Spieldateien nicht gibt, nennt die Client-Konsole (F8), sobald eine Pflanze ihn zum ersten Mal zeigen würde.

### Andere Pflanzen

Nichts im Script ist an eine Pflanzenart gebunden. Eine zweite Kultur mit eigenem Samen, eigenem Ernte-Item und drei Ernten pro Pflanze:

```lua
Config.Strains.tobacco = {
    label = 'Tobacco',
    seed = 'seed_tobacco',
    harvest = { item = 'tobacco_leaf', min = 6, max = 10 },
    stages = { 'yourpack_tobacco_small', 'yourpack_tobacco_large' },
    growTime = 45,
    waterLasts = 60,
    regrow = 2,           -- wächst zweimal nach: drei Ernten insgesamt
}
```

Trage die Items `seed_tobacco` und `tobacco_leaf` in `Config.Items` ein, und ergänze Verpackungsrezepte und Preise für die neue Ernte, wenn du sie willst (siehe [Verpacken](#verpacken) und [Abnehmer](#abnehmer)).

## Pflanzen

```lua
Config.Planting = {
    max = 5,
    ground = 'soil',
    soil = { 'Grass', 'GrassLong', 'GrassShort', 'Soil', 'DirtTrack', 'MudHard', 'MudSoft', 'MudDeep',
             'MudPothole', 'ClayHard', 'ClaySoft', 'SandCompact', 'Marsh', 'Hay', 'Leaves', 'Woodchips' },
    outdoorsOnly = true,
    world = 'main',
    spacing = 1.2,
    reach = 3.0,
    maxSlope = 35,
    allowed = {},
    forbidden = { ... },
    pot = { required = false, item = 'plant_pot', giveBack = true },
}
```

| Option | Bedeutung |
|--------|-----------|
| `max` | Pflanzen, die ein Spieler gleichzeitig haben darf. `0` = keine Grenze. |
| `ground` | `'soil'` = nur auf den Bodenmaterialien aus `soil`. `'any'` = auf jedem Boden. |
| `soil` | Die Bodenmaterialien, die als Erde zählen, mit den Namen des Spiels (siehe unten). |
| `outdoorsOnly` | Kein Pflanzen in Gebäuden (Interiors). |
| `world` | `'main'` = nur in der normalen Welt (Routing-Bucket 0). `'any'` = auch in Instanzen. Eine Pflanze sehen nur Spieler in dem Bucket, in dem sie gepflanzt wurde. |
| `spacing` | Meter, die zwei Pflanzen mindestens auseinander stehen. |
| `reach` | Meter vom Spieler, in denen die Vorschau stehen darf. |
| `maxSlope` | Grad: kein Pflanzen auf Boden, der steiler ist. `90` = keine Grenze. |
| `allowed` | Kreise auf der Karte. Gibt es mindestens einen, geht Pflanzen nur in einem davon. |
| `forbidden` | Kreise auf der Karte, in denen nichts gepflanzt wird, egal wo es sonst erlaubt ist. |
| `pot` | Ein Topf pro Pflanze, siehe unten. |

### So läuft das Pflanzen ab

1. Der Spieler benutzt einen Samen aus dem Inventar. Der Server prüft, dass der Spieler geladen, am Leben und zu Fuß ist, den Samen (und den Topf) hat und unter der Grenze liegt. Noch wird nichts genommen.
2. Eine durchsichtige Pflanze folgt dem Blick des Spielers: grün, wo sie stehen darf, rot, wo nicht, mit dem Grund unter den Tasten. `E` pflanzt, die Pfeiltasten drehen sie, die Rücktaste bricht ab.
3. Der Server prüft die Stelle noch einmal, lässt die Pflanzarbeit laufen, prüft danach alles erneut und nimmt erst dann den Samen und schreibt die Pflanze. Scheitert ein späterer Schritt, kommt das Genommene zurück.

### Bodenmaterialien

Die Namen, die das Script kennt:

| Art | Namen |
|-----|-------|
| Gras und Pflanzen | `Grass`, `GrassLong`, `GrassShort`, `Hay`, `Bushes`, `Twigs`, `Leaves`, `Woodchips` |
| Erde | `Soil`, `DirtTrack`, `MudHard`, `MudSoft`, `MudDeep`, `MudPothole`, `ClayHard`, `ClaySoft`, `Marsh`, `MarshDeep` |
| Sand | `SandLoose`, `SandCompact`, `SandWet`, `SandTrack`, `SandDryDeep`, `SandWetDeep` |
| Kies | `GravelSmall`, `GravelLarge`, `GravelDeep` |

Einen Boden, für den das Script keinen Namen hat, trägst du als Zahl ein (den Material-Hash). Um herauszufinden, woraus eine Stelle besteht, setzt du `Config.Debug = true` und benutzt einen Samen: Die Vorschau zeigt den Namen oder die Zahl des Bodens unter ihr.

> [!NOTE]
> Den Boden, seine Neigung und die Prüfung "im Freien" liest das Spiel des Spielers, denn der Server hat keine Karte. Der Server prüft alles, was er selbst wissen kann: dass der gemeldete Boden in deiner Liste steht, die Entfernung zum Spieler, dass die Stelle auf einer Höhe liegt, die der Spieler erreicht, die Gebiete, den Abstand, die Grenze und die Items. Ein verändertes Spiel könnte Gras melden, wo Beton ist, oder eine flache Stelle an einem Steilhang. Es kann nicht weit weg vom Spieler pflanzen, nicht direkt unter seinen Füßen tief im Boden, nicht in einem verbotenen Gebiet, nicht mehr Pflanzen als erlaubt und nicht ohne die Items. `/plants` listet deinem Team jede Pflanze mit ihrem Ort.

### Gebiete

Ein Gebiet ist ein Kreis: `{ coords = vec3(x, y, z), radius = Meter }`. Die Höhe wird nicht beachtet.

```lua
Config.Planting.allowed = {
    { coords = vec3(2220.0, 5577.0, 53.8), radius = 120.0 },   -- ein Feld in Grapeseed
}
Config.Planting.forbidden = {
    { coords = vec3(441.8, -982.0, 30.7), radius = 90.0 },     -- Polizeiwache, Mission Row
    { coords = vec3(298.0, -584.5, 43.3), radius = 90.0 },     -- Krankenhaus, Pillbox Hill
    { coords = vec3(195.2, -933.8, 30.7), radius = 100.0 },    -- Legion Square
}
```

Mit einer leeren `allowed`-Liste geht Pflanzen überall außerhalb der verbotenen Kreise. Die drei verbotenen Kreise oben sind die Standardwerte.

### Töpfe

```lua
Config.Planting.pot = {
    required = true,
    item = 'plant_pot',
    giveBack = true,
}
```

Mit `required = true` kostet ein Pflanzen einen Samen und einen Topf. Der Topf wird geprüft, bevor irgendetwas genommen wird. `giveBack` gibt den Topf zurück, wenn die Pflanze ausgegraben oder zum letzten Mal geerntet wird.

## Wachstum

Das Wachstum wird nach der Uhr gezählt. Das Script speichert, wie eine Pflanze zu einem Zeitpunkt war, und rechnet aus, wie sie jetzt ist, sobald jemand sie ansieht oder an ihr arbeitet. Nichts läuft auf einem Timer, Pflanzen wachsen also auch, während der Server aus ist, solange sie Wasser haben.

### Wasser

```lua
Config.Water = {
    item = 'plant_water',
    start = 0,
    perUse = 50,
    refuseAbove = 75,
    usable = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `item` | Wird pro Gießen verbraucht. |
| `start` | Wasserstand einer neuen Pflanze in Prozent. `0` = die Pflanze wächst erst, wenn sie gegossen wurde. |
| `perUse` | Prozent, die einmal Gießen bringt. Der Stand geht nie über 100. |
| `refuseAbove` | Kein Gießen, solange der Stand darüber liegt, damit nichts verschwendet wird. |
| `usable` | Das Item aus dem Inventar zu benutzen gießt die Pflanze, an der der Spieler steht. |

Eine Pflanze trinkt nur, während sie wächst. Wie schnell, bestimmt `waterLasts` der Sorte: Mit `waterLasts = 100` reicht ein voller Stand für 100 Minuten Wachstum, einmal Gießen mit 50 % also für 50 Minuten. Eine Pflanze ohne Wasser bleibt stehen, wo sie ist, und wächst weiter, sobald sie gegossen wird. Eine reife Pflanze behält ihr Wasser.

### Dünger

```lua
Config.Fertilizer = {
    enabled = true,
    item = 'plant_fertilizer',
    lasts = 30,
    speed = 1.5,
    yield = 1.25,
    usable = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` nimmt den Dünger aus dem Script und von der Karte. |
| `item` | Wird pro Portion verbraucht. |
| `lasts` | Minuten Wachstum, die eine Portion wirkt. Danach nimmt die Pflanze die nächste. |
| `speed` | Wie viel schneller die Pflanze wächst, solange eine Portion wirkt. `1.5` = 50 % schneller. |
| `yield` | Ernte einer Pflanze, die ihr ganzes Wachstum über gedüngt war. `1.25` = 25 % mehr. Eine Pflanze, die die halbe Zeit gedüngt war, bekommt den halben Bonus. |
| `usable` | Das Item aus dem Inventar zu benutzen düngt die Pflanze, an der der Spieler steht. |

### Qualität

```lua
Config.Quality = {
    enabled = true,
    grace = 10,
    minYield = 0.5,
    metadata = true,
    step = 10,
    unknown = 50,
}
```

Die Qualität ist der Anteil ihres Lebens, in dem eine Pflanze Wasser hatte: Eine Pflanze, die nie trocken stand, hat 100 %, eine, die so lange trocken stand, wie sie gewachsen ist, hat 50 %.

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` = jede Pflanze zählt als 100 % und die Karte zeigt keine Qualität. |
| `grace` | Minuten ohne Wasser, die nie zählen, damit Zeit bleibt, Wasser zu holen. |
| `minYield` | Anteil der Ernte, den eine Pflanze mit 0 % Qualität noch gibt. `0.5` = die Hälfte. |
| `metadata` | Schreibt die Qualität als Stärke (Schlüssel `potency`) mit dem Schlüssel der Sorte auf das geerntete Item, und das Verpacken gibt sie an das verpackte Item weiter. Das klappt mit jedem Inventar, das Item-Daten speichert: di_inventory, ox_inventory und qs-inventory. Das ESX-Standardinventar speichert keine: Dort tragen die Items nichts, und alles andere läuft genauso. Siehe [Items](./items.md#qualität-auf-dem-item). `false` = schlichte Items. |
| `step` | Die Stärke auf dem Item wird darauf gerundet, damit Items in wenigen Gruppen stapeln. Größerer Schritt, weniger Stapel. |
| `unknown` | Die Stärke, mit der das Verpacken ein Ernte-Item ohne Stärke zählt (eines von vor 1.1 oder von einem Hook, der keine schreibt). `0` bis `100`. |

So viele Items gibt eine Ernte:

1. Der Server zieht eine Zahl zwischen `harvest.min` und `harvest.max` der Sorte.
2. Die Qualität skaliert sie: 100 % lässt sie stehen, 0 % lässt `minYield` davon übrig, alles dazwischen auf einer geraden Linie.
3. Der Dünger gibt seinen Bonus für den Anteil des Wachstums, der gedüngt war.
4. Das Ergebnis wird gerundet. Eine Sorte, deren Spanne über 0 beginnt, gibt immer mindestens 1.

### Eingehen

```lua
Config.Death = {
    enabled = false,
    after = 180,
}
```

Mit `enabled = true` geht eine Pflanze ein, die `after` Minuten am Stück ohne Wasser bleibt. Eine eingegangene Pflanze kann nur noch ausgegraben werden. Standardmäßig aus: Eine trockene Pflanze wartet dann so lange auf Wasser, wie es dauert, und verliert nur Qualität.

## An der Pflanze

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 1.7,
    targetIcon = 'fa-solid fa-seedling',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'auto'` = ein Target an jeder Pflanze, wo ox_target läuft, sonst die Taste. `'key'` oder `'target'` erzwingt eines. |
| `key`, `keyLabel` | Die Control-ID und der Buchstabe im Hinweis. `38` = E. |
| `range` | Meter von der Pflanze. Der Server prüft dieselbe Entfernung. |
| `targetIcon` | Das Icon der Target-Option. |

Die Karte öffnet sich für jeden, der an einer Pflanze steht. Was er dort tun darf, legt `Config.Access` fest.

### Wer was darf

```lua
Config.Access = {
    care = 'owner',
    harvest = 'owner',
    dig = 'owner',
    ignoreGroups = { 'unemployed', 'none' },
}
```

| Wert | Bedeutung |
|------|-----------|
| `'owner'` | Nur der Spieler, der sie gepflanzt hat. |
| `'group'` | Der Besitzer und jeder mit dem Job oder der Gang des Besitzers. |
| `'anyone'` | Jeder, der an der Pflanze steht. |

`care` umfasst Gießen und Düngen, `dig` das Ausgraben. `ignoreGroups` listet die Jobs und Gangs, die nie als Gruppe zählen: Ohne sie würden sich alle Spieler ohne Job eine teilen. Gangs gibt es nur auf Qbox.

### Erntewerkzeug

```lua
Config.Harvest = {
    tool = 'garden_shears',
    consumeTool = false,
}
```

`tool = false` erntet mit bloßen Händen. `consumeTool = true` verbraucht das Werkzeug bei jeder Ernte.

Eine Ernte wird abgelehnt, solange der Spieler sie nicht tragen kann. Die Pflanze bleibt dann reif und nichts geht verloren.

### Polizei

```lua
Config.Police = {
    jobs = { 'police', 'sheriff' },
    onDuty = true,
    evidence = { item = false, amount = 1 },
    alert = { plant = 0, harvest = 15 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `jobs` | Jobs, die an jeder Pflanze die Schaltfläche **Vernichten** bekommen. |
| `onDuty` | Nur im Dienst. |
| `evidence` | Ein Item, das der Beamte pro vernichteter Pflanze bekommt, zum Beispiel `{ item = 'evidence_bag', amount = 1 }`. Der Hook `Open.OnDestroyed` läuft in jedem Fall. |
| `alert` | Chance in Prozent, dass `Open.Dispatch` nach einem Pflanzen oder einer Ernte läuft. Der Hook tut nichts, bis du dein Dispatch-Script anbindest, siehe [Anpassung](./customization.md#dispatch-und-beweise). |

## Arbeit

Wie lange jede Arbeit dauert, in Sekunden, und was der Spieler währenddessen tut:

```lua
Config.Work = {
    plant     = { time = 3, anim = { scenario = 'WORLD_HUMAN_GARDENER_PLANT' } },
    water     = { time = 2, anim = { dict = 'weapon@w_sp_jerrycan', clip = 'fire', flag = 1 } },
    fertilize = { time = 2, anim = { ... } },
    harvest   = { time = 5, anim = { ... } },
    dig       = { time = 4, anim = { ... } },
    destroy   = { time = 4, anim = { ... } },
    pack      = { anim = { ... } },
    sell      = { time = 2, anim = { ... } },
}
```

Die Animation steht im Progress-Format von ox_lib: `{ dict, clip, flag }` oder `{ scenario }`. Verpacken dauert so lange wie sein Rezept. Der Spieler kann jeden Balken abbrechen, dann wird nichts genommen. Der Server misst die Zeit selbst, ein Balken, der früher endet, ändert also nichts.

## Die Pflanzen sehen

```lua
Config.Stream = {
    range = 80.0,
    buffer = 170.0,
    collision = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um den Spieler, in denen sein Spiel Pflanzen aufbaut. |
| `buffer` | Meter über diese Reichweite hinaus, von denen der Server dem Spiel schon erzählt, damit Pflanzen da sind, bevor der Spieler ankommt. |
| `collision` | Pflanzen sind fest. |

Pflanzen sind keine vernetzten Objekte: Jedes Spiel baut die Pflanzen in seiner Nähe selbst auf und tauscht das Modell, wenn eine Pflanze ihre nächste Stufe erreicht. Ein Spiel erfährt immer nur von den Pflanzen um seinen Spieler.

## Verpacken

```lua
Config.Packing = {
    enabled = true,
    maxPerRun = 20,
    recipes = {
        {
            inputs = { { item = 'green_leaf', amount = 5 }, { item = 'plastic_bag', amount = 1 } },
            output = { item = 'green_leaf_pack', amount = 1 },
            time = 8,
        },
    },
    places = {
        { label = 'Backyard', coords = vec4(-1171.4, -1572.0, 4.66, 125.0), radius = 2.0, ped = 'g_m_y_mexgoon_01', blip = false },
    },
    table = { item = 'packing_table', prop = 'bkr_prop_weed_table_01a' },
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` nimmt das Verpacken heraus: keine Orte, kein Tisch. |
| `maxPerRun` | Ein Druck verpackt Portion um Portion, bis die Zutaten ausgehen, höchstens so viele. `1` = eine Portion pro Druck. |
| `recipes` | Kommt leer. Von oben geprüft: Das erste Rezept, für das der Spieler alles dabeihat, wird verpackt. `time` sind Sekunden pro Portion. |
| `places` | Kommt leer. Wo verpackt wird: `{ label, coords = vec4(...), radius }`. `ped` (ein Ped-Modell) und `blip` (`{ sprite, color, scale }`) sind optional. |
| `table.item` | Ein Item, das überall verpackt, wo der Spieler steht. Es wird nicht verbraucht. `false` schaltet es ab. |
| `table.prop` | Der Tisch, der vor dem Spieler steht, während er mit dem Item verpackt. `false` = kein Tisch. |

Jede Portion nimmt erst die Zutaten und gibt dann das Ergebnis. Passt das Ergebnis nicht ins Inventar, kommen die Zutaten zurück, mit allen Daten, die sie hatten.

Das verpackte Item übernimmt die Stärke und die Sorte dessen, woraus es gemacht ist. Items gleicher Stärke und Sorte werden zusammen genommen, die besten zuerst. Eine Portion aus 3 Items mit 90 % und 2 mit 60 % ergibt ein Item mit 78 %, gerundet auf `Config.Quality.step`. Ein Ernte-Item ohne Stärke zählt mit `Config.Quality.unknown`. Siehe [Items](./items.md#qualität-auf-dem-item).

Ein zweites Rezept, zum Beispiel eine größere Packung:

```lua
{
    inputs = { { item = 'green_leaf_pack', amount = 10 }, { item = 'cardboard_box', amount = 1 } },
    output = { item = 'green_leaf_box', amount = 1 },
    time = 15,
},
```

Setze es über das erste, wenn es gewinnen soll, sobald beide möglich sind.

## Abnehmer

```lua
Config.Buyers = {
    enabled = true,
    active = 4,
    account = 'cash',
    reroll = 60,
    maxPerSale = 0,
    noPolice = true,
    groups = nil,
    goods = {
        { item = 'green_leaf_pack', min = 220, max = 300 },
    },
    places = {
        { id = 'stab_city', label = 'Earl', ped = 'a_m_m_hillbilly_02', coords = vec4(78.4, 3705.2, 41.08, 90.0) },
    },
    range = 2.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` nimmt die Abnehmer heraus, für einen Server, dessen eigenes Script die Ernte verkauft. |
| `active` | Wie viele der Orte bei jedem Start gezogen werden. `0` = alle. |
| `account` | Worin der Abnehmer zahlt: `'cash'`, `'bank'` oder `'black'`. |
| `reroll` | Minuten, nach denen ein Abnehmer neue Preise würfelt. `0` = nur beim Start. |
| `maxPerSale` | Wie viel ein Abnehmer von einem Item höchstens auf einmal nimmt. `0` = alles. |
| `noPolice` | Die Jobs aus `Config.Police` können nicht verkaufen. |
| `groups` | Wer verkaufen darf. `nil` = jeder. Jobs oder Gangs: `'ballas'`, `{ 'ballas', 'vagos' }` oder `{ ballas = 1 }` (Name = Mindestrang). |
| `goods` | Kommt leer. Die Preisspanne pro Stück, in ganzen Beträgen. |
| `places` | Kommt leer. Die Abnehmer: `{ id, label, ped, coords = vec4(...), blip }`. `id` ist ein eigener Name, `blip` ist optional. |
| `range` | Meter vom Abnehmer. |

Ein Abnehmer nimmt alles aus `goods`, was der Spieler dabeihat, zu einem Preis, den er innerhalb der Spanne gewürfelt hat. Jeder Abnehmer würfelt eigene Preise, die Fahrt kann sich also lohnen. Ein Spieler, der nichts zu verkaufen hat, erfährt, was der Abnehmer zahlt.

Hast du mehr Orte als `active`, zieht jeder Start andere, die Abnehmer wechseln also. Für die Koordinaten eines Ortes stellst du dich dorthin und nutzt einen Koordinaten-Befehl deines Servers (die meisten Frameworks und Admin-Menüs haben einen). Die Blickrichtung ist die vierte Zahl von `vec4`.

Erst wird die Ware genommen, dann das Geld gezahlt. Kann das Geld nicht gezahlt werden, kommt die Ware zurück.

## Orte

Wie die Verpackungsorte und die Abnehmer sich öffnen:

```lua
Config.Places = {
    method = 'auto',
    pedDistance = 60.0,
    scenario = 'WORLD_HUMAN_SMOKING',
    packIcon = 'fa-solid fa-box',
    sellIcon = 'fa-solid fa-hand-holding-dollar',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'auto'` = ein Target, wo der Ort einen Ped hat und ox_target läuft, sonst die Taste. `'key'` oder `'target'` erzwingt eines. |
| `pedDistance` | Meter, ab denen ein Ped existiert. |
| `scenario` | Was die Peds tun. `false` = sie stehen still. |
| `packIcon`, `sellIcon` | Die Icons der Target-Optionen. |

## Team

```lua
Config.Admin = {
    list = 'plants',
    remove = 'plantremove',
    radius = 50,
}
```

| Befehl | Was er tut |
|--------|------------|
| `/plants [Meter]` | Listet die Pflanzen um dich herum (die nächsten 60) mit Sorte, Besitzer, Zustand und Entfernung. Ohne Zahl sucht er im Umkreis von `radius` Metern. Jeder Eintrag setzt einen Wegpunkt oder entfernt die Pflanze. In der Serverkonsole gibt er aus, wie viele Pflanzen stehen, nach Sorte und nach Besitzer. |
| `/plantremove <id>` | Entfernt eine Pflanze über ihre Nummer. Geht auch in der Serverkonsole. |

Beide sind für Admins (`Config.AdminAce` von di_core). Setze einen Namen auf `false`, um den Befehl zu entfernen.

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 1.5,
    workTolerance = 750,
    burst = 5,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `rangeTolerance` | Meter, die der Server über die Reichweiten oben hinaus zulässt (Lag). |
| `workTolerance` | Millisekunden, die eine Arbeit früher enden darf (Lag). |
| `burst`, `perSecond` | Anfragen, die ein Spieler auf einmal senden darf, und wie viele pro Sekunde nachgefüllt werden. |
| `invalidLimit`, `invalidWindow` | Fehlerhafte Anfragen innerhalb so vieler Sekunden. Über der Grenze werden die Anfragen des Spielers so lange ignoriert, und die Konsole nennt ihn. |

Ändere diese Werte nur, wenn du weißt, warum. Was der Server bei jeder Anfrage prüft: dass ein Charakter geladen, am Leben und zu Fuß ist, die Entfernung zur Pflanze oder zum Ort, die Rechte, die Items, dass niemand sonst an der Pflanze arbeitet, und dass jeder Wert den richtigen Typ und Bereich hat. Mengen, Preise und Zeiten kommen nie aus dem Spiel des Spielers.
