---
order: 34
icon: i-lucide-wrench
---

# Tuning

Tuning (`di_tuning`) gibt deinen Tuning-Werkstätten einen eigenen Bildschirm. Wer fährt, hält in der Halle, wählt Teile auf fünf Tabs und sieht jedes am Fahrzeug, bevor bezahlt wird. Mit dem Einbau von Hand werden die bezahlten Teile danach am Fahrzeug montiert: an den Rädern, unter der Motorhaube, am Heck.

## Features

- Der Bildschirm: ein Panel mit fünf Tabs (Karosserie, Leistung, Felgen, Farben und die verbauten Teile), ein Warenkorb mit der Summe und ein Feld mit dem gewählten Teil und seinem Preis.
- Live-Vorschau: Jede Auswahl ist sofort am Fahrzeug zu sehen. Die Ansicht dreht sich zum Teil (die Motorhaube öffnet sich für den Motor, der Kofferraum für den Tank), und du drehst und zoomst sie mit der Maus.
- Nur was das Fahrzeug hat: Ein Modell ohne Spoiler hat keine Zeile "Spoiler", und jede Zeile listet die Varianten dieses Modells.
- 50 Zeilen ab Werk: die Teile von Karosserie und Innenraum, Motor, Bremsen, Getriebe, Fahrwerk, Panzerung und Turbo, neun Felgen-Familien, Lacke, Perleffekt, Lackierung, Felgenfarbe, Reifenqualm, Kennzeichen und Scheibentönung. Was verkauft wird und was es kostet, legst du in einer Liste fest.
- Der fünfte Tab listet, was verbaut ist, mit einem X zum Ausbauen.
- Einbau von Hand: Nach dem Bezahlen steigt die Mechanikerin oder der Mechaniker aus und baut jedes Teil an seiner Stelle ein, mit Fortschrittsbalken. Teile, die bezahlt und nie eingebaut wurden, werden erstattet.
- Das Tuning wird in die Fahrzeugtabelle deines Servers geschrieben (Qbox, ESX oder Garage), es ist also nach dem Einparken noch da.
- Beliebig viele Werkstätten, jede mit eigenem Titel, Logo, Job oder Gang und eigenen Konten.
- Der Server legt jeden Preis fest, prüft Werkstatt, Sitz, Fahrzeug und jeden Wert, bevor er das Geld nimmt, und bestätigt jeden Schritt des Einbaus.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache ergänzen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose D.I-Store-Bridge, auf Qbox, ESX oder standalone.
- [ox_lib](https://github.com/overextended/ox_lib) und [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Schalte dein altes Tuning-Script ab, damit nicht zwei Scripts in derselben Halle öffnen.
2. Lege die Resource in deinen `resources`-Ordner. Der Ordner muss `di_tuning` heißen.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_tuning
```

4. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource mit Escrow geschützt ist: `config.lua`, `shops.lua`, `parts.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quelltext in `web/`) ist nie geschützt.

## Schnellstart

1. Fahre in ein Los Santos Customs und halte an. Der Hinweis erscheint.
2. Drücke `E`. Die Ansicht fährt zum Fahrzeug, und der Bildschirm öffnet sich.
3. Klicke eine Zeile an und ändere sie mit den Pfeilen. Das Fahrzeug zeigt das Teil, das Feld unten seinen Preis.
4. Drücke **In den Warenkorb**, wähle weitere Teile und drücke **Kaufen**.
5. Der Bildschirm schließt sich. Steig aus, geh zu einer Markierung am Fahrzeug und drücke `E`, um das Teil einzubauen. Ist das letzte dran, ist die Arbeit fertig.

Mit `Config.Realistic.enabled = false` sind die Teile in dem Moment am Fahrzeug, in dem sie bezahlt sind, und Schritt 5 entfällt.

### Tasten auf dem Bildschirm

| Taste | Was sie tut |
|-------|-------------|
| Pfeil hoch, Pfeil runter | Die Zeile darüber oder darunter. |
| Pfeil links, Pfeil rechts | Die vorige oder nächste Variante der Zeile. |
| Enter | Legt das gewählte Teil in den Warenkorb. Auf dem fünften Tab baut es das Teil aus. |
| Entf, Rücktaste | Auf dem fünften Tab: baut das Teil aus. |
| Mit der Maus über das Spiel ziehen | Dreht die Ansicht. |
| Mausrad über dem Spiel | Bewegt die Ansicht näher heran oder weiter weg. |
| Escape | Schließt den Bildschirm. Das Fahrzeug ist wie vorher, bis auf das Bezahlte. |

## Seiten

- [Konfiguration](./configuration.md): der Bildschirm, die Werkstätten, die Fahrzeuge, das Bezahlen, die Ansicht und wo das Tuning gespeichert wird.
- [Teile und Preise](./parts.md): die Zeilen des Bildschirms, ihre Preise, die Lacke und der Reifenqualm.
- [Einbau von Hand](./mounting.md): die Arbeit am Fahrzeug nach einem Kauf.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und der Bildschirm.
