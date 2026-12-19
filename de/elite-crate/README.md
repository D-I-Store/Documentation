---
order: 45
icon: i-lucide-laptop
---

# Elite Crate

Elite Crate (`di_elite_crate`) ist eine verschlossene Kiste mit einem Laptop darauf. Ein Spieler hackt den Laptop, und auf dem Bildschirm läuft ein grüner Countdown, für jeden Spieler gleich. Bei null zeigt der Bildschirm OPEN, und der Server löst ein Event für dein Loot-Script aus.

## Modell

| Modell | Größe | Dreiecke (hoch / mittel / niedrig / sehr niedrig) | Sichtbar bis |
| --- | --- | --- | --- |
| `di_elite_crate` | 1,05 x 1,01 x 1,25 m | 2385 / 949 / 371 / 219 | 25 / 60 / 120 / 250 m |

- Die Texturen stecken im Modell: ein Satz für die Kiste und einer für den Laptop, jeweils Diffuse 2048, Normal und Specular 1024.
- Der Laptop-Bildschirm ist die Textur `script_rt_di_elite_crate_screen`. GTA verbindet eine Textur nur dann mit einem benannten Render Target, wenn ihr Name mit `script_rt_` beginnt. Das Script zeichnet auf das Render Target `di_elite_crate_screen`. Der Bildschirm hat 1024 x 512 Pixel.

## Voraussetzungen

Keine. Die Ressource läuft eigenständig. [ox_target](https://overextended.dev/ox_target) wird genutzt, wenn es läuft, sonst ein E-Hinweis. Läuft [di_core](../di_core/README.md), erscheinen der E-Hinweis und die Meldungen in der Oberfläche deines Servers (im Progress-&-Prompt-Look von [di_interact](../interact/README.md), in ox_lib oder dem, was du in di_core eingestellt hast), sonst in GTAs eigenem Hilfetext und Feed.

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
- Nach `Config.OpenTime` (5 Minuten) kann die Kiste wieder gehackt werden. Mit `0` bleibt sie bis zu einem Neustart offen.
- Der Bildschirm zeigt die Kiste, die dir am nächsten ist. GTA hat ein Render Target pro Name, deshalb zeigen zwei Kisten nebeneinander dasselbe Bild.

## Konfiguration

Alles steht in der `config.lua`.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Duration` | `15 * 60` | Sekunden, die der Hack dauert. |
| `Config.OpenTime` | `5 * 60` | Sekunden, die die Kiste OPEN zeigt, bevor sie wieder gehackt werden kann. `0` lässt sie bis zu einem Neustart offen. |
| `Config.InteractDistance` | `2.0` | Meter von der Kiste, ab denen der Hack startet. |
| `Config.DrawDistance` | `20.0` | Der Bildschirm wird gezeichnet, solange du so nah an einer Kiste bist. |
| `Config.Interaction` | `'auto'` | `'auto'`: ox_target, wenn es läuft, sonst der E-Hinweis. `'target'` oder `'key'` erzwingen eines davon. |
| `Config.Beep` | | Der Piepton, während ein Hack läuft: `interval` (3 Sekunden), `distance` (25 m) und der GTA-Sound als `name` und `set`. `false` schaltet ihn ab. |
| `Config.HackScreen` | `true` | Der animierte Bildschirm mit Schloss und Terminal. `false` zeigt nur die einfache Zeit. |
| `Config.Screen` | | Das Aussehen des Bildschirms: die Farben `background`, `green` und `dim` (drei Zahlen von 0 bis 255), und für die einfache Zeit `font` sowie Größe und Zeilenbeginn der Zeit (`timerScale`, `timerY`) und des Labels darunter (`labelScale`, `labelY`). Ein Zeilenbeginn ist `0` oben am Bildschirm und `1` unten. |
| `Config.Text` | | Die Überschrift der Meldungen (`title`, mit di_core), der Hinweis, das Target-Label, die Meldungen und die drei Bildschirm-Labels `LOCKED`, `HACKING` und `OPEN`. Ein langes Label wird kleiner geschrieben, damit es auf dem Bildschirm bleibt. `started` bekommt die Minuten als `%d` (aufgerundet, mindestens 1). |
| `Config.TestCommand` | `true` | `/elitecrate` spawnt eine Kiste vor dir. Auf einem Live-Server auf `false` setzen. |

Lass `Config.Model` und `Config.RenderTarget`, wie sie sind: Sie benennen das Modell und seinen Bildschirm.

## Events und Exports (Server)

```lua
AddEventHandler('di_elite_crate:unlocked', function(coords, startedBy)
    -- Loot geben, Wachen spawnen, ... startedBy ist die Spieler-ID (nil beim Start per Export)
end)

AddEventHandler('di_elite_crate:started', function(coords, startedBy) end)
AddEventHandler('di_elite_crate:reset', function(coords) end)

exports.di_elite_crate:StartHack(coords)            -- einen Hack aus deinem eigenen Script starten
local state, secondsLeft = exports.di_elite_crate:GetState(coords)  -- 'locked' | 'hacking' | 'open'
exports.di_elite_crate:Reset(coords)                -- die Kiste wieder verschließen
```

Zwei Koordinaten, die weniger als 0,5 m auseinanderliegen, gelten als dieselbe Kiste.

> [!WARNING]
> Der Server prüft, dass der Spieler nahe an den Koordinaten steht, die er schickt. Props aus der Map sieht er nicht. Wenn ein Cheater von einem gefälschten Hack profitieren könnte, prüfe in deinem Loot-Script, dass bei `coords` wirklich eine Kiste steht.

## Eingebaute Tests

Mit installiertem [di_core](../di_core/README.md) prüft `/ditest di_elite_crate` die Config, die Exports und Events und einen Hack an einer Kiste vor dir. Ohne di_core läuft die Ressource genauso, nur ohne die Tests. Siehe [Eingebaute Tests](../di_core/ditest.md).
