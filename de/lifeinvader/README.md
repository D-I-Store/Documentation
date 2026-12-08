---
order: 16
icon: i-lucide-megaphone
---

# Lifeinvader

Lifeinvader (`di_lifeinvader`) bringt bezahlte Anzeigen auf deinen Server. Im Anzeigenbüro schreibt ein Spieler eine Anfrage oder ein Angebot und zahlt pro Zeichen. Jeder Spieler bekommt die Anzeige als Benachrichtigung und findet sie in der Liste der laufenden Anzeigen.

## Funktionen

- Der Bildschirm: ein Schalter zwischen Anfrage und Angebot, der Kontakt der Anzeige, der Text mit Zähler, der Preis, der mit jedem Zeichen wächst, und Versenden.
- Die Liste der laufenden Anzeigen: Art, Text, Kontakt und Alter, mit einem Filter für Anfragen und Angebote.
- Jeder Spieler erfährt von einer neuen Anzeige. Standard ist eine Benachrichtigung, ein Hook macht daraus eine Chat- oder Handy-Nachricht.
- Preis pro Zeichen mit Mindestpreis, bezahlt mit Bargeld oder vom Bankkonto.
- Eine Wartezeit pro Spieler, eine Laufzeit pro Anzeige, eine Obergrenze der Liste und ein optionaler Wortfilter.
- Anzeigenbüros mit Blip und Mitarbeiter. Spieler öffnen den Bildschirm mit einem Tasten-Prompt oder ox_target / qb-target.
- Ein Befehl zeigt die Liste von überall. Wenn du willst, gibt er auch von überall Anzeigen auf.
- Ein Team-Befehl listet die Anzeigen mit ihren Autoren und entfernt sie.
- Eigener Name, eigenes Logo und eigene Farben. Exports für deine Handy-App oder andere Scripts.
- Der Bildschirm sendet nur die Art und den Text einer Anzeige. Der Server legt Preis, Kontakt und Laufzeit fest, prüft jede Anzeige, nimmt zuerst das Geld und gibt es zurück, wenn die Anzeige nicht online gehen kann.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- OneSync, wie auf jedem aktuellen Server: Der Server misst, wie weit der Spieler vom Büro entfernt steht.

> [!NOTE]
> Standalone hat von sich aus kein Geld. Verbinde dein Geldsystem in der `custom/server.lua` von di_core (siehe [Standalone](../di_core/standalone.md)), oder mach Anzeigen kostenlos mit `pricePerChar = 0` und `minPrice = 0`.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_lifeinvader`.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_lifeinvader
```

3. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Bilder in `images/` und der Bildschirm (`html/`, sein Quellcode in `web/`) sind nie per Escrow geschützt.

## Schnellstart

1. Geh zum Anzeigenbüro: der rote Büro-Blip in Rockford Hills, in der Lobby des Lifeinvader-Gebäudes. Drücke E neben dem Mitarbeiter.
2. Wähle **Anfrage** oder **Angebot**, schreibe mindestens 10 Zeichen und drücke **Versenden**. Der Preis wird von deinem Bargeld genommen, oder von deinem Bankkonto, wenn das Bargeld nicht reicht.
3. Jeder andere Spieler bekommt die Anzeige als Benachrichtigung. Der Bildschirm wechselt zur Liste der laufenden Anzeigen.
4. Tippe irgendwo `/ads`, um die laufenden Anzeigen zu lesen.
5. Tippe als Admin `/adsadmin`, um zu sehen, wer welche Anzeige aufgegeben hat, und um Anzeigen zu entfernen.
6. Tippe `/adsmute`, um die Ankündigungen neuer Anzeigen für dich auszuschalten, und noch einmal, um sie wieder einzuschalten.

> [!NOTE]
> Die Lobby des Gebäudes ist ein Kartenteil, der geladen sein muss. [bob74_ipl](https://github.com/Bob74/bob74_ipl) lädt ihn, und die offiziellen Server-Vorlagen von Qbox, QBCore und ESX bringen es mit. Ohne es legst du das Büro vor das Gebäude, siehe [Die Anzeigenbüros](./configuration.md#die-anzeigenbüros).

## Was jedes Framework einträgt

| | Qbox | QBCore | ESX | Standalone |
|---|------|--------|-----|------------|
| Kontakt einer Anzeige | Die Telefonnummer des Charakters | Die Telefonnummer des Charakters | Der Name des Charakters, bis der Hook die Nummer deines Handy-Scripts liest | Der FiveM-Name |
| Geld | Bargeld und Bank | Bargeld und Bank | Bargeld und Bank | Dein eigenes System über di_core |
| Team | Das Ace oder das Admin-Ace von di_core (`Config.AdminAce`) | Das Ace oder das Admin-Ace von di_core (`Config.AdminAce`) | Das Ace, das Admin-Ace von di_core oder die Admin-Gruppen von di_core (`Config.AdminGroups`) | Das Ace oder das Admin-Ace von di_core (`Config.AdminAce`) |

Für die Telefonnummer deines Handy-Scripts änderst du einen Hook. Siehe [Der Kontakt einer Anzeige](./configuration.md#der-kontakt-einer-anzeige).

## Seiten

- [Konfiguration](./configuration.md): der Bildschirm, Preise, Wartezeiten, der Kontakt, der Wortfilter, Büros, Befehle und das Team.
- [Anpassung](./customization.md): Sprachen, dein eigener Name und dein eigenes Logo, Hooks, Exports und der Bildschirm selbst.
