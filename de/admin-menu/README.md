---
order: 25
icon: i-lucide-shield
---

# Admin-Menü

Das Admin-Menü (`di_admin`) ist das Menü, mit dem dein Team den Server führt. Ein Dashboard zeigt die Zahlen deines Servers; die Spielerliste öffnet pro Spieler eine Seite mit allen Aktionen daneben; Tickets geben einem Spieler einen Chat mit dem Team; Reports, die Fahrzeugliste, die Fraktionen und ein Log über alles, was auf dem Server passiert, sind einen Klick entfernt. Teamränge legen fest, wer welche Seite sieht und wer was darf. Die Seite im Spiel sagt nur, was das Teammitglied möchte: Der Server prüft jede Anfrage und entscheidet alles Weitere.

## Die Seiten

| Seite | Was sie tut |
|-------|-------------|
| Dashboard | Die Zahlen deines Servers (Spieler, Geld, Team, Tickets, Banns ...) und die Serververwaltung: Ankündigung, Neustart mit Countdown, Serversperre, Wetter, Uhrzeit, alle beleben, Chat leeren, Fahrzeuge löschen, alle kicken. |
| Spielerliste | Jeder Spieler auf dem Server und die Spieler, die offline sind. Eine Zeile öffnet die Seite des Spielers: Werte, aktive Verwarnungen, Notizen, die Aktionen, die Historie des Accounts und seine verknüpften Accounts. |
| Werkzeuge | Admin-Dienst, Noclip, Unsichtbarkeit, Godmode, Namen über den Köpfen, Spieler auf der Karte, Heilen, Teleports (Kartenmarkierung, Koordinaten, gespeicherte Orte, zurück), Fahrzeug-Werkzeuge (spawnen, reparieren, umdrehen, tunen, Kennzeichen, löschen) und ein Aufräumen um dich herum. |
| Fahrzeugliste | Jedes Fahrzeug eines Spielers mit Modell, Kennzeichen, Garage und Besitzer. In den Kofferraum schauen, hingehen, herholen, einparken. |
| Häuserübersicht, Lagerhallenübersicht | Standardmäßig aus. Sie zeigen, was zwei Hooks für dein Haus-Skript zurückgeben. |
| Fraktionsübersicht | Jeder Job (und auf Qbox jede Gang), der als Fraktion zählt, mit Leader, Mitgliedern und Kasse. Mitgliederliste öffnen, ein Mitglied hinzufügen oder entfernen, ins Lager schauen. |
| Teamliste | Die Mitglieder deines Teams mit ihrem Rang, online oder nicht, und der Teamchat. |
| Tickets | Die Tickets der Spieler: wartend, offen und geschlossen. Ein Ticket öffnet einen Chat mit dem Spieler und die Aktionen für ihn. |
| Reports | Was Spieler gemeldet haben, mit den Spielern, die in der Nähe standen. |
| Sanktionen | Die aktiven Banns, Verwarnungen, Fraktionssperren und Jail-Zeiten, jede per Klick aufgehoben. |
| Logs | Wer kam, ging, starb, tötete, gebannt, gekickt oder verwarnt wurde und was das Team getan hat, mit Filtern. Auch in Discord. |
| Ressourcen | Die Ressourcen des Servers: starten, stoppen und neu starten. |

Unter [Die Seiten](./pages.md) steht jede Seite im Detail und was die Spieler benutzen.

## Funktionen

