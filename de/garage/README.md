---
order: 17
icon: i-lucide-warehouse
---

# Garage

Garage (`di_garage`) gibt deinen Garagen einen Garagen-Bildschirm: ein Schalter für **Einparken** und **Ausparken**, eine Karte pro Fahrzeug und eine Schaltfläche. Deine Garagen behalten Orte, Blips, Job- und Gang-Regeln und Verwahrstellen, und deine Fahrzeuge bleiben in der Tabelle deines Frameworks. Nur der Bildschirm ändert sich.

## Funktionen

- Der Garagen-Bildschirm: eine Spalte aus Feldern links, daneben bleibt das Spiel sichtbar. Ein Schalter mit gleitender Markierung, eine scrollende Liste mit einer Karte pro Fahrzeug, und auf der offenen Karte der Tankinhalt in Litern, die Fahrzeug-ID, das Kennzeichen, eine Notiz und die Schaltfläche.
- Behält deine Garagen: liest von selbst die Garagen von qbx_garages (Qbox), qb-garages (QBCore) oder esx_garage (ESX), mit ihren Orten, Blips, Parkplätzen und Zugangsregeln. Ohne beides nutzt es seine eigene `garages.lua`.
- Arbeitet auf deiner Fahrzeugtabelle: `player_vehicles` auf Qbox und QBCore, `owned_vehicles` auf ESX. Ohne Framework führt es eine eigene Tabelle.
- Öffentliche Garagen, Job- und Gang-Garagen, gemeinsame Fuhrparks, Verwahrstellen mit Gebühr und Garagen für Boote und Luftfahrzeuge.
- Einparken speichert Tankinhalt, Motor- und Karosseriezustand, Schäden und Tuning im Format deines Frameworks. Ausparken stellt das Fahrzeug so auf einen freien Parkplatz, wie dein Framework es macht, stellt alles wieder her und gibt die Schlüssel aus.
- Blips, ein Parkwächter oder eine Markierung, ein Tasten-Hinweis oder ox_target / qb-target. Im Fahrzeug öffnet sich die Garage vom Fahrersitz aus.
- Hooks für dein Schlüssel-Script, dein Tank-Script, die Gebühr der Verwahrstelle, ein Kilometer-Script und eigene Regeln. Ein Export gibt anderen Scripts die Fahrzeuge eines Spielers mit ihrem Standort, zum Beispiel für eine Handy-App.
- Der Server prüft jede Aktion: den Zugang zur Garage, die Entfernung, den Besitzer, dass das Fahrzeug wirklich drin ist (oder wirklich an der Garage steht), dass es ein Fahrzeug nur einmal in der Welt gibt, und die Gebühr der Verwahrstelle, bevor das Fahrzeug herauskommt.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Schalte das Menü deines alten Garagen-Scripts ab, wie in [Deine Garagen](./your-garages.md) beschrieben. Seine Garagen und deine Fahrzeuge bleiben, wo sie sind.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_garage`.
3. Starte sie in deiner `server.cfg` nach `oxmysql`, `ox_lib`, `di_core` und deinem Framework:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure qbx_garages   # nur Qbox: es läuft weiter
ensure di_garage
```

Auf QBCore darf qb-garages nicht starten, sein Ordner bleibt aber: siehe [qb-garages (QBCore)](./your-garages.md#qb-garages-qbcore).

4. Starte deinen Server neu. Die Konsole zeigt, woher die Garagen kommen:

```bash
[di_garage] 31 garages from qbx_garages
```

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `garages.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Garagen-Bildschirm (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Schnellstart

1. Fahr zu einer Garage und halte dort an. Drücke `E` auf dem Fahrersitz.
2. Der Bildschirm öffnet sich auf **Einparken** und listet das Fahrzeug. Öffne seine Karte und drücke **Einparken**: Du steigst aus und das Fahrzeug ist eingeparkt.
3. Drücke an der Garage wieder `E` (oder nutze dein Target am Parkwächter), wechsle auf **Ausparken** und öffne eine Karte.
4. Drücke **Ausparken**. Das Fahrzeug steht auf einem freien Parkplatz, mit Tankinhalt und Schäden, wie du es abgestellt hast, und du hast die Schlüssel.

## Seiten

- [Deine Garagen](./your-garages.md): woher die Garagen und die Fahrzeuge kommen und was du abschaltest.
- [Konfiguration](./configuration.md): der Bildschirm, Parken, die Verwahrstelle, Tankinhalt, Interaktion, Blips und die eigene Garagenliste.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und der Garagen-Bildschirm.
