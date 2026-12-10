---
order: 25
icon: i-lucide-hammer
---

# Crafting

Crafting (`di_crafting`) stellt Werkbänke auf deinen Server, an denen Spieler aus Materialien Items herstellen. Ein Spieler wählt ein Rezept und eine Menge und startet einen Auftrag. Der Auftrag läuft auf der Uhr des Servers, und die Items warten an der Werkbank, bis der Spieler sie abholt.

## Funktionen

- Werkbänke aus einer Liste in `config.lua`, jede mit eigenen Rezepten, einem Prop, einem Blip und einem Tasten-Hinweis oder ox_target / qb-target. Das Script kommt ohne Werkbänke, Rezepte und Items: Du baust deine eigenen, und jede Tabelle in `config.lua` hat ein vollständiges Beispiel zum Kopieren.
- Mengen: Ein Stück dauert die Zeit des Rezepts, eine Menge von 4 dauert viermal so lange. Die Materialien der ganzen Menge werden beim Start des Auftrags genommen.
- Aufträge laufen auf der Uhr des Servers: auch bei geschlossenem Bildschirm, wenn der Spieler offline ist, und über einen Neustart hinweg. Eine Nachricht sagt dem Spieler, wann ein Auftrag fertig ist.
- Fertige Items warten an der Werkbank, bis der Spieler sie abholt: ins Inventar oder in den Kofferraum eines eigenen Fahrzeugs, das an der Werkbank parkt (di_inventory, ox_inventory und qb-inventory).
- Ein laufender Auftrag lässt sich abbrechen. Der Spieler bekommt jedes Material zurück.
- Werkzeuge, die gebraucht, aber behalten werden, und Baupläne, die ein Rezept freischalten. Ein Werkzeug kann sich abnutzen: Jedes hergestellte Stück senkt seine Haltbarkeit, und mit einem kaputten Werkzeug startet kein Auftrag.
- Eigene Items in `Config.Items`: di_core fügt sie deinem Inventar hinzu, wo das Inventar es erlaubt, und schreibt einen fertigen Eintrag zum Einfügen in die Konsole, wo nicht.
- Öffentliche Werkbänke oder Werkbänke nur für Jobs, Gangs (mit Rängen) oder für den, der ein Schlüssel-Item trägt. Auch ein einzelnes Rezept lässt sich auf Jobs oder Gangs beschränken.
- Ein Auftrag pro Rezept und Werkbank und eine Grenze offener Aufträge pro Spieler.
- Der Server prüft jede Anfrage: die Entfernung, den Zugang, die Materialien, die Grenze der Aufträge und dass ein Auftrag nur einmal abgeholt oder abgebrochen wird.
- Hooks für deine eigenen Regeln und Logs. Exports, um eine Werkbank zu öffnen und Werkbänke aus anderen Scripts hinzuzufügen.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md) 0.5.0 oder neuer, die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone. Mit einem älteren di_core sagt die Konsole das einmal beim Start, und bis du es aktualisierst, nutzen sich Werkzeuge nie ab, es werden keine Kofferräume angeboten und `Config.Items` kommt nicht in dein Inventar.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql). Crafting speichert die Aufträge in einer eigenen Tabelle, die beim ersten Start angelegt wird.
- Ein Inventar, das di_core unterstützt: di_inventory, ox_inventory, qs-inventory, qb-inventory auf QBCore oder das ESX-Standardinventar. Die Materialien und die Produkte sind Items.

Optional:

| Ressource | Was sie hinzufügt |
|-----------|-------------------|
| `ox_target` oder `qb-target` | Werkbänke öffnen sich über das Target statt über den Tasten-Hinweis. |

