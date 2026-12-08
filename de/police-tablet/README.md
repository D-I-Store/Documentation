---
order: 24
icon: i-lucide-tablet
---

# Polizei-Tablet

Das Polizei-Tablet (`di_tablet`) ist ein Tablet für die Dienst-Jobs deines Servers. Die Polizei sucht Personen und Fahrzeuge, führt eine offene Akte pro Person mit Anklagepunkten aus deinem eigenen Strafgesetzbuch, schreibt Personen und Fahrzeuge zur Fahndung aus, entzieht Lizenzen, hinterlegt Bemerkungen und macht Fahndungsfotos. Jede Abteilung bearbeitet die Notrufe des [Handys](../phone/README.md) und sieht ihre eigenen Mitarbeiter. Die Seite im Spiel sagt nur, was der Beamte will: Der Server prüft jede Anfrage und entscheidet alles andere.

## Abteilungen

Jeder Job in `Config.Departments` ist eine Abteilung: Sie bekommt ihren eigenen Namen, ihr eigenes Wappen und ihre eigenen Apps. Spieler anderer Jobs können das Tablet nicht öffnen. Diese Abteilungen sind fertig eingerichtet:

| Abteilung | Job | Apps |
|-----------|-----|------|
| Los Santos Police Department | `police` | alle sechs |
| Federal Investigation Bureau | `fib` | alle sechs |
| San Andreas Army | `army` | alle sechs |
| Los Santos Medical Center | `ambulance` | Leitstelle, Mitarbeiter |
| Los Santos Customs | `mechanic` | Leitstelle, Mitarbeiter |
| Department of Motor Vehicles | `dmv` | Leitstelle, Mitarbeiter |

Die drei Polizei-Abteilungen teilen sich ein Strafgesetzbuch. Benenne die Abteilungen um, ändere ihre Apps oder füge jeden Job hinzu, den du willst (einen Sheriff, die Feuerwehr, ein Gericht), siehe [Konfiguration](./configuration.md#abteilungen).

## Die Apps

| App | Was sie macht |
|-----|---------------|
| Personen | Sucht Personen nach Name oder `#ID`. Das Profil einer Person enthält die Lizenzen, die offene Akte mit ihren Anklagepunkten, den Fahndungsstatus, eine Bemerkung, ein Fahndungsfoto und den Verlauf. |
| Fahrzeuge | Sucht Fahrzeuge nach Kennzeichen, Modell oder `#ID`. Das Profil eines Fahrzeugs enthält den Besitzer, die Farbe, den Fahndungsstatus und seinen Verlauf. |
| Gesucht | Jede Person und jedes Fahrzeug, die gerade zur Fahndung ausgeschrieben sind. |
| Gesetze | Das Strafgesetzbuch: jedes Gesetz mit Strafe und Haftzeit, nach Kategorie. |
| Leitstelle | Die Notrufe der Notruf-App von di_phone: einen Notruf annehmen, eine Route dorthin setzen, ihn abschließen. |
| Mitarbeiter | Jedes Mitglied der Abteilung, online und offline, mit Rang und Dienst. |

Was jede App macht und welcher Rang was darf, steht unter [Die Apps](./apps.md).

## Funktionen

- Eine offene Akte pro Person. Anklagepunkte kommen aus deinem Strafgesetzbuch und behalten den Namen, die Strafe und die Haftzeit, die das Gesetz beim Vergeben hatte.
- Fahndungsstatus für Personen und Fahrzeuge, mit Titel, Grund und einem Verlauf jeder Änderung.
- Entzieht Lizenzen: die Lizenzen von Qbox und QBCore, die `user_licenses` von ESX (esx_license) oder eine eigene Tabelle auf Standalone.
- Bemerkungen und Fahndungsfotos bei jeder Person. Der Server lädt das Foto hoch, der Schlüssel des Upload-Dienstes erreicht also nie das Spiel eines Spielers.
- Ein Mindestrang für jede Aktion, auf Wunsch pro Abteilung.
- Zwei Beamte, die gleichzeitig an derselben Person arbeiten, kommen sich nie in die Quere.
- Das Tablet verhängt selbst keine Strafen und keine Haft. Hooks geben die Anklagepunkte an deine Rechnungs- und Gefängnis-Scripts weiter.
- Exports für Blitzer, Kennzeichenleser und andere Scripts.
- Englisch und Deutsch sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql). Das Tablet speichert seine Daten in eigenen Tabellen, die beim ersten Start angelegt werden.

