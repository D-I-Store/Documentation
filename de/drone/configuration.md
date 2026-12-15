---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource verschlüsselt ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_drone`).

## Allgemein

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` nimmt die Sprache von di_core, sonst `'en'` / `'de'`. |

## Das Item

Das Benutzen des Items startet die Drohne. Das Item muss im Inventar bleiben, bis die Drohne in der Luft ist.

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Item.name` | `'drone'` | Der Name des Items. `false`: kein Item (dann `Config.Command` oder den Export `Launch` nutzen). |
| `Config.Item.register` | `true` | di_core legt das Item in deinem Inventar an, wo es kann (di_inventory, die ESX-Tabelle `items`), und gibt für die anderen (ox_inventory, qs-inventory) einen fertigen Eintrag aus. `false`: du legst es selbst an. |
| `Config.Item.label` | `nil` | Der Name des Items im Inventar. `nil` nimmt den Text der Locale (`item_label`: "Drone" / "Drohne"). |
| `Config.Item.description` | `nil` | Die Beschreibung des Items. `nil` nimmt den Text der Locale (`item_description`). |
| `Config.Item.weight` | `2000` | Das Gewicht in Gramm. |
| `Config.Item.consume` | `false` | `true`: ein Flug pro Item, das Item geht weg, sobald die Drohne in der Luft ist. `false`: die Drohne ist wiederverwendbar, der Spieler behält das Item. |
| `Config.Item.lostWhenShotDown` | `true` | Mit `consume = false`: eine abgeschossene Drohne nimmt das Item mit. |

Ein Start, bei dem die Drohne nie in die Luft kommt (das Modell lädt nicht, der Pilot stirbt dabei), behält das Item immer.

Während eine behaltene Drohne fliegt, prüft der Server jede Sekunde, ob der Pilot das Item noch hat. Wer es in der Zeit weitergibt, dessen Drohne wird zurückgeholt.

## Befehl

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Command` | `false` | Ein Befehl, der ohne Item startet, zum Beispiel `'drone'`. `false`: kein Befehl. |

> [!WARNING]
> `Config.Access` gilt auch für den Befehl. Mit `Config.Access.enabled = false` könnte jeder mit dem Befehl fliegen. Beschränke ihn auf einen Job, ein Ace oder die Admins.

## Zugriff

Mit `enabled = false` darf jeder mit dem Item fliegen. Mit `enabled = true` braucht ein Spieler eine der Regeln; lass weg, was du nicht nutzt. Der Server prüft sie vor jedem Start.

| Option | Beispiel | Was sie tut |
| --- | --- | --- |
| `Config.Access.enabled` | `false` | Schaltet die Regeln ein. |
| `Config.Access.jobs` | `{ police = 2 }` | `'police'`, `{ 'police', 'sheriff' }` oder Jobname = Mindestrang. |
| `Config.Access.gangs` | `'ballas'` | Das Gleiche für Gangs (Qbox; ESX hat keine Gangs). |
| `Config.Access.ace` | `'drone.fly'` | Ein Ace, zum Beispiel `add_ace group.police drone.fly allow`. |
| `Config.Access.admins` | `false` | `true`: jeder, den di_core als Admin zählt. |

Beispiel: nur Polizei ab Rang 2 darf fliegen.

```lua
Config.Access = {
    enabled = true,
    jobs = { police = 2 },
}
```

## Wartezeit

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Cooldown` | `0` | Sekunden nach einem Flug, bevor derselbe Spieler wieder starten kann, wie das Laden des Akkus. |
| `Config.FailedLaunchCooldown` | `30` | Sekunden Wartezeit nach einem Start, bei dem die Drohne nie in die Luft kam. |

## Die Drohne

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Model` | `'reh_prop_reh_drone_02a'` | Das Prop, das alle sehen. Es braucht Game Build 2699 oder neuer; auf einem älteren Build zum Beispiel `'ch_prop_casino_drone_02a'` nehmen. |
| `Config.Drone.flightTime` | `150` | Sekunden, die ein Akku hält. Danach landet die Drohne von selbst. |
| `Config.Drone.maxDistance` | `120.0` | Meter, die die Drohne sich vom Startpunkt entfernen darf, in jede Richtung. Ab 85 % davon warnt die Anzeige vor schwachem Signal. |
| `Config.Drone.maxHits` | `5` | Treffer, die sie aushält; der letzte holt sie runter. `0`: sie kann nicht abgeschossen werden. |
| `Config.Drone.spawnHeight` | `2.0` | Meter über dem Piloten, wo sie startet (weniger unter einer niedrigen Decke). |
| `Config.Drone.radius` | `0.6` | Ihr Körper für Kollisionen: so weit vor Wänden hält sie an und gleitet an ihnen entlang. |

