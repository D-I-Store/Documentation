---
order: 23
icon: i-lucide-smartphone
---

# Phone

Phone (`di_phone`) ist ein vollständiges Handy für deinen Server: Anrufe mit Sprache, Nachrichten, Kontakte, Notizen, die Bank, Notrufe an die Dienste, die eigene Fraktion, ein Funkgerät, eine Übersicht über den Besitz eines Spielers, eine Kamera mit Galerie und vier soziale Apps. Der Spieler holt es mit dem Handy-Item, einer Taste oder einem Befehl heraus. Die Seite im Spiel sagt nur, was der Spieler möchte: Der Server prüft jede Anfrage und entscheidet alles andere.

## Die Apps

| App | Was sie macht |
|-----|---------------|
| Telefon | Ziffernblock, Anrufliste (alle oder verpasste) und Kontakte. Anrufe zwischen Spielern, mit Sprache über pma-voice. |
| Kontakte | Dieselbe App, geöffnet auf dem Reiter Kontakte. Aus einem Kontakt heraus ruft ein Spieler an, schreibt, schickt seine Position oder überweist Geld. |
| Nachrichten | Chats zwischen zwei Nummern: Texte, eine geteilte Position, die der Empfänger als Wegpunkt setzt, und Fotos aus der Galerie. |
| Notizen | Notizen mit Titel und Text, pro Charakter, mit einer Suche. |
| Einstellungen | Flugmodus, Banner, Face-ID für die Bank-App, Klingelton, Benachrichtigungston und Lautstärke, Hintergründe für Sperr- und Home-Bildschirm und die persönliche Seite mit Name, Nummer, Beruf und Fraktion. |
| Bank | Das Bankguthaben des Charakters, eine Überweisung an Vor- und Nachname (auch an Charaktere, die offline sind) und die Liste der Transaktionen. |
| LifeInvader | Die laufenden Anzeigen von di_lifeinvader, mit einem Filter für Angebote und Gesuche und Buttons, um den Inserenten anzurufen oder ihm zu schreiben. |
| Notruf | Notrufe an die Dienste deines Servers (Polizei, Rettungsdienst, ...). Mitglieder eines Dienstes nehmen die Notrufe an, schließen sie ab und setzen einen Wegpunkt. |
| Fraktion | Der Job des Spielers (oder auf Qbox und QBCore seine Gang) mit allen Mitgliedern. Ein Chef ändert Ränge, Gehälter und Rechte oder entlässt ein Mitglied. |
| Funk | Tritt über pma-voice einer Frequenz bei. Frequenzen lassen sich für Jobs reservieren, mit Favoriten und Push-to-Talk. |
| Übersicht | Die Fahrzeuge, Häuser und Lagerhallen eines Spielers, ein Wegpunkt zu jedem und wer einen Schlüssel hat. |
| Export | Was Export-Händler gerade für Waren zahlen, aus der Config oder deinem Export-Script. |
| Kamera | Macht ein Foto der Spielansicht mit der hinteren oder der vorderen Kamera. Der Server lädt es hoch. |
| Galerie | Die Fotos eines Charakters: ansehen, in einem Chat verschicken, löschen. |
| Picta | Ein Foto-Feed: Profile, Beiträge mit Bildunterschrift, Likes, Kommentare, Follower und Aktivität. |
| Squawk | Kurze Beiträge, die jeder Spieler liest: Antworten, Likes, Reposts, @Erwähnungen, #Tags, eine Suche und Mitteilungen. |
| Amora | Eine Dating-App: ein Profil mit Fotos, Profile zum Liken oder Weiterwischen, Matches und ein Chat pro Match. |
| Shade | Anonyme Chaträume. Ein Raum hat einen Code, jedes Mitglied schreibt unter einem Alias, Nachrichten verschwinden nach einer Weile. |

Jede App lässt sich vom Home-Bildschirm nehmen, und du kannst eigene hinzufügen. Was jede App im Einzelnen macht, steht unter [Die Apps](./apps.md).

## Funktionen

- Jeder Charakter bekommt eine eigene Telefonnummer, sobald er zum ersten Mal mit laufendem Handy auf den Server kommt. Ihre Ziffern und ihr Aussehen legst du in `config.lua` fest.
- Das Handy sitzt in der Ecke unten rechts und nimmt etwas mehr als die Hälfte der Bildschirmhöhe ein (Größe und Platz sind einstellbar), mit Sperrbildschirm, Taschenlampe und Kamera-Button. Der Spieler kann weiter laufen und fahren, solange es draußen ist.
- Der Charakter hält ein Handy in der Hand, während eines Anrufs am Ohr.
- Banner mit dem Symbol der App, rote Zahlen auf den Symbolen und je vier eingebaute Klingeltöne und Benachrichtigungstöne (ohne Sounddateien).
- Das Team entfernt Beiträge, Kommentare und Profilbilder in Picta und Squawk und sieht sich gemeldete Amora-Profile an.
- Hooks für jede Regel, die von deinem Server abhängt: wer ein Handy hat, wer Mitglied eines Dienstes ist, woher Fahrzeuge und Häuser kommen, wohin Fotos hochgeladen werden.
- Exports für andere Scripts: eine Nachricht, ein Banner oder einen Notruf schicken, Notrufe auf einem anderen Bildschirm bearbeiten, ein Foto in die Galerie legen, ein Gehalt lesen.
- Englisch und Deutsch sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql). Das Handy speichert seine Daten in eigenen Tabellen, die beim ersten Start angelegt werden.