Die Lieferung in den Kofferraum eines eigenen Fahrzeugs klappt mit jedem Inventar, dessen Kofferräume di_core füllen kann: di_inventory, ox_inventory und qb-inventory. Mit qs-inventory und dem ESX-Standardinventar gehen die Produkte in die Taschen.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_crafting`.
2. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql`, `di_core` und deinem Inventar:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_crafting
```

3. Starte deinen Server neu. Die Tabelle wird beim ersten Start angelegt. Ohne Werkbänke und Rezepte sagt die Konsole das einmal:

```bash
[di_crafting] config.lua has no benches and no recipes yet (Config.Stations, Config.Recipes). The documentation explains how to add them (crafting/configuration.md).
```

4. Bau deine Werkbänke und Rezepte in `config.lua`, siehe [Deine erste Werkbank](#deine-erste-werkbank). Trag die Items, die sie brauchen, in `Config.Items` ein, oder nutze Items, die dein Inventar schon hat, siehe [Items](./items.md). Starte `di_crafting` neu.

Kommst du von einem Test-Build mit den alten fertigen Werkbänken: Aufträge der Werkbänke `workbench` und `mechanic` bleiben in der Tabelle und warten, bis eine Werkbank mit derselben `id` wieder da ist.

Ein Fehler in einer Werkbank oder einem Rezept in `config.lua` steht in der Serverkonsole. Diese Werkbank oder dieses Rezept wird weggelassen, der Rest läuft weiter. Etwa 15 Sekunden nach dem Start nennt die Konsole außerdem jedes Item der Rezepte, das dein Inventar noch nicht kennt. Items aus `Config.Items` fehlen in dieser Zeile: Die nennt di_core selbst.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Deine erste Werkbank

`config.lua` enthält ein Beispiel pro Tabelle, als Kommentar: drei Items, eine öffentliche Werkbank in den Werkstätten in Cypress Flats und ein Rezept. Kopiere jeden Block zwischen die Klammern seiner Tabelle, entferne das `-- ` am Anfang jeder Zeile und ändere die Werte:

```lua
Config.Items = {
    my_material = { label = 'My Material', weight = 100 },
    my_tool = { label = 'My Tool', weight = 500, durability = true, description = 'Wears a little with every use.' },
    my_product = { label = 'My Product', weight = 250, description = 'Made at a workbench.' },
}

Config.Stations = {
    {
        id = 'my_bench',
        label = 'Workbench',
        coords = vec4(896.10, -2121.40, 30.46, 85.0),
        prop = { model = 'prop_tool_bench02' },
        blip = { sprite = 446, color = 5, scale = 0.7 },
        recipes = { 'my_product' },
    },
}

