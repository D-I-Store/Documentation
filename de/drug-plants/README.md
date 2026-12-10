---
order: 20
icon: i-lucide-sprout
---

# Drug Plants

Mit Drug Plants (`di_drugplants`) bauen deine Spieler überall auf der Karte Pflanzen an. Ein Samen aus dem Inventar wird mit einer Vorschau gepflanzt, die grün wird, wo eine Pflanze stehen darf. Die Pflanze wächst nach der Uhr, braucht Wasser, verträgt Dünger, und eine kleine Karte an der Pflanze zeigt, wie es ihr geht. Nach der Ernte gibt es Verpackungsrezepte und Abnehmer. Die Sorten sind eine Liste in der Config: Das Script ist nicht an eine Pflanzenart gebunden.

Es sind keine Sorten, Rezepte oder Abnehmer vorgegeben: Jeder Server baut seine eigenen. Die `config.lua` bringt diese Listen leer mit, jede mit einem vollständigen auskommentierten Beispiel, und jede Einstellung mit einem funktionierenden Standardwert.

## Funktionen

- Sorten als Liste: jede mit ihrem Samen, ihrem Ernte-Item samt Menge, einem Modell pro Stufe (so viele Stufen, wie du willst), ihrer Wachstumszeit, der Zeit, die ihr Wasser reicht, und der Angabe, ob sie nachwächst. Die Liste kommt leer, mit einem Beispiel auf spieleigenen Modellen.
- Pflanzen mit einer Vorschau, die dem Blick folgt: grün, wo die Pflanze stehen darf, rot, wo nicht, mit dem Grund. Regeln für den Boden (nur Erde oder überall), erlaubte und verbotene Gebiete, den Abstand zwischen Pflanzen, Pflanzen pro Spieler und einen optionalen Topf.
- Wachstum nach der Uhr: Auf dem Server läuft kein Takt. Ein Neustart kostet nichts, und Hunderte Pflanzen kosten nichts. Eine Pflanze ohne Wasser pausiert und kann daran eingehen, wenn du das einschaltest.
- Qualität von 0 bis 100 %: wie gut die Pflanze gegossen wurde. Sie verändert die Ernte und steht als Stärke mit der Sorte auf dem Item, in jedem Inventar, das Item-Daten speichert. Das Verpacken gibt sie an das verpackte Item weiter.
- Items in einer Liste, `Config.Items`: di_core legt sie auf Qbox, QBCore, ESX und Standalone in deinem Inventar an oder gibt die Einträge zum Einfügen aus.
- Die Pflanzenkarte: Sorte, Stufe, Wachstum, Wasser, Qualität, Dünger, Restzeit und die Schaltflächen zum Gießen, Düngen, Ernten und Ausgraben. Öffnet sich mit einem Tasten-Hinweis oder ox_target / qb-target.
- Wer ernten darf: der Besitzer, der Job oder die Gang des Besitzers, oder jeder. Polizei-Jobs vernichten Pflanzen, mit einem Hook für Beweise und einem für einen Dispatch-Alarm.
- Pflanzen gibt es nur in den Spielen in ihrer Nähe, als lokale Objekte. Der Server führt die Liste und nennt jedem Spiel die Pflanzen in seiner Umgebung, mehr nicht.
- Nach der Ernte: Verpackungsrezepte an Orten, die du festlegst, oder mit einem Tisch-Item, und eine kleine Liste von Abnehmern mit einer Preisspanne pro Item. Beides lässt sich abschalten, mit Hooks für dein eigenes Verkaufs-Script.
- Der Server entscheidet jede Menge, jeden Preis und jede Zeit und prüft jede Anfrage: die Entfernung, die Items, die Rechte und dass an einer Pflanze immer nur einer arbeitet.
- Ein Team-Befehl listet die Pflanzen um dich herum und entfernt sie. Hooks, Exports, englische und deutsche Texte sind dabei.

## Voraussetzungen

- [di_core](../di_core/README.md) 0.5.0 oder neuer, die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone. Mit einem älteren di_core sagt die Konsole das einmal beim Start: Das Script läuft dann mit schlichten Items, legt nichts in deinem Inventar an und zeigt keine Bilder.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql).
- Ein Inventar, das di_core unterstützt: di_inventory, ox_inventory, qs-inventory, qb-inventory (QBCore) oder das ESX-Standardinventar.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_drugplants`.
2. Starte sie in deiner `server.cfg` nach `oxmysql`, `ox_lib`, `di_core` und deinem Framework:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_drugplants
```

3. Starte deinen Server neu. Die Tabelle `di_drugplants` wird beim ersten Start angelegt. Die Konsole sagt, dass die Inhaltslisten noch leer sind, und zeigt, wie viele Pflanzen geladen wurden:

