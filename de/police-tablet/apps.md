---
order: 3
---

# Die Apps

Was jede App des Tablets für die Beamten macht. Eine Abteilung sieht nur die Apps ihrer Zeile in `Config.Departments`, und ein Button erscheint nur, wenn der Rang des Beamten ihn benutzen darf. Den Rang jeder Aktion legst du in `Config.Grades` fest, siehe [Ränge](#ränge).

## Die #ID

Jede Person und jedes Fahrzeug bekommt eine Nummer des Tablets, sobald sie zum ersten Mal angezeigt werden, zum Beispiel `#5412`. Sie bleibt gleich und steht auf dem Profil. Wer `#5412` in eine Suche tippt, öffnet genau diese Person oder dieses Fahrzeug, auch wenn die Suche sonst mehr Zeichen bräuchte.

## Personen

Die **Personensuche** findet Personen nach Vor- und Nachname (Groß- und Kleinschreibung egal) oder nach `#ID`. Eine Suche braucht mindestens `Config.Limits.search` Zeichen und zeigt bis zu 30 Personen mit Name, `#ID`, Geschlecht, Geburtsdatum und Status. Auf Qbox, QBCore und ESX liest sie jeden Charakter des Frameworks, online oder nicht. Auf Standalone kennt sie jeden Spieler, der auf den Server kam, während das Tablet lief, unter seinem FiveM-Namen.

Ein Klick auf eine Zeile öffnet das Profil der Person.

### Das Profil

| Teil | Was er zeigt |
|------|--------------|
| Foto | Das Fahndungsfoto, oder "Kein Bild". |
| Vorname, Nachname, Geburtsdatum, Geschlecht | Aus dem Framework. |
| ID | Die `#ID` des Tablets. |
| Status | Gesucht (rot) oder Nicht gesucht (grün). |
| Beruf | Der Job, den die Person gerade hat, solange sie online ist, sonst der gespeicherte. |
| Telefonnummer | Die Nummer von di_phone, solange es läuft, sonst die des Frameworks. `-`, wenn es keine gibt. |
| Lizenzen | Eine Kachel pro Zeile von `Config.Licenses`. Eine vorhandene Lizenz leuchtet. |

Die Buttons rechts:

| Button | Was er macht | Rang |
|--------|--------------|------|
| Status ändern | Schreibt die Person zur Fahndung aus oder hebt die Fahndung auf. | `status` |
| Fahrzeuge | Die Fahrzeuge, die die Person besitzt. Ein Klick öffnet ein Fahrzeug. | `search` |
| Akte vergeben | Öffnet das Anklage-Panel. | `charges`, oder `editCharges`, solange die offene Akte Anklagepunkte hat |
| Lizenz entnehmen | Entzieht Lizenzen. | `licenses` |

### Die offene Akte

Eine Person hat höchstens eine offene Akte. Sie zeigt ihre Nummer, das Datum, an dem sie eröffnet wurde, die Summe ihrer Strafen mit der Zahl der Anklagepunkte und die Summe ihrer Haftzeit. Darunter eine Zeile pro Anklagepunkt: das Gesetz, seine Strafe, seine Haftzeit und der Beamte, der ihn vergeben hat.

- **Akte vergeben** (oder der Stift an der offenen Akte) öffnet das Anklage-Panel. Es listet die Gesetze nach Kategorie, mit einer Suche und einem Reiter "Bereits ausgewählt". Ein Streifen oben fasst die Anklagepunkte, die Strafe und die Haftzeit der Auswahl zusammen. Hake die Gesetze an, die die Person gebrochen hat, und drück **Akte vergeben**. Ohne offene Akte eröffnet der erste Anklagepunkt eine neue. Ein Beamter, der nur den Rang `charges` hat, kann Gesetze hinzufügen, aber keine abwählen; einer mit nur `editCharges` kann nur abwählen.
- **Zurückziehen** neben einem Anklagepunkt nimmt ihn nach einem zweiten Klick wieder aus der Akte. Rang `editCharges`.
- **Akte schließen** schließt die Akte nach einem zweiten Klick. Sie wandert in den Aktenverlauf und lässt sich danach nicht mehr ändern. Eine Akte ohne Anklagepunkte wird stattdessen gelöscht. Rang `closeFile`.

Zwei Beamte können gleichzeitig an derselben Akte arbeiten. Beim Speichern kommt nur hinzu oder fällt weg, was dieser Beamte geändert hat. Anklagepunkte, die ein anderer Beamter in der Zwischenzeit erfasst hat, bleiben in der Akte.

Ein Anklagepunkt behält den Namen, die Strafe und die Haftzeit seines Gesetzes so, wie sie beim Vergeben waren. Die Person bekommt eine Nachricht, wenn gegen sie Anklagepunkte erfasst werden, solange sie online ist (`Config.NotifyTarget.charges`).

> [!IMPORTANT]
> Anklagepunkte zu vergeben verhängt keine Strafe und keine Haft. Das Tablet hält sie fest und ruft `Open.OnCharges` auf, wo deine Rechnungs- und Gefängnis-Scripts übernehmen, siehe [Anpassung](./customization.md#strafen-und-haft).

### Status

**Status ändern** öffnet ein Panel mit der Wahl Nicht gesucht oder Gesucht, einem Titel (nötig, bis zu `Config.Limits.title` Zeichen) und einem Grund (optional, bis zu `Config.Limits.reason` Zeichen). Jede Änderung ist ein Eintrag im Statusverlauf, auch wenn der Status gleich bleibt, zum Beispiel für einen neuen Grund. Eine gesuchte Person erscheint in der App Gesucht.

### Lizenzen

**Lizenz entnehmen** zeigt die Kacheln der Lizenzen, die die Person hat. Wähle eine oder mehrere und drück **Entnehmen**. Jede entzogene Lizenz ist ein Eintrag im Statusverlauf, und die Person bekommt eine Nachricht, solange sie online ist (`Config.NotifyTarget.licenses`). Das Tablet entzieht Lizenzen nur, es vergibt nie welche.

### Bemerkung

Eine freie Notiz der Beamten zu der Person, bis zu `Config.Limits.remark` Zeichen. Beamte mit dem Rang `remark` bearbeiten sie und drücken **Speichern**; ein leerer Text entfernt sie. Alle anderen lesen sie.

### Fahndungsfoto

**Foto machen** im Fotofeld richtet eine Kamera auf das Gesicht der Person und speichert das Bild als ihr Fahndungsfoto. Rang `photo`. Die Person muss online sein und höchstens `Config.Photos.distance` Meter vom Beamten entfernt stehen, und ein Beamter wartet `Config.Photos.cooldown` Sekunden zwischen zwei Fotos. Der Button erscheint nur, solange Fahndungsfotos eingerichtet sind, siehe [Fahndungsfotos](./configuration.md#fahndungsfotos).

### Die beiden Verläufe

| Verlauf | Was er enthält |
|---------|----------------|
| Aktenverlauf | Jede geschlossene Akte: Nummer, Datum, Beamter, Zahl der Anklagepunkte und die Summe der Strafen. Das Auge öffnet die Akte mit jedem Anklagepunkt, den Strafen und der Haftzeit. |
| Statusverlauf | Jede Statusänderung (mit Titel und Grund) und jede entzogene Lizenz, die neuesten zuerst. Das Auge öffnet den Eintrag. |

Die beiden Verläufe zeigen zusammen die 50 neuesten Einträge einer Person.

## Fahrzeuge

Die **Fahrzeugsuche** findet Fahrzeuge nach Kennzeichen oder nach `#ID`. Auf Qbox und QBCore findet sie sie auch nach Modell, zum Beispiel "buffalo". Bis zu 30 Fahrzeuge erscheinen mit Name, `#ID`, Kennzeichen, Besitzer und Status. Sie findet die Fahrzeuge mit Besitzer aus dem Framework (`player_vehicles` von Qbox und QBCore, `owned_vehicles` von ESX, di_garage auf Standalone) und jedes Kennzeichen, das das Tablet schon kennt, zum Beispiel eines, das ein Blitzer zur Fahndung ausgeschrieben hat.

Das Profil zeigt Name, Kennzeichen, `#ID`, Farbe, Modell, Status und Besitzer des Fahrzeugs. Ein Klick auf den Besitzer öffnet sein Profil, wenn die Abteilung die Personen-App hat. **Status ändern** funktioniert wie bei einer Person: Es ist eine Polizei-Aktion und braucht deshalb den Rang `status` und die Personen-App. Der Fahrzeugverlauf listet jede Statusänderung. Ein Fahrzeugprofil öffnet auch aus der Fahrzeugliste einer Person.

## Gesucht

Jede gesuchte Person und jedes gesuchte Fahrzeug, in zwei Listen, die letzte Änderung zuerst (bis zu 100 je Liste). Ein Klick öffnet das Profil: eine Person mit der Personen-App, ein Fahrzeug mit der Fahrzeug-App.

## Gesetze

Das Strafgesetzbuch aus `Config.Laws`: jedes Gesetz mit Strafe und Haftzeit. Eine Kategorie über der Liste filtert sie; ein zweiter Klick zeigt wieder jedes Gesetz.

## Leitstelle

Die Notrufe der Notruf-App von di_phone. Die App erscheint nur, solange di_phone läuft und der Beamte Mitglied in mindestens einem seiner Notruf-Dienste ist. Bleibt einem Beamten dadurch keine App, zum Beispiel in einer Abteilung, deren einzige App der Notruf ist, während di_phone gestoppt ist, öffnet sich das Tablet nicht und sagt ihm das.

Die Notrufe eines Dienstes stehen in drei Listen: Offen, Angenommen und Abgeschlossen, die neuesten zuerst. Jeder Notruf zeigt Name und Nummer des Anrufers, die Uhrzeit, den Text und wer ihn übernommen hat. Wer Mitglied in mehr als einem Dienst ist, wechselt oben zwischen ihnen.

| Button | Was er macht |
|--------|--------------|
| Annehmen | Übernimmt einen offenen Notruf. Unter "Übernommen von" steht dann der Name des Beamten. |
| Route | Setzt den Wegpunkt dorthin, wo der Notruf herkam. |
| Schließen | Schließt einen angenommenen Notruf ab. Ein offener Notruf muss erst angenommen werden. |

Es sind dieselben Notrufe wie in der App auf dem Handy. Ein Notruf, der auf einem Tablet angenommen wird, ist sofort auf jedem Handy und jedem Tablet angenommen, und umgekehrt. Neue Notrufe und Änderungen erscheinen, solange das Tablet offen ist. Die Notrufe liegen in di_phone: Sie bleiben `Config.Dispatch.keepMinutes` lang im Speicher (in der Konfiguration von di_phone) und sind nach einem Neustart von di_phone weg. Für die Leitstelle auf dem Tablet braucht man kein Handy im Inventar.

## Mitarbeiter

Jedes Mitglied des eigenen Jobs des Beamten: Name, Rang, online oder offline, im oder außer Dienst. Mitglieder, die online sind, stehen oben, dann nach Rang, der höchste zuerst. Mit der Personen-App öffnet ein Klick auf ein Mitglied sein Profil.

Mitglieder, die offline sind, kommen aus dem Framework: der Tabelle `players` von Qbox und QBCore (der Hauptjob eines Charakters) und der Tabelle `users` von ESX. Auf Standalone enthält die Liste nur die Mitglieder, die online sind.

## Ränge

Welcher Schlüssel aus `Config.Grades` welche Aktion schützt:

| Schlüssel | Standard | Schützt |
|-----------|----------|---------|
| `open` | 0 | Das Öffnen des Tablets. Jede Anfrage. Leitstelle, Mitarbeiter und Gesetze brauchen nichts weiter. |
| `search` | 0 | Personensuche, Fahrzeugsuche, Profile, die Fahrzeuge einer Person, Verlaufseinträge, die App Gesucht. |
| `charges` | 0 | Anklagepunkte zur offenen Akte hinzufügen. |
| `editCharges` | 2 | Anklagepunkte aus der offenen Akte zurückziehen. |
| `closeFile` | 2 | Die offene Akte schließen. |
| `status` | 0 | Status ändern bei einer Person oder einem Fahrzeug (nur mit der Personen-App). |
| `licenses` | 2 | Lizenz entnehmen. |
| `photo` | 0 | Foto machen. |
| `remark` | 0 | Die Bemerkung schreiben. |

`charges`, `editCharges`, `closeFile`, `status`, `licenses`, `photo` und `remark` sind Polizei-Aktionen: Eine Abteilung ohne die Personen-App kann keine davon, egal welche Ränge sie hat. Eine Abteilung kann mit `grades` eigene Ränge festlegen, siehe [Konfiguration](./configuration.md#ränge).
