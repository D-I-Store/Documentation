---
order: 39
icon: i-lucide-store
---

# Marktplatz

Marktplatz (`di_marketplace`) lässt Spieler einander Items verkaufen. Ein Verkäufer stellt Items aus dem Inventar mit einem Preis pro Stück auf den Markt. Andere Spieler kaufen alles oder einen Teil davon, und der Verkäufer bekommt das Geld, auch wenn er offline ist. Ein Diagramm zeigt, wofür ein Item in den letzten Tagen verkauft wurde.

## Funktionen

- Angebote direkt aus dem Inventar: Stapel wählen, Preis pro Stück und Menge eintragen, fertig. Die Items verlassen das Inventar mit ihren Metadaten (Haltbarkeit, Seriennummern, ...) und kommen genau so wieder zurück.
- Teilkäufe: Ein Käufer nimmt 3 aus einem Angebot von 25, der Rest bleibt im Verkauf.
- Der Verkäufer wird auch offline bezahlt. Das Geld wartet in der Datenbank und wird beim nächsten Einloggen ausgezahlt, mit einer Nachricht.
- Ein Abbruch über das Menü des Angebots gibt die Items zurück.
- **Marktwert des Items**: der niedrigste und höchste Preis, der gerade im Verkauf ist, und ein Diagramm der letzten Tage: der höchste Preis der Verkäufe jedes Tages als blaue Linie, der niedrigste als grüne, dazu eine gestrichelte Linie beim günstigsten Angebot. Fahr über einen Tag für seine Preise.
- Ein Tab **Verlauf** mit jedem Verkauf und Kauf, und ein Diagramm mit dem Geld jedes Tages: Einnahmen wachsen von der Mittellinie nach oben, Ausgaben nach unten.
- Preisgrenzen für alle Items oder pro Item, eine Gebühr auf jeden Verkauf, eine optionale Gebühr pro Angebot, eine Grenze für Angebote pro Spieler und eine Sperrliste mit Items, die nie verkauft werden können.
- Orte aus einer Liste in `config.lua`, jeder mit einem Händler (Ped oder Prop), einem Blip und einem Tasten-Hinweis oder ox_target. Auf Wunsch ein Befehl, der den Marktplatz überall öffnet.
- Zugang für alle, oder nur für Jobs, Gangs oder ein Ace, für alle Orte oder pro Ort.
- Der Server entscheidet alles: die Entfernung, den Zugang, den Preis, den der Käufer gesehen hat, den Platz im Inventar, das Geld. Ein Kauf geht ganz durch oder gar nicht.
- Hooks für eigene Regeln und Logs. Exports, um den Marktplatz zu öffnen und Angebote, Marktwerte und wartende Auszahlungen zu lesen.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md) 0.7.0 oder neuer, die kostenlose D.I-Store Bridge, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Marktplatz speichert Angebote, Verkäufe und wartende Auszahlungen in drei eigenen Tabellen, die beim ersten Start angelegt werden.
- Ein Inventar, das di_core unterstützt: di_inventory, ox_inventory, qs-inventory oder das ESX-Standardinventar.

Optional:

| Ressource | Was sie hinzufügt |
|-----------|-------------------|
| `ox_target` | Der Marktplatz öffnet sich mit dem Target am Händler statt mit dem Tasten-Hinweis. |

