---
order: 28
icon: i-lucide-car
---

# Vehicle Shop

Vehicle Shop (`di_vehicleshop`) ist ein Händler-Bildschirm für die Fahrzeuge deines Servers: am Bildschirmrand eine Liste mit Preisen, daneben das gewählte Fahrzeug in der Welt, eine Reihe Farben und eine Schaltfläche **Kaufen**. Verkauft wird die Fahrzeugliste, die dein Framework schon hat, und ein gekauftes Fahrzeug wird dort angemeldet, wo dein Garagen-Script es findet.

## Funktionen

- Der Händler-Bildschirm: ein schmales Panel am linken oder rechten Bildschirmrand mit dem Namen des Händlers, der Liste der Fahrzeuge mit ihren Preisen, der Farbreihe und der Schaltfläche. Das Spiel bleibt daneben sichtbar.
- Eine Live-Vorschau: Das gewählte Fahrzeug steht in der gewählten Farbe in der Welt, gesehen durch eine Kamera, die bei großen Modellen zurückfährt. Ziehen mit der Maus dreht es. Nur der Spieler, der es ansieht, sieht es.
- Weiche Bewegung: Das Panel gleitet beim Öffnen herein, die Markierung gleitet in der Liste zum gewählten Fahrzeug, und das Fahrzeug blendet sich ein. Eine Einstellung schaltet das ab.
- Behält deine Fahrzeugliste: die Fahrzeuge und Preise von qbx_core (Qbox), qb-core (QBCore) oder der ESX-Tabelle `vehicles`. Ohne Framework nutzt es die eigene `vehicles.lua`.
- Schreibt dorthin, wo dein Server seine Fahrzeuge hält: `player_vehicles` auf Qbox und QBCore, `owned_vehicles` auf ESX, die eigene Tabelle von [Garage](../garage/README.md) oder über einen Hook deine eigene Tabelle.
- Beliebig viele Händler, jeder mit eigenen Fahrzeugen (nach Kategorie, Modell oder Preis), eigenem Ort, Verkäufer, Blip, Übergabeplätzen und auf Wunsch eigenen Jobs oder Gangs, die dort kaufen dürfen.
- Ein gekauftes Fahrzeug steht auf einem freien Übergabeplatz, mit Kennzeichen, Farbe, vollem Tank und den Schlüsseln, und der Käufer sitzt darin. Ist kein Platz frei, wartet es in einer Garage.
- Blips, ein Verkäufer, eine Tastenanzeige oder ox_target / qb-target.
- Hooks für dein Schlüssel-Script, dein Tank-Script, den Preis pro Spieler, die Bezahlung und eigene Regeln. Exports geben anderen Scripts die Händler, die Angebote und einen Weg, ein Fahrzeug zu vergeben.
- Der Server prüft jeden Kauf: die Entfernung, den Zugang, dass der Händler dieses Fahrzeug verkauft, und den Preis. Der Bildschirm schickt nur, welches Fahrzeug und welche Farbe. Das Geld wird zuerst genommen und zurückgegeben, wenn das Fahrzeug nicht angemeldet werden kann.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Stoppe den Fahrzeughändler deines Frameworks: Entferne `ensure qbx_vehicleshop`, `ensure qb-vehicleshop` oder `ensure esx_vehicleshop` aus deiner `server.cfg` (oder die Ressource aus ihrem Ordner). Deine Fahrzeugliste, deine Preise und die Fahrzeuge deiner Spieler bleiben, wo sie sind.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_vehicleshop`.
3. Starte sie in deiner `server.cfg` nach `oxmysql`, `ox_lib`, `di_core` und deinem Framework:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_vehicleshop
```

4. Starte deinen Server neu. Die Konsole zeigt, woher die Fahrzeuge kommen:

```bash
[di_vehicleshop] 312 vehicles from qbx_core
```

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `shops.lua`, `vehicles.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Händler-Bildschirm (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

> [!IMPORTANT]
> Ohne Framework ist die Fahrzeugliste bei der Auslieferung leer: Trage deine Fahrzeuge und Preise in die `vehicles.lua` ein, siehe [Die eigene Fahrzeugliste](./configuration.md#die-eigene-fahrzeugliste).

## Schnellstart

1. Geh zum Autohaus an der Power Street (der Händler-Blip auf der Karte) und drücke beim Verkäufer `E`.
2. Der Bildschirm öffnet sich, das günstigste Fahrzeug ist gewählt. Es steht im Autohaus, und der Blick fährt zu ihm.
3. Klicke ein anderes Fahrzeug an oder nutze die Pfeiltasten. Wähle eine Farbe. Ziehe mit der Maus über den freien Teil des Bildschirms, um das Fahrzeug zu drehen.
4. Drücke **Kaufen**. Der Preis wird von deinem Bankkonto (oder deinem Bargeld) genommen, und das Fahrzeug steht mit deinen Schlüsseln vor dem Gebäude. `Esc` schließt den Bildschirm ohne Kauf.

## Seiten

- [Konfiguration](./configuration.md): die Fahrzeugliste, die Händler, der Bildschirm, die Vorschau, Bezahlung, Übergabe und Kennzeichen.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und der Händler-Bildschirm.
