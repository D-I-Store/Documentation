---
order: 45
icon: i-lucide-laptop
---

# Elite Crate

Elite Crate (`di_elite_crate`) ist eine verschlossene Kiste mit einem Laptop darauf. Ein Spieler hackt den Laptop, und auf dem Bildschirm läuft ein grüner Countdown, für jeden Spieler gleich. Bei null zeigt der Bildschirm OPEN. Dann plündern Spieler die Kiste aus deiner Loot-Tabelle (eingebaut, über di_core), oder der Server löst ein Event für dein eigenes Loot-Script aus. Helikopter-Drops bringen Kisten an Orte, die du einträgst: Ein Cargobob lässt die Kiste am Seil herab, per Befehl oder zufällig nach Timer.

## Modell

| Modell | Größe | Dreiecke (hoch / mittel / niedrig / sehr niedrig) | Sichtbar bis |
| --- | --- | --- | --- |
| `di_elite_crate` | 1,05 x 1,01 x 1,25 m | 2385 / 949 / 371 / 219 | 25 / 60 / 120 / 250 m |

- Die Texturen stecken im Modell: ein Satz für die Kiste und einer für den Laptop, jeweils Diffuse 2048, Normal und Specular 1024.
- Der Laptop-Bildschirm ist die Textur `script_rt_di_elite_crate_screen`. GTA verbindet eine Textur nur dann mit einem benannten Render Target, wenn ihr Name mit `script_rt_` beginnt. Das Script zeichnet auf das Render Target `di_elite_crate_screen`. Der Bildschirm hat 1024 x 512 Pixel.

## Voraussetzungen

