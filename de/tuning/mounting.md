---
order: 4
---

# Einbau von Hand

Mit `Config.Realistic.enabled = true` (dem Standard) bezahlt ein Kauf die Teile nur. Der Bildschirm schließt sich, der Motor geht aus, und die Teile warten darauf, am Fahrzeug eingebaut zu werden.

## So läuft es ab

1. Die Mechanikerin oder der Mechaniker steigt aus. An jeder Stelle mit offener Arbeit erscheint eine Markierung.
2. In der Nähe einer Markierung nennt der Hinweis das Teil: `[E] Einbauen: Spoiler`.
3. Ein Druck auf die Taste dreht die Figur zum Fahrzeug, öffnet Motorhaube, Kofferraum oder Tür, wo das Teil dahinter sitzt, und startet einen Fortschrittsbalken mit einer Animation.
4. Der Server bestätigt den Schritt. Mit dem letzten Schritt eines Teils kommt das Teil ans Fahrzeug und wird in deine Fahrzeugtabelle geschrieben.
5. Ist kein Teil mehr offen, ist die Arbeit fertig und das Fahrzeug wieder frei.

Das Fahrzeug steht still, solange daran gearbeitet wird, und keine Werkstatt öffnet ihren Bildschirm dafür.

## Wo ein Teil eingebaut wird

Der `spot` einer Zeile in `parts.lua` legt die Stelle fest:

| Spot | Wo gearbeitet wird | Schritte |
|------|--------------------|----------|
| `'front'` | Vor dem Fahrzeug. | 1 |
| `'rear'` | Hinter dem Fahrzeug. | 1 |
| `'side'`, `'side_left'` | An der linken Seite. | 1 |
| `'side_right'` | An der rechten Seite. | 1 |
| `'engine'` | Am Motor, mit offener Haube. Bei einem Fahrzeug mit Heckmotor dahinter. | 1 |
| `'trunk'` | Am Heck, mit offenem Kofferraum. | 1 |
| `'interior'` | An der Fahrertür, mit offener Tür. | 1 |
| `'wheels'` | An jedem Rad. | 4, bei einem Motorrad 2 (neue Felgen: 8 und 4) |
| `'paint'` | An der linken und an der rechten Seite. | 2 |

Felgen, Bremsen, Fahrwerk, Hydraulik, die Felgenfarbe und der Reifenqualm kommen mit dem Spot `'wheels'`: Es geht von Rad zu Rad.

## Neue Felgen

Neue Felgen werden wie in einer echten Werkstatt gewechselt:

1. Zuerst kommt jedes alte Rad ab: `[E] Altes Rad abnehmen (1/4)`. Das Rad ist weg vom Fahrzeug und liegt daneben auf dem Boden.
2. Erst wenn alle ab sind, erscheinen die Markierungen für die neuen Räder: `[E] Einbauen: Felgen (1/4)`. Die neuen Felgen zeigen sich mit dem ersten.
3. Wird die Arbeit vor dem letzten Rad abgebrochen, sind die alten Felgen wieder dran.

Die abgenommenen Räder und die Räder auf dem Boden sieht nur der Mechaniker. Die neuen Felgen sehen alle. `swapWheels.enabled = false` baut neue Felgen mit einem Schritt pro Rad ein.

## Optionen

`Config.Realistic`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `enabled` | `true` | `false` bringt die Teile in dem Moment ans Fahrzeug, in dem sie bezahlt sind. |
| `key`, `keyLabel` | `38`, `'E'` | Die Einbau-Taste und ihr Name im Hinweis. |
| `range` | `1.3` | Meter um eine Markierung, in denen der Hinweis erscheint. |
| `duration` | `{ default = 6000, wheels = 4500, paint = 8000, engine = 7000 }` | Wie lange ein Schritt dauert, in ms, pro Spot. `default` gilt für jeden Spot, der nicht genannt ist. |
| `canCancel` | `true` | Ein Schritt kann abgebrochen werden. Er wird dann neu gemacht. |
| `marker` | `true` | Die Markierungen am Fahrzeug. `false` lässt nur den Hinweis. |
| `leaveDistance` | `40.0` | Meter. Weiter weg vom Fahrzeug endet die Arbeit. |
| `timeout` | `20` | Minuten. Danach endet die Arbeit. |
| `cancelCommand` | `'canceltuning'` | Der Befehl, der die Arbeit abbricht. |
| `tool` | `false` | Ein Item, das für jeden Schritt gebraucht wird, zum Beispiel `'toolbox'`. Es wird nicht verbraucht. |
| `swapWheels` | `{ enabled = true, prop = 'prop_wheel_tyre' }` | Neue Felgen: zuerst jedes alte Rad ab, dann die neuen dran (siehe oben). `prop` ist das alte Rad auf dem Boden, `false` lässt den Boden leer. `enabled = false`: ein Schritt pro Rad. |
| `animations` | siehe `config.lua` | Was an einem Spot getan wird: eine Animation (`{ dict, clip, flag }`) oder ein Szenario (`{ scenario = '...' }`), auf Wunsch mit einem Prop in der Hand. `fallback` läuft stattdessen, wenn der Game-Build des Servers die Animation nicht hat. Der Lack wird mit einer Dose gesprüht (ab Game-Build 2802); auf einem älteren Build schüttelt der Fallback nur die Dose. |

## Geld zurück

Teile, die bezahlt und nicht eingebaut wurden, werden auf das Konto erstattet, von dem sie bezahlt wurden, wenn:

- die Arbeit mit `/canceltuning` abgebrochen wird,
- die Zeit um ist oder die Entfernung zum Fahrzeug zu groß wird,
- das Fahrzeug weg ist,
- die Resource stoppt.

Teile, die schon eingebaut sind, bleiben am Fahrzeug und bleiben bezahlt.

Verlässt jemand mitten in der Arbeit den Server, werden die offenen Teile eines Fahrzeugs aus deiner Qbox- oder ESX-Tabelle hineingeschrieben, sie sind also dran, wenn es das nächste Mal ausgeparkt wird. Steht das Fahrzeug noch da, bekommt es sie sofort. Bei jedem anderen Fahrzeug nennt die Server-Konsole den Betrag, der noch offen ist, und `Open.Log` bekommt die Aktion `'owed'`.

## Dein eigenes Minispiel

Ein Schritt ist der Hook `OpenClient.Progress(options, part, vehicle)` in `client/open.lua`. Er gibt `true` zurück, wenn der Schritt zu Ende gelaufen ist. Setze dort dein eigenes Minispiel oder einen Skill-Check ein. Der Server zählt einen Schritt erst, wenn ein Anteil seiner Zeit vergangen ist (`Config.Security.stepSlack`). Stelle die `duration` eines Spots also auf das ein, was dein Minispiel mindestens dauert.