Optional:

| Ressource | Was sie beiträgt |
|-----------|------------------|
| [di_phone](../phone/README.md) | Die Leitstellen-App und die Telefonnummern auf den Personenprofilen. Ohne es erscheint die Leitstelle nicht, und ein Profil zeigt die Nummer des Frameworks (`charinfo.phone` bei Qbox und QBCore, die Spalte `phone_number` bei ESX, wenn deine `users`-Tabelle sie hat). |
| [screenshot-basic](https://github.com/citizenfx/screenshot-basic) | Nötig für Fahndungsfotos, zusammen mit einem Upload-Dienst, siehe [Fahndungsfotos](./configuration.md#fahndungsfotos). Ohne es gibt es keinen Kamera-Button. |
| [di_garage](../garage/README.md) | Die Fahrzeuge auf einem Standalone-Server. Auf Qbox, QBCore und ESX liest das Tablet die Fahrzeugtabelle des Frameworks. |

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_tablet`.
2. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`, und nach di_phone und screenshot-basic, wenn du sie nutzt:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure screenshot-basic
ensure di_phone
ensure di_tablet
```

3. Lege das Item `tablet` in deinem Inventar an. Qbox und ESX bringen es nicht mit. QBCore bringt es mit, aber nicht benutzbar: siehe [Items](./items.md#qbcore). Bei ox_inventory in `ox_inventory/data/items.lua`:

```lua
['tablet'] = { label = 'Tablet', weight = 500, stack = false, close = true },
```

   Bei ESX ohne ox_inventory eine Zeile in der Tabelle `items`:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES ('tablet', 'Tablet', 1, 0, 1);
```

   qs-inventory und Standalone: siehe [Items](./items.md). Du kannst auch den Namen eines Items, das du schon hast, in `Config.Open.item` eintragen, oder es auf `false` setzen: Das Tablet öffnet dann ohne Item, nur mit dem Befehl oder der Taste.
4. Prüfe die Jobnamen in `Config.Departments` gegen die Jobs deines Servers, siehe [Konfiguration](./configuration.md#abteilungen).
5. Für Fahndungsfotos setzt du den Schlüssel deines Upload-Dienstes in der `server.cfg`, siehe [Fahndungsfotos](./configuration.md#fahndungsfotos).
6. Starte deinen Server neu. Die Tabellen werden beim ersten Start angelegt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) ist nie geschützt.

## Das Tablet öffnen

Ein Mitglied einer Abteilung öffnet das Tablet mit dem Item, dem Befehl oder einer Taste. `Escape` steckt es wieder weg.

| Weg | Standard | Einstellung |
|-----|----------|-------------|
| Item | `tablet` | `Config.Open.item` |
| Befehl | `/tablet` | `Config.Open.command` |
| Taste | keine | `Config.Open.key` |

Jeder Spieler kann seine eigene Taste unter **Einstellungen > Tastenbelegung > FiveM** festlegen ("Polizei-Tablet: öffnen oder schließen"), auch wenn `Config.Open.key` auf `false` steht.

Der Charakter hält ein Tablet in den Händen, solange es offen ist. Das Tablet öffnet nicht, solange der Spieler tot oder am Boden ist, und ein offenes Tablet wird dann weggesteckt. Ein Wechsel von Job, Rang oder Dienst steckt es ebenfalls weg: Beim nächsten Öffnen fragt es den Server erneut.

## Dienst

Mit `Config.RequireDuty = true` (dem Standard) muss ein Mitglied im Dienst sein, um das Tablet zu öffnen, und bei jeder Anfrage. Wer mit offenem Tablet aus dem Dienst geht, steckt es weg. Der Dienst kommt über di_core aus deinem Framework. Auf Standalone entscheidet die `custom/server.lua` von di_core über Job und Dienst, siehe [Standalone](../di_core/standalone.md).

## Seiten

- [Items](./items.md): das Tablet-Item für ox_inventory, qs-inventory, QBCore und das ESX-Inventar.
- [Konfiguration](./configuration.md): Abteilungen und ihre Apps, Ränge, das Strafgesetzbuch, Lizenzen, Fahndungsfotos und Grenzen.
- [Die Apps](./apps.md): was jede App für die Beamten macht und welcher Rang was darf.
- [Anpassung](./customization.md): Sprachen, Hooks für Strafen, Haft und Logs, Exports, Events und die Tabellen.
