---
order: 44
icon: i-lucide-sliders-horizontal
---

# Weapon Mods

Weapon Mods (`di_weaponmods`) ist ein Vollbild-Editor für die Waffe in der Hand eines Spielers. Die Waffe dreht sich als 3D-Modell vor einem dunklen Hintergrund, Karten rundherum nennen jeden Slot, und Linien führen von den Karten zu den Teilen. Spieler setzen Aufsätze an, wählen eine Variante oder einen Skin und eine Farbe, sehen, was jede Änderung an den Werten der Waffe macht, und bezahlen, was sie hinzufügen. Die Waffe behält ihre Teile pro Charakter und trägt sie überall, wo sie gezogen wird.

## Funktionen

- **Die Waffe in 3D:** Der Editor zeigt die gehaltene Waffe als eigenes Modell, beleuchtet vor einem Hintergrund. Die Kamera fährt zum Teil der offenen Karte, und Ziehen mit der Maus dreht die Waffe.
- **Zwei Tabs:** *Aufsätze* hat sieben Karten (Mündung, Lauf, Taschenlampe, Visier, Unterlauf, Magazin und Munition), jede mit einer Liste dessen, was die Waffe nimmt, mit Bildern. *Anpassen* hat die Skins, die Varianten und die Farben in einem Raster mit Suche und Sortierung.
- **Werte live:** Präzision, Schaden, Reichweite, Feuerrate, Kapazität und Kontrolle, aus dem Spiel gelesen und von jedem Teil verändert, neben der Zahl der belegten Slots.
- **Die Teile des Spiels:** 47 Waffen mit jedem Aufsatz, den das Spiel für sie hat, die Tarnmuster und Luxus-Ausführungen des Spiels und alle 8 Farben (32 für Mk-II-Waffen). Spezialmunition (Leuchtspur, Brand, panzerbrechend, Vollmantel, Hohlspitz, explosiv) und die Magazine schließen sich gegenseitig aus, wie im Spiel.
- **Preise:** Nur was ein Spieler hinzufügt, kostet: ein Aufsatz, eine Variante, ein Skin oder eine Farbe, jedes mit eigenem Preis, oder ein Preis pro Teil. Ein Teil abnehmen ist kostenlos.
- **Pro Charakter gespeichert:** Der Server hält in der Datenbank fest, was jede Waffe trägt, und die Teile kommen jedes Mal dran, wenn die Waffe in die Hand des Spielers kommt.
- **Eigene Skins:** Addon-Komponenten (Lackierungen oder eigene Waffenmodelle) erscheinen unter *Skin*, offen für alle oder nur für bestimmte Jobs, Gangs oder Ace-Rechte. Andere sehen sie gesperrt.
- **Addon-Waffen:** Eigene Waffen und ihre Aufsätze kommen in die Config.
- **Wo er sich öffnet:** mit einem Befehl, an eigenen Orten (ein Waffenschmied mit Ped oder ein Werkbank-Prop, ein Blip, das Target oder ein Tasten-Hinweis) oder aus eigenen Scripts über einen Export.
- **Sicher gebaut:** Der Server prüft jede Anfrage: die Waffe in der Hand, den Abstand, die Zugriffsregeln, tot oder im Fahrzeug, die Teile, die die Waffe nimmt, und das Geld. Eine Abklingzeit stoppt Fluten von Anfragen.
- **Tastatur und Maus:** ESC geht zurück, ENTER öffnet eine Karte oder rüstet aus, R setzt den Tab auf Standard zurück, die Maus dreht die Waffe.
- Qbox, ESX und Standalone. Englisch und Deutsch dabei.

## Voraussetzungen

- [di_core](../di_core/README.md), ox_lib und oxmysql
- Qbox, ESX oder Standalone
- Für die Bilder der Teile: ein Inventar mit Aufsatz-Items (di_inventory, ox_inventory, qs-inventory) oder eigene Bilder. Ohne sie zeigt jedes Teil das Symbol seines Slots.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_weaponmods`.
2. Starte sie nach ox_lib, oxmysql und di_core in deiner `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_weaponmods
```

3. Starte deinen Server neu. Die Tabelle `di_weaponmods` wird beim ersten Start angelegt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource verschlüsselt ist: `config.lua`, `locales/*.lua`, `shared/weapons.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Nimm eine Waffe, die Aufsätze nimmt, zum Beispiel ein Karabinergewehr, in die Hand.
2. Gib `/weaponmods` ein. Der Editor öffnet sich im Tab *Aufsätze*.
3. Klicke die Karte *Visier* an (oder drücke ENTER darauf), wähle ein Visier und drücke *Ausrüsten*.
4. Drücke *Änderungen übernehmen*. Der Preis geht vom Bankkonto ab, und die Waffe trägt das Visier ab jetzt.

Damit sich der Editor nur bei einem Waffenschmied öffnet, schalte den Befehl ab und lege einen Ort an (siehe [Konfiguration](./configuration.md#orte)).

## Wie eine Änderung geprüft wird

| Prüfung | Was sie bedeutet |
| --- | --- |
| Die Waffe in der Hand | Der Spieler hält die Waffe, die der Editor zeigt. Ein Waffenwechsel schließt den Editor. |
| Der Ort | Mit einem Ort: Der Spieler steht innerhalb von `Config.Distance.use` davon. Mit dem Befehl: Der Befehl ist an. |
| Lebend und zu Fuß | Niemand bearbeitet tot, am Boden oder im Fahrzeug. |
| Zugriff | `Config.Access` und die eigenen `jobs`, `gangs` und `ace` des Orts. |
| Deine eigene Regel | `Open.CanUse` (siehe [Anpassung](./customization.md)). |
| Die Teile | Nur Teile, die die Waffe nimmt, eines pro Slot, und kein gesperrter Skin. |
| Das Geld | Der Preis der Änderung liegt auf dem Konto (`Config.Prices.account`). |

## Seiten

- [Konfiguration](./configuration.md): der Befehl, Zugriff, Orte, Preise, Bilder, Addon-Waffen und Skins.
- [Anpassung](./customization.md): die offenen Hooks und die Exports.
