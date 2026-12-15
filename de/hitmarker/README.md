---
order: 40
icon: i-lucide-crosshair
---

# Hitmarker

Hitmarker (`di_hitmarker`) zeigt jeden Treffer, den ein Spieler landet: über dem Getroffenen erscheint eine Schadenszahl, steigt auf und verblasst, in einer Farbe für Leben, Rüstung oder einen Kopftreffer, und ein kurzer Sound spielt. Wer die Rüstung des Getroffenen bricht, hört einen eigenen Sound dafür. Jeder Spieler stellt es in einem Menü (`/hitmarker`) so ein, wie er es mag: Zahlen und Sounds an oder aus, die Sound-Effekte, die Schriftart und die Farben. Die Einstellungen werden auf dem PC des Spielers gespeichert.

## Funktionen

- **Schadenszahlen:** ganze Zahlen in 3D über dem Kopf des Getroffenen. Jede erscheint größer, schrumpft auf ihre Größe, driftet ein wenig zu einer zufälligen Seite, steigt auf und verblasst. Bis zu 12 gleichzeitig; eine neue ersetzt die älteste.
- **Farben:** eine für einen Treffer aufs Leben, eine für einen Treffer auf jemanden, der noch Rüstung trägt, eine für einen Kopftreffer.
- **Sounds:** ein Treffer-Sound, ein eigener Kopftreffer-Sound und ein Sound für den Treffer, der die Rüstung bricht. Drei Sound-Effekte sind dabei; eigene lassen sich hinzufügen.
- **Richtige Zahlen bei jedem Ziel:** von einem Ped, das ein anderer Client besitzt (jeder andere Spieler, viele NPCs), sieht der Schütze nur die synchronisierte Gesundheit. Dort kommen mehrere Treffer als einer an und ein Kill als die ganze Lebensleiste. Der Server liest, was jeder Treffer wirklich angerichtet hat, und sagt es dem Schützen, damit die Zahl stimmt. Ein Treffer, den dein Anticheat abgebrochen hat, wird nie bestätigt.
- **Einstellungsmenü:** im Native-UI-Look. Schalter, die Sound-Effekte mit Vorschau, die Schriftart und die Farben aus einer Palette, die du festlegst, ein Test, der alle drei Trefferarten zeigt, und ein Zurücksetzen.
- **Ziele:** andere Spieler und, wenn du willst, andere Peds (NPCs und Tiere).
- **Für andere Skripte:** den Hitmarker für einen Spieler ausschalten (ein Minispiel, eine Zwischensequenz), die Einstellungen lesen und ändern, eigene Zahlen anzeigen.
- Standalone, Qbox oder ESX über di_core. Keine Datenbank. Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md) und ox_lib
- Qbox, ESX oder Standalone
- OneSync für die Bestätigung durch den Server bei Treffern auf Peds, die andere Clients besitzen

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_hitmarker`.
2. Starte sie nach ox_lib und di_core in deiner `server.cfg`. Wenn du einen Anticheat nutzt, der Treffer abbricht, starte di_hitmarker nach ihm:

```bash
ensure ox_lib
ensure di_core
ensure di_hitmarker
```

3. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Schieß auf einen NPC oder einen Freund: über ihm steigt eine Zahl auf, und der Treffer-Sound spielt.
2. Gib `/hitmarker` ein, um das Menü zu öffnen. Die Pfeiltasten hoch und runter wählen eine Zeile, links und rechts ändern ihren Wert, Enter schaltet oder wählt sie, Esc oder Rücktaste schließen das Menü. Die Maus geht auch.
3. Wähle **Test anzeigen**, um vor dir einen Treffer aufs Leben, einen, der die Rüstung bricht, und einen Kopftreffer zu sehen, mit deiner aktuellen Schriftart, deinen Farben und Sounds.

## Wann ein Treffer zählt

Der Client hört auf das Schadensereignis des Spiels. Ein Treffer zählt, wenn der eigene Ped des Spielers ihn einem anderen Ped zugefügt hat, der bis zu diesem Treffer lebte, und die Config diese Art Ziel zählen lässt (Spieler, andere Peds). Ein Rammen mit dem Auto, ein Treffer auf den eigenen Ped, ein Auto oder eine Leiche zählen nicht.

- **Ein Ped, das der eigene Client des Spielers besitzt** (die meisten NPCs in seiner Nähe): die Zahl erscheint sofort, mit dem Schaden, den das Spiel gelesen hat.
- **Ein Ped, das ein anderer Client besitzt** (jeder andere Spieler, NPCs in der Nähe anderer Spieler): der Sound spielt sofort, die Zahl wartet auf den Server. Der Server liest den Schaden aus dem Treffer des Schützen und schickt ihn dem Schützen. Kommt innerhalb von `Config.Confirm.timeout` keine Antwort, zeigt die Zahl, was das Spiel des Schützen gesehen hat.
- **Rüstungsbruch:** der Client merkt sich die Rüstung, die jeder Treffer übrig gelassen hat. Der Treffer, der sie auf null bringt, spielt den Bruch-Sound.

## Seiten

- [Konfiguration](./configuration.md): Ziele, die Zahlen, die Bestätigung durch den Server, Sounds, Schriftarten, Farben und die Einstellungen eines neuen Spielers.
- [Anpassung](./customization.md): die offenen Hooks, die Exports, das Menü und eigene Sounds.