Metadaten (Haltbarkeit, Seriennummern) wandern mit den Items, in jedem Inventar, das welche hat. Das ESX-Standardinventar hat keine Metadaten: Dort ist ein Item nur sein Name und seine Anzahl.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_marketplace`.
2. Starte sie nach `ox_lib`, `oxmysql`, `di_core` und deinem Inventar in deiner `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_marketplace
```

3. Starte deinen Server neu. Die Tabellen werden beim ersten Start angelegt.

Das Script kommt mit einem Ort: einem Händler am Legion Square. Stell dich im Spiel an den Ort, den du willst, nimm dort die Koordinaten deines Charakters und trage sie in `Config.Locations` ein, siehe [Orte](./configuration.md#orte).

Ein Fehler in einem Ort der `config.lua` wird in der Server-Konsole genannt. Dieser Ort fällt weg, der Rest läuft weiter.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quellcode in `web/`) wird nie geschützt.

## Den Marktplatz benutzen

Geh zum Händler und drück `E` (oder nutze dein Target an ihm). Der Bildschirm öffnet sich auf **Meine Angebote**. `Escape` schließt ihn. Er schließt sich auch, wenn du weggehst oder stirbst.

### Verkaufen

1. Das Feld oben links, **Inventar**, zeigt jeden Stapel, den du verkaufen kannst. Die Plakette ist die Anzahl, der Ring die Haltbarkeit. Tippe in die Suche oder wähle eine Art in der Liste, um ein Item zu finden.
2. Klick auf einen Stapel. Die Karte **Angebot erstellen** zeigt ihn, und **Marktwert des Items** zeigt, wofür er gerade verkauft wird und wofür er an den letzten Tagen verkauft wurde.
3. Trage den **Preis pro Stück** ein. Das leere Feld zeigt den niedrigsten erlaubten Preis für das Item und nimmt nicht mehr als den höchsten.
4. Trage die **Menge** ein, oder drück **Max** für den ganzen Stapel (höchstens `Config.Listings.maxQuantity`).
5. Drück **Angebot erstellen**. Die Items verlassen dein Inventar, und das Angebot erscheint unter **Deine Angebote**.

Die drei Punkte eines Angebots öffnen sein Menü: Es zeigt den Preis pro Stück, und **Angebot zurückziehen** gibt die Items in dein Inventar zurück.

Wenn ein Angebot verkauft wird, bekommst du eine Nachricht, und das Geld geht auf dein Bankkonto (`Config.Money.payout`). Bist du offline, wartet das Geld und wird beim nächsten Einloggen ausgezahlt.

### Kaufen

1. Öffne den Tab **Marktplatz**. Das linke Feld listet jedes Item, das andere Spieler verkaufen, mit der Stückzahl im Verkauf.
2. Klick auf ein Item. **Angebote** listet seine Angebote, das günstigste zuerst. Ändere die Reihenfolge in der Liste neben der Suche.
3. Klick auf ein Angebot. Die Karte **Item kaufen** zeigt es mit seinem Preis pro Stück.
4. Trage die **Menge** ein, oder drück **Max** für alles.
5. Drück **Für ... kaufen**. Das Geld wird von deinem Bankkonto genommen (`Config.Money.account`), und die Items gehen in dein Inventar.

Der Kauf wird abgelehnt, wenn der Verkäufer das Angebot geändert hat, seit du es angesehen hast, wenn du das Geld nicht hast oder wenn die Items nicht passen. Dann wird nichts genommen.

### Verlauf

Der Tab **Verlauf** listet deine Verkäufe und Käufe, die neuesten zuerst. Klick auf einen Eintrag für seinen Preis pro Stück und die Summe. **Dein Handel** zeigt, was du an jedem der letzten Tage eingenommen und ausgegeben hast.

## Wenn etwas abgelehnt wird

Eine Ablehnung erscheint als kurze Meldung in der oberen Leiste des Bildschirms, oder als Benachrichtigung, wenn sich der Marktplatz nicht öffnet. Die häufigsten:

| Meldung | Warum |
|---------|-------|
| Das kannst du nicht benutzen. | Der Ort oder der Marktplatz ist einem Job, einer Gang oder einem Ace vorbehalten, das der Spieler nicht hat. |
| Du bist zu weit weg. | Der Spieler ist vom Händler weggegangen. |
| Dieser Preis ist für dieses Item nicht erlaubt. | Der Preis liegt außerhalb der Grenzen von `Config.Prices`. |
| So viele gibt es nicht. | Mehr, als das Angebot hat, oder mehr als `Config.Listings.maxQuantity`. |
| Du hast zu viele Angebote. Zieh zuerst eins zurück. | Der Spieler hat `Config.Listings.max` Angebote. |
| Dieses Item kann hier nicht verkauft werden. | Das Item steht auf `Config.Blacklist`, oder `Open.CanList` hat nein gesagt. |
| Du kannst die Angebotsgebühr nicht bezahlen. | `Config.Fee.listing` ist gesetzt, und der Spieler hat das Geld nicht. |
| Dein Inventar hat sich geändert. Versuch es noch einmal. | Der Stapel ist nicht mehr da, wo er war, oder hat jetzt weniger Items. |
| Dieses Angebot gibt es nicht mehr. | Jemand hat den Rest gekauft, oder der Verkäufer hat es zurückgezogen. |
| Dieses Angebot hat sich geändert. Schau noch einmal. | Der Preis oder die Menge hat sich geändert, seit der Spieler hingesehen hat. |
| Du hast nicht genug Geld. | Der Käufer hat die Summe nicht. |
| Nicht genug Platz in deinem Inventar. | Die Items eines Kaufs oder eines Abbruchs passen nicht. Es wird nichts genommen. |
| Du kannst dein eigenes Angebot nicht kaufen. | Eigene Angebote stehen nicht auf dem Markt ihres Verkäufers. |

Jeder Text steht in `locales/en.lua` und `locales/de.lua`, siehe [Anpassung](./customization.md#sprachen).

## Seiten

- [Konfiguration](./configuration.md): Orte, Zugang, Geld, Gebühren, Preisgrenzen, die Sperrliste und jede Einstellung.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events, die Tabellen und der Bildschirm.