```bash
[di_drugplants] Config.Strains, Config.Packing.recipes, Config.Buyers.goods, Config.Buyers.places are empty: config.lua has one commented example each, the documentation explains every field (Drug Plants, Configuration).
[di_drugplants] 0 plants loaded
```

4. Bau deine erste Sorte, siehe unten. di_core legt die Items aus `Config.Items` in deinem Inventar an oder sagt dir in der Konsole, was du wo einfügen musst (siehe [Items](./items.md)).

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Pflanzenkarte (`html/`, ihr Quellcode in `web/`) ist nie per Escrow geschützt.

## Deine erste Sorte

1. Such in der `config.lua` nach `Config.Strains`. Kopiere das auskommentierte Beispiel `green_leaf`, nimm das `-- ` vor seinen Zeilen weg und gib ihm deinen eigenen Schlüssel, Namen, Samen und dein Ernte-Item.
2. Trag in `Config.Items` oben den Samen und das Ernte-Item ein (die auskommentierten Zeilen des Beispiels zeigen, wie). Wasser, Dünger, Topf, Schere und Packtisch stehen schon drin.
3. Um die Ernte zu verpacken und zu verkaufen, ergänzt du genauso ein Rezept und einen Ort in `Config.Packing` und Waren und einen Ort in `Config.Buyers`. Für die Koordinaten stellst du dich im Spiel an die Stelle und nimmst sie mit einem Koordinaten-Befehl deines Servers.
4. Starte den Server neu. Auf ESX und mit ox_inventory oder qs-inventory folgst du der Konsolenzeile von di_core (noch einmal neu starten oder die ausgegebenen Einträge einfügen), siehe [Items](./items.md).
5. Gib dir den Samen, `plant_water` und `garden_shears`. Stell dich auf eine Wiese und benutze den Samen. Eine durchsichtige Pflanze folgt deinem Blick. Wo sie grün ist, drückst du `E`.
6. Drücke `E` an der Pflanze (oder nutze dein Target an ihr). Die Karte öffnet sich: Die Pflanze ist trocken und wächst noch nicht. Drücke **Gießen**.
7. Mit `growTime = 60` aus dem Beispiel ist die Pflanze nach 60 Minuten Wachstum reif. Einmal Gießen reicht für 50 davon, sie braucht also zweimal Wasser. Wenn auf der Karte **Erntereif** steht, drückst du **Ernten**.

Zum Testen setzt du `growTime` deiner Sorte auf `2`.

## Update von 1.0

Version 1.1 bringt die `config.lua` ohne Sorten, Rezepte und Abnehmer mit und führt `Config.Items` ein. In der Datenbank ändert sich nichts.

- **Behalte deine eigene `config.lua`.** Sie läuft, wie sie ist: Ohne `Config.Items` wird nichts angelegt, und `Config.Quality.metadata = false` lässt die Items schlicht. `Config.Items`, `Config.Quality.unknown` und die neuen Kommentare übernimmst du aus der neuen Datei, wann du willst.
- **Oder nimm die neue `config.lua`.** Kopiere deine `Config.Strains`, `Config.Packing.recipes`, `Config.Packing.places`, `Config.Buyers.goods` und `Config.Buyers.places` mit denselben Sortenschlüsseln hinüber, und trag deine Samen, Ernte-Items, Tüten und verpackten Items in `Config.Items` ein. Fehlt ein Sortenschlüssel, sind seine Pflanzen versteckt (sie bleiben in der Datenbank, eine Konsolenzeile pro Sorte), bis er wieder da ist.
- **Sortennamen.** 1.0 hatte die Namen in `locales/*.lua` (`strain_<Schlüssel>`). Die neuen Dateien haben keine: Kopiere deine Zeilen hinüber, oder lass das `label` der Sorte anzeigen.
- **Items aus 1.0.** Items mit Qualität aus 1.0 (nur ox_inventory) tragen `quality` und den Namen der Sorte. Das Verpacken liest sie weiter; neue Items tragen `potency` und den Schlüssel der Sorte. Schlichte Items zählen mit `Config.Quality.unknown`.
- **di_core.** Bring di_core auf 0.5.0 oder neuer.

## Seiten

- [Items](./items.md): `Config.Items`, wie di_core die Items in jedem Inventar anlegt, Stärke auf den Items und Bilder.
- [Konfiguration](./configuration.md): Sorten und eigene Pflanzenmodelle, Pflanzregeln, Wachstum, die Pflanze, Polizei, Verpacken und Abnehmer.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und die Pflanzenkarte.