- Fünfzehn Aktionen für einen Spieler: Bannen, Kicken, Verwarnen, Einfrieren, Beobachten, Hingehen, Herholen, Beleben, Teamrang, Nachricht, Dimension, Fraktionssperre, Geld, Gegenstände und Job.
- Offline-Spieler: Such jeden, der auf dem Server war, und banne, verwarne, sperre oder befördere ihn, ohne zu warten, bis er beitritt.
- Sieben weitere Aktionen darunter: das Inventar eines Spielers (mit Wegnehmen von Gegenständen), ein Screenshot seines Bildschirms, Leben und Rüstung, Hunger und Durst, Stummschalten, Admin-Jail und ein Fahrzeug dauerhaft geben.
- Eine Spaß-Reihe mit einem Recht pro Kachel: Ped ändern (und den eigenen Charakter zurückgeben), Ragdoll, Hochwerfen, Anzünden, eine harmlose Explosion, betrunken, ein Käfig, geplatzte Reifen und Rauswerfen. Ein Schalter stellt die ganze Reihe ab.
- Die Historie eines Accounts (jeder Bann, jede Verwarnung, jeder Kick, jede Fraktionssperre und Jail-Zeit, auch vergangene) und seine verknüpften Accounts über gemeinsame Identifier und Hardware-Tokens.
- Ein Admin-Jail, dessen Zeit nur läuft, solange der Spieler auf dem Server ist, und das einen Relog übersteht.
- Vorlagen für Banns, Verwarnungen und Kicks, die Grund und Dauer ausfüllen.
- Admin-Dienst: Werkzeuge nur im Dienst, ein Schild mit dem Rang über dem Kopf, ein Log-Eintrag, `/aduty`.
- Team-Werkzeuge: Noclip mit eigener Taste, Unsichtbarkeit, Godmode, Namen über den Köpfen, Spieler als Blips auf der Karte, Heilen, dazu Fahrzeuge spawnen, reparieren, umdrehen, voll tunen, Kennzeichen ändern und löschen.
- Teleports: Kartenmarkierung, getippte oder eingefügte Koordinaten, gespeicherte Orte, zurück zum letzten Standort und die eigene Position kopieren.
- Ein Aufräumen, das Fahrzeuge, Peds oder Objekte in einem Radius um dich herum löscht.
- Neustarts zu festen Uhrzeiten und Ankündigungen, die sich wiederholen.
- Eine Sanktionsseite, die Banns, Verwarnungen, Fraktionssperren und Jail-Zeiten per Klick aufhebt, ein Teamchat und Notizen zu Spielern.
- Wetter und Uhrzeit für alle Spieler, mit Renewed-Weathersync, deinem eigenen Wetter-Skript oder dem eigenen Abgleich des Menüs.
- Die Ressourcen des Servers: starten, stoppen und neu starten aus dem Menü.
- Jeder Log-Eintrag in Discord über Webhooks, einer für alles oder einer je Art. Die Adressen bleiben auf dem Server.
- Banns auf Zeit oder dauerhaft, gebunden an die Lizenz, jeden weiteren Identifier und die Hardware-Tokens des Spielers.
- Verwarnungen, die eine Anzahl Tage aktiv bleiben, und Fraktionssperren, die einen Spieler aus jeder Fraktion heraushalten.
- Tickets mit Live-Chat: `/ticket` für den Spieler, ein Ticketfenster auf seinem Bildschirm und eine Zeile im Chat für jede Aktion, die ein Teammitglied aus dem Ticket heraus ausführt.
- Reports mit `/report` und den Spielern, die in der Nähe standen.
- Serververwaltung im Dashboard: Ankündigung, ein Neustart mit Countdown, der sich abbrechen lässt, eine Sperre, die nur das Team beitreten lässt, Wetter, Uhrzeit, alle beleben, Chat leeren, leere Fahrzeuge löschen und alle Spieler kicken.
- Weiche Bewegung überall: Seiten, Listen, Dialoge und Menüs blenden ein und gleiten herein, statt zu springen.
- Deine eigenen Teamränge. Jede Seite und jede Aktion hat den niedrigsten Rang, den sie braucht.
- Ein Teammitglied kann kein anderes Mitglied mit gleichem oder höherem Rang bannen, kicken oder verwarnen.
- Ein eigenes Log mit einem Export, damit andere Skripte auf dieselbe Seite schreiben.
- Hooks für deine Skripte für Häuser, Garagen, Medizin, Inventar, Wetter und Schlüssel und für eigene Zahlen im Dashboard.
- Englisch und Deutsch enthalten. Du kannst deine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose D.I-Store Bridge, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Das Menü hält seine Daten in eigenen Tabellen, die beim ersten Start angelegt werden.
- OneSync, das auf jedem aktuellen Server läuft.

Optional:

| Ressource | Was sie ergänzt |
|-----------|-----------------|
| [di_inventory](../inventory/README.md) oder ox_inventory | In Kofferräume und Lager schauen und Gegenstände herausnehmen. Ohne eines von beiden antworten diese Menüeinträge, dass das Lager nicht geöffnet werden kann. |
| [di_garage](../garage/README.md) | Die Fahrzeugliste auf einem Standalone-Server und das Einparken über den Abschlepphof. Auf Qbox und ESX liest das Menü die Fahrzeugtabelle des Frameworks. |
| screencapture oder screenshot-basic | Der Screenshot vom Bildschirm eines Spielers. Das Senden an Discord braucht screencapture. |
| qbx_medical, esx_death, esx_ambulancejob | Beleben über dein Medizin-Skript. Ohne eines davon heilt das Menü den Spieler selbst. |
| Renewed-Banking, esx_addonaccount | Die Kasse einer Fraktion. Ohne eines davon zeigt die Spalte `-`. |

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_admin`.
2. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_admin

# "Server neustarten" im Dashboard stoppt den Server mit diesem Befehl
add_ace resource.di_admin command.quit allow
```

3. Dein Team ist ohne Einrichtung da: Das Menü liest die Gruppen von ESX (`superadmin`, `admin`, `mod`) und die Aces von Qbox (`admin`, `mod`, `support`) und gibt jeder einen Rang. Die Ränge ändern oder Leute von Hand eintragen kannst du unter [Teamränge](./configuration.md#teamränge).
4. Starte deinen Server neu. Die Tabellen werden beim ersten Start angelegt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource per Escrow geschützt ist: `config.lua`, `config_server.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) ist nie geschützt.

## Das Menü öffnen

| Weg | Standard | Einstellung |
|-----|----------|-------------|
| Befehl | `/admin` | `Config.Open.command` |
| Taste | `F9` | `Config.Open.key` |

Jeder Spieler kann unter **Einstellungen > Tastenbelegung > FiveM** seine eigene Taste belegen ("Admin-Menü öffnen"). Ein Spieler ohne Teamrang bekommt kein Menü: Der Befehl antwortet, dass er nicht zum Team gehört, die Taste tut nichts.

`Escape` geht einen Schritt zurück: Es schließt zuerst einen Dialog, dann einen geöffneten Spieler oder ein Ticket, dann das Menü.

## Seiten

- [Konfiguration](./configuration.md): Teamränge, Seiten, Berechtigungen, das Dashboard, Fraktionen, Lager, Banns, Tickets, Reports, Logs, der Neustart, Wetter und Zeit, Werkzeuge, Admin-Dienst, die Fun-Zeile, das Admin-Jail, Screenshots, Ressourcen, der Teamchat und die Discord-Webhooks.
- [Die Seiten](./pages.md): was jede Seite tut und was die Spieler benutzen.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und die Tabellen.
