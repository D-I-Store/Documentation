---
order: 15
icon: i-lucide-id-card
---

# ID Card

ID Card (`di_idcard`) gibt jedem Charakter einen Personalausweis. Ein Spieler zeigt ihn mit einem Befehl, einer Taste oder einem Item, und wer neben ihm steht, sieht ihn für ein paar Sekunden auf dem Bildschirm.

## Funktionen

- Der Ausweis: Foto, Vor- und Nachname, Herkunft, Geburtsdatum, Geschlecht, Beruf, bis zu acht Lizenz-Felder, eine Unterschrift und ein Barcode.
- Füllt sich aus deinem Framework: Namen und Daten kommen vom Charakter, die Lizenz-Felder leuchten nach den Metadaten `licences` von Qbox und QBCore oder nach esx_license.
- Das Foto ist das Porträt, das das Spiel selbst vom Charakter macht. Du brauchst weder einen Screenshot-Dienst noch einen Upload.
- Der Ausweis erscheint, ohne den Cursor zu nehmen. Er verschwindet nach ein paar Sekunden oder mit der Rücktaste.
- Zeig ihn allen in der Nähe oder nur dem nächsten Spieler. `/idcard` zeigt ihn nur dem Spieler selbst.
- Ein Befehl, eine Tastenbelegung, ein benutzbares Item und Exports für deine eigenen Menüs.
- Eigenes Siegel, Akzentfarbe, Position und Größe. Jede Zeile lässt sich ausblenden oder ersetzen.
- Der Server baut jeden Ausweis und entscheidet, wer nah genug steht, um ihn zu sehen. Ein Client kann weder ändern, was auf dem Ausweis steht, noch den Ausweis eines anderen Spielers anfordern.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- OneSync, wie auf jedem aktuellen Server: Der Server misst, wer neben dem Spieler steht.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_idcard`.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_idcard
```

3. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Bilder in `images/` und der Ausweis (`html/`, sein Quellcode in `web/`) sind nie per Escrow geschützt.

## Schnellstart

1. Tippe `/idcard`. Dein eigener Ausweis erscheint in der Mitte des Bildschirms und verschwindet nach 8 Sekunden, oder früher mit der Rücktaste.
2. Stell dich neben einen anderen Spieler und tippe `/showid`. Ihr seht beide deinen Ausweis, und eine Benachrichtigung sagt dir, wie viele Leute ihn sehen.
3. Lege für beide Befehle eine Taste fest, unter **Einstellungen > Tastenbelegung > FiveM**.

## Was jedes Framework einträgt

| Zeile | Qbox | QBCore | ESX | Standalone |
|-------|------|--------|-----|------------|
| Vor- und Nachname | Charakter | Charakter | Charakter | Der FiveM-Name |
| Herkunft | Nationalität | Nationalität | Aus `di_charcreator`, sonst `-` (siehe `Config.Card.nationality`) | Aus `di_charcreator`, sonst `-` |
| Geburtsdatum | Charakter | Charakter | Charakter | `-` |
| Geschlecht | Charakter | Charakter | Charakter | `-` |
| Zeile oben rechts | Citizen ID | Citizen ID | Größe | Ausgeblendet |
| Beruf | Name des Jobs | Name des Jobs | Name des Jobs | `-` |
| Lizenzen | Metadaten `licences` | Metadaten `licences` | esx_license | Keine |

Du kannst jede Zeile ausblenden und jede Zeile mit einem Hook selbst füllen. Siehe [Konfiguration](./configuration.md#die-zeilen-des-ausweises) und [Anpassung](./customization.md#server-hooks).

## Seiten

- [Konfiguration](./configuration.md): der Ausweis, seine Zeilen, Lizenzen, das Foto, Befehle, Tasten, wer ihn sieht und das Item.
- [Anpassung](./customization.md): Sprachen, dein eigenes Siegel, Hooks, Exports und der Ausweis selbst.
