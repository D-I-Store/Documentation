---
order: 21
icon: i-lucide-flask-conical
---

# Meth Cooking

Meth Cooking (`di_methlab`) baut ein Labor ins Heck eines Journey oder eines Camper. Ein Labor-Set wird einmal in ein Fahrzeug eingebaut. Danach ist ein Kochvorgang ein Prozess, den deine Spieler steuern müssen: eine Temperaturanzeige und eine Druckanzeige, ein Brenner, Schritte mit ihren Zutaten und Ereignisse, die innerhalb von Sekunden die richtige Taste brauchen. Wie gut die Anzeigen in ihren Bereichen gehalten wurden, ist die Reinheit der Charge. Ein Kochvorgang, der aus dem Ruder läuft, qualmt, und am Ende brennt oder explodiert das Labor. Nach dem Kochen gibt es Verpacken und Abnehmer.

Die Zutaten und das Produkt sind erfundene Items eines Spiels. Das Rezept ist eine Liste von Schritten mit je zwei Zahlenbereichen, mehr nicht.

## Funktionen

- Ein Labor im Fahrzeug: Die Modelle sind eine Liste in der Config (Journey und Camper sind eingerichtet). Das Labor-Set ist ein Item, wird einmal eingebaut und nach Kennzeichen gespeichert, ein Labor übersteht also einen Neustart und die Garage. Ein Kochvorgang pro Fahrzeug, zu Fuß am Heck, damit es für jedes Modell funktioniert, ohne Sitze, zu denen man laufen müsste.
- Auch feste Labore: Orte aus der Config, die ohne Fahrzeug und ohne Set als Labor funktionieren, zum Beispiel ein Raum in einem Interior.
- Kochen als Prozess: zwei Anzeigen von 0 bis 100, ein Brenner mit Stufen, "Lüften" und "Rühren". Jeder Schritt eines Rezepts hat einen grünen Bereich für beide Anzeigen, eine Zeit und wahlweise eine Zutat, die zu Beginn dazukommt.
- Ereignisse zu zufälligen Zeiten: ein Druckstoß, Schaum, ein Brenner, der ausgeht, eine heiße Stelle, Klumpen. Jedes braucht innerhalb weniger Sekunden die richtige Taste. Ein verpasstes Ereignis kostet Reinheit und erhöht die Gefahr.
- Reinheit von 0 bis 100 %: Jede Sekunde im grünen Bereich erhöht sie, jede Sekunde außerhalb senkt sie. Sie steht auf dem Item (ox_inventory) oder wird zu einer von drei Güten mit je einem Item.
- Gefahr: Zeit außerhalb der Bereiche und verpasste Ereignisse erhöhen sie. Ein Labor in hoher Gefahr qualmt, bei 100 brennt oder explodiert es, und das Set kann dabei verloren gehen.
- Ein Helfer: Ein zweiter Spieler am Labor lüftet und rührt mit, und die Reinheit steigt schneller. Der Koch kann einen Helfer wegschicken.
- Qualm, den jeder in der Nähe sieht, Dämpfe, die ohne Gasmaske schaden, und ein Hook für dein Dispatch-Script mit einer Chance pro Anlass.
- Das Labor verlassen, losfahren, sterben oder die Verbindung verlieren beendet den Kochvorgang. Du legst fest, ob die Charge verloren ist oder mit niedriger Reinheit gerettet wird.
- Nach dem Kochen: Das Blech wartet im Labor, volle Taschen verlieren es also nie. Es wird in Tüten verpackt, und eine kleine Liste von Abnehmern zahlt nach Reinheit. Beides lässt sich abschalten, mit Hooks für dein eigenes Verkaufs-Script.
- Rezepte sind Config-Einträge: Zutaten, Schritte, Bereiche, Zeiten, Ereignisse und das Ergebnis. Cooldowns pro Spieler und pro Labor und eine Grenze pro Neustart.
- Der Server führt den ganzen Kochvorgang: die Anzeigen, die Ereignisse, die Reinheit und die Gefahr. Ein Spiel sendet nur, welche Taste gedrückt wurde. Hooks, Exports, Events, Team-Befehle, englische und deutsche Texte sind dabei.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql).
- Ein Inventar, das di_core unterstützt: ox_inventory, qs-inventory, qb-inventory (QBCore) oder das ESX-Standardinventar. Auch ein Standalone-Server braucht eines davon.
- OneSync, das bei aktuellen Servern der Standard ist: Der Server liest Positionen, Kennzeichen und den Motorzustand selbst.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_methlab`.
2. Lege die Items in deinem Inventar an, wie in [Items](./items.md) aufgelistet.
3. Starte sie in deiner `server.cfg` nach `oxmysql`, `ox_lib`, `di_core` und deinem Framework:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_methlab
```

