---
order: 26
icon: i-lucide-boxes
---

# Prop Placer

Prop Placer (`di_propplacer`) lässt dich live im Spiel mappen und lässt Spieler ihre eigenen Orte einrichten. Das Script hat zwei Modi:

- **Team-Modus** (`/propplacer`): Dein Team setzt Props überall, während der Server läuft. Gearbeitet wird in Projekten. Ein neues Projekt ist ein Entwurf, den nur seine Bearbeiter sehen. Mit einem Klick auf **Veröffentlichen** geht es für alle live. Projekte lassen sich als echte `.ymap`-Datei exportieren.
- **Spielermodus** (`/decorate`): Spieler richten die Zonen ein, in denen sie bauen dürfen. Sie wählen Props aus deinen Kategorien (oder suchen jedes Prop des Spiels, wo du es erlaubst), zahlen mit Geld oder einem Item und bekommen einen Teil zurück, wenn sie ein Prop wieder entfernen. Housing-Scripts legen diese Zonen über Exports an und verschieben sie.

## Funktionen

- Projekte: Entwürfe, Veröffentlichen, Sichtbar, Gesperrt, Duplizieren, Löschen. Ein Projekt namens `General` gibt es immer.
- Platzieren mit dem Gizmo des Spiels (Pfeile verschieben, Ringe drehen) oder mit dem Mauszeiger: Das Prop folgt dem Zeiger und liegt auf der Fläche auf.
- Das Menü geht mit der Maus und mit den Tasten: auf eine Zeile zeigen, sie anklicken, durch die Zeilen scrollen, ins Suchfeld klicken.
- Einrasten in Raster und Winkel, auf den Boden setzen, an einer Fläche ausrichten, genaue Zahlen per Eingabe, Tasten für Feinschritte, ein Messwerkzeug.
- Eine Freecam für das Team (und für Spieler in ihrer Zone, wenn du es erlaubst).
- Mehrfachauswahl, Gruppen, Kopieren und Einfügen, Reihen, Raster und Kreise.
- Rückgängig und Wiederholen, ein Verlauf jeder Änderung, in dem sich eine einzelne Änderung zurücknehmen lässt, und Schnappschüsse ganzer Projekte.
- Licht: Gib einem Prop ein Punkt- oder Spotlicht, oder setze ein reines Licht.
- Türen: Gesetzte Tür-Props und Türen der Map werden zu abschließbaren Türen, mit Zugriffsregeln, Paaren und automatischem Abschließen. Eingebaut oder über ox_doorlock, wenn es läuft.
- Objekte der Map ausblenden.
- Ein Projekt, eine Gruppe oder eine Auswahl als binäre `.ymap` plus CodeWalker-`.ymap.xml` exportieren. Eine CodeWalker-`.ymap.xml` als neuen Entwurf importieren.
- Zonen für Spieler: Form, Routing-Bucket, wer einrichten darf, wer die Türen benutzen darf, ein Besitzer, Grenzen, erlaubte Kategorien, die Suche, Preise und die Erstattung.
- Eine Suche über jedes platzierbare Objekt des Spiels: 16.541 Namen aus dem Grundspiel und den DLCs. Favoriten und zuletzt platzierte Props.
- Eigene Kategorien: 14 fertige Kategorien mit rund 310 Props und Preisen in der `categories.lua`, und weitere, im Spiel angelegt, ohne Neustart.
- Der Server prüft jede Anfrage: Rechte, Reichweite, Grenzen, die Zone, den Preis und gleichzeitige Änderungen.
- Hooks für eigene Regeln, Zahlungen und Logs. Exports für Housing und andere Scripts. Ein Discord-Webhook, wenn du willst.
- Englische und deutsche Texte sind dabei.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose D.I-Store-Brücke, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Prop Placer speichert alles in eigenen Tabellen, die beim ersten Start angelegt werden.
- `di_propplacer_maps`, die zweite Ressource im Download. Sie streamt die exportierten `.ymap`-Dateien.

Optional:

| Ressource | Was sie hinzufügt |
|-----------|-------------------|
| [ox_doorlock](https://github.com/overextended/ox_doorlock) | Mit `Config.Doors.system = 'auto'` (Standard) entstehen neue Türen in ox_doorlock, solange es läuft. Siehe [Türen](./mapping.md#türen). |
| `ox_target` | Türen öffnen sich über das Target statt über den Tasten-Hinweis (`Config.Doors.interaction`; bei `'auto'` nur ohne di_interact). di_core findet die Target-Ressource. |

## Installation

1. Lege beide Ordner in deinen `resources`-Ordner. Behalte die Namen `di_propplacer` und `di_propplacer_maps`.
2. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`, und gib dem Script das Recht, die Map-Ressource neu zu starten:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_propplacer
ensure di_propplacer_maps

add_filesystem_permission di_propplacer write di_propplacer_maps
add_ace resource.di_propplacer command.ensure allow
```

3. Starte deinen Server neu. Die Tabellen werden beim ersten Start angelegt. Die Konsole zeigt dann `[di_propplacer] ready: 1 projects, 0 props`.

Die Zeile `add_filesystem_permission` erlaubt Prop Placer, die exportierten `.ymap`-Dateien in die Maps-Ressource zu schreiben. Ohne sie lässt FXServer keine Ressource in eine andere schreiben. Fehlt die Zeile, wird ein Export abgelehnt mit `Die ymap konnte nicht geschrieben werden. Die Serverkonsole nennt den Grund.` Prop Placer prüft das bei jedem Start: Darf es nicht schreiben, zeigt die Konsole `ymap exports will fail` und nennt die fehlende Zeile. Die Prüfung legt die Datei `xml/write-check.txt` in der Maps-Ressource ab. Die Zeile zählt nur beim Serverstart, starte den Server also neu, nachdem du sie eingetragen hast.

Die `add_ace`-Zeile erlaubt **Maps neu laden** im Team-Menü, `ensure di_propplacer_maps` auszuführen. Ohne sie lehnt das Menü ab mit `Der Server erlaubt diesem Script nicht, die Maps neu zu starten. Sieh in der Installationsanleitung nach.` Alles andere geht auch ohne. Neue Exporte laden dann beim nächsten Serverstart.

Wenn eine Tabelle nicht angelegt werden kann oder ein Startschritt scheitert, zeigt die Konsole eine rote Zeile und Prop Placer bleibt aus. Anfragen werden dann abgelehnt mit `Der Prop Placer ist noch nicht bereit. Versuch es gleich noch mal.`

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource verschlüsselt (escrowed) ist: `config.lua`, `categories.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Seite (`html/`, ihr Quellcode in `web/`) wird nie verschlüsselt.

> [!IMPORTANT]
> Lass `stream/di_pp_placeholder.ymap` in `di_propplacer_maps` liegen. Eine Ressource mit leerem `stream`-Ordner streamt nichts, also muss die Datei bis zu deinem ersten Export bleiben.

Optional: ein Discord-Webhook für das Log. Trag ihn in die `server.cfg` ein, nie in die `config.lua` (diese Datei erreicht jedes Spiel):

```bash
set di_propplacer_webhook "https://discord.com/api/webhooks/..."
```

## Erste Schritte

1. Komm als Admin auf den Server. Der Team-Modus ist standardmäßig nur für Admins (`Config.Staff.access = { admin = true }`, geprüft mit der Admin-Prüfung von di_core). Auch jedes Recht im Menü ist nur für Admins. Siehe [Team-Zugang und Rechte](./configuration.md#team-zugang-und-rechte).
2. Gib `/propplacer` ein. Der Editor öffnet sich mit dem Projekt `General`, das live ist.
3. Öffne **Projekte** und dann **Neues Projekt**, um an einem Entwurf zu arbeiten, den nur du siehst.
4. Öffne **Platzieren**, tipp einen Namen in die Suche oder wähle eine Kategorie, dann ein Prop. Ein Klick setzt es ab.
5. Wenn der Entwurf fertig ist, öffne das Projekt unter **Projekte** und drück **Veröffentlichen**.

`/propplacer` und `/decorate` öffnen und schließen den Editor. Du kannst beide auf eine Taste legen: Öffne im Pausenmenü **Einstellungen > Tastenbelegung > FiveM** und such die Einträge des Prop Placer. `Config.Staff.key` setzt eine Standardtaste für den Team-Modus, standardmäßig keine.

Spieler öffnen den Spielermodus mit `/decorate`, während sie in einer Zone stehen, die sie einrichten dürfen. Nach der Installation gibt es noch keine Zone. Leg eine in der [config.lua](./configuration.md#zonen) an, im Team-Menü unter **Zonen** oder aus einem Housing-Script, siehe [Einrichten](./decorating.md).

Der Editor öffnet sich nicht, solange der Spieler tot oder am Boden ist, das Pausenmenü offen ist oder `OpenClient.CanOpen` nein sagt. Er schließt sich beim Tod, beim Ausloggen und wenn die Ressource stoppt.

## Das Menü

Das Menü steht am Rand des Bildschirms, mit einer Info-Leiste. Sie zeigt den Modus, das Projekt und seinen Stand (oder die Zone und ihre Anzahl), die Auswahl, die Position, die Drehung, das Einrasten, das Gizmo und das Freecam-Tempo.

| Zeile | Was darin steht | Recht |
|-------|-----------------|-------|
| **Platzieren** | Die Suche über jedes Prop des Spiels, Favoriten, zuletzt platziert und die Kategorien. **Kategorien verwalten** legt Kategorien im Spiel an. | `place` (die Suche: `Config.Props.search`, verwalten: `categories`) |
| **Auswahl** | Position, Drehung, Gizmo, auf den Boden setzen und ausrichten, Optionen, Licht, Tür, Gruppe, in Projekt verschieben, Kopien, Löschen. | `place` |
| **In der Nähe** | Die Props im Umkreis von 40 m um die Kamera (höchstens 60). | |
| **Projekte** | Neues Projekt und die Liste der Projekte, jedes mit Öffnen, Umbenennen, Sichtbar, Gesperrt, Veröffentlichen, Duplizieren, Schnappschuss und Löschen. | `place` |
| **Türen** | Eine Tür der Map abschließbar machen, und die Türen in der Nähe. | `doors` |
| **Zonen** | Neue Zone, Zonen zeigen und jede Zone mit ihren Einstellungen. | `zones` |
| **Map-Objekte ausblenden** | Ein Objekt der Map per Klick ausblenden, und die ausgeblendeten Objekte in der Nähe. | `hide` |
| **YMAP** | Exportieren, Props zurückholen, Dateien, Import und Maps neu laden. | `export`, `import` oder `reloadMaps` |
| **Verlauf** | Schnappschüsse, die letzten Änderungen und ältere Änderungen. | `history` |
| **Einstellungen** | Rasterschritt, Winkelschritt, Ausrichten, Boxen, Zonen, Freecam, Messen, die Tasten. | |

Der Spielermodus zeigt **Platzieren** (die Kategorien der Zone mit Preisen, und die Suche, wo die Zone sie erlaubt), **Auswahl**, **In der Nähe** und **Einstellungen**. Jedes Werkzeug ist in [Mapping](./mapping.md) und [Einrichten](./decorating.md) erklärt.

## Tasten

Jede Taste unten ist eine Tastenbelegung. Jeder Spieler kann sie unter **Einstellungen > Tastenbelegung > FiveM** ändern. Die Standards:

| Belegung | Standard | Was sie macht |
|----------|----------|---------------|
| Team-Modus öffnen | keine (`Config.Staff.key`) | Öffnet und schließt den Team-Modus. |
| Spielermodus öffnen | keine | Öffnet und schließt den Spielermodus. |
| Suche | `TAB` | Sucht im Menü. Ein Klick ins Suchfeld tut dasselbe. |
| In eine Kategorie | `K` | Fügt das ausgewählte Prop des Menüs **Platzieren** einer Kategorie hinzu, die im Spiel angelegt wurde. Recht `categories`. |
| Klick | Linke Maustaste | Platzieren, auswählen, ziehen, und die Zeilen des Menüs. Mit `Strg` zur Auswahl hinzufügen. |
| Rückgängig / Wiederholen | `Z` / `Y` | Deine eigenen Schritte zurücknehmen und wiederholen. |
| Kopieren / Einfügen | `C` / `V` | Die Auswahl kopieren und einfügen. |
| Löschen | `Entf` | Die Auswahl löschen. |
| Auswahl aufheben | `X` | Die Auswahl aufheben oder das Platzieren beenden. |
| Anheben / Absenken | `Bild auf` / `Bild ab` | Das Prop beim Platzieren anheben. |
| Auf den Boden setzen | `Ende` | Die Auswahl auf den Boden setzen (ausgerichtet, wenn **An Flächen ausrichten** an ist). |
| Feinschritt | `Num 8`, `2`, `4`, `6` | Nach vorn, hinten, links, rechts. |
| Feinschritt hoch / runter | `Num 9` / `Num 3` | Nach oben und unten. |
| Drehen | `Num 7` / `Num 1` | Nach links und rechts drehen. |
| Drehachse | `Num 5` | Die Achse zum Drehen wechseln: z, x, y. |
| Freecam | `H` | Freecam an und aus. |
| Gizmo | `G` | Gizmo an und aus. |
| Gizmo-Modus | `R` | Verschieben oder drehen. |
| Gizmo-Achsen | `L` | Welt- oder eigene Achsen. |
| Tür benutzen | `E` | Die Tür, an der du stehst, ab- oder aufschließen. |

Halte `Shift` für feine Schritte: 1° und 0,01 m. Das Mausrad dreht das Prop beim Platzieren (um den Winkelschritt, oder um 5°, wenn der Schritt aus ist). In der Freecam stellt das Mausrad das Tempo ein.

Das Menü selbst nutzt feste Tasten des Spiels: Die Pfeiltasten bewegen und ändern Werte, `Enter` öffnet, `Rücktaste` geht zurück und schließt ganz oben den Editor. `Esc` und das Pausenmenü sind aus, solange der Editor offen ist.

### Maus

Der Mauszeiger ist zu sehen, solange der Editor offen ist.

- Halte die rechte Maustaste, um dich umzusehen. Der Zeiger verschwindet, ein Punkt markiert die Bildmitte.
- Auf dem Menü: Zeigen wählt eine Zeile aus, ein Klick öffnet sie, das Mausrad bewegt durch die Zeilen. Ein Klick auf eine Zeile mit Liste (`<` Wert `>`) zeigt den nächsten Wert, ein Klick auf ihren linken Pfeil den vorigen.
- Ein Klick ins Suchfeld schreibt hinein. Während du tippst, zeigst du auf ein Ergebnis und klickst es an: Der Editor nimmt es und bekommt seine Tasten zurück. `Enter`, `Esc` oder ein Klick neben das Menü gibt die Tasten ebenfalls zurück.
- Überall sonst zielt der Zeiger: Platzieren, Auswählen, Messen und die Türen und Objekte der Map folgen ihm.

Ein Dialog, der nach einer Zahl fragt, hat ein Feld. Zeilen mit mehreren Zahlen (eine Position, eine Drehung, die Kopien von **Reihe**, **Raster** und **Kreis**, die Größe einer Zone) zeigen eine Zeile je Zahl.

## Wenn etwas abgelehnt wird

Der Server beantwortet jede Anfrage. Eine Ablehnung erscheint als Benachrichtigung. Die häufigsten:

| Meldung | Warum |
|---------|-------|
| Dafür hast du nicht das Recht. | Dem Teammitglied fehlt das Recht dieses Werkzeugs in `Config.Staff.rights`. |
| Das darfst du hier nicht. | Kein Team-Zugang, oder der Spieler darf diese Zone nicht einrichten, oder das Prop gehört jemand anderem. |
| Diese Einstellung kann nur das Team ändern. | Ein Spieler wollte Kollision, Fixiert, Unsichtbar, die Sichtweite, ein Licht, einen Raum oder eine Gruppe ändern. |
| Du bist an keinem Ort, den du einrichten kannst. | `/decorate` außerhalb jeder Zone oder in einem anderen Routing-Bucket. |
| Das ist zu weit weg. | Das Prop ist außer Reichweite: `Config.Player.reach` für Spieler, Freecam-Abstand plus `Config.Editor.reach` für das Team. |
| Dieses Projekt ist gesperrt. | Entsperre das Projekt zuerst. |
| Dieses Projekt steckt jetzt in einer ymap. Hol es zurück, um es zu ändern. | Das Projekt wurde mit **Props durch die Datei ersetzen** exportiert. |
| Jemand hat das inzwischen geändert. Es wurde nichts geändert. | Ein anderer Bearbeiter hat das Prop zuerst geändert. |
| Das passt nicht in diesen Ort. | Das Prop würde aus der Zone ragen. |
| Diese Art von Prop ist hier nicht erlaubt. | Die Zone erlaubt diese Kategorie nicht. |
| Dieses Prop darfst du hier nicht platzieren. | Das Prop steht in keiner Kategorie, die der Spieler hier nutzen darf, und weder die Suche noch ein eingetippter Name ist dafür erlaubt. Siehe [Props](./configuration.md#props). |
| Dieser Ort hat schon so viele Props, wie er darf. | Die Grenze der Zone ist erreicht. |
| Du hast nicht genug Geld. | Der Spieler kann den Preis nicht zahlen. |
| Dir fehlt der Gegenstand dafür. | Der Eintrag des Props in seiner Kategorie kostet ein Item, das der Spieler nicht dabei hat. |
| Dieses Modell ist auf diesem Server gesperrt. | Das Modell steht in `Config.Models.block`. |
| Nicht so schnell. | Mehr als `Config.Limits.requests` Anfragen in einer Sekunde. |
| Nicht, solange du am Boden bist. | Der Spieler ist tot oder am Boden. |
| Das Editor-Fenster antwortet nicht. Schließ den Editor und öffne ihn erneut. | Die Menüseite hat nicht geladen oder antwortet nicht mehr. Siehe unten. |

Antwortet die Menüseite nicht, gibt das Spiel ihr die Maus nicht und zeigt diese Meldung. Hört die Seite auf zu antworten, während ein Dialog oder die Suche offen ist, holt sich das Spiel Maus und Tasten nach etwa 6 Sekunden zurück.

Jeder Text steht in `locales/en.lua` und `locales/de.lua`.

## Seiten

- [Mapping](./mapping.md): Projekte, Platzieren, Verlauf, Türen, ausgeblendete Map-Objekte, der ymap-Export und der Import.
- [Einrichten](./decorating.md): Zonen, Preise und Erstattungen, und ein Housing-Beispiel mit den Exports.
- [Konfiguration](./configuration.md): jede Einstellung, die Zugriffsfilter, die Suche und die Kategorien.
- [Anpassung](./customization.md): Hooks, Exports, Events, die Tabellen und der Webhook.
