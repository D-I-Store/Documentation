---
order: 18
icon: i-lucide-user-round-pen
---

# Character Creator

Character Creator (`di_charcreator`) ist der Bildschirm, auf dem ein Spieler seinen Charakter baut: Eltern, Gesicht, Haare, Make-up und Tattoos. Jede Änderung ist sofort am Charakter zu sehen. Er öffnet sich für neue Charaktere anstelle des Creators deines Frameworks und für bestehende über einen Export oder einen Team-Befehl.

## Funktionen

- Sieben Seiten: Abstammung (Eltern, Ähnlichkeit, Haut- und Augenfarbe), Haare mit Farbe, Strähnen und Fade, Nase, Lippen und Make-up, Gesichtsform, Hautdetails und Tattoos.
- Jede Änderung ist sofort am Charakter. Die Kamera zeigt den Teil, der gerade bearbeitet wird, und ein Regler dreht den Charakter.
- Speichert in dem Format, das dein Server schon nutzt: illenium-appearance auf Qbox, qb-clothing auf QBCore, esx_skin auf ESX, ein eigener Speicher auf Standalone. Kleidungsläden und Friseure funktionieren weiter.
- Keine Kleidungsseite: Ein neuer Charakter startet im Start-Outfit deiner Config, und Kleidung bleibt Sache deiner Kleidungsläden. Der Creator ändert nie, was ein bestehender Charakter trägt.
- Tattoos pro Körperteil mit einer Obergrenze und einer Liste der getragenen, und ein Start-Outfit pro Geschlecht.
- Auf Wunsch ein Charakter pro Spieler: Er lädt beim Beitritt von selbst, ohne Auswahlbildschirm, auf Qbox, QBCore und ESX. Ein neuer Spieler bekommt die Datenseite, den Creator und deine Start-Items.
- Eine Datenseite für Vorname, Nachname, Herkunft und Geburtsdatum, mit Regeln für Länge, Zeichen, gesperrte Wörter und Alter. Die Herkunft ist eine Liste der Länder mit Flaggen und Suche. Sie erscheint dort, wo dein Framework nicht selbst fragt.
- Öffnet sich auch für bestehende Charaktere (ein Schönheitschirurg, ein Team-Menü): Speichern übernimmt die Änderungen, Escape stellt alles wieder her.
- Ein Wechsel des Geschlechts behält Leben, Rüstung und Waffen des Spielers.
- Der Server prüft jeden Wert eines Aussehens, bevor es gespeichert wird. Ein Client kann nur sein eigenes Aussehen speichern, und nur solange der Server den Creator für ihn geöffnet hat.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- oxmysql auf Qbox, QBCore und ESX, wo es ohnehin läuft. Standalone braucht keine Datenbank.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_charcreator`.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_charcreator
```

3. Gib deinem Team den Befehl:

```bash
add_ace group.admin di_charcreator.staff allow
```

4. Schalte den Creator deines Frameworks ab: [Deinen Creator ersetzen](./replacing-your-creator.md).
5. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Liste der Fades und Tattoos (`data/decorations.json`) und die Seite (`html/`, ihr Quellcode in `web/`) sind nie per Escrow geschützt.

## Schnellstart

1. Tippe `/charcreator`. Der Creator öffnet sich für deinen eigenen Charakter, mit einem Knopf zum Speichern und einem zum Abbrechen.
2. Ändere auf jeder Seite etwas und drücke dann Escape. Dein Charakter sieht aus wie vorher.
3. Öffne ihn wieder, ändere etwas und speichere. Das Aussehen liegt dort, wo dein Server Aussehen ablegt.
4. `/charcreator 12` öffnet den Creator für den Spieler mit der Server-ID 12.
5. Erstelle einen neuen Charakter, um zu sehen, wie sich der Creator von selbst öffnet, siehe [Deinen Creator ersetzen](./replacing-your-creator.md).

## Was jedes Framework bekommt

| | Qbox | QBCore | ESX | Standalone |
|---|------|--------|-----|------------|
| Wo das Aussehen liegt | illenium-appearance (`playerskins`) | qb-clothing (`playerskins`), oder illenium-appearance, wenn es läuft | esx_skin (`users.skin`), oder illenium-appearance, wenn es läuft | Der eigene Speicher des Scripts |
| Wer das Aussehen beim Beitritt anlegt | illenium-appearance | qb-clothing | esx_skin und skinchanger | Das Script |
| Die Datenseite | Aus: qbx_core fragt nach Name, Geburtsdatum und Geschlecht. An mit einem Charakter pro Spieler | Aus: qb-multicharacter fragt nach Name, Geburtsdatum und Geschlecht. An mit einem Charakter pro Spieler | Aus mit esx_identity, an ohne | An |
| Ein neuer Charakter öffnet den Creator | Wenn qbx_core meldet, dass der Charakter neu ist, und wenn ein Charakter ganz ohne Aussehen beitritt | Wenn qb-multicharacter (oder qb-apartments in der ersten Wohnung) meldet, dass der Charakter neu ist, und wenn ein Charakter ganz ohne Aussehen beitritt | Wenn esx_skin (oder esx_multicharacter) nach seinem Creator fragt. Ohne esx_identity: wenn ein Charakter ohne Skin beitritt | Wenn ein Charakter ohne Aussehen lädt |

Jede Zeile lässt sich ändern: siehe [Konfiguration](./configuration.md).

### Was ein ESX-Skin nicht fassen kann

Ein ESX-Skin speichert ganze Zahlen und kennt weder Tattoos noch einen Haar-Fade. Mit esx_skin macht der Creator deshalb Folgendes:

- Er bewegt seine Regler in Zehnteln, damit das, was du siehst, auch gespeichert wird.
- Er bietet die Farben von Lippenstift, Rouge und Make-up aus der Haar-Palette an, weil skinchanger sie aus dieser Palette aufträgt.
- Er hält Tattoos und den Haar-Fade in seinem eigenen Speicher und legt sie wieder an, sobald skinchanger den Spieler eingekleidet hat.

### Was ein qb-clothing-Skin nicht fassen kann

Auch ein qb-clothing-Skin speichert ganze Zahlen. Er kennt keine Tattoos, keinen Haar-Fade, keine Stärke für ein Overlay, keinen zweiten Haarton und hat keinen Platz für fünf Overlays (Unreinheiten, Teint, Sonnenschäden, Brusthaar, Körperunreinheiten). Sein Lader überspringt außerdem Sommersprossen im Stil 0. Mit qb-clothing macht der Creator deshalb Folgendes:

- Er bewegt seine Regler in Zehnteln und bietet die Make-up-Farben aus der Haar-Palette an, wie bei esx_skin.
- Er hält, was qb-clothing nicht fassen kann, in seinem eigenen Speicher und legt es wieder an, sobald qb-clothing den Spieler eingekleidet hat.

Manches geht im Format von qb-clothing verloren: Es kennt keinen dritten Elternteil, und ein Prop mit der Nummer 0 wird nicht gespeichert. Die Vorschau von qb-multicharacter zeigt nur den Teil des Aussehens, den qb-clothing fasst.

## Seiten

- [Deinen Creator ersetzen](./replacing-your-creator.md): was du auf Qbox, QBCore, ESX und Standalone abschaltest und wie du den Creator aus deinem eigenen Script öffnest.
- [Konfiguration](./configuration.md): Speicherort, neue Charaktere, die Datenseite, die Seiten, das Start-Outfit, die Szene und die Kamera.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Tattoos und die Seite selbst.