4. Starte deinen Server neu. Die Tabelle `di_methlab` wird beim ersten Start angelegt, und die Konsole zeigt, wie viele Labore geladen wurden:

```bash
[di_methlab] 0 labs loaded
```

Etwa 15 Sekunden nach dem Start nennt die Konsole jedes Item des Scripts, das dein Inventar noch nicht hat.

> [!NOTE]
> Diese Dateien bleiben editierbar, wenn die Ressource escrowed ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Kochbildschirm (`html/`, sein Quellcode in `web/`) ist nie escrowed.

## Schnellstart

1. Gib dir ein Labor-Set und das, was eine Charge braucht: 1 `lab_kit`, 2 `lab_base`, 1 `lab_solvent`, 1 `lab_reagent`, 1 `lab_salt` und 1 `lab_gas`.
2. Parke einen Journey oder einen Camper und stell den Motor ab. Stell dich dahinter und benutze das Labor-Set aus deinem Inventar. Nach 8 Sekunden ist das Fahrzeug ein Labor.
3. Drück `E` am Heck des Fahrzeugs (oder nutze dein Target darauf). Der Bildschirm zeigt das Rezept und was du dabeihast. Drück **Kochen starten**.
4. Der erste Schritt wartet auf seine Zutat. Dreh den Brenner mit `W` hoch, bis die Temperaturnadel auf den grünen Bereich zuläuft, und drück dann `E`, um die Zutat dazuzugeben.
5. Halte beide Nadeln im grünen Bereich: `W` und `S` für den Brenner, `V` lässt Druck ab, `F` rührt und zieht die Temperatur zur Mitte des Bereichs. Kommt ein Ereignis, drück innerhalb von 5 Sekunden die Taste, die es nennt.
6. Nach dem letzten Schritt zeigt der Bildschirm die Reinheit. Drück **Blech mitnehmen**.
7. Benutze das Blech aus deinem Inventar mit 10 Plastiktüten: Es wird zu 10 Tüten. Verkaufe sie an einen der Abnehmer.

Mit den Standardwerten dauert eine Charge viereinhalb Minuten. Zum Testen kürzt du die `time` der Schritte in der `config.lua` und setzt beide Werte von `Config.Cooldown` auf `0`.

## So funktioniert ein Labor

| Thema | Wie es geregelt ist |
|-------|---------------------|
| Wo der Koch steht | Zu Fuß am Heck des Fahrzeugs. Der Motor muss aus sein und das Fahrzeug geparkt. |
| Wem das Labor gehört | Das Set gehört dem Spieler, der es eingebaut hat. Jeder am Labor darf darin kochen. Nur der Besitzer baut das Set wieder aus (oder jeder, siehe `Config.Lab.remove`). |
| Ein Kochvorgang pro Labor | Ein zweiter Spieler an einem Labor mit laufendem Kochvorgang steigt als Helfer ein, und der Koch kann ihn wegschicken. Ein dritter findet es besetzt. |
| Esc | Verlässt den Bildschirm. Der Kochvorgang läuft 20 Sekunden weiter und kann am Labor wieder aufgenommen werden. |
| Verlassen | Weggehen, in ein Fahrzeug steigen, den Motor starten, sterben oder die Verbindung verlieren beendet den Kochvorgang. Ab 60 % Gefahr brennt die Charge dabei, als hätte sie 100 erreicht (`Config.Danger.abandonAt`). |
| Das Blech | Wartet 10 Minuten im Labor auf den Koch und wird über den Bildschirm mitgenommen. So lange startet im Labor kein neuer Kochvorgang. |
| Ein Neustart | Labore sind gespeichert. Ein laufender Kochvorgang ist es nicht: Ein Neustart beendet ihn. Wird nur diese Ressource gestoppt, kommen die Zutaten laufender Kochvorgänge zurück, und ein fertiges Blech, das noch wartet, geht an seinen Koch. Ein Blech, das nicht übergeben werden kann (sein Koch ist nicht auf dem Server oder hat keinen Platz), wird in der Server-Konsole genannt. Die Cooldowns beginnen neu. |

## Seiten

- [Items](./items.md): die Items, die das Script nutzt, fertig für ox_inventory, qs-inventory, QBCore und ESX, und woher die Zutaten kommen können.
- [Konfiguration](./configuration.md): das Labor, Rezepte, wie die Anzeigen funktionieren, Reinheit und Gefahr, Ereignisse, Qualm und Dämpfe, Verpacken und Abnehmer.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events, der Kochbildschirm und was ein manipuliertes Spiel trotzdem könnte.
