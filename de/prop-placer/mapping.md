---
order: 2
---

# Mapping

Der Team-Modus ist für dein Mapping-Team. Öffne ihn mit `/propplacer` (oder deiner Taste, siehe [Tasten](./README.md#tasten)). Wer ihn öffnen darf und welche Werkzeuge jeder bekommt, steht in [Team-Zugang und Rechte](./configuration.md#team-zugang-und-rechte). Das Recht, das ein Werkzeug braucht, steht in seinem Abschnitt.

## Projekte

Jedes Team-Prop gehört zu einem Projekt. Ein Projekt ist eine benannte Sammlung von Props, Gruppen, Türen und ausgeblendeten Map-Objekten. Der Editor arbeitet immer an einem offenen Projekt, das die Info-Leiste zeigt.

| Stand | Wer die Props sieht |
|-------|---------------------|
| Entwurf | Nur Teammitglieder, die dieses Projekt im Editor offen haben. Ein neues Projekt startet als Entwurf. |
| Live | Alle, solange **Sichtbar** an ist. |
| Exportiert | Die Props stecken in einer `.ymap`-Datei. Das Projekt lässt sich nicht ändern, bis du die Props zurückholst. Siehe [Ymap-Export](#ymap-export). |

Ein Projekt gehört außerdem zu dem Routing-Bucket, in dem es angelegt wurde. Seine Props sehen nur Spieler in diesem Bucket.

Das Projekt `General` wird beim ersten Start als Live-Projekt angelegt. Fehlt es bei einem Start, wird es neu angelegt.

Öffne **Projekte** (Recht `place`):

- **Neues Projekt**: Gib einen Namen ein (höchstens 64 Zeichen, einmalig, beginnt nicht mit `zone:`). Das Projekt startet als Entwurf und öffnet sich.
- Die Liste zeigt jedes Projekt mit seinem Stand, der Zahl seiner Props und wann es zuletzt geändert wurde. Öffne ein Projekt für sein Untermenü:

| Zeile | Was sie macht | Recht |
|-------|---------------|-------|
| **Öffnen** | Du arbeitest ab jetzt an diesem Projekt. | `place` |
| **Umbenennen** | Ein neuer Name. | `place` |
| **Sichtbar** | Aus versteckt ein Live-Projekt vor allen außer den Teammitgliedern, die es offen haben. | `publish` |
| **Gesperrt** | An: Nichts im Projekt lässt sich ändern oder löschen. | `publish` |
| **Veröffentlichen** | Nur bei Entwürfen, mit Rückfrage. Der Entwurf geht für alle live. Vorher wird ein Schnappschuss `auto: publish` gespeichert. | `publish` |
| **Als Entwurf duplizieren** | Kopiert Props, Gruppen, Türen und ausgeblendete Map-Objekte in einen neuen Entwurf namens `<Name> Kopie`, im selben Bucket, und öffnet ihn. | `place` |
| **Schnappschuss speichern** | Siehe [Schnappschüsse](#verlauf-und-schnappschüsse). | `history` |
| **Projekt löschen** | Löscht das Projekt mit seinen Props, Gruppen, Türen, ausgeblendeten Map-Objekten, dem Verlauf und den Schnappschüssen. Bei mehr als 50 Props musst du den Namen eintippen. Ein gesperrtes Projekt lässt sich nicht löschen. | `delete` |

Nach dem Veröffentlichen ist jede Änderung sofort live. Um ein Live-Projekt im Verborgenen zu überarbeiten, dupliziere es als Entwurf, arbeite an der Kopie, veröffentliche sie und lösche oder verstecke das alte.

## Platzieren

Öffne **Platzieren** (Recht `place`). Bevor du tippst, stehen dort **Favoriten**, **Zuletzt platziert** (bis zu 20) und die [Kategorien](./configuration.md#kategorien), die du sehen darfst. Drück `TAB` und tipp, um zu suchen:

- Die Suche geht durch die Props deiner Kategorien (Name, Suchwörter, Modellname) und, mit [`Config.Props.search`](./configuration.md#props), durch jedes platzierbare Objekt des Spiels: 16.541 Namen aus dem Grundspiel und den DLCs. Aus der Liste des Spiels erscheint nichts, bevor du tippst.
- Jedes Wort, das du tippst, muss vorkommen. Akzente zählen nicht.
- Props der Kategorien kommen zuerst, dann die Namen des Spiels. Namen, die mit deinem ersten Wort beginnen, stehen vor dem Rest.
- Die Ergebnisse kommen in Seiten zu `Config.Props.results` (50). **Mehr Ergebnisse** zeigt die nächste Seite.
- Namen, die dein Spiel nicht hat (zum Beispiel ein DLC-Prop auf einem älteren Spiel-Build), bleiben draußen.

In einer Prop-Zeile startet `Enter` das Platzieren, links oder rechts markiert sie als Favoriten. Wenn du über eine Zeile fährst, wechselt das Prop an deinem Zeiger. Favoriten und zuletzt platzierte Props werden pro Spieler gespeichert. Welche Teile das Menü zeigt, legt `Config.Props.parts` fest.

Beim Platzieren folgt eine durchscheinende Kopie des Props (der Geist) deinem Mauszeiger. Sie liegt mit ihrer Unterseite auf der Fläche unter dem Zeiger, und rastet in x und y im Raster ein. Ein grüner Umriss heißt, das Prop lässt sich setzen. Ein roter heißt, es würde abgelehnt (zum Beispiel, weil es zu weit weg ist).

- Ein Klick setzt das Prop ab. Du setzt dasselbe Prop so lange, bis du `X` drückst.
- Das Mausrad dreht das Prop um den Winkelschritt.
- `Bild auf` und `Bild ab` heben und senken es um den Rasterschritt (0,05 m, wenn das Raster aus ist).
- `Shift` gibt feine Schritte: 1° und 0,01 m.

Ein Prop, das nicht in der Liste des Spiels steht, zum Beispiel eines, das eine andere Ressource streamt, setzt du über seinen genauen Namen: Tipp den ganzen Namen, dann erscheint die Zeile `Modell <Name> platzieren`, sobald dein Spiel das Modell hat (die Ressource, die es streamt, läuft). Das braucht `Config.Props.custom`, und jeder Spieler braucht das Modell. Der Server lehnt Modelle aus `Config.Models.block` ab, und mit gesetztem `Config.Models.allowOnly` jedes Modell, das weder auf dieser Liste noch in einer Kategorie steht. Diese Regeln gelten für jedes Modell, das das Team setzt, auch beim Kopieren und Einfügen.

Mit dem Recht `categories` legt `K` die ausgewählte Zeile des Menüs **Platzieren** in eine Kategorie, die im Spiel angelegt wurde, oder in eine neue. **Platzieren > Kategorien verwalten** legt diese Kategorien an, ändert und löscht sie. Siehe [Kategorien aus dem Spiel](./configuration.md#kategorien-aus-dem-spiel).

Ein gesetztes Team-Prop gehört dem Teammitglied, das es gesetzt hat. Um Props anderer Teammitglieder zu verschieben, zu ändern oder zu löschen, brauchst du das Recht `editOthers`. Das gilt auch, um sie zu gruppieren oder eine Gruppe aufzulösen, die sie enthält.

## Auswählen und bearbeiten

Klick auf ein Prop, um es auszuwählen. `Strg` und Klick fügt weitere hinzu. `X` hebt die Auswahl auf. **In der Nähe** zeigt die Props im Umkreis von 40 m um die Kamera (höchstens 60): `Enter` wählt eins aus (`Strg` fügt hinzu), rechts fliegt die Freecam hin.

**Auswahl** enthält:

| Zeile | Was sie macht |
|-------|---------------|
| **Position** | Je eine Zeile für x, y und z: `Enter` oder ein Klick tippt die Zahl ein. Nur ein Prop. |
| **Drehung** | Je eine Zeile für Nicken (x), Rollen (y) und Richtung (z) in Grad: `Enter` oder ein Klick tippt die Zahl ein. Nur ein Prop. |
| **Gizmo** | Das Gizmo an oder aus (auch `G`). |
| **Auf den Boden setzen** | Setzt die Auswahl auf das, was darunter liegt (auch `Ende`). |
| **An der Fläche ausrichten** | Setzt die Auswahl auf die Fläche darunter und dreht sie passend dazu. |
| **Kollision** | Das Prop hält Spieler und Fahrzeuge auf. Standardmäßig an. |
| **Fixiert** | Standardmäßig an. Aus: Das Prop hat Physik und kommt in jedem Spiel selbst zur Ruhe. |
| **Unsichtbar** | Eine Sperre: Kollision ohne Bild. Der Editor zeichnet ihre Box. |
| **Sichtweite** | Ab wie vielen Metern das Prop zu sehen ist: 10 bis `Config.Stream.radius`, in Schritten von 10. Standard `Config.Stream.lod`. |
| **Licht** | Nur ein Prop. Licht an, Art (Punkt oder Spot), Rot, Grün, Blau (0–255), Reichweite (0,5–50 m), Stärke (0,1–50), Kegelwinkel bei einem Spot (5–120°), dann **Übernehmen**. |
| **Tür** | Nur ein Prop, Recht `doors`. Siehe [Türen](#türen). |
| **Gruppe** | Auswahl gruppieren, aus der Gruppe nehmen, Gruppe auflösen (die Props bleiben), ganze Gruppe auswählen. |
| **In Projekt verschieben** | Die Auswahl wandert in ein anderes Projekt. |
| **Duplizieren** | Eine Kopie folgt dem Zeiger, ein Klick setzt sie ab. |
| **Kopieren** | Kopiert die Auswahl. `V` fügt sie am Zeiger ein. |
| **Reihe** | Kopien in einer Linie entlang der Seite des Props: Anzahl 2–200, der Abstand startet bei der Breite des Props plus 5 cm. |
| **Raster** | Kopien in Reihen und Spalten: je 1–50, mit einem Abstand in x und y. |
| **Kreis** | Kopien im Kreis, jede nach außen gedreht: Anzahl 2–200, Radius (Standard 3 m). |

**Reihe**, **Raster** und **Kreis** öffnen ein Menü mit einer Zeile je Zahl: Links und rechts ändern sie, `Enter` oder ein Klick tippt sie ein. **Kopien erstellen** setzt sie.
| **Löschen** | Löscht die Auswahl, Recht `delete`. Auch die Taste `Entf`. |
| **Auswahl aufheben** | Hebt die Auswahl auf. |

Eine Anfrage enthält höchstens `Config.Editor.batch` Props (200). Eine größere Reihe, ein größeres Raster oder Einfügen wird abgelehnt mit `Das sind zu viele Props auf einmal.`

### Das Gizmo

Das Gizmo ist das eigene Editor-Gizmo des Spiels: Pfeile verschieben die Auswahl, Ringe drehen sie. `R` wechselt zwischen Verschieben und Drehen, `L` zwischen Welt- und eigenen Achsen. Halte die rechte Maustaste, um dich kurz umzusehen. Was das Gizmo liefert, rastet im Rasterschritt und im Winkelschritt ein.

Das Gizmo nutzt eine Native, die Cfx als nicht für den direkten Gebrauch gedacht markiert. Wenn sie auf deinem Spielstand nicht klappt, sagt der Editor das und arbeitet ohne Gizmo weiter: Platzieren mit dem Zeiger und die Feinschritt-Tasten können alles.

### Feinschritte

Der Ziffernblock verschiebt und dreht die Auswahl um einen Schritt pro Druck und wiederholt, solange du die Taste hältst:

- `Num 8`, `2`, `4`, `6`: nach vorn, hinten, links, rechts. Die Richtung folgt der Kamera, eingerastet auf die nächste Weltachse.
- `Num 9` und `3`: nach oben und unten.
- `Num 7` und `1`: drehen. `Num 5` wechselt die Achse: z, x, y.

Der Schritt ist der Rasterschritt und der Winkelschritt, oder 0,01 m und 1° mit `Shift`. Beim Loslassen wird die Bewegung als ein Schritt zum Rückgängigmachen gespeichert.

### Einrasten

Unter **Einstellungen** stehen der Rasterschritt (`0`, `0,05`, `0,1`, `0,25`, `0,5`, `1` m, Standard `0,1`) und der Winkelschritt (`0`, `1`, `5`, `15`, `45`, `90`°, Standard `15`). `0` schaltet das Einrasten aus. **An Flächen ausrichten** lässt `Ende` die Auswahl auch passend zur Fläche drehen. Die Listen kommen aus `Config.Editor.grid` und `Config.Editor.angles`. Deine Einstellungen werden pro Spieler gespeichert.

### Freecam

`H` schaltet die Freecam an. Der Ped bleibt, wo er stand.

- Rechte Maustaste gehalten: umsehen.
- `W`, `A`, `S`, `D`: fliegen. `E` hoch, `Q` runter.
- `Shift`: schneller (`Config.Freecam.fast`), `Strg`: langsamer (`Config.Freecam.slow`).
- Das Mausrad stellt das Tempo ein (1–80), solange du nicht platzierst. Es steht auch unter **Einstellungen > Freecam-Tempo**.

Die Kamera darf sich `Config.Freecam.maxDistance` Meter (300) vom Ped entfernen. Props im Umkreis von `Config.Editor.reach` Metern (60) um die Kamera lassen sich bearbeiten.

### Messen

**Einstellungen > Messen**: Klick auf zwei Punkte. Die Info-Leiste zeigt den Abstand und den Höhenunterschied.

### Rückgängig und wiederholen

`Z` nimmt deinen letzten Schritt zurück, `Y` wiederholt ihn. Der Editor merkt sich `Config.Editor.undo` Schritte (50). Sie verfallen, wenn du den Editor schließt. Rückgängig wird abgelehnt mit `Jemand hat das inzwischen geändert. Es wurde nichts geändert.`, wenn ein anderer Bearbeiter das Prop seitdem geändert hat.

## Verlauf und Schnappschüsse

Öffne **Verlauf** (Recht `history`) für das offene Projekt.

- **Letzte Änderungen** zeigt die Änderungen mit dem, der sie gemacht hat, und wann. `Enter` macht genau diese Änderung rückgängig. Das klappt nur, solange das Prop noch so ist, wie diese Änderung es hinterlassen hat. Sonst wird nichts geändert und du siehst die Meldung über die gleichzeitige Änderung.
- **Ältere Änderungen** blättert in Schritten von 50 zurück.
- **Schnappschüsse** speichert das ganze Projekt (Props, Gruppen, Türen, ausgeblendete Map-Objekte) unter einem Namen und stellt einen Schnappschuss mit Rückfrage wieder her.

Beim Wiederherstellen wird zuerst der aktuelle Stand als `auto: before restore` gespeichert, dann wird der Inhalt des Projekts ersetzt. Wiederhergestellte Props bekommen neue Nummern. Das Script speichert außerdem `auto: publish` vor dem Veröffentlichen und `auto: before export` vor einem Export, der die Props ersetzt.

Der Verlauf hält `Config.History.days` Tage (30). Ältere Einträge werden beim Start und alle 6 Stunden entfernt. Schnappschüsse bleiben, bis ihr Projekt gelöscht wird. Bei einem gesperrten oder exportierten Projekt lässt sich nichts wiederherstellen oder rückgängig machen. Rückgängig aus dem Verlauf und Schnappschüsse gehen nur bei Team-Projekten, nicht bei den Props von Zonen.

## Türen

Eine Tür lässt sich abschließen und öffnen. Es gibt zwei Arten:

- Eine **gesetzte Tür**: ein gesetztes Prop mit einem Türmodell. Wähle es aus, öffne **Tür** (Recht `doors`) und drück **Zur abschließbaren Tür machen**. Die Kategorie **Türen und Tore** der `categories.lua` enthält Türmodelle. Nach 1,5 s warnt der Editor mit `Das Türsystem hat dieses Modell nicht angenommen. Es ist wohl keine Tür.`, wenn das Türsystem des Spiels es nicht angenommen hat.
- Eine **Tür der Map**: Öffne **Türen > Tür der Map abschließbar machen** (Recht `worldDoors`) und klicke dann auf die Tür, höchstens 30 m entfernt. `Rücktaste` bricht ab. Mit den Tasten: Zeige mit dem Zeiger auf die Tür und drücke `Enter` auf der Zeile.

Eine neue Tür übernimmt `Config.Doors.locked` (abgeschlossen) und `Config.Doors.distance` (2 m). **Türen > Türen in der Nähe** zeigt die Türen im Umkreis von 50 m (höchstens 40). Das Tür-Untermenü:

| Zeile | Was sie macht |
|-------|---------------|
| **Name** | Steht im Hinweis, höchstens 48 Zeichen. Ein leerer Name löscht ihn. |
| **Abgeschlossen** | Der Zustand. Eine Änderung wirkt wie das Benutzen der Tür: Das Paar folgt, das automatische Abschließen startet und `di_propplacer:doorState` kommt. |
| **Schließt wieder ab nach** | Automatisches Abschließen: 0–3600 s in Schritten von 5. `0` ist aus. |
| **Abstand zum Benutzen** | 0,5–10 m. |
| **Wer die Tür benutzen darf** | Ein [Filter](./configuration.md#filter). Eine neue Tür startet mit `{ admin = true }`. |
| **Mit der nächsten Tür koppeln** / **Entkoppeln** | Koppelt die Tür mit der nächsten Tür im Umkreis von 6 m. Ein Paar schließt und öffnet sich gemeinsam. |
| **Speichern** | Speichert die Änderungen. |
| **Schloss entfernen** | Die Tür ist nicht mehr abschließbar. Das Prop bleibt. |

Die Tür eines gesetzten Props folgt ihrem Prop, wenn du es verschiebst, und verschwindet, wenn das Prop gelöscht wird. Gesetzte Tür-Props sind nie fixiert, damit sie aufschwingen können.

Spieler benutzen eine Tür mit `E` innerhalb ihres Abstands zum Benutzen, oder über das Target, wenn eines läuft (`Config.Doors.interaction`). Den Hinweis sehen nur Spieler, die die Tür benutzen dürfen. Der Server prüft Zugriff und Abstand noch einmal. Mit `Config.Doors.saveState = true` überlebt der Zustand einen Neustart.

### Türen mit ox_doorlock

Mit `Config.Doors.system = 'auto'` (oder `'ox_doorlock'`) und laufendem ox_doorlock entsteht eine neue Tür in ox_doorlock, unter dem Namen `di_pp_<Nummer>`. Ab dann gehört sie ox_doorlock: eigener Hinweis, eigener Zustand, eigene Zugriffsprüfung. Der Hinweis des Prop Placer, `Open.CanUseDoor` und die Prüfung des Abstands gelten für sie nicht.

Der Zugriffsfilter wird als `groups` von ox_doorlock übergeben (Jobs und Gangs mit ihren Rängen), als `characters` (Identifier ohne `:`, plus der Besitzer der Zone) und als `items`. Die Teile `ace`, `admin` und `public` gibt es dort nicht. Sie fallen weg. Ein neuer Besitzer einer Zone oder ein geänderter Filter `doors` wird sofort übergeben.

ox_doorlock schließt seine Türen selbst automatisch ab. Jede Änderung des Zustands, die es meldet, erreicht die Spiele und löst `di_propplacer:doorState` aus, siehe [Events](./customization.md#events).

Türen, die vor dem Start von ox_doorlock entstanden sind, bleiben eingebaute Türen. Türen in ox_doorlock, deren Prop-Placer-Tür es nicht mehr gibt, werden entfernt, wenn ox_doorlock startet.

## Ausgeblendete Map-Objekte

**Map-Objekte ausblenden** (Recht `hide`) blendet Objekte aus, die zur Map gehören.

- **Objekt der Map ausblenden**: Wähle es aus und klicke dann auf das Objekt, höchstens 60 m entfernt. `Rücktaste` bricht ab. Das Modell wird im Umkreis von 0,5 m um diesen Punkt ausgeblendet.
- **Ausgeblendet in der Nähe** zeigt die ausgeblendeten Objekte um dich herum (höchstens 50), benannt nach ihrem Modell-Hash. `Enter` zeigt eines wieder.

Ein ausgeblendetes Map-Objekt gehört zum offenen Projekt. Es ist ausgeblendet, solange die Props des Projekts zu sehen sind: nur für seine Bearbeiter, solange es ein Entwurf oder nicht sichtbar ist, und für alle, sobald es live ist. Es ist nur im Bucket des Projekts ausgeblendet. Ein gesperrtes oder exportiertes Projekt kann keine Objekte aus- oder einblenden.

## Ymap-Export

**YMAP** schreibt Props in die Map-Ressource (`Config.Ymap.resource`, Standard `di_propplacer_maps`), als zwei Dateien:

- `stream/<Name>.ymap`: die binäre Datei, die das Spiel lädt.
- `xml/<Name>.ymap.xml`: dieselbe Map für CodeWalker. Sie wird nicht gestreamt.

**Exportieren** (Recht `export`):

| Zeile | Was sie macht |
|-------|---------------|
| **Was** | Das ganze Projekt, die Gruppe der Auswahl oder die Auswahl. |
| **Dateiname** | Startet mit dem Namen des Projekts. Buchstaben, Ziffern, `_` und `-`, höchstens 48 Zeichen. |
| **Props durch die Datei ersetzen** | Nur beim ganzen Projekt. Siehe unten. |
| **Datei schreiben** | Schreibt sie. Fragt nach, bevor eine Datei mit demselben Namen überschrieben wird. |

Hält die Datei, die du überschreibst, noch Props eines anderen Projekts, kommen diese Props zurück ins Script und ihr Projekt wird wieder live. Du siehst `Die Props von "<Projekt>" lagen in <Name>.ymap und sind zurück im Script.`

Lichter und unsichtbare Props kommen nie in eine Datei: Eine `.ymap` hat keinen Platz für sie. Ausgeblendete Map-Objekte auch nicht. Der Editor sagt dir, wie viele von jedem draußen geblieben sind.

Die neue Datei lädt, wenn die Map-Ressource neu startet: Drück **Maps neu laden** (Recht `reloadMaps`, mit Rückfrage) oder starte den Server neu. Neu laden führt `ensure di_propplacer_maps` aus und braucht die `add_ace`-Zeile aus der [Installation](./README.md#installation). Jeder Spieler bekommt dabei einen kurzen Ruckler.

> [!CAUTION]
> Ohne **Props durch die Datei ersetzen** bleiben die Props im Script und die Datei enthält eine Kopie. Sobald die Datei auf demselben Server lädt, steht jedes Prop doppelt. Nutze das, um eine Map auf einen anderen Server mitzunehmen, oder ersetze die Props.

**Props durch die Datei ersetzen** übergibt das Projekt an die Datei:

1. Ein Schnappschuss `auto: before export` wird gespeichert.
2. Die Datei wird geschrieben und das Projekt wird **Exportiert**. Seine Props lassen sich nicht mehr ändern.
3. Bis die Map-Ressource die Datei lädt, zeigt das Script die Props weiter. Nach dem Neuladen zeigt die Datei sie und das Script hört auf.
4. Türen auf exportierten Props bleiben als Türen der Map abschließbar.
5. Lichter und unsichtbare Props bleiben im Script.

**Props zurückholen** (Recht `export`) geht nur bei einem exportierten Projekt. Jedes andere wird abgelehnt mit `Dieses Projekt ist in keiner ymap.` Es leert die Datei, gibt die Props an das Script zurück und macht das Projekt wieder live. Lade die Maps neu, damit der alte Inhalt der Datei verschwindet.

**Dateien** zeigt jede geschriebene Datei mit der Zahl ihrer Objekte und ob sie geladen ist. `Enter` entfernt eine Datei: Eine leere tritt an ihre Stelle, und Props, die diese Datei ersetzt hat, kommen ins Script zurück.

Die `.ymap` enthält von jedem Prop das Modell, die Position, die Drehung und die Sichtweite. Tür-Props und nicht fixierte Props werden als dynamisch geschrieben, die anderen als statisch.

## Import

**YMAP > .ymap.xml importieren** (Recht `import`) liest eine `.ymap.xml` von CodeWalker:

1. Leg die Datei in `di_propplacer_maps/import/`. Dieser Ordner wird nicht gestreamt.
2. Gib den Dateinamen ohne `.ymap.xml` ein.
3. Die Objekte werden ein neuer Entwurf, benannt nach der Datei (`Name (2)`, wenn der Name vergeben ist), in deinem Routing-Bucket. Er öffnet sich.

Der Import lehnt ab:

- eine Datei über 8 MB: `Diese Datei ist zu groß. Eine ymap.xml darf höchstens 8 MB haben.`
- eine Datei mit mehr als `Config.Ymap.maxImport` Objekten (5000): `Diese Datei hat zu viele Props.`
- eine Datei, die das neue Projekt über `Config.Limits.perProject` bringen würde: `Diese Datei hat 6200 Props, ein Projekt darf aber höchstens 5000 haben.`
- eine Datei, die den Server über `Config.Limits.props` bringen würde.

Objekte mit gesperrtem Modell oder ungültiger Position werden übersprungen. Ein Objekt, das nur einen Hash und keinen Modellnamen hat, wird auch gegen `Config.Models.block` und `Config.Models.allowOnly` geprüft. Importierte Props sind fixiert, haben Kollision und behalten die Sichtweite aus der Datei.

## Grenzen

| Einstellung | Standard | Was sie begrenzt |
|-------------|----------|------------------|
| `Config.Limits.props` | 20000 | Props aller Projekte und Zonen zusammen. |
| `Config.Limits.perProject` | 5000 | Props eines Projekts, auch eines importierten. |
| `Config.Limits.perPlayer` | 0 | Props, die ein Teammitglied in Team-Projekten gesetzt hat. `0` heißt keine Grenze. |
| `Config.Limits.requests` | 15 | Anfragen pro Sekunde und Spieler. |
| `Config.Editor.batch` | 200 | Props in einer Anfrage. |

Jedes Spiel baut nur die Props um sich herum: `Config.Stream.radius` Meter (200), höchstens `Config.Stream.maxObjects` (800) gleichzeitig. Siehe [Streaming](./configuration.md#streaming).
