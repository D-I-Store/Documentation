---
order: 25
icon: i-lucide-hammer
---

# Crafting

Crafting (`di_crafting`) stellt Werkbänke auf deinen Server, an denen Spieler aus Materialien Items herstellen. Ein Spieler wählt ein Rezept und eine Menge und startet einen Auftrag. Der Auftrag läuft auf der Uhr des Servers, und die Items warten an der Werkbank, bis der Spieler sie abholt.

## Funktionen

- Werkbänke aus einer Liste in `config.lua`, jede mit eigenen Rezepten, einem Prop, einem Blip und einem Tasten-Hinweis oder ox_target / qb-target. Zwei Werkbänke und sechs Rezepte sind fertig dabei.
- Mengen: Ein Stück dauert die Zeit des Rezepts, eine Menge von 4 dauert viermal so lange. Die Materialien der ganzen Menge werden beim Start des Auftrags genommen.
- Aufträge laufen auf der Uhr des Servers: auch bei geschlossenem Bildschirm, wenn der Spieler offline ist, und über einen Neustart hinweg. Eine Nachricht sagt dem Spieler, wann ein Auftrag fertig ist.
- Fertige Items warten an der Werkbank, bis der Spieler sie abholt: ins Inventar oder, mit ox_inventory, in den Kofferraum eines eigenen Fahrzeugs, das an der Werkbank parkt.
- Ein laufender Auftrag lässt sich abbrechen. Der Spieler bekommt jedes Material zurück.
- Werkzeuge, die gebraucht, aber behalten werden, und Baupläne, die ein Rezept freischalten.
- Öffentliche Werkbänke oder Werkbänke nur für Jobs, Gangs (mit Rängen) oder für den, der ein Schlüssel-Item trägt. Auch ein einzelnes Rezept lässt sich auf Jobs oder Gangs beschränken.
- Ein Auftrag pro Rezept und Werkbank und eine Grenze offener Aufträge pro Spieler.
- Der Server prüft jede Anfrage: die Entfernung, den Zugang, die Materialien, die Grenze der Aufträge und dass ein Auftrag nur einmal abgeholt oder abgebrochen wird.
- Hooks für deine eigenen Regeln und Logs. Exports, um eine Werkbank zu öffnen und Werkbänke aus anderen Scripts hinzuzufügen.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql). Crafting speichert die Aufträge in einer eigenen Tabelle, die beim ersten Start angelegt wird.
- Ein Inventar, das di_core unterstützt: Die Materialien und die Produkte sind Items.

Optional:

| Ressource | Was sie hinzufügt |
|-----------|-------------------|
| `ox_target` oder `qb-target` | Werkbänke öffnen sich über das Target statt über den Tasten-Hinweis. |
| [ox_inventory](https://github.com/overextended/ox_inventory) | Lieferung in den Kofferraum eines eigenen Fahrzeugs. Mit jedem anderen Inventar gehen die Produkte in die Taschen. |

## Installation

1. Füge die Items der Rezepte in dein Inventar ein. [Items](./items.md) listet sie auf, mit fertigen Einträgen für ox_inventory, qs-inventory, QBCore und ESX. Du kannst auch die Item-Namen in `config.lua` auf Items ändern, die du schon hast.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_crafting`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql`, `di_core` und deinem Inventar:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_crafting
```

4. Starte deinen Server neu. Die Tabelle wird beim ersten Start angelegt.

Ein Fehler in einer Werkbank oder einem Rezept in `config.lua` steht in der Serverkonsole. Diese Werkbank oder dieses Rezept wird weggelassen, der Rest läuft weiter. Etwa 15 Sekunden nach dem Start nennt die Konsole außerdem jedes Item der Rezepte, das dein Inventar noch nicht kennt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Die fertigen Werkbänke

| Werkbank | Wo | Wer | Rezepte |
|----------|----|-----|---------|
| Workbench | Die Werkstätten in Cypress Flats, mit Blip | alle | Lockpick, Screwdriver Set, Bandage, Advanced Lockpick |
| Mechanic Bench | Los Santos Customs in Burton, ohne Blip | Job `mechanic` | Repair Kit, Advanced Repair Kit |

| Rezept | Materialien pro Stück | Werkzeug | Ergibt pro Stück | Zeit pro Stück | Größte Menge |
|--------|-----------------------|----------|------------------|----------------|--------------|
| `lockpick` | 1 `steel`, 1 `iron` | - | 2 `lockpick` | 20 s | 10 |
| `screwdriverset` | 2 `steel`, 1 `plastic` | - | 1 `screwdriverset` | 30 s | 3 |
| `bandage` | 2 `cloth` | - | 3 `bandage` | 10 s | 10 |
| `advancedlockpick` | 1 `lockpick`, 2 `steel`, 1 `plastic` | 1 `screwdriverset` | 1 `advancedlockpick` | 45 s | 5 |
| `repairkit` | 3 `steel`, 2 `iron`, 1 `rubber` | 1 `screwdriverset` | 1 `repairkit` | 60 s | 5 |
| `advancedrepairkit` | 1 `repairkit`, 3 `steel`, 2 `rubber` | 1 `screwdriverset` | 1 `advancedrepairkit` | 120 s | 3 |

Der Advanced Lockpick braucht außerdem den Bauplan `lockpick_blueprint`. `config.lua` enthält noch eine Werkbank als Kommentar: eine versteckte Gang-Werkbank mit einem Pistolen-Rezept, siehe [Konfiguration](./configuration.md#die-gang-werkbank-als-beispiel).

Die Namen der Werkbänke und die Beschreibungen der Rezepte stehen in `config.lua` auf Englisch (`Workbench`, `Opens simple locks.`). Ändere dort die Felder `label` und `description`, wenn dein Server deutsch ist. Die Namen der Rezepte kommen aus deinem Inventar.

> [!IMPORTANT]
> Die Orte der fertigen Werkbänke sind ein Ausgangspunkt. Besuche jede Werkbank einmal auf deinem Server und verschiebe sie in `config.lua`, wo der Prop auf deiner Karte nicht gut steht.

## Eine Werkbank benutzen

1. Geh zur Werkbank und drücke `E` (oder nutze dein Target daran). Der Bildschirm öffnet sich.
2. Die linke Seite listet die Rezepte der Werkbank. Jede Zeile zeigt das Produkt, eine kurze Beschreibung und die Zeit für ein Stück. Tippe in die Suche, um ein Rezept über seinen Namen oder über ein Material oder Werkzeug zu finden.
3. Klick ein Rezept an. Die Karte **Benötigte Materialien** zeigt jedes Material und Werkzeug mit dem, was du hast, und dem, was die Menge braucht (`3 / 4`). Ein Werkzeug hat ein kleines Werkzeug-Zeichen: Es bleibt bei dir.
4. Stell die Menge mit `-` und `+` ein. Daneben steht die Zeit für die ganze Menge.
5. Optional, mit ox_inventory: Parkt eines deiner eigenen Fahrzeuge an der Werkbank, zeigt sich seine Kachel unter der Karte. Klick sie an, damit das Produkt in seinen Kofferraum kommt. Klick sie noch einmal an für dein Inventar.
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
- [Items](./items.md): jedes Item der fertigen Rezepte, mit Einträgen für dein Inventar.
