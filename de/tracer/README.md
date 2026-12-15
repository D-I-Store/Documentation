---
order: 41
icon: i-lucide-zap
---

# Tracer

Tracer (`di_tracer`) zeichnet Leuchtspuren: Jede Kugel, die ein Spieler abfeuert, hinterlässt eine dünne Linie von der Mündung der Waffe bis dorthin, wo sie eingeschlagen ist, in einer Farbe, die der Spieler wählt. Die Linie blendet innerhalb einer halben Sekunde aus. Nur der Schütze sieht seine eigenen Tracer; nichts davon geht an andere Spieler. Jeder Spieler schaltet die Tracer in einem kleinen Menü ein oder aus und wählt dort die Farbe.

## Funktionen

- **Eine Linie pro Kugel:** von der Mündung bis zum Einschlag. Meldet das Spiel keinen Einschlag (ein Schuss in den Himmel), endet die Linie dort, wo das Zielen die erste Wand, das erste Fahrzeug, die erste Person oder den ersten Baum trifft, sonst weit draußen in Zielrichtung.
- **Nur der Schütze sieht sie:** alles wird auf dem eigenen Bildschirm gezeichnet. Andere Spieler sehen nichts davon.
- **Ausblenden:** jede Linie blendet in einer eingestellten Zeit von voll bis unsichtbar aus.
- **Automatikwaffen:** jede Kugel bekommt ihre eigene Linie, auch bei hoher Feuerrate. Eine Obergrenze für Linien auf dem Bildschirm verhindert, dass eine Minigun sie aufstapelt.
- **Auf jede Entfernung lesbar:** ein dünnes Band, zur Kamera gedreht, über einer Linie von einem Pixel. So bleibt eine Linie in der Ferne sichtbar und wird aus der Nähe nie dick.
- **Spieler-Einstellungen:** an oder aus und die Farbe aus einer Palette, in einem Menü im Native-UI-Look (`/tracer`). Gespeichert auf dem PC des Spielers, ohne Datenbank.
- **Nur Schusswaffen:** Nahkampfwaffen und Wurfwaffen zeichnen nie eine Linie. Ganze Waffengruppen und einzelne Waffen lassen sich ausschließen oder hinzufügen.
- **Zugriff:** offen für alle oder nur für bestimmte Jobs, Gangs, ein Ace oder die Admins.
- **Zuschauen:** ein Spectate-Tool schaltet die Tracer mit einem Export auf die Schüsse des beobachteten Spielers um und mit einem weiteren Aufruf zurück.
- Qbox, ESX und Standalone. Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md) und ox_lib
- Qbox, ESX oder Standalone

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_tracer`.
2. Starte sie nach ox_lib und di_core in deiner `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_tracer
```

3. Starte deinen Server neu. Es braucht keine Datenbank und keine Items.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Betritt deinen Server und nimm eine Waffe.
2. Schieß ein paar Mal auf eine Wand: eine gelbe Linie führt von der Mündung zu jedem Einschussloch und blendet aus.
3. Gib `/tracer` ein, um die Einstellungen zu öffnen. Schalte die Tracer aus und wieder an oder wähle mit den Pfeiltasten oder der Maus eine andere Farbe.
4. Womit neue Spieler starten, stellst du in `Config.Defaults` ein (siehe [Konfiguration](./configuration.md#spieler-einstellungen)).

## Das Menü

`/tracer` öffnet die Einstellungen links auf dem Bildschirm:

| Zeile | Was sie macht |
| --- | --- |
| **Tracer** | Schaltet die eigenen Tracer an oder aus. |
| **Farbe** | Die Farbe der Linien, mit einem Farbfeld. Die Pfeile blättern durch die Farben aus `Config.Colors`. |
| **Schließen** | Schließt das Menü. |

Die Pfeiltasten hoch und runter wechseln die Zeile, links und rechts ändern sie, Enter ändert sie ebenfalls, Esc oder Rücktaste schließen das Menü. Die Maus geht auch: ein Klick auf eine Zeile ändert sie, ein Klick auf einen Pfeil blättert die Farbe zurück oder vor. Jede Änderung gilt sofort und wird gespeichert.

## Seiten

- [Konfiguration](./configuration.md): Standardwerte für neue Spieler, die Farben, der Befehl, das Aussehen der Linien, die Waffen und wer Tracer nutzen darf.
- [Anpassung](./customization.md): die offenen Hooks, die Exports und wie ein Spectate-Tool die Tracer des beobachteten Spielers zeigt.
