---
order: 45
icon: i-lucide-laptop
---

# Elite Crate

Elite Crate (`di_elite_crate`) ist eine verschlossene Kiste mit einem Laptop darauf. Ein Spieler hackt den Laptop, und auf dem Bildschirm läuft ein grüner Countdown, für jeden Spieler gleich. Bei null zeigt der Bildschirm OPEN. Dann plündern Spieler die Kiste aus deiner Loot-Tabelle (eingebaut, über di_core), oder der Server löst ein Event für dein eigenes Loot-Script aus.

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
4. Test: `/elitecrate` spawnt eine Kiste vor dir. Der Befehl braucht das Ace `command.elitecrate`. Auf einem Live-Server schaltest du ihn mit `Config.TestCommand = false` ab.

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
| `Config.Text` | | Die Überschrift der Meldungen (`title`, mit di_core), die Hinweise, die Target-Labels, die Meldungen und die drei Bildschirm-Labels `LOCKED`, `HACKING` und `OPEN`. Ein langes Label wird kleiner geschrieben, damit es auf dem Bildschirm bleibt. `started` bekommt die Minuten als `%d` (aufgerundet, mindestens 1), `looted` und `partial` bekommen als `%s`, was der Spieler erhalten hat, `money` einen Betrag als `%d`. `notHere` ist die Meldung an einer Kiste, die nicht in `Config.Spots` steht, `wait` die während `Config.StartCooldown`, mit den Sekunden als `%d`. |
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

Mit installiertem [di_core](../di_core/README.md) prüft `/ditest di_elite_crate` die Config, die Exports und Events, die Loot-Tabelle, den Stash für das Panel sowie einen Hack, ein Plündern und das Panel an einer Kiste vor dir. Der Loot-Test zahlt 1 $ bar aus und nimmt ihn wieder weg. Ohne di_core läuft die Ressource genauso, nur ohne die Tests. Siehe [Eingebaute Tests](../di_core/ditest.md).