## Flug

Geschwindigkeiten in Metern pro Sekunde.

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Flight.speed` | `14.0` | Reisegeschwindigkeit. |
| `Config.Flight.boostMultiplier` | `2.2` | Faktor mit gedrückter Shift-Taste. |
| `Config.Flight.verticalSpeed` | `7.0` | Steigen und Sinken. |
| `Config.Flight.accel` | `4.0` | Wie schnell sie die Geschwindigkeit erreicht, die die Tasten verlangen. |
| `Config.Flight.brake` | `6.0` | Wie stark sie ohne Tasten bremst. |
| `Config.Flight.tilt` | `18.0` | Grad, um die Nase und Flügel bei voller Fahrt in die Bewegung kippen. |
| `Config.Flight.tiltRate` | `6.0` | Wie schnell sich die Neigung einpendelt. |
| `Config.Flight.bobHeight` | `0.06` | Meter, die sie beim Schweben wippt. |
| `Config.Flight.bobTime` | `2200` | Millisekunden für ein Wippen. |
| `Config.Flight.bobFadeSpeed` | `2.0` | Ab dieser Geschwindigkeit wippt sie nicht mehr. |
| `Config.Flight.minClearance` | `1.2` | Näher als das sinkt sie nie an den Boden. |

## Kamera

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Camera.distance` | `3.5` | Die Verfolgeransicht sitzt so weit hinter der Drohne ... |
| `Config.Camera.height` | `0.9` | ... und so weit über ihr. |
| `Config.Camera.follow` | `12.0` | Wie schnell die Verfolgeransicht folgt (höher: enger). |
| `Config.Camera.wallPull` | `0.2` | Hinter einer Wand sitzt die Verfolgeransicht diesen Anteil des Wegs zurück zur Drohne. |
| `Config.Camera.gimbalDrop` | `0.35` | So weit unter der Drohne hängt die Gimbal-Ansicht. |
| `Config.Camera.easeTime` | `500` | Millisekunden, die die Sicht vom Spieler weg und zurück braucht. |
| `Config.Camera.sensitivity` | `8.0` | Mausempfindlichkeit. Beim Zoomen wird sie mit der Sicht langsamer. |
| `Config.Camera.pitchMin` / `pitchMax` | `-70.0` / `35.0` | Wie weit die Kamera nach unten und oben kippt. |
| `Config.Camera.fov` | `60.0` | Sichtfeld beim Start. |
| `Config.Camera.fovMin` / `fovMax` | `20.0` / `70.0` | Ganz hinein- und ganz herausgezoomt. |
| `Config.Camera.fovStep` | `5.0` | Ein Schritt des Mausrads. |
| `Config.Camera.timecycle` | `'heliGunCam'` | Der Bildfilter während des Flugs, in der normalen Sicht. `false`: keiner. |

