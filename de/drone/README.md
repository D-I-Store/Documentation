---
order: 42
icon: i-lucide-drone
---

# Drohne

Drohne (`di_drone`) gibt deinen Spielern eine kleine Aufklärungsdrohne. Ein Spieler benutzt das Drohnen-Item (oder einen Befehl), die Drohne steigt über seinem Kopf auf, und er fliegt sie mit Maus und Tasten, während seine Figur mit einem Tablet in der Hand stehen bleibt. Alle sehen die Drohne am Himmel und können sie abschießen. Der Flug endet, wenn der Akku leer ist, der Pilot landet, stirbt oder in ein Fahrzeug steigt, oder die Drohne abgeschossen wird.

## Funktionen

- **Weicher Flug:** die Maus schaut sich um, W/S fliegen vor und zurück in Blickrichtung, A/D zur Seite, Leertaste steigt, Strg sinkt, Shift fliegt schneller. Die Drohne beschleunigt sanft, bremst ohne Tasten bis zum Stillstand, neigt Nase und Flügel in die Bewegung und wippt leicht, während sie schwebt.
- **Zwei Kameras:** eine Verfolgeransicht hinter der Drohne, die ihr sanft folgt und vor Wänden bleibt, und eine Gimbal-Ansicht unter der Drohne (V wechselt). Das Mausrad zoomt.
- **Nacht- und Wärmesicht:** H schaltet die Kamera von der normalen Ansicht auf Nachtsicht, bei der das Dunkel hell und grün wird, und auf Wärmebild, bei dem Menschen, Tiere und laufende Motoren weiß leuchten. Jeder Modus lässt sich weglassen.
- **Wände und Boden:** die Drohne hält vor Wänden, Fahrzeugen, Personen und Objekten an und gleitet an ihnen entlang. Sie sinkt nie in den Boden und fliegt nicht durch Gebäude.
- **Reichweite und Akku:** sie kann eine Kugel um den Startpunkt nicht verlassen (Standard 120 m), und ein Akku hält standardmäßig 2:30 Minuten. Die Anzeige warnt bei schwachem Signal und leerem Akku.
- **Für alle sichtbar:** die Drohne ist ein vernetztes Prop. Jeder Spieler sieht sie fliegen und kann sie abschießen (Standard 5 Treffer). Eine abgeschossene Drohne fällt vom Himmel.
- **Ein Pilot in Gefahr:** der Pilot bleibt am Startpunkt stehen, eingefroren und angreifbar, mit einem Tablet in den Händen, damit andere sehen, wer fliegt.
- **Item oder Befehl:** Start mit einem Item, das di_core in deinem Inventar anlegt, oder mit einem Befehl. Das Item kann bleiben (eine wiederverwendbare Drohne), beim Abschuss verloren gehen oder bei jedem Flug verbraucht werden.
- **Zugriff:** offen für alle oder nur für bestimmte Jobs (mit Mindestrang), Gangs, ein Ace oder die Admins.
- **Anzeige:** Akku, Höhe, Reichweite, Hülle, der Sichtmodus und die Tasten auf dem Bildschirm des Piloten, im Text des Spiels.
- **Sicher gebaut:** der Server erlaubt jeden Start, prüft die Drohne, die das Spiel des Piloten meldet, beendet Flüge von Piloten, die gestorben sind, in ein Fahrzeug gestiegen sind oder die Drohne weitergegeben haben, und räumt jede Drohne weg, die ein Pilot zurücklässt.
- Qbox, ESX und Standalone. Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md) und ox_lib
- Qbox, ESX oder Standalone
- OneSync
- Game Build 2699 oder neuer für das Standard-Drohnenmodell (`sv_enforceGameBuild 2699` oder höher). Auf einem älteren Build wählst du in `Config.Model` ein anderes Modell.

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_drone`.
2. Starte sie nach ox_lib und di_core in deiner `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_drone
```

3. Starte deinen Server neu. di_core legt das Item `drone` in di_inventory und in der ESX-Tabelle `items` selbst an. Für ox_inventory, qs-inventory und andere gibt es einen fertigen Eintrag in der Serverkonsole aus: füge ihn in deine Item-Liste ein und starte neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Gib dir das Item, zum Beispiel mit ox_inventory: `/giveitem me drone 1`.
2. Benutze die Drohne aus deinem Inventar. Die Drohne steigt über deinem Kopf auf, und die Sicht wechselt hinter sie.
3. Flieg mit Maus und WASD herum, steig mit der Leertaste, sink mit Strg, wechsle die Kamera mit V und die Sicht mit H.
4. Drück die Rücktaste (oder Escape), um zu landen. Die Kamera geht zurück zu deiner Figur.

## Steuerung

| Taste | Was sie tut |
| --- | --- |
| Maus | Umsehen |
| W / S | Vor / zurück in Blickrichtung |
| A / D | Nach links / rechts |
| Leertaste / Strg | Steigen / sinken |
| Shift | Schneller fliegen |
| Mausrad | Zoomen |
| V | Verfolger- oder Gimbal-Ansicht |
| H | Normale Sicht, Nachtsicht oder Wärmebild |
| Rücktaste / Escape | Landen |
| N | Push-to-Talk funktioniert weiter |

Alle anderen Tasten des Spiels ruhen, während die Drohne fliegt. Die Tasten lassen sich in `Config.Controls` ändern (siehe [Konfiguration](./configuration.md#steuerung)).

## Wie ein Flug endet

| Was passiert | Ergebnis |
| --- | --- |
| Der Pilot landet | Die Drohne verschwindet, die Kamera geht zurück zum Piloten. |
| Der Akku ist leer | Die Drohne landet von selbst, und der Pilot bekommt eine Meldung. |
| Die Drohne wird abgeschossen | Sie fällt vom Himmel und wird nach ein paar Sekunden weggeräumt. Mit `Config.Item.lostWhenShotDown` ist auch das Item weg. |
| Der Pilot stirbt oder liegt am Boden | Die Drohne landet sofort. |
| Der Pilot steigt in ein Fahrzeug oder hat das Drohnen-Item nicht mehr | Der Server holt die Drohne zurück. |
| Der Pilot verlässt den Server oder loggt sich aus | Die Drohne wird sofort weggeräumt. |

## Seiten

- [Konfiguration](./configuration.md): das Item, wer fliegen darf, Akku, Reichweite und Treffer, der Flug, die Kamera, das Tablet, die Anzeige und die Steuerung.
- [Anpassung](./customization.md): die offenen Hooks und die Exports.