Config.Recipes = {
    my_product = {
        item = 'my_product',
        amount = 1,
        description = 'Made from two materials.',
        time = 30,
        max = 5,
        ingredients = { { 'my_material', 2 } },
        tools = { { 'my_tool', 1, wear = 5 } },
    },
}
```

Zwei `my_material` und ein `my_tool` ergeben ein `my_product` in 30 Sekunden, bis zu 5 auf einmal. Jedes hergestellte Stück senkt die Haltbarkeit des Werkzeugs um 5. Gib den Items eigene Namen und Labels, oder lass `Config.Items` leer und nutze Items, die dein Inventar schon hat. Jedes Feld erklärt [Konfiguration](./configuration.md).

Die Namen der Werkbänke, die Labels der Items und die Beschreibungen der Rezepte schreibst du selbst in `config.lua`. Schreib sie auf Deutsch, wenn dein Server deutsch ist.

> [!IMPORTANT]
> Stell dich im Spiel an den Ort einer Werkbank und nimm seine Koordinaten für `coords`. Der Ort des Beispiels ist ein Ausgangspunkt: Prüfe, ob der Prop auf deiner Karte gut steht.

## Eine Werkbank benutzen

1. Geh zur Werkbank und drücke `E` (oder nutze dein Target daran). Der Bildschirm öffnet sich.
2. Die linke Seite listet die Rezepte der Werkbank. Jede Zeile zeigt das Produkt, eine kurze Beschreibung und die Zeit für ein Stück. Tippe in die Suche, um ein Rezept über seinen Namen oder über ein Material oder Werkzeug zu finden.
3. Klick ein Rezept an. Die Karte **Benötigte Materialien** zeigt jedes Material und Werkzeug mit dem, was du hast, und dem, was die Menge braucht (`3 / 4`). Ein Werkzeug hat ein kleines Werkzeug-Zeichen: Es bleibt bei dir.
4. Stell die Menge mit `-` und `+` ein. Daneben steht die Zeit für die ganze Menge.
5. Optional, mit einem Inventar mit Kofferräumen: Parkt eines deiner eigenen Fahrzeuge an der Werkbank, zeigt sich seine Kachel unter der Karte. Klick sie an, damit das Produkt in seinen Kofferraum kommt. Klick sie noch einmal an für dein Inventar.
6. Drücke **Herstellen**. Die Materialien werden sofort genommen und der Auftrag startet.

Solange der Auftrag läuft, zeigt das Rezept **In Arbeit...**, der Ring um das Bild füllt sich und die Restzeit zählt herunter. Du kannst den Bildschirm schließen und weggehen. Ist der Auftrag fertig, sagt dir eine Nachricht Bescheid, auch wenn du offline warst (dann beim nächsten Login).

7. Komm zurück zur Werkbank und öffne sie. Das Rezept zeigt **Fertig**. Drücke **Produkt abholen**: Die Items kommen in dein Inventar oder in den Kofferraum des Fahrzeugs, das du gewählt hast. Ist das Fahrzeug weg oder sein Kofferraum voll, erscheint die Schaltfläche **Ins Inventar holen**. Antwortet der Kofferraum nicht rechtzeitig, siehst du `Keine Antwort vom Server.`: Der Auftrag wartet an der Werkbank, bis die Antwort kommt, und ist dann im Kofferraum oder wieder an der Werkbank zum Abholen.

Um einen laufenden Auftrag abzubrechen, wähle sein Rezept und drücke **Abbrechen**, dann innerhalb von 3 Sekunden **Sicher?**. Jedes Material kommt zurück. Einen fertigen Auftrag kannst du nicht abbrechen: Hol ihn ab.

`Escape` schließt den Bildschirm. Er schließt sich auch, wenn du dich von der Werkbank entfernst oder stirbst.

> [!NOTE]
> Ein Auftrag gehört zu seiner Werkbank. Hol ihn an der Werkbank ab, an der du ihn gestartet hast.

## Wenn etwas abgelehnt wird

Eine Ablehnung erscheint als kurzer Hinweis auf dem Bildschirm, oder als Benachrichtigung, wenn sich die Werkbank nicht öffnet. Die häufigsten:

| Meldung | Warum |
|---------|-------|
| Das darfst du nicht benutzen. | Die Werkbank oder das Rezept ist einem Job oder einer Gang vorbehalten, oder braucht ein Schlüssel-Item, das der Spieler nicht trägt. |
| Stell dich an die Werkbank, um etwas herzustellen. | Der Spieler steht zu weit von der Werkbank weg. |
| Dir fehlen die Materialien dafür. | Von einem Material ist nicht genug für die Menge da. |
| Dir fehlt das Werkzeug dafür. | Ein Werkzeug fehlt. |
| Dein Werkzeug ist abgenutzt. Besorg dir ein neues. | Ein Werkzeug des Rezepts nutzt sich ab, und das des Spielers steht bei 0. Die Karte zeigt das schon vor dem Start in Gelb. |
| Dafür brauchst du den Bauplan. | Das Rezept braucht einen Bauplan, den der Spieler nicht trägt. Die Karte zeigt das schon vor dem Start in Gelb. |
| Für dieses Rezept gibt es schon einen Auftrag. Hol ihn zuerst ab oder brich ihn ab. | Ein Auftrag pro Rezept und Werkbank. |
| Du hast zu viele Aufträge. Hol zuerst einen ab. | Der Spieler hat `Config.Orders.max` Aufträge, laufende und fertige, über alle Werkbänke, die es gerade gibt. |
| Nicht genug Platz im Inventar. Mach Platz, um ihn abzuholen. | Das Produkt des ganzen Auftrags passt nicht. Der Auftrag bleibt und wartet. |
| Mach Platz im Inventar, um die Materialien zurückzubekommen. | Ein Abbruch braucht Platz für jedes Material. |
| Das Fahrzeug steht nicht mehr an der Werkbank. | Das gewählte Fahrzeug ist weggefahren. **Ins Inventar holen** wird angeboten. |
| Nicht genug Platz im Kofferraum. | Das Produkt passt nicht in den Kofferraum. **Ins Inventar holen** wird angeboten. |
| Deine letzte Lieferung ist noch unterwegs. Versuch es gleich noch einmal. | Ein Abholen in einen Kofferraum hat nicht rechtzeitig eine Antwort bekommen. Bis der Kofferraum antwortet, lässt sich der Auftrag weder abholen noch abbrechen. Danach ist er im Kofferraum oder wieder an der Werkbank. |
| Dieses Rezept gibt es hier nicht mehr. | Das Rezept wurde von der Werkbank entfernt. Ein Auftrag davon lässt sich trotzdem abholen oder abbrechen. |

Jeder Text steht in `locales/en.lua` und `locales/de.lua`, siehe [Anpassung](./customization.md#sprachen).

## Seiten

- [Konfiguration](./configuration.md): Werkbänke, Rezepte, Zugang, Aufträge, Fahrzeuge und jede Einstellung.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events, die Tabelle und der Bildschirm.
- [Items](./items.md): `Config.Items`, was jedes Inventar damit macht, und Bilder.