Keine. Die Ressource läuft eigenständig. [ox_target](https://overextended.dev/ox_target) wird genutzt, wenn es läuft, sonst ein E-Hinweis. Läuft [di_core](../di_core/README.md), erscheinen der E-Hinweis und die Meldungen in der Oberfläche deines Servers (im Progress-&-Prompt-Look von [di_interact](../interact/README.md), in ox_lib oder dem, was du in di_core eingestellt hast), sonst in GTAs eigenem Hilfetext und Feed. Der eingebaute Loot braucht di_core, das dein Inventar und dein Geld kennt.

## Installation

1. Leg die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_elite_crate`.
2. Starte sie in deiner `server.cfg`:

```bash
ensure di_elite_crate
```

3. Platziere Kisten mit deinem Map-Editor oder spawne `di_elite_crate` aus einem Script.
4. Test: `/elitecrate` spawnt eine Kiste vor dir. Der Befehl braucht das Ace `command.elitecrate`. Auf einem Live-Server schaltest du ihn mit `Config.TestCommand = false` ab. `/elitedrop` bringt eine Kiste per Helikopter an deine Position (Ace `command.elitedrop`), siehe [Helikopter-Drops](#helikopter-drops).

## So funktioniert es

- Interaktion: ox_target, wenn es läuft, sonst ein E-Hinweis innerhalb von `Config.InteractDistance` (2 m). Mit `Config.Interaction` erzwingst du eines davon. Mit di_core umrandet der Hinweis die Kiste, und die Meldungen tragen die Überschrift `Config.Text.title`.
- Der Server führt jeden laufenden Hack, daher sieht auch ein Spieler, der später dazukommt, die richtige Zeit.
- Eine verschlossene Kiste zeigt ein Schloss und die Dauer des Hacks.
- Während ein Hack läuft, zeigt der Laptop ein animiertes Terminal: oben die Zeit, darunter getippte Befehle, Fortschrittsbalken, Speicherauszüge und das Knacken von Schlüsseln in sechs Schritten von CONNECT bis OVERRIDE. Öffnet sich die Kiste, steht dort ACCESS GRANTED. Jeder Spieler sieht dieselben Zeilen. Alle Befehle sind erfunden.
- Während ein Hack läuft, piept der Laptop alle 3 Sekunden, im Takt mit dem Countdown. Jeder Spieler im Umkreis von 25 m hört es von der Kiste.
- Mit Belohnungen in `Config.Loot` wird die Kiste beim Öffnen einmal gefüllt (siehe [Eingebauter Loot](#eingebauter-loot)).
- Nach `Config.OpenTime` (5 Minuten) kann die Kiste wieder gehackt werden. Mit `0` bleibt sie bis zu einem Neustart offen.
- Jede Kiste zeigt ihren eigenen Bildschirm: Die drei Kisten, die dir am nächsten sind, bekommen jeweils ein eigenes Bild, das über den Laptop-Bildschirm gezeichnet wird. GTA hat ein Render Target pro Name, deshalb würde die Bildschirm-Textur des Modells auf jeder Kiste dasselbe Bild zeigen. Sie zeigt weiter die einfache Zeit der nächsten Kiste: Die siehst du kurz, während ein Bildschirm lädt, an einer vierten Kiste in der Nähe und mit `Config.HackScreen = false`.

## Konfiguration

Alles steht in der `config.lua`.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Duration` | `15 * 60` | Sekunden, die der Hack dauert. |
| `Config.OpenTime` | `5 * 60` | Sekunden, die die Kiste OPEN zeigt, bevor sie wieder gehackt werden kann. `0` lässt sie bis zu einem Neustart offen. |
| `Config.InteractDistance` | `2.0` | Meter von der Kiste, ab denen der Hack startet. |
| `Config.DrawDistance` | `20.0` | Der Bildschirm wird gezeichnet, solange du so nah an einer Kiste bist. |
| `Config.StartCooldown` | `60` | Sekunden, die ein Spieler nach dem Start eines Hacks wartet, bevor er einen weiteren starten kann. `0` = keine Wartezeit. Sie bleibt über einen Rejoin erhalten. |
| `Config.Spots` | leer | Optional: die Koordinaten deiner Kisten (`vector3`, so wie deine Map sie platziert, auf 0,5 m genau). Ist die Liste gefüllt, können Spieler nur diese Kisten hacken. Der Export `StartHack` ist nicht daran gebunden. |
| `Config.Interaction` | `'auto'` | `'auto'`: ox_target, wenn es läuft, sonst der E-Hinweis. `'target'` oder `'key'` erzwingen eines davon. |
| `Config.Beep` | | Der Piepton, während ein Hack läuft: `interval` (3 Sekunden), `distance` (25 m) und der GTA-Sound als `name` und `set`. `false` schaltet ihn ab. |
| `Config.HackScreen` | `true` | Der animierte Bildschirm mit Schloss und Terminal, auf jeder Kiste ein eigener. `false` zeigt nur die einfache Zeit, die auf allen Kisten in deiner Nähe gleich ist. |
| `Config.Screen` | | Das Aussehen des Bildschirms: die Farben `background`, `green` und `dim` (drei Zahlen von 0 bis 255), und für die einfache Zeit `font` sowie Größe und Zeilenbeginn der Zeit (`timerScale`, `timerY`) und des Labels darunter (`labelScale`, `labelY`). Ein Zeilenbeginn ist `0` oben am Bildschirm und `1` unten. |
| `Config.Loot` | keine Belohnungen | Der eingebaute Loot: `mode` (`'panel'` oder `'direct'`), `duration` des Ladebalkens (5 Sekunden), die `animation`, die `slots` des Panels, die `moneyItems` und die Liste `rewards`. Ohne Belohnungen öffnet sich die Kiste nur. Siehe [Eingebauter Loot](#eingebauter-loot). |
| `Config.Text` | | Die Überschrift der Meldungen (`title`, mit di_core), die Hinweise, die Target-Labels, die Meldungen und die drei Bildschirm-Labels `LOCKED`, `HACKING` und `OPEN`. Ein langes Label wird kleiner geschrieben, damit es auf dem Bildschirm bleibt. `started` bekommt die Minuten als `%d` (aufgerundet, mindestens 1), `looted` und `partial` bekommen als `%s`, was der Spieler erhalten hat, `money` einen Betrag als `%d`. `notHere` ist die Meldung an einer Kiste, die nicht in `Config.Spots` steht, `wait` die während `Config.StartCooldown`, mit den Sekunden als `%d`. `dropping` und `droppingStreet` kündigen einen Drop an (das Label und die Straße als `%s`); `notLanded`, `dropStarted`, `dropsCleared`, `unknownType`, `maxActive` und `noPermission` sind die Meldungen der Drops und ihrer Befehle. |
| `Config.Drops` | | Die Helikopter-Drops: Helikopter, Drop-Typen, Blip, Ankündigung, automatische Drops und Befehle. Siehe [Helikopter-Drops](#helikopter-drops). |
| `Config.TestCommand` | `true` | `/elitecrate` spawnt eine Kiste vor dir. Auf einem Live-Server auf `false` setzen. |

Lass `Config.Model` und `Config.RenderTarget`, wie sie sind: Sie benennen das Modell und seinen Bildschirm.

## Eingebauter Loot

Füll `Config.Loot.rewards`, und die Kiste enthält Loot, wenn der Hack endet. Solange sie OPEN zeigt, öffnen Spieler sie mit E (oder der ox_target-Option) und einem Ladebalken. Ausgeliefert ist die Liste leer: Die Kiste öffnet sich nur, und dein eigenes Script übernimmt über die Events unten.

```lua
Config.Loot = {
    mode = 'panel',
    duration = 5,
    animation = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 },
    slots = 10,
    moneyItems = { cash = 'money', black = 'black_money' },
    rewards = {
        { type = 'item', name = 'weapon_pistol', min = 1, max = 1, chance = 0.5 },
        { type = 'money', account = 'cash', min = 5000, max = 10000, chance = 1.0 },
    },
}
```

- `type = 'item'` mit seinem `name` oder `type = 'money'` mit dem Konto `account` (`'cash'`, `'bank'` oder `'black'`, wie in di_core benannt).
- `min` bis `max` ist die Anzahl. `chance` (0 bis 1) entscheidet, ob der Eintrag überhaupt in der Kiste liegt; ohne sie ist er immer dabei.
- Ein Name kann je Framework anders sein: `name = { esx = 'weapon_pistol', qbox = 'WEAPON_PISTOL', default = 'weapon_pistol' }`.
- Die Kiste wird einmal ausgewürfelt, wenn sie sich öffnet. Jeder Spieler kann sie plündern, solange etwas übrig ist. Verschließt sich die Kiste nach `Config.OpenTime` wieder, ist der Rest weg.
- Eine leer geplünderte Kiste verschwindet für jeden Spieler, bis sie sich wieder verschließt (nach `Config.OpenTime`, mit dem Export `Reset` oder bei einem Neustart). Dann steht sie wieder da.
- `mode = 'panel'`: Mit [ox_inventory](https://overextended.dev/ox_inventory) oder [di_inventory](../inventory/README.md) öffnet sich die Kiste als Panel neben dem Inventar des Spielers, dort, wo sonst der Boden ist, und Spieler nehmen sich, was sie wollen. Der Loot liegt in einem Stash des Inventars, einem pro Kiste. Geld ist dort ein Item: `moneyItems` nennt das Item je Konto, ein Konto ohne Eintrag nimmt das Bargeld-Item. `slots` ist die Größe des Panels, mindestens ein Platz pro Belohnung.
- Mit anderen Inventaren oder mit `mode = 'direct'` landet der Loot direkt im Inventar des Spielers. Was nicht mehr passt, bleibt für den Nächsten in der Kiste.
- Ein Item, das dein Inventar nicht kennt, wird mit einer Warnung in der Server-Konsole übersprungen.
- Der Server führt eine eigene Uhr: Die Kiste öffnet sich erst nach einem vollen Ladebalken, mit dem Spieler an der Kiste und nicht in einem Fahrzeug. Den Stash des Panels öffnet nur der Server, und das Inventar schließt ihn, wenn der Spieler weggeht.
- Ohne di_core öffnet sich die Kiste ohne Loot, und die Server-Konsole sagt das einmal.

## Helikopter-Drops

Ein Cargobob fliegt einen Ort an und sinkt, bis die Kiste an seinem Seil ein paar Meter über dem Boden hängt. Dann lässt er los: Die Kiste fällt auf den Boden, und der Helikopter fliegt weiter. Alle Spieler sehen denselben Flug an derselben Stelle. Der Helikopter ist nicht vernetzt, man kann ihn also weder abschießen noch einsteigen. Steht die Kiste, ist sie eine Elite Crate wie jede andere: Spieler hacken sie, und wenn sie offen ist, plündern sie sie. Ist sie leer geplündert, ist ihre Offen-Zeit vorbei oder hat sie niemand innerhalb ihrer Lebensdauer gehackt, sind Kiste und Drop weg.

Drops kommen per `/elitedrop`, über den Export `SpawnDrop` oder automatisch an den Orten in `Config.Drops.auto`. Mit den mitgelieferten Einstellungen erreicht der Helikopter den Ort nach 40 Sekunden, lässt nach 57 Sekunden los, und nach 110 Sekunden ist er weg. Ab dem Start markiert ein Blip den Ort, und jeder Spieler bekommt eine Nachricht mit der Straße.

### Einstellungen

Alles steht in `Config.Drops` in der `config.lua`.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `maxActive` | `2` | Drops gleichzeitig. Ein weiterer wird abgelehnt. |
| `helicopter.model` | `'cargobob4'` | Der Helikopter. `false` = kein Helikopter: Die Kiste steht sofort am Ort. |
| `helicopter.pilot` | `'s_m_m_pilot_02'` | Der Pilot. `false` = keiner. |
| `helicopter.speed` | `30.0` | Meter pro Sekunde. |
| `helicopter.distance` | `1200.0` | Meter, aus denen er heranfliegt und wieder wegfliegt. |
| `helicopter.height` | `120.0` | Flughöhe über dem Ort. Er fliegt eine gerade Linie und weicht dem Gelände nicht aus. |
| `helicopter.rope` | `8.0` | Meter Seil zwischen Helikopter und Kiste. |
| `helicopter.dropHeight` | `4.0` | Meter zwischen Boden und Unterkante der Kiste, wenn der Helikopter loslässt. So weit fällt die Kiste auf den Boden. |
| `blip` | an | Ein Blip am Ort mit Gebietskreis: `sprite` (`94`), `color` (`5`), `scale`, `shortRange`, `radius` (`75.0`, `0` = kein Kreis), `radiusColor` und `radiusAlpha`. `enabled = false` schaltet ihn ab. |
| `announce` | an | Eine Nachricht an jeden Spieler, wenn der Helikopter startet. `showStreet` fügt die Straße des Ortes hinzu, `duration` ist in Millisekunden. `enabled = false` schaltet sie ab. |
| `commands` | | Die Namen der Befehle (`spawn = 'elitedrop'`, `clear = 'clearelitedrops'`) und das `ace` (`command.elitedrop`). Ein Name auf `false` wird nicht registriert, `commands = false` schaltet beide ab. |

### Drop-Typen

Jeder Drop hat einen Typ. Ein Typ startet mit `Config.Drops.defaults` und nennt nur, was abweicht.

```lua
defaults = {
    label = 'Elite Crate',
    model = nil,
    hack = true,
    duration = nil,
    lifetime = 30 * 60,
    openTime = nil,
    rewards = nil,
},

types = {
    elite = {},
    -- supply = { label = 'Supply Crate', model = 'your_crate_prop', rewards = { ... } },
},
```

| Feld | Standard | Was es macht |
| --- | --- | --- |
| `label` | `'Elite Crate'` | Der Name in der Ankündigung, am Blip und in den Nachrichten von `/elitedrop`. |
| `model` | `nil` | `nil` = `di_elite_crate` mit Laptop. Der Name eines anderen Props gibt deinem eigenen Typ ein Prop, das du besitzt und selbst streamst. |
| `hack` | `true` | `false` = die Kiste öffnet sich bei der Landung, und Spieler plündern sie sofort. |
| `duration` | `nil` | Sekunden, die der Hack dauert. `nil` = `Config.Duration`. |
| `lifetime` | `30 * 60` | Sekunden, die eine gelandete Kiste auf einen Hack wartet, bevor sie weg ist. Ein laufender Hack oder eine offene Kiste wird nie abgebrochen. `false` = sie wartet für immer. |
| `openTime` | `nil` | Sekunden, die die offene Kiste bleibt, bevor sie weg ist. `nil` = `Config.OpenTime`. |
| `rewards` | `nil` | Der Loot, im Format von `Config.Loot.rewards`. `nil` = `Config.Loot.rewards`. |

Der mitgelieferte Typ `elite` nutzt alle Standardwerte. `/elitedrop` ohne Typ wirft ihn ab.

**Dein eigenes Prop.** Ein eigenes Prop hat keinen Laptop, kann also nicht gehackt werden: Ein Typ mit eigenem `model` öffnet sich bei der Landung, auch mit `hack = true` (die Serverkonsole sagt das einmal). Spieler plündern ihn mit E oder der ox_target-Option, aus den Belohnungen des Typs. Ohne Belohnungen im Typ und in `Config.Loot` öffnet er sich nur, und dein Loot-Script bekommt `di_elite_crate:unlocked` wie bei jeder Kiste. Kann das Spiel das Prop nicht laden, wirft es stattdessen `di_elite_crate` ab und schreibt eine Warnung in die F8-Konsole.

Beispiel: eine Versorgungskiste mit einem gekauften Prop und eine Kiste mit kürzerem Hack.

```lua
types = {
    elite = {},
    supply = {
        label = 'Supply Crate',
        model = 'my_supply_crate',
        lifetime = 15 * 60,
        rewards = {
            { type = 'item', name = 'bandage', min = 2, max = 5, chance = 1.0 },
            { type = 'money', account = 'cash', min = 1000, max = 2500 },
        },
    },
    quick = { label = 'Quick Crate', duration = 5 * 60, openTime = 2 * 60 },
},
```

### Automatische Drops

```lua
auto = {
    enabled = false,
    interval = { min = 180, max = 300 },
    hours = nil,
    minPlayers = 1,
    types = { elite = 100 },
    locations = {
        -- vec3(1691.1, 3271.6, 41.0),
    },
},
```

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `enabled` | `false` | Schaltet automatische Drops ein. |
| `interval` | `{ min = 180, max = 300 }` | Minuten zwischen den Drops: für jede Wartezeit eine zufällige ganze Zahl zwischen `min` und `max`. Alle 4 Stunden: `{ min = 240, max = 240 }`. |
| `hours` | `nil` | Ein Zeitfenster nach Serveruhr, zum Beispiel `{ from = 16, to = 24 }`. Drops kommen nur darin. `nil` = jederzeit. |
| `minPlayers` | `1` | Spieler, die online sein müssen. |
| `types` | `{ elite = 100 }` | Typen mit Gewicht. Ein höheres Gewicht wird öfter gewählt. |
| `locations` | leer | Die Orte: `vec3(x, y, z)` auf freiem Gelände, das ein Helikopter erreicht, oder eine Tabelle `{ coords = vec3(x, y, z), heading = 90.0, type = 'supply' }`. |

- `heading` ist die Himmelsrichtung, aus der der Helikopter kommt: `0` Norden, `90` Osten, `180` Süden, `270` Westen. `nil` = zufällig. Gib eine an, wo der Weg über Hügel oder hohe Gebäude führt.
- `type` wirft an diesem Ort immer diesen Typ ab. `nil` = nach Gewichtung gewählt.
- Setze z auf die Bodenhöhe oder etwas darüber, zum Beispiel deine eigene Position. Das Spiel stellt die Kiste auf den Boden.
- Ein Ort mit einem aktiven Drop im Umkreis von 100 m wird übersprungen, zwei Drops landen also nie am selben Ort.

So arbeitet der Timer:

1. Das Script wählt eine zufällige Zeit ein Intervall voraus. Der erste automatische Drop kommt ein Intervall nach dem Start der Ressource, nicht sofort.
2. Zu dieser Zeit prüft es `minPlayers` und ob ein Ort frei ist. Wenn ja, wählt es einen Typ nach Gewicht und einen zufälligen freien Ort, und der Helikopter startet.
3. Wenn nicht, oder wenn `maxActive` erreicht ist, versucht das Script es 5 Minuten später erneut. Ohne Orte in `locations` kommt nie ein Drop.
4. Mit `hours` wartet ein fälliger Drop außerhalb des Fensters auf das Fenster: Er kommt zu einer zufälligen Minute in dessen erster Stunde. `{ from = 22, to = 4 }` läuft über Mitternacht, von 22:00 bis 04:00 Uhr. `from` gleich `to` heißt jederzeit.
5. Die Zeit des nächsten Drops wird gespeichert, ein Server-Neustart beginnt das Intervall also nicht von vorn. Ist diese Zeit verstrichen, während der Server aus war, kommt der Drop 5 bis 15 Minuten nach dem Start.

### Befehle

```bash
/elitedrop [type] [x y z]
/clearelitedrops
```

`/elitedrop` bringt eine Kiste des Typs (Standard `elite`) per Helikopter an deine Position oder an die Koordinaten. In der Serverkonsole gibst du alles an: `elitedrop elite 1691.1 3271.6 41.0`. `/clearelitedrops` entfernt jeden Drop mit seiner Kiste, auch eine Kiste mit laufendem Hack. Beide funktionieren für Spieler mit dem Ace `command.elitedrop`, für di_core-Admins, wenn di_core läuft, und in der Serverkonsole.

```bash
add_ace group.admin command.elitedrop allow
```

Der Server lehnt einen Hack ab, solange die Kiste noch am Helikopter hängt. Drops funktionieren auch mit gesetzten `Config.Spots`: Ihre Kisten müssen dort nicht stehen.

### Exports und Events der Drops (Server)

```lua
local id, reason = exports.di_elite_crate:SpawnDrop({
    type = 'elite',              -- ein Typ aus Config.Drops.types, Standard 'elite'
    coords = vec3(x, y, z),      -- der Ort am Boden
    heading = nil,               -- Himmelsrichtung, aus der der Helikopter kommt, standardmäßig zufällig
})
exports.di_elite_crate:RemoveDrop(id)              -- true, wenn es den Drop gab
local drops = exports.di_elite_crate:GetDrops()    -- pro Drop: id, type, coords, heading, elapsedMs, landed, heli

AddEventHandler('di_elite_crate:dropSpawned', function(id, coords, type) end)  -- der Helikopter ist gestartet
AddEventHandler('di_elite_crate:dropLanded', function(id, coords) end)         -- die Kiste steht
AddEventHandler('di_elite_crate:dropRemoved', function(id) end)                -- der Drop ist weg
```

`SpawnDrop` gibt die Drop-ID zurück, oder `nil` und einen Grund: `'unknown_type'`, `'bad_coords'` oder `'max_active'`. Die Kiste eines Drops löst dieselben Events aus wie jede Kiste (`started`, `unlocked`, `opened`, `looted`), an den Koordinaten des Drops.

## Events und Exports (Server)

```lua
AddEventHandler('di_elite_crate:unlocked', function(coords, startedBy)
    -- Loot geben, Wachen spawnen, ... startedBy ist die Spieler-ID (nil beim Start per Export)
end)

AddEventHandler('di_elite_crate:opened', function(coords, source)
    -- eingebauter Loot als Panel: ein Spieler hat die Kiste geöffnet
end)

AddEventHandler('di_elite_crate:looted', function(coords, source, paid, empty)
    -- eingebauter Loot direkt ins Inventar: paid ist eine Liste aus { type, name oder account, amount }, empty ist true, wenn nichts mehr übrig ist
end)

AddEventHandler('di_elite_crate:started', function(coords, startedBy) end)
AddEventHandler('di_elite_crate:reset', function(coords) end)

exports.di_elite_crate:StartHack(coords)            -- einen Hack aus deinem eigenen Script starten
local state, secondsLeft = exports.di_elite_crate:GetState(coords)  -- 'locked' | 'hacking' | 'open'
exports.di_elite_crate:Reset(coords)                -- die Kiste wieder verschließen
local loot = exports.di_elite_crate:GetLoot(coords)  -- was beim eingebauten Loot übrig ist, oder nil
```

Zwei Koordinaten, die weniger als 0,5 m auseinanderliegen, gelten als dieselbe Kiste. Ohne `Config.Spots` zählt ein Start weniger als 2 m neben einer laufenden oder offenen Kiste als diese Kiste: Es startet kein zweiter Hack.

> [!WARNING]
> Der Server prüft, dass der Spieler nahe an den Koordinaten steht, die er schickt. Props aus der Map sieht er nicht. Wenn ein Cheater von einem gefälschten Hack profitieren könnte, trag deine Kisten in `Config.Spots` ein, oder prüfe in deinem Loot-Script, dass bei `coords` wirklich eine Kiste steht.

## Eingebaute Tests

Mit installiertem [di_core](../di_core/README.md) prüft `/ditest di_elite_crate` die Config, die Drop-Einstellungen, die Helikopter- und Prop-Modelle der Drops, die Exports und Events, die Loot-Tabelle, den Stash für das Panel sowie einen Hack, ein Plündern und das Panel an einer Kiste vor dir. Der Loot-Test zahlt 1 $ bar aus und nimmt ihn wieder weg. Ohne di_core läuft die Ressource genauso, nur ohne die Tests. Siehe [Eingebaute Tests](../di_core/ditest.md).