## Sicht

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Vision` | `{ 'normal', 'night', 'thermal' }` | Die Modi der Kamera, in der Reihenfolge, in der die Sicht-Taste (H) sie durchschaltet. Der erste ist die Sicht beim Start. |

| Modus | Was der Pilot sieht |
| --- | --- |
| `'normal'` | Die normale Sicht, mit dem Filter aus `Config.Camera.timecycle`. |
| `'night'` | Nachtsicht: Das Dunkel wird hell und grün. |
| `'thermal'` | Wärmebild: Menschen, Tiere und laufende Motoren leuchten weiß, wie im Polizeihubschrauber des Spiels. |

Lass einen Modus weg, um ihn zu streichen, zum Beispiel `{ 'normal', 'night' }` für eine Drohne ohne Wärmebild. Mit nur `{ 'normal' }` gibt es keine Sicht-Taste, und die Anzeige zeigt weder die Sicht-Zeile noch die Taste.

## Der Pilot

Der Pilot bleibt am Startpunkt stehen, eingefroren und angreifbar. Dabei hält er ein Tablet, damit alle sehen, wer fliegt.

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Pilot.animation` | `{ dict = 'amb@world_human_tourist_map@male@base', name = 'base' }` | Die Animation des Piloten. `false`: der Pilot steht nur still (und hält kein Tablet). |
| `Config.Pilot.prop.model` | `'prop_cs_tablet'` | Das Prop in der Hand des Piloten. |
| `Config.Pilot.prop.bone` | `28422` | Der Knochen, an dem es sitzt (die rechte Hand). |
| `Config.Pilot.prop.offset` / `rotation` | `vector3(0.0, -0.03, 0.0)` / `vector3(20.0, -90.0, 0.0)` | Wo es in der Hand sitzt. |

## Absturz

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Crash.fallTime` | `3000` | Millisekunden, die eine abgeschossene Drohne fällt, bevor sie weggeräumt wird. |
| `Config.Crash.fallSpeed` | `4.0` | Mindestens so schnell fällt sie (Meter pro Sekunde). |

## Anzeige

Die Anzeige des Piloten am linken Rand und die Tastenzeile unten, im Text des Spiels. Positionen sind Anteile des Bildschirms (0 = links oder oben, 1 = rechts oder unten).

| Option | Standard | Was sie tut |
| --- | --- | --- |
| `Config.Hud.enabled` | `true` | `false`: keine Anzeige. |
| `Config.Hud.font` / `scale` | `4` / `0.32` | Die Schrift des Spiels und die Textgröße. |
| `Config.Hud.x` | `0.018` | Der linke Rand der Anzeige. |
| `Config.Hud.title`, `battery`, `altitude`, `distance`, `hull` | `0.62` bis `0.75` | Die Höhe jeder Zeile. |
| `Config.Hud.vision` | `0.78` | Die Höhe der Sicht-Zeile. `false`: keine Sicht-Zeile. |
| `Config.Hud.controls` | `0.93` | Die Höhe der Tastenzeile. `false`: keine Tastenzeile. |
| `Config.Hud.controlsScale` | `0.34` | Ihre Textgröße. |
| `Config.Hud.lowBattery` | `20` | Prozent: ab hier warnt die Akku-Zeile. |
| `Config.Hud.weakSignal` | `0.85` | Anteil von `maxDistance`: ab hier warnt die Reichweiten-Zeile. |

## Steuerung

GTA-Control-IDs, siehe die [FiveM-Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). Alle anderen Controls des Spiels ruhen während des Flugs, damit Escape landet, statt das Pausemenü zu öffnen.

| Option | Standard | Taste |
| --- | --- | --- |
| `forward` / `back` | `32` / `33` | W / S |
| `left` / `right` | `34` / `35` | A / D |
| `ascend` / `descend` | `22` / `36` | Leertaste / Strg |
| `boost` | `21` | Shift |
| `lookX` / `lookY` | `1` / `2` | Maus |
| `zoomIn` / `zoomOut` | `241` / `242` | Mausrad |
| `camera` | `0` | V |
| `vision` | `74` | H: normale Sicht, Nachtsicht oder Wärmebild (`Config.Vision`) |
| `land` | `{ 194, 200 }` | Rücktaste, Escape |
| `pause` | `{ 199, 200 }` | Die Tasten des Pausemenüs, während des Flugs gesperrt |
| `keep` | `{ 249 }` | Controls, die während des Flugs an bleiben: N (Push-to-Talk) |

> [!TIP]
> Wenn du eine Taste änderst, ändere auch die Tastenzeile in `locales/en.lua` und `locales/de.lua` (`hud_controls` und für die Sicht-Taste `hud_controls_vision`).
