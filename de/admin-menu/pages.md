---
order: 3
---

# Die Seiten

Was jede Seite des Menüs tut und was die Spieler benutzen. Welcher Rang eine Seite sieht und eine Aktion nutzen darf, steht in der [Konfiguration](./configuration.md#seiten).

## Dashboard

Die Zahlen aus `Config.Dashboard`, drei in einer Reihe, zählen beim Öffnen der Seite hoch. Darunter steht die Serververwaltung. Ein Teammitglied sieht nur die Buttons, die sein Rang benutzen darf, siehe [Berechtigungen](./configuration.md#berechtigungen).

| Button | Was er tut |
|--------|------------|
| Server neustarten | Fragt nach einem Grund (optional), warnt dann jeden Spieler, zählt herunter und stoppt den Server, siehe [Neustart](./configuration.md#neustart). Solange der Countdown läuft, heißt der Button **Neustart abbrechen**: Er stoppt den Countdown und sagt es jedem Spieler. |
| Ankündigung | Fragt nach einem Text und zeigt ihn jedem Spieler als Benachrichtigung. |
| Server sperren | Fragt vorher nach. Nur das Team kann beitreten, bis **Server entsperren** gedrückt wird, auch nach einem Neustart des Servers. Spieler, die auf dem Server sind, bleiben. |
| Wetter | Wähle eine Wetterart für alle Spieler, siehe [Wetter und Uhrzeit](./configuration.md#wetter-und-uhrzeit). |
| Uhrzeit | Gib eine Tageszeit (`14:30`) für alle Spieler ein. |
| Alle beleben | Fragt vorher nach. Belebt jeden Spieler auf dem Server. |
| Chat leeren | Leert den Chat jedes Spielers. |
| Fahrzeuge löschen | Fragt vorher nach. Löscht jedes Fahrzeug auf der Karte, in dem kein Spieler sitzt. |
| Alle Spieler kicken | Fragt nach einem Grund. Jeder Spieler verlässt den Server; das Team bleibt, siehe [Serververwaltung](./configuration.md#serververwaltung). |

Was das Menü einem Teammitglied zu sagen hat (eine Aktion hat geklappt, eine Ablehnung), kommt als normale Benachrichtigung deines Servers, dieselbe, die jedes andere D.I-Store Skript benutzt.

Der Server kann außerdem zu festen Uhrzeiten von selbst neu starten und Ankündigungen alle paar Minuten wiederholen. Beides stellst du in der Config ein, siehe [Neustart](./configuration.md#neustart) und [Wiederkehrende Ankündigungen](./configuration.md#wiederkehrende-ankündigungen).

## Spielerliste

Jeder Spieler auf dem Server mit ID, Charaktername, FiveM-Name, Teamrang und Fraktion. Die Suche findet eine ID oder einen Teil eines Namens. Eine Zeile öffnet die Seite des Spielers.

**Offline-Spieler** (neben der Suche) zeigt jeden, der schon auf dem Server war und gerade nicht da ist: Charaktername, FiveM-Name, wann er zuletzt gesehen wurde, sein Teamrang und ob er gebannt ist. Die Suche findet einen Teil eines Namens oder eine Lizenz. Eine Zeile öffnet dieselbe Seite wie bei einem Spieler, der online ist, mit den Aktionen, die ohne ihn gehen: Bannen, Verwarnen, Rang setzen, Fraktionssperre, Jail und Entlassen.

### Die Seite eines Spielers

Die Werte aus `Config.PlayerInfo`, die aktiven Verwarnungen des Accounts, die Notizen des Teams und die Aktionen:

| Aktion | Was sie tut |
|--------|-------------|
| Bannen | Fragt nach einer Dauer (oder "permanent") und einem Grund. Der Spieler verlässt den Server sofort und wird abgewiesen, bis die Zeit um ist. |
| Kicken | Fragt nach einem Grund. Der Spieler verlässt den Server und darf wieder beitreten. |
| Verwarnen | Fragt nach einem Grund. Der Spieler liest ihn, und er steht auf seiner Seite, solange er aktiv ist. |
| Einfrieren | Der Spieler kann sich nicht bewegen, nicht schießen und sein Fahrzeug nicht verlassen. Dieselbe Aktion taut ihn wieder auf. |
| Beobachten | Du schaust dem Spieler zu; dein Charakter ist versteckt und kann nicht verletzt werden. Mit [di_tracer](../tracer/README.md) siehst du die Tracer des Spielers. Die `Rücktaste` beendet es und bringt dich zurück. |
| Hingehen | Bringt dich zum Spieler, in seine Dimension. |
| Herholen | Bringt den Spieler zu dir, in deine Dimension. |
| Beleben | Belebt den Spieler über dein Medizin-Skript oder heilt ihn, wenn es keines gibt. |
| Rang setzen | Gibt dem Spieler einen Teamrang oder nimmt ihn weg. |
| Nachricht | Der Spieler liest deinen Text als Benachrichtigung. |
| Dimension | Setzt den Spieler in einen anderen Routing Bucket. `0` ist die normale Welt. |
| Fraktionssperre | Fragt nach einer Dauer (oder "permanent") und einem Grund. Der Spieler verliert seine Fraktion und kann keiner beitreten, bis die Zeit um ist. |
| Geld | Geld geben, abziehen oder den Kontostand setzen, für jedes Konto des Spielers (Bargeld, Bank ...). |
| Items | Einen Gegenstand geben oder aus dem Inventar nehmen. Das Feld schlägt beim Tippen die Gegenstände deines Inventar-Skripts vor. |
| Job setzen | Setzt den Job und seinen Rang, auf Qbox auch die Gang. So setzt du einen Spieler auch von seiner Seite aus in eine Fraktion. Ein Spieler mit Fraktionssperre kann keinen Fraktionsjob bekommen. |

Die Dialoge für Bann, Verwarnung und Kick bieten **Vorlagen** an: Wähle eine, und der Grund (beim Bann auch die Dauer) ist ausgefüllt. Sie stehen in `Config.Punish.templates`, siehe [Banns, Verwarnungen und Fraktionssperren](./configuration.md#banns-verwarnungen-und-fraktionssperren).

Unter den Werten stehen zwei weitere Reihen mit Kacheln. **Weitere Aktionen**:

| Kachel | Was sie tut |
|--------|-------------|
| Inventar | Zeigt, was der Spieler bei sich trägt. Wähle Gegenstände und nimm sie weg (das Wegnehmen braucht das Recht `removeItems`). |
| Screenshot | Zeigt, was der Spieler gerade sieht, siehe [Screenshots](./configuration.md#screenshots). |
| Leben | Setzt Leben und Rüstung in Prozent. Ein Leben von 0 tötet den Spieler. |
| Bedürfnisse | Füllt Hunger und Durst auf. |
| Stumm | Der Spieler kann im Voice-Chat nicht sprechen und im Chat nicht schreiben. Die Kachel bleibt hervorgehoben, und dieselbe Kachel hebt es wieder auf. Die Stummschaltung bleibt, wenn der Spieler geht und wiederkommt. Sie endet, wenn ein Teammitglied sie aufhebt oder der Server neu startet. |
| Jail | Fragt nach einer Dauer und einem Grund und steckt den Spieler ins Admin-Jail, siehe [Admin-Jail](./configuration.md#admin-jail). Das geht auch bei einem Spieler, der offline ist: Seine Zeit beginnt, wenn er beitritt. Solange ein Spieler im Jail sitzt, heißt die Kachel **Freilassen**. |
| Fahrzeug | Fragt nach einem Modellnamen und einem Kennzeichen (leer: beliebig). Das Fahrzeug gehört dem Spieler dauerhaft, siehe [Ein Fahrzeug geben](./configuration.md#ein-fahrzeug-geben). |

**Spaß**:

| Kachel | Was sie tut |
|--------|-------------|
| Ped | Macht den Spieler zu einem anderen Modell: Wähle eines aus `Config.Fun.peds` oder tippe einen beliebigen Modellnamen. **Wieder eigener Charakter** gibt ihm sein Aussehen zurück. |
| Ragdoll | Der Spieler fällt für ein paar Sekunden um. |
| Hochwerfen | Wirft den Spieler (oder das Fahrzeug, in dem er sitzt) in die Luft. Der Sturz verletzt ihn nicht. |
| Anzünden | Setzt den Spieler für ein paar Sekunden in Brand. |
| Explosion | Eine Explosion beim Spieler, die niemanden verletzt. |
| Betrunken | Der Spieler torkelt und sieht eine Weile verschwommen. |
| Käfig | Stellt für eine Weile einen Käfig um den Spieler. |
| Reifen | Lässt die Reifen des Fahrzeugs platzen, in dem der Spieler sitzt. |
| Rauswerfen | Wirft den Spieler aus seinem Fahrzeug. |

Jede Kachel beider Reihen hat ihr eigenes Recht und steht im Log. Die Spaß-Reihe lässt sich als Ganzes abschalten, siehe [Spaß](./configuration.md#spaß).

Banns, Verwarnungen und Fraktionssperren gehören zum Account (der Lizenz), nicht zu einem Charakter. Jede hat eine ID, die das Log nennt (`#12`). Die Seite [Sanktionen](#sanktionen) hebt eine per Klick auf; die Befehle `/unban`, `/unwarn` und `/unblock` tun es über die ID, auch in der Serverkonsole. Eine Verwarnung hat außerdem einen kleinen Button auf der Seite des Spielers, der sie entfernt.

**Notizen** sind das, was sich das Team zu einem Spieler aufschreibt: Text eingeben und **Notiz hinzufügen** drücken. Jedes Teammitglied mit dem Recht liest sie, auf der Seite eines Spielers, der online ist oder nicht. Wer eine Notiz geschrieben hat, kann sie wieder entfernen, ein höherer Rang jede Notiz (`noteRemove`).

Die **Historie** listet alles, was der Account je bekommen hat: Banns, Verwarnungen, Kicks, Fraktionssperren und Jail-Zeiten, auch die vergangenen, jeweils mit dem Grund, von wem sie stammt und ob sie noch aktiv ist. **Verknüpfte Accounts** listet die anderen Accounts, die einen Identifier (Discord, Steam ...) oder ein Hardware-Token mit diesem teilen, mit dem, was sie teilen, und ob sie gebannt oder online sind. Eine Zeile öffnet diesen Account. Das Menü sammelt Identifier und Kicks ab dem Tag, an dem diese Version läuft; die Internetadresse (IP) eines Spielers speichert es nie. Beide Abschnitte brauchen das Recht `history`.

Ein Teammitglied kann eine Aktion, die dort keinen Sinn ergibt, nicht auf sich selbst anwenden (Bannen, Kicken, Verwarnen, Einfrieren, Beobachten, Hingehen, Herholen, Rang, Fraktionssperre, Stumm, Jail und Entlassen) und mit `Config.ProtectStaff` nicht auf ein Mitglied mit gleichem oder höherem Rang.

## Werkzeuge

Die Werkzeuge eines Teammitglieds, als Kacheln in vier Gruppen. Eine eingeschaltete Kachel bleibt hervorgehoben.

Mit dem Admin-Dienst (standardmäßig an) bringt dich der Button oben rechts in den Dienst und wieder heraus, ebenso `/aduty`. Die Werkzeuge dieser Seite gehen nur im Dienst, andere Spieler sehen ein Schild mit deinem Rang über deinem Kopf, und Beginn und Ende stehen im Log. Siehe [Admin-Dienst](./configuration.md#admin-dienst).

| Kachel | Was sie tut |
|--------|-------------|
| Noclip | Du fliegst durch die Welt: `W A S D`, hoch und runter mit `Leertaste` und `Strg`, schneller mit `Shift`, das Mausrad stellt das Tempo. Du kannst nicht verletzt werden, und andere Spieler sehen dich standardmäßig nicht. Das Menü schließt sich beim Einschalten. Jedes Teammitglied kann Noclip in den Tasteneinstellungen des Spiels (FiveM) eine Taste geben. |
| Unsichtbar | Andere Spieler sehen dich nicht. |
| Godmode | Du kannst nicht verletzt werden. |
| Namen | Zeigt die Server-ID und den Charakternamen über dem Kopf jedes Spielers in deiner Nähe. Der Name eines Spielers, der spricht, ist farbig. |
| Spieler-Blips | Ein Schalter: Solange er an ist, ist jeder Spieler ein Blip auf deiner Karte und Minimap, mit ID und Name, der Blickrichtung und einem Auto-Symbol, solange er in einem Fahrzeug sitzt. Die Positionen kommen alle zwei Sekunden vom Server, auch weit entfernte Spieler sind also zu sehen. Nur du siehst die Blips. |
| Heilen | Heilt und belebt dich. |

Die Teleport-Kacheln:

| Kachel | Was sie tut |
|--------|-------------|
| Wegpunkt | Bringt dich zur Markierung auf deiner Karte. |
| Koordinaten | Fragt nach Koordinaten: `x, y, z`. Ohne `z` landest du auf dem Boden. Ein kopiertes `vec3(...)` oder `vec4(...)` geht auch. |
| Orte | Bringt dich zu einem der Orte aus `Config.Tools.places`. |
| Zurück | Bringt dich dorthin zurück, wo du standest, bevor das Menü dich zuletzt bewegt hat. |
| Pos kopieren | Kopiert deine Position als `vec4(x, y, z, heading)` in die Zwischenablage. |

Die Fahrzeug-Kacheln:

| Kachel | Was sie tut |
|--------|-------------|
| Spawnen | Fragt nach einem Modellnamen (`sultan`). Das Fahrzeug erscheint dort, wo du stehst, du sitzt darin und bekommst seine Schlüssel. |
| Reparieren | Repariert das Fahrzeug, in dem du sitzt, sonst das nächste. |
| Umdrehen | Stellt dieses Fahrzeug wieder auf die Räder. |
| Tuning | Baut den besten Motor, die besten Bremsen, das beste Getriebe, Fahrwerk und die beste Panzerung ein, dazu einen Turbo. |
| Kennzeichen | Fragt nach einem neuen Kennzeichen. Bei einem Fahrzeug mit Besitzer ändert es sich auch in der Datenbank. |
| Löschen | Löscht dieses Fahrzeug. |

Die Welt-Kachel:

| Kachel | Was sie tut |
|--------|-------------|
| Aufräumen | Fragt, was gelöscht wird (Fahrzeuge, in denen niemand sitzt, Peds, Objekte oder alles) und in welchem Radius um dich herum. |

Jedes Werkzeug hat sein eigenes Recht, siehe [Berechtigungen](./configuration.md#berechtigungen), und jede Benutzung steht im Log.

## Fahrzeugliste

Jedes Fahrzeug eines Spielers mit ID, Modell, Kennzeichen, Garage und Besitzer. Die Suche findet ein Kennzeichen, eine ID und (auf Qbox) einen Modellnamen. Das Menü einer Zeile:

| Eintrag | Was er tut |
|---------|------------|
| Inventar | Zeigt, was im Kofferraum liegt. Wähle Gegenstände und nimm sie heraus. |
| Hingehen | Bringt dich zum Fahrzeug, solange es draußen auf der Karte steht. |
| Herholen | Bringt das Fahrzeug vor dich, solange es draußen auf der Karte steht. |
| Einparken | Nimmt das Fahrzeug von der Karte und parkt es ein. Mit di_garage kommt es kostenlos auf den Abschlepphof; ohne wird es als in seiner Garage geparkt markiert. |

## Häuser und Lagerhallen

Beide Seiten sind aus, bis du sie in `Config.Pages` einschaltest und die Hooks für dein Haus-Skript füllst, siehe [Anpassung](./customization.md#häuser-und-lagerhallen). Ihr Menü: ins Lager schauen, zum Ort gehen, den Eintrag entfernen.

## Fraktionsübersicht

Jeder Job, der als Fraktion zählt (und auf Qbox jede Gang), mit Name, Leader, Anzahl der Mitglieder und Kasse. Das Menü einer Zeile:

| Eintrag | Was er tut |
|---------|------------|
| Lagerinhalt | Zeigt, was im Lager der Fraktion liegt, wenn `Config.Storages.faction` es benennt. |
| Mitgliederliste | Jedes Mitglied, online oder nicht, mit Rang und Gehalt. Ein Mitglied, das online ist, zeigt seine Server-ID. **Entfernen** nimmt ein Mitglied aus der Fraktion. Die Zeile über der Liste nimmt einen Spieler auf: Wähle einen Spieler, der auf dem Server ist (oder tippe seine ID), wähle den Rang und drücke **Hinzufügen**. Ein Spieler mit Fraktionssperre wird abgelehnt. |

## Teamliste

Die Mitglieder deines Teams mit ihrem Rang: jeder, der online ist, und jeder, dem das Menü einen Rang gegeben hat. Ein Mitglied, das online ist, zeigt seine Server-ID.

Der zweite Tab ist der **Teamchat**. Jedes Teammitglied mit dem Recht liest und schreibt ihn, die Zeilen bleiben `Config.TeamChat.keepDays` Tage erhalten. Ein Mitglied, dessen Menü geschlossen ist, bekommt bei einer neuen Zeile eine Benachrichtigung, und `/tc <Text>` schreibt in den Chat, ohne das Menü zu öffnen, siehe [Teamchat und Notizen](./configuration.md#teamchat-und-notizen).

## Tickets

Drei Reiter: wartende Tickets, offene Tickets und geschlossene. Ein wartendes Ticket übernimmt das Teammitglied, das es öffnet; es wandert zu den offenen Tickets, und der Spieler erfährt es. Der zweite Button einer Zeile bringt dich zum Spieler.

Das Ticket selbst zeigt den Spieler, den Bearbeiter, die Zeiten, den Chat und diese Aktionen: Ticket schließen, zum Spieler gehen, Ticket löschen, Beobachten, Bannen, Kicken, Verwarnen, Einfrieren, Herholen und Beleben. Eine Aktion aus dem Ticket heraus schreibt eine Zeile in den Chat ("Administrator Diego Belvedere hat Jordan Miles wiederbelebt"), damit jeder, der das Ticket später liest, weiß, was passiert ist.

### Was der Spieler tut

| Befehl | Was er tut |
|--------|------------|
| `/ticket <Text>` | Erstellt ein Ticket und öffnet das Ticketfenster. |
| `/ticket` | Öffnet das Fenster des Tickets wieder. |

Das Fenster zeigt den Chat mit dem Team. **Fenster minimieren** versteckt es (das Ticket bleibt offen, und eine neue Antwort erscheint als Benachrichtigung); **Ticket schließen** schließt das Ticket. Ein Spieler hat ein Ticket zur selben Zeit.

## Reports

Ein Spieler schreibt `/report <Text>`. Das Team erfährt es, und der Report erscheint mit den Spielern, die beim Schreiben innerhalb von `Config.Reports.radius` standen. Ein Name öffnet die Seite dieses Spielers. Das Menü einer Zeile: den meldenden Spieler beobachten, zu ihm gehen oder den Report entfernen.

## Sanktionen

Die aktiven Banns, Verwarnungen, Fraktionssperren und Jail-Zeiten in vier Tabs, jeweils mit dem Spieler, dem Grund, von wem sie stammt und bis wann sie gilt. Ein Jail-Eintrag zeigt die Restzeit. Die Suche findet einen Namen, einen Grund oder eine ID. **Aufheben** fragt einmal nach und hebt den Eintrag dann auf: Ein gebannter Spieler kann sofort wieder beitreten. Den Button sieht nur ein Rang, der diese Art aufheben darf (`unban`, `unwarn`, `unblock`, `unjail`).

## Logs

Das Log deines Servers, die neuesten Einträge zuerst. Beim Scrollen laden weitere Einträge. Der Filter rechts:

- eine Suche über Namen, Texte und `#ID`
- die Arten der Einträge (Anmeldungen, Kills, Banns ...)
- ein Zeitraum: Tippe Anfang und Ende als `TT.MM HH:MM` und drücke `Enter` oder den Kalender-Button
- **Filter leeren** zeigt wieder alles

Diese Einträge schreibt das Menü selbst: Anmeldung, Abmeldung, Kill, Tod, Bann, Kick, Verwarnung, Jail, gegebene und entfernte Gegenstände und jede weitere Aktion des Teams als "Admin" (Geld, Jobs, Werkzeuge, Dienst, Wetter, Ressourcen, Notizen). Andere Skripte ergänzen Einträge über den [Export](./customization.md#exports). Jeder Eintrag kann auch an Discord gehen, siehe [Discord-Webhooks](./configuration.md#discord-webhooks).

## Ressourcen

Jede Ressource des Servers mit ihrem Zustand. Das Menü einer Zeile startet, stoppt oder startet sie neu. Die Ressourcen aus `Config.Resources.protected` und das Admin-Menü selbst lassen sich von hier nicht stoppen.
