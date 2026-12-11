---
order: 3
---

# Die Apps

Was jede App für Spieler macht, welche Grenzen gelten und was das Team darf. Die Grenzen stellst du in `config.lua` ein, siehe [Konfiguration](./configuration.md). Jede App prüft ihre Anfragen auf dem Server: Die Seite sagt nur, was der Spieler möchte.

## Das Handy selbst

- **Sperrbildschirm:** Datum, Uhrzeit und das neueste Banner. Ein Klick öffnet den Home-Bildschirm. Zwei Buttons schalten die Taschenlampe ein und aus und öffnen die Kamera-App. `Config.Look.lockScreen = false` überspringt ihn.
- **Home-Bildschirm:** die Apps aus `Config.Apps`, vier pro Reihe, und die vier Apps aus `Config.Dock` unten. Rote Zahlen auf den Symbolen zählen, was neu ist: ungelesene Nachrichten, neue Matches, neue Aktivität in Picta und Squawk und ungelesene Nachrichten in Shade.
- **Banner:** Eine Nachricht, ein verpasster Anruf, eingegangenes Geld oder ein neuer Notruf erscheint als Banner mit dem Symbol der App. Ein Tippen öffnet die App. Banner spielen den Benachrichtigungston.
- **Anrufe:** Ein Anruf, der klingelt oder läuft, erscheint über jeder App und überspringt den Sperrbildschirm. Während eines Anrufs hält der Charakter das Handy am Ohr.

Ein Spieler im Flugmodus bekommt keine Anrufe, Nachrichten oder Banner und kann weder anrufen noch schreiben. Nachrichten, die ihm in der Zeit geschickt werden, warten auf ihn, wenn er ihn ausschaltet.

## Telefon und Kontakte

Eine App mit drei Reitern: **Anrufliste**, **Kontakte** und **Ziffernblock**. Das Telefon-Symbol öffnet den Ziffernblock, das Kontakte-Symbol die Kontaktliste.

- **Ziffernblock:** eine Nummer eintippen und anrufen.
- **Anrufliste:** jeder Anruf, eingehend und ausgehend, mit einem Filter für verpasste Anrufe. Zeilen lassen sich einzeln oder alle auf einmal löschen. Ein Charakter behält `Config.Calls.history` Anrufe.
- **Kontakte:** Vor- und Nachname, Nummer, E-Mail und Fraktion, mit einer Suche und der eigenen Karte des Spielers oben. Ein gespeicherter Name erscheint überall, wo die Nummer erscheint: in Anrufen, der Anrufliste, Chats und Bannern. Ein Charakter behält `Config.Contacts.max` Kontakte.
- Aus einem Kontakt oder einer Nummer heraus ruft ein Spieler an, öffnet den Chat, schickt seine Position als Nachricht oder öffnet die Bank-App mit dem Namen des Kontakts.

Ein Anruf erreicht einen Spieler, der online ist, ein Handy hat, den Flugmodus aus hat und in keinem anderen Anruf ist. Sonst hört der Anrufer, dass die Nummer nicht erreichbar ist, und auf der anderen Seite erscheint der Anruf als verpasst. Ein Anruf klingelt `Config.Calls.ringSeconds` Sekunden. Die Sprache läuft über pma-voice: Beide Spieler treten für den Anruf einem eigenen Voice-Kanal bei. Mit pma-voice nimmt Stummschalten den Spieler aus dem Voice-Kanal des Anrufs, bis er die Stummschaltung aufhebt. In der Zeit hört er also auch nichts.

## Nachrichten

Chats zwischen zwei Nummern, die neuesten zuerst, mit einer Suche.

- **Text:** bis zu `Config.Messages.maxLength` Zeichen, mit einer kurzen Wartezeit zwischen zwei Nachrichten (`cooldown`).
- **Position:** Der Server liest, wo der Spieler steht. Ein Tippen auf die Nachricht setzt den Wegpunkt.
- **Foto:** ein Foto aus der Galerie. Siehe [Fotos](./photos.md).

