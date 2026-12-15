---
order: 36
icon: i-lucide-gauge
---

# HUD

HUD (`di_hud`) ist die ganze Bildschirmanzeige deines Servers im Look von Cloud Roleplay. Es zeigt, was ein Spieler beim Spielen braucht, liest es aus deinem Framework, deinem Voice-System und deiner Tank-Resource und blendet die passenden Teile des Spiel-HUDs aus.

## Funktionen

- **Oben rechts:** Uhrzeit und Datum, die Server-ID des Spielers, die Spieler online und dein Server-Logo.
- **Voice und Funk:** ein Mikrofon, das aufleuchtet, solange der Spieler spricht, mit einem Punkt in der Farbe der Sprachreichweite, und ein Funkgerät, das in einem Kanal aufleuchtet, mit einem Punkt, der grün wird, solange der Spieler funkt. Gelesen aus pma-voice.
- **Waffe:** der Name der Waffe in der Hand, die Schuss im Magazin und die übrigen Schuss. Nahkampfwaffen zeigen nur den Namen.
- **Minimap:** Die Minimap des Spiels sitzt im Rahmen unten links. Sie zeigt immer, nur im Fahrzeug (wie ein Navi) oder nur mit Handy oder GPS im Inventar.
- **Leben und Rüstung:** zwei Balken unter der Karte. Wenig Leben blinkt.
- **Hunger und Durst:** zwei Hexagone, die sich von oben leeren. Unter 20 Prozent blinken sie. Gelesen aus Qbox und esx_status.
- **Bargeld:** das Bargeld des Spielers, mit "+ 250" oder "- 250" für ein paar Sekunden, wenn es sich ändert.
- **Ort:** die Straße, das Gebiet und ein Kompass-Buchstabe (N, NO, O ...) der Blickrichtung.
- **Tacho:** die Geschwindigkeit mit führenden Nullen, ein Ring, der sich bis zur Höchstgeschwindigkeit des Fahrzeugs füllt, ein Tankring, der Kilometerzähler und Symbole für den Motor (gelb bei Schaden, rot kurz vor dem Ausfall, blass bei aus), offene Türen und wenig Sprit.
- **Kilometerzähler:** Jedes Fahrzeug zählt die gefahrene Strecke, pro Kennzeichen auf dem Server gespeichert. Der nächste Fahrer desselben Autos sieht sie auch, ohne Datenbank.
- **Punktetafel:** zwei Teams mit Punkten und einem Timer oben in der Mitte, für Gangkriege, Paintball und andere Runden. Andere Resources zeigen sie mit einem Export.
- Gebietsname, Straßenname, Fahrzeugname, Bargeld und Waffensymbol des Spiels werden ausgeblendet.
- `/hud` blendet das ganze HUD für Screenshots und Videos aus. Pausenmenü und Ladebildschirme blenden es von selbst aus.
- Jede Größe richtet sich nach der Höhe des Spielfensters und dem Sicherheitsbereich des Spiels, es passt also zu jeder Auflösung.
- Englisch und Deutsch sind dabei.

## Voraussetzungen

- [di_core](../di_core/README.md)
- Qbox, ESX oder Standalone
- Optional: pma-voice für Voice und Funk, ox_fuel, LegacyFuel oder jede Tank-Resource mit dem State Bag `fuel` oder einem Export `GetFuel`, esx_status auf ESX

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_hud`.
2. Starte sie nach di_core in deiner `server.cfg`:

```bash
ensure di_core
ensure di_hud
```

3. Stoppe jede andere HUD-Resource (qbx_hud, esx_hud und ähnliche). Zwei HUDs zeichnen übereinander und verschieben beide die Minimap.
4. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource escrowed ist: `config.lua`, `locales/*.lua`, `shared/weapons.lua` und `client/open.lua`.

> [!TIP]
> [Compass & Ping](../compass/README.md) setzt seinen Kompass-Streifen oben in die Mitte, wo während einer Runde die Punktetafel des HUD steht. Beides läuft zusammen; die Punktetafel zeigt nur, solange eine Resource sie anfordert.

## Schnellstart

1. Verbinde dich mit deinem Server. Das HUD erscheint, sobald dein Charakter geladen ist.
2. Steig in ein Fahrzeug: Unten rechts erscheint der Tacho, der Kilometerzähler beginnt zu zählen.
3. Tippe `/hud`, um es aus- und wieder einzublenden.

## Seiten

- [Konfiguration](./configuration.md): jeder Teil des HUD, die Karten-Modi, der Tacho und die Farben.
- [Anpassung](./customization.md): eigene Voice-, Tank- und Hunger-Systeme, Waffennamen, die Punktetafel und die übrigen Exports.