Optional:

| Ressource | Was sie beiträgt |
|-----------|------------------|
| [pma-voice](https://github.com/AvarianKnight/pma-voice) | Die Sprache von Anrufen und Funk. Ohne sie verbinden Anrufe, aber ohne Ton. Ein anderes Voice-Script funktioniert über einen Hook, siehe [Anpassung](./customization.md#client-hooks). |
| [screenshot-basic](https://github.com/citizenfx/screenshot-basic) | Nötig für die Kamera-App. Ohne sie sagt die Kamera dem Spieler, dass sie screenshot-basic braucht. Die Kamera braucht außerdem einen Upload-Dienst, siehe [Fotos](./photos.md). |
| [di_banking](../banking/README.md) | Die Bank-App zeigt auch die Einzahlungen, Auszahlungen und Überweisungen aus di_banking. |
| [di_lifeinvader](../lifeinvader/README.md) | Die Anzeigen der LifeInvader-App. Ohne es bleibt die App leer. |
| [di_garage](../garage/README.md) | Die Fahrzeuge der Übersicht-App. Ohne es liest die Übersicht die Fahrzeugtabelle von Qbox, QBCore oder ESX. |

## Installation

1. Stoppe das Handy, das dein Server jetzt hat, siehe [Dein Handy ersetzen](./replacing.md). Zwei Handys streiten sich um dasselbe Item, dieselbe Taste und denselben Befehl.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_phone`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`, und nach pma-voice und screenshot-basic, wenn du sie nutzt:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure pma-voice
ensure screenshot-basic
ensure di_phone
```

4. Sorge dafür, dass dein Inventar ein Item namens `phone` kennt, oder setze `Config.Open.item` auf den Namen deines Items (oder auf `false` für kein Item), siehe [Dein Handy ersetzen](./replacing.md#das-handy-item).
5. Für die Kamera-App setzt du den Schlüssel deines Upload-Dienstes in der `server.cfg`, siehe [Fotos](./photos.md).
6. Starte deinen Server neu. Die Tabellen werden beim ersten Start angelegt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) ist nie geschützt.

## Schnellstart

1. Drück `F1` (oder benutze das Handy-Item, oder tippe `/phone`). Das Handy öffnet auf dem Sperrbildschirm. Klick darauf, um zum Home-Bildschirm zu kommen.
2. Öffne **Einstellungen** und tippe auf die Karte oben: Sie zeigt deinen Namen und deine Telefonnummer.
3. Gib deine Nummer einem anderen Spieler. In **Telefon** tippt er sie in den Ziffernblock und ruft dich an. Du nimmst auf deinem Handy ab.
4. Öffne **Nachrichten** und schreib an eine Nummer, oder teile deine Position aus einem Kontakt heraus.
5. `Escape`, `F1` oder `/phone` stecken das Handy weg.

| Weg | Standard | Einstellung |
|-----|----------|-------------|
| Item | `phone` | `Config.Open.item` |
| Taste | `F1` | `Config.Open.key` |
| Befehl | `/phone` | `Config.Open.command` |

Jeder Spieler kann seine eigene Taste unter **Einstellungen > Tastenbelegung > FiveM** festlegen.

## Team

Ein Spieler gehört in den sozialen Apps zum Team, wenn er das Ace `di_phone.staff` hat oder einer der Admins von di_core ist (`Config.AdminAce` und `Config.AdminGroups` von di_core). So gibst du einer Gruppe das Recht in deiner `server.cfg`:

```bash
add_ace group.moderator di_phone.staff allow
```

Was das Team darf, steht pro App unter [Die Apps](./apps.md#team). Um es anders zu entscheiden, ändere `Open.IsStaff` (siehe [Anpassung](./customization.md#server-hooks)).

## Seiten

- [Dein Handy ersetzen](./replacing.md): was du auf Qbox, QBCore und ESX abschaltest, das Handy-Item, die Nummern und was übernommen wird.
- [Konfiguration](./configuration.md): das Handy herausholen, Nummern, die Apps auf dem Home-Bildschirm, Töne und die Einstellungen jeder App.
- [Die Apps](./apps.md): was jede App für Spieler macht, die Grenzen und was das Team darf.
- [Fotos](./photos.md): die Kamera, der Upload-Dienst und welche Bildadressen angezeigt werden.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events, eigene Apps und der Bildschirm.