Ein Chat gehört den beiden Nummern. Einen Chat löschen blendet ihn nur auf einer Seite aus: Die andere Seite behält ihn. Nachrichten, die älter als `keepDays` sind, werden gelöscht. Eine Nachricht an eine Nummer, die niemand hat, erscheint als gesendet, aber niemand bekommt sie (oder sie wird mit `refuseUnknown = true` abgelehnt).

Andere Scripts schreiben Spielern mit dem Export `SendMessage`, zum Beispiel ein Mechaniker, der sagt, dass das Auto fertig ist. Siehe [Exports](./customization.md#server-exports).

## Notizen

Eine Liste von Notizen mit Titel und Text, die neuesten zuerst, mit einer Suche. Zurückgehen speichert die Notiz. Jeder Charakter hat seine eigenen Notizen, bis zu `Config.Notes.maxNotes`.

## Einstellungen

| Einstellung | Was sie macht |
|-------------|---------------|
| Persönliche Informationen | Name, Geburtsdatum, Geschlecht, Beruf, Telefonnummer und Fraktion des Charakters, mit einem Bild (`Open.GetAvatar`, sonst das Standardgesicht). |
| Flugmodus | Keine Anrufe, Nachrichten oder Banner. |
| Benachrichtigungen | `Aus`: keine Banner und kein Benachrichtigungston. |
| Face-ID | Die Bank-App öffnet mit einem kurzen Face-ID-Scan. |
| Klingeltöne | Der Klingelton, der Benachrichtigungston und die Lautstärke. |
| Hintergrundbilder | Die Bilder von Sperrbildschirm und Home-Bildschirm. |

Die Einstellungen werden pro Charakter auf dem Server gespeichert.

## Bank

Das Bankguthaben des Charakters, der Name auf der Karte und die Liste der Transaktionen, mit einer Suche und einem Filter (Auszahlung, Einzahlung, eingehend, ausgehend).

**Geld überweisen:** Der Spieler tippt Vor- und Nachname des Empfängers und den Betrag. Der Server sucht den Charakter mit diesem Namen, online oder nicht (`Config.Bank.offline`). Ein Name, den zwei Charaktere teilen, wird mit dem Hinweis abgelehnt, die genaue Schreibweise zu erfragen. Der Betrag muss zwischen `minTransfer` und `maxTransfer` liegen, und ein Spieler darf es innerhalb von `window` Sekunden `transfers` Mal versuchen. Der Empfänger bekommt ein Banner, wenn er online ist.

Die Liste zeigt die eigenen Überweisungen des Handys, die Zeilen, die andere Scripts mit dem Export `AddBankTransaction` hinzufügen, und, solange di_banking läuft, die Einzahlungen, Auszahlungen und Überweisungen von dort.

## LifeInvader

Die Anzeigen, die gerade laufen, die neuesten zuerst, mit einem Filter für Angebote und Gesuche. Jede Anzeige zeigt ihren Text, ihr Alter und ihren Kontakt. Ein Button ruft die Nummer der Anzeige an oder schreibt ihr.

Die Anzeigen kommen von di_lifeinvader. Eine Anzeige gibt man in dessen Büro oder per Befehl auf, nicht auf dem Handy. Ohne di_lifeinvader bleibt die App leer. Für ein anderes Anzeigen-Script siehe [Anpassung](./customization.md#lifeinvader).

## Notruf

Notrufe an die Dienste aus `Config.Dispatch.services`.

- **Jeder Spieler:** wählt einen Dienst, schreibt, was passiert ist, und schickt den Notruf ab. Der Server fügt Name, Nummer und Position hinzu. „Deine Notrufe“ zeigt die eigenen Notrufe mit ihrem Zustand: offen, angenommen (von wem) oder erledigt. Ein Spieler wartet `cooldown` Sekunden zwischen zwei Notrufen und hat höchstens `maxOpen` offene Notrufe.
- **Mitglieder eines Dienstes:** wechseln in die Arbeitsansicht ihres Dienstes. Sie listet offene, angenommene und erledigte Notrufe. Ein Mitglied nimmt einen Notruf an, schließt ihn ab, wenn er erledigt ist, und setzt einen Wegpunkt dorthin. Zwei Mitglieder können denselben Notruf nicht annehmen. Mitglieder bekommen ein Banner für jeden neuen Notruf (`notifyMembers`).

Wer Mitglied ist: die Jobs der Zeile des Dienstes, im Dienst bei `duty = true` (`Open.IsDispatchMember`). Notrufe bleiben `keepMinutes` Minuten und liegen nur im Speicher des Servers.

Andere Scripts schicken Notrufe mit dem Export `SendDispatch`, zum Beispiel einen Überfallalarm. Das [Polizei-Tablet](../police-tablet/apps.md#leitstelle) zeigt dieselben Notrufe: Ein Notruf, der auf einem Tablet angenommen oder abgeschlossen wird, ändert sich sofort auf jedem Handy, und umgekehrt.

## Fraktion

Der Job des Spielers, oder auf Qbox und QBCore seine Gang mit `Config.Faction.source = 'gang'`: Name, Bild und Mitglieder, die Mitglieder, die online sind, zuerst. Ein Tippen auf ein Mitglied ruft es an oder schreibt ihm.

**Verwalten:** Ein Chef-Rang, oder ein Mitglied mit dem Recht zu verwalten, verwaltet die Mitglieder unter dem eigenen Rang:

- **Rang:** bis zum eigenen Rang. Das Mitglied bekommt ein Banner.
- **Gehalt:** ein Betrag bis `maxPayday`, oder leer für das Gehalt des Rangs. Das Handy speichert es, dein Gehalts-Script zahlt es aus (`GetFactionPayday`).
- **Rechte:** Lager, Bank und Verwalten. Das Handy speichert die Rechte für Lager und Bank für deine Lager- und Bank-Scripts (`HasFactionRight`). Das Recht zu verwalten öffnet die Verwaltungsseite.
- **Entlassen:** setzt das Mitglied auf `dismissJob` (oder `dismissGang`). Das Mitglied bekommt ein Banner.

Mitglieder, die online sind, ändern sich sofort über das Framework. Mitglieder, die offline sind, ändern sich auf Qbox, QBCore und ESX in der Datenbank (`Open.FactionSetGrade`, `Open.FactionDismiss`). Auf QBCore und ESX wird die Änderung nur geschrieben, solange das Mitglied den Job oder die Gang noch hat. Auf Standalone lassen sich Mitglieder, die offline sind, nicht ändern.

## Funk

Ein Feld für die Frequenz mit **Verbinden** und **Verlassen**, Favoriten und der Art zu sprechen.

- Frequenzen liegen zwischen `Config.Radio.min` und `max`. Reservierte Bereiche stehen nur ihren Jobs oder Gangs offen.
- **Push-to-Talk:** Der Spieler hält die Funktaste von pma-voice (standardmäßig die linke Alt-Taste). Sprachaktivierung wird abgelehnt, außer bei `voiceActivation = true`.
- Der Spieler wird aus der Frequenz genommen, wenn er stirbt oder am Boden ist (`leaveOnDeath`), kein Handy mehr hat (`leaveWithoutPhone`), den Job eines reservierten Bereichs verliert oder das Funk-Item verliert (`Config.Radio.item`). Der Server prüft das alle `checkSeconds`.

## Übersicht

Drei Listen: die Fahrzeuge, Häuser und Lagerhallen, die dem Spieler gehören. Jeder Eintrag hat einen Button für den Wegpunkt und eine Seite mit den Personen, die einen Schlüssel haben.

| Liste | Woher sie standardmäßig kommt |
|-------|-------------------------------|
| Fahrzeuge | di_garage, wenn es läuft, sonst `player_vehicles` von Qbox und QBCore oder `owned_vehicles` von ESX. Der Wegpunkt führt zum Fahrzeug, wenn es draußen ist, und zu seiner Garage, wenn es geparkt ist. Ein abgeschlepptes Fahrzeug bekommt keinen Wegpunkt. Auf QBCore ohne di_garage zählt ein Fahrzeug mit Depotpreis (`depotprice` über 0) oder von der Polizei beschlagnahmt (`state = 2`) als abgeschleppt. Ohne di_garage bekommt ein Fahrzeug, das in einer Garage von qb-garages steht, keinen Wegpunkt („Der Ort ist nicht bekannt.“): qb-garages verrät anderen Scripts nichts über seine Garagen. |
| Häuser | qbx_properties, qb-houses oder esx_property, mit den Bewohnern und den Fahrzeugen in der Hausgarage. |
| Lagerhallen | Nichts. Es gibt kein verbreitetes Lagerhallen-Script: Fülle `Open.OverviewWarehouses` mit deinem. |

**Schlüssel:** Auf Qbox kommen die Schlüsselinhaber eines Hauses von qbx_properties und die eines Fahrzeugs, das draußen steht, von qbx_vehiclekeys. Auf QBCore kommen die Schlüsselinhaber eines Hauses von qb-houses und die eines Fahrzeugs von qb-vehiclekeys (nur Spieler, die online sind). Der Besitzer nimmt einen Schlüssel mit **Entfernen** zurück. Schlüssel von esx_property und qb-houses werden am Haus selbst zurückgenommen.

Jede Liste lässt sich aus deinen eigenen Scripts lesen, siehe [Anpassung](./customization.md#übersicht).

## Export

Was Export-Händler gerade für Waren zahlen: eine Zeile pro Ware mit Bild, Namen, einer optionalen zweiten Zeile (zum Beispiel, wo man sie verkauft) und dem Preis. Das Handy zeigt nur die Preise: Kaufen und Verkaufen gehören zu einem Export-Script. Standardmäßig kommt die Liste aus `Config.Export.items`, siehe [Konfiguration](./configuration.md#export). Ein Export-Script gibt seine eigenen Preise über `Open.GetExportPrices` weiter, siehe [Anpassung](./customization.md#export).

## Kamera und Galerie

Die Kamera macht ein Foto der Spielansicht mit der hinteren oder der vorderen Kamera, und der Server lädt es hoch. Die Galerie zeigt die Fotos des Charakters, die neuesten zuerst. Ein Foto lässt sich ansehen, an einen Kontakt oder eine Nummer schicken oder löschen. Schon verschickte Fotos bleiben in ihren Chats.

Wie die Kamera funktioniert und wie du den Upload einrichtest: [Fotos](./photos.md).

## Picta

Ein Foto-Feed. Ein Spieler legt zuerst ein Profil an: einen Namen, ein Handle (3 bis 20 Buchstaben, Ziffern, `_` oder Punkte), eine Bio und ein Bild.

- **Feed:** Beiträge der Personen, denen er folgt, oder von allen (Entdecken). Beiträge laden seitenweise beim Scrollen.
- **Beitrag:** ein Foto aus der Galerie mit Bildunterschrift. Likes und Kommentare.
- **Suche:** Personen nach Name oder @Handle.
- **Aktivität:** Likes, Kommentare und neue Follower, mit einem Banner.
- **Profil:** Beiträge, Follower und gefolgte Profile.

Der Autor löscht seine eigenen Beiträge und Kommentare. Der Besitzer eines Beitrags löscht auch die Kommentare darunter.

## Squawk

Kurze Beiträge, die jeder Spieler liest. Ein Profil hat einen Anzeigenamen, ein Handle (3 bis 15 kleine Buchstaben, Ziffern oder `_`), eine Bio und ein Bild.

- **Start:** „Für dich“ zeigt jeden Beitrag, „Gefolgt“ die Beiträge der Personen, denen ein Spieler folgt.
- **Beiträge:** Text bis `textMax` Zeichen und ein Foto aus der Galerie. Antworten, Likes und Reposts. `@handle` benachrichtigt dieses Profil, `#tag` macht ein Thema.
- **Suche:** Beiträge, #Tags und Personen.
- **Aktivität:** Antworten, Likes, Reposts, Erwähnungen und neue Follower. Die Arten aus `Config.Squawk.banners` zeigen auch ein Banner.

Der Autor löscht seine eigenen Beiträge. Beiträge, die älter als `keepDays` sind, werden gelöscht.

## Amora

Eine Dating-App. Ein Spieler legt ein Profil an: Fotos aus der Galerie, Name, Alter, wer er ist, wen er sehen möchte und ein paar Worte über sich.

- **Entdecken:** ein Stapel von Profilen, die zuletzt aktiven zuerst. Like oder Nope. Ein weggewischtes Profil kommt nach `passDays` wieder.
- **Matches:** Zwei Spieler, die sich gegenseitig geliked haben, bekommen ein Match und einen Chat. Nur Matches können schreiben, und die Telefonnummer bleibt privat.
- **Entmatchen:** löscht den Chat für beide. Sie begegnen sich nicht wieder.
- **Melden:** Fake-Profil, anstößiger Inhalt, Spam oder etwas anderes. Wer meldet, sieht dieses Profil nie wieder. Bei `reportsToHide` Meldungen verschiedener Spieler wird das Profil verborgen, bis das Team es ansieht.
- **Profil verbergen:** Niemand Neues sieht es. Matches und Chats bleiben.
- **Profil löschen:** Fotos, Matches und Chats werden endgültig gelöscht.

## Shade

Anonyme Chaträume.

- **Neuer Raum:** ein Raum mit einem optionalen Namen und einem zufälligen Code aus sechs Zeichen. Wer den Code kennt, kann beitreten.
- **Alias:** Jedes Mitglied schreibt unter einem Alias, den der Server bildet („Raven 47“), in diesem Raum jedes Mal derselbe. Niemand sieht einen Namen oder eine Nummer.
- Nachrichten verschwinden nach `Config.Shade.hours`. Banner für neue Nachrichten zeigen nie den Text.
- Wenn das letzte Mitglied geht, werden der Raum und seine Nachrichten gelöscht.
- Zu viele falsche Codes innerhalb von zehn Minuten (`joinAttempts`), und das Beitreten muss warten.

Mit `Config.Shade.item` braucht Shade ein Item, zum Beispiel eine Wegwerf-SIM. Wer was geschrieben hat, erreicht trotzdem `Open.Log` auf dem Server, für das Team.

## Team

Zum Team gehören Spieler mit dem Ace `di_phone.staff` oder die Admins von di_core (`Open.IsStaff`).

| App | Was das Team darf |
|-----|-------------------|
| Picta | Jeden Beitrag, jeden Kommentar und jedes Profilbild entfernen. |
| Squawk | Jeden Beitrag und jedes Profilbild entfernen. Ein Handle aus `Config.Squawk.reserved` nehmen. |
| Amora | Eine Seite **Meldungen** im eigenen Profil: die gemeldeten Profile mit Anzahl und Gründen. Die Meldungen verwerfen (ein verborgenes Profil erscheint wieder), ein einzelnes Foto entfernen oder das ganze Profil mit Matches und Chats entfernen. Der Besitzer bekommt ein Banner. |
| Shade | Keine Werkzeuge in der App. Jeder Raum, jeder Alias und jede Nachricht erreicht `Open.Log`. |

Jedes Entfernen durch das Team erreicht `Open.Log` mit dem Teammitglied, für deine Logs.
