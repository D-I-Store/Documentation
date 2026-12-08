---
order: 11
icon: i-lucide-compass
---

# Compass & Ping

Compass & Ping (`di_compass`) zeigt einen Kompass am oberen Bildschirmrand und gibt deinen Spielern eine Ping-Taste. Ein Ping markiert die Stelle, auf die sie schauen: in der Welt, auf der Karte und auf dem Kompass, für sie und ihr Team.

## Funktionen

- Ein Kompassband oben in der Mitte. Das Spiel zeichnet es in jedem Frame, deshalb dreht es sich ohne Verzögerung mit der Kamera: zu Fuß, im Fahrzeug und in der Ego-Perspektive. Es behält seine Größe bei jeder Auflösung.
- Eine Taste zum Pingen (Standard: die Mausradtaste, Spieler können sie ändern). Auf einem anderen Spieler zu Fuß ist es ein Gegner-Ping, überall sonst ein Orts-Ping. Dieselbe Taste auf dem eigenen Ping entfernt ihn wieder, auch durch eine Wand.
- In der Welt ist ein Ping eine Raute über der Stelle. Sie ist durch Wände sichtbar und in jeder Entfernung gleich groß. Darunter steht die Entfernung und für Teammitglieder der Name des Absenders. Sie erscheint mit einem Puls, blendet am Ende aus und beleuchtet die Stelle leicht.
- Jeder Ping erscheint auf dem Kompass in seiner Richtung mit seiner Entfernung und als blinkender Blip auf der Minimap und der Karte im Pausenmenü.
- Du legst fest, wer die Pings eines Spielers sieht: derselbe Job, dieselbe Gang, alle in der Nähe, alle oder dein eigenes Party-Script.
- Der Server prüft jeden Ping: Der Spieler muss leben und nah genug sein. Eine Abklingzeit, ein Limit für Pings in wenigen Sekunden, ein Limit für aktive Pings pro Spieler und ein Anfragebudget verhindern Spam.
- Spieler blenden ihren eigenen Kompass mit `/compass` aus.
- Englisch und Deutsch sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_compass`: Exports und Events nutzen ihn.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_compass
```

3. Starte deinen Server neu.

Benachrichtigungen folgen `Config.UI` in di_core, wie bei jedem Script von D-I Store. Die Sprache folgt `Config.Locale` in di_core, außer du legst eine für den Kompass fest (siehe [Anpassung](./customization.md#sprachen)).

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua`, `client/open.lua`, `client/textures.lua` und `client/atlas.lua`.

## Schnellstart

Betritt deinen Server und lade einen Charakter. Der Kompass erscheint oben am Bildschirm.

1. Schau ein paar Meter entfernt auf den Boden und drück die Mausradtaste. Eine blaue Raute markiert die Stelle, mit der Entfernung darunter, einem Blip auf der Karte und einer Markierung auf dem Kompass.
2. Richte das Fadenkreuz auf die Raute und drück die Taste erneut. Der Ping ist weg.
3. Bitte einen zweiten Spieler mit demselben Job zu pingen. Du siehst seinen Ping mit seinem Namen darunter.

> [!TIP]
> Spieler ändern die Taste unter **Einstellungen > Tastenbelegung > FiveM**. Die Taste in `config.lua` ist nur der Standard für Spieler, die keine eigene gewählt haben.

## Seiten

- [Konfiguration](./configuration.md): Kompass, Ping-Regeln, Ping-Arten und Aussehen.
- [Wer einen Ping sieht](./sharing.md): Jobs, Gangs, Radius, Routing Buckets und Party-Scripts.
- [Anpassung](./customization.md): Sprachen, die offenen Hook-Dateien, Exports und Events.
