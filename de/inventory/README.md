---
order: 27
icon: i-lucide-backpack
---

# Inventory

Inventory (`di_inventory`) ist ein Slot-Inventar für Server mit Qbox, QBCore, ESX oder ohne Framework. Spieler ziehen Items zwischen ihren Taschen, einem Rucksack, drei Ausrüstungs-Slots, dem Boden, Kofferräumen, Handschuhfächern, Stashes und Shops hin und her. Die gespeicherten Inventare bleiben dort, wo dein altes Inventar sie abgelegt hat. Außerdem übernimmt es die Rolle von ox_inventory und qb-inventory: Zwei kleine offene Ressourcen mit diesen Namen reichen jeden Aufruf deiner anderen Scripts an `di_inventory` weiter, sodass diese Scripts unverändert weiterlaufen.

## Das Fenster

| Bereich | Was er zeigt |
|---------|--------------|
| Taschen | Die eigenen Slots des Spielers mit ihrem Gewicht. Die ersten 5 Slots sind die Hotbar. |
| Rucksack | Die Slots des angelegten Rucksacks. |
| Ausrüstung | Drei Slots: Rucksack, Langwaffe und Weste. Sie zählen nicht zum Gewicht der Taschen. |
| Kleidung | Was der Spieler trägt. Ein Klick zieht ein Teil aus oder wieder an. |
| Rechte Seite | Was der Spieler neben den Taschen geöffnet hat: den Boden, eine Ablage, einen Kofferraum, ein Handschuhfach, einen Stash, einen Shop, eine Werkbank oder einen anderen Spieler. |
| Item-Hinweise | Wenn Items dazukommen, wegfallen oder benutzt werden, zeigt unten rechts ein kleiner Block das Bild des Items, seinen Namen und die Anzahl. |

## Bedienung

| Geste | Was sie macht |
|-------|---------------|
| Ziehen mit links | Verschiebt ein Item oder einen Stapel. Auf dasselbe Item gezogen, stapelt es; auf ein anderes Item, tauschen beide den Platz. |
| Ziehen mit rechts oder mitte | Teilt den Stapel. Ein Feld fragt nach der Menge; ein leeres Feld heißt den halben Stapel. |
| Rechtsklick | Öffnet das Kontextmenü: Benutzen, Geben, Ablegen, die eigenen Buttons des Items und bei Waffen Entladen. |
| Doppelklick | Benutzt das Item. |
| Shift + Klick | Schiebt das Item direkt auf die andere Seite. |
| Tasten `1` bis `5` | Benutzen die Hotbar-Slots. |
| `Escape` | Bricht ein Ziehen oder eine Eingabe ab, sonst schließt es das Fenster. |

Wer ein Item außerhalb aller Slots loslässt, bewirkt nichts. Die Öffnen-Taste schaltet das Fenster um: Ein Druck öffnet es, der nächste schließt es.

Der Tooltip eines Items zeigt nur seinen Namen. Setze `Config.Tooltip.details` auf `true`, damit er nach kurzem Hovern die Details zeigt (Beschreibung, Gewicht, Zustand, Seriennummer, Munition, Aufsätze, Besitzer, Preis). Eine Werkbank listet die Zutaten ihrer Rezepte immer auf.

## Funktionen

- Taschen plus ein Rucksack-Slot, ein Langwaffen-Slot und ein Westen-Slot. Die Slots des Rucksacks erscheinen, sobald er angelegt ist.
- Rucksack und Langwaffe hängen sichtbar auf dem Rücken, für alle Spieler in der Nähe.
- Die Weste gibt Panzerung aus ihrem eigenen Wert. Die Panzerung sinkt nur, und bei 0 verschwindet die Weste (oder bleibt kaputt erhalten, wenn du das willst).
- Ein Kleidungsbereich, in dem Spieler Kleidung aus- und wieder anziehen.
- Geben mit Spielerliste und einem Marker über dem gewählten Spieler. Ablagen auf dem Boden mit Prop und Marker, höchstens 50 pro Spieler gleichzeitig (`Config.Drops.perPlayer`).
- Kofferräume und Handschuhfächer in den Größen deines alten Inventars, Stashes (gemeinsam oder einer pro Spieler), Shops mit Bestand, Lizenzen und Job-Rängen.
- Waffen mit Munition, Aufsätzen, Tints, Haltbarkeit und Seriennummern. Nachladen nimmt die Munitions-Items.
- Item-Bilder aus dem Ordner deines alten Inventars. Items, die dein Server noch nicht kennt, bleiben erhalten und werden nie gelöscht.
- Die Exports und Hooks von ox_inventory und qb-inventory, dazu eigene Exports für neue Scripts.
- Speichern im Hintergrund alle 30 Sekunden und immer, wenn ein Spieler geht oder der Server stoppt.
- Ein Weg zurück: Konsolenbefehle schreiben alles in das Format deines alten Inventars zurück.
- Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md) ab 0.5.0, auf Qbox, QBCore, ESX oder ohne Framework.
- [ox_lib](https://github.com/overextended/ox_lib). Das Server-Rezept von QBCore bringt es nicht mit: Auf QBCore musst du es ergänzen.
- [oxmysql](https://github.com/overextended/oxmysql).

Optional:

| Ressource | Was sie bringt |
|-----------|----------------|
| esx_status (ESX) | Essen und Trinken ändern Hunger und Durst, siehe [Items](./items.md#status). Ohne esx_status bewirkt der Item-Status auf ESX nichts. |
| qb-weapons (QBCore) | Solange es läuft, kümmert es sich auf QBCore wie bisher um die Waffen. Ohne qb-weapons übernimmt das `di_inventory`. |

## Installation

Im Download liegen `di_inventory` und ein Ordner `[compat]` mit zwei offenen Ressourcen: `ox_inventory` (für Qbox und ESX) und `qb-inventory` (für QBCore). Nimm die für dein Framework.

1. Stoppe zuerst dein altes Inventar, siehe [Inventar wechseln](./switching.md). Behalte seine Item-Dateien und Bilder.
2. Lege `di_inventory` in deinen `resources`-Ordner. Behalte den Ordnernamen.
3. Lege die Compat-Ressource deines Frameworks in `resources`. Behalte ihren Ordnernamen (`ox_inventory` oder `qb-inventory`).
4. Kopiere deine Item-Dateien und Bilder in die Compat-Ressource:
   - Qbox und ESX: die alten `data/*.lua`-Dateien nach `ox_inventory/data`, die alten Bilder nach `ox_inventory/web/images`.
   - QBCore: die alten Bilder nach `qb-inventory/html/images`. Die Items bleiben in `shared/items.lua` von qb-core.
5. Starte zuerst den Framework-Kern, dann `di_inventory`, dann die Compat-Ressource.

**Qbox**

```bash
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure di_core
ensure di_inventory
ensure ox_inventory
```

**ESX**

```bash
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure di_core
ensure di_inventory
ensure ox_inventory
```

Auf ESX stoppst du `esx_inventory` und lässt `Config.CustomInventory` von es_extended auf `'ox'` oder ungesetzt. Bei jedem anderen Wert startet `di_inventory` nicht: Es schreibt eine Zeile in die Konsole und beantwortet jede Anfrage mit `not_ready`.

**QBCore**

```bash
ensure oxmysql
ensure ox_lib
ensure qb-core
ensure di_core
ensure di_inventory
ensure qb-inventory
```

**Ohne Framework**

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_inventory
```

Ohne Framework brauchst du keine Compat-Ressource. Das Inventar jedes Spielers wird unter seinem Identifier gespeichert (`Config.Identifier`, standardmäßig `license`). Ein Spieler ohne diesen Identifier spielt mit einem Inventar, das nie gespeichert wird.

6. Starte deinen Server neu. `di_inventory` legt die nötigen Tabellen beim ersten Start an.

> [!IMPORTANT]
> Der Framework-Kern muss vor `di_inventory` starten und die Compat-Ressource danach. Die Compat-Ressource trägt `di_inventory` als Abhängigkeit.

> [!IMPORTANT]
> Setze `sv_stateBagStrictMode true` in deiner `server.cfg`. Ohne diese Einstellung kann ein Client seine eigenen Statebags schreiben, zum Beispiel den Status tot, gefesselt oder beschäftigt löschen und das Inventar trotzdem öffnen. Auf Qbox und QBCore kommen tot und gefesselt zusätzlich aus den Metadaten des Frameworks, die ein Client so nicht löschen kann. Auf ESX kommen sie nur aus den Statebags.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource verschlüsselt ist: `config.lua`, `locales/*.lua`, `data/*.lua`, `server/open.lua` und `client/open.lua`. Das Fenster (`html/`, der Quellcode in `web/`) wird nie verschlüsselt.

## Tasten

| Taste | Standard | Was sie macht |
|-------|----------|---------------|
| Öffnen | Qbox und ESX: die erste Taste der Convar `inventory:keys` (`F2`). QBCore: `TAB`. | Öffnet und schließt das Inventar. |
| Zweite | Qbox und ESX: die zweite Taste von `inventory:keys` (`K`). | Öffnet Kofferraum, Handschuhfach oder einen Stash. |
| Hotbar | Qbox und ESX: die dritte Taste von `inventory:keys` (`TAB`). QBCore: `Z`. | Zeigt die Hotbar. |
| `1` bis `5` | | Benutzen die Hotbar-Slots. |
| Nachladen | `R` | Lädt die gezogene Waffe aus den Munitions-Items nach. |
| Hauptwaffe | `6` | Zieht die Waffe im Langwaffen-Slot oder steckt sie weg. |

Eigene Tasten stellst du in der [Konfiguration](./configuration.md#tasten) ein. Jeder Spieler kann die Tasten unter **Einstellungen > Tastenbelegung > FiveM** ändern.

## Admin-Befehle

| Befehl | Was er macht |
|--------|--------------|
| `additem <Spieler-ID> <Item> <Anzahl> [Metadaten-Typ]` | Gibt einem Spieler Items. |
| `removeitem <Spieler-ID> <Item> <Anzahl> [Metadaten-Typ]` | Nimmt einem Spieler Items. |
| `setitem <Spieler-ID> <Item> <Anzahl>` | Setzt die Anzahl eines Items. |
| `clearinv <Spieler-ID oder Inventar-ID>` | Leert ein Inventar. |
| `viewinv <Spieler-ID oder Inventar-ID>` | Öffnet dir ein beliebiges Inventar. Ein Kennzeichen darf Leerzeichen enthalten. |
| `saveinv` | Speichert jetzt jedes geänderte Inventar. |
| `di_inventory export` | Nur Konsole. Schreibt alles für dein altes Inventar zurück, siehe [Zurückwechseln](./switching.md#zurückwechseln). |
| `di_inventory esxexport` | Nur Konsole, nur ESX. Schreibt alles in das eigene Format von ESX zurück. |

Die Befehle brauchen das Ace aus `Config.Admin.ace` (`group.admin`) oder Admin-Rechte in di_core. Die Konsole darf sie immer. Die Befehle von ox_inventory und qb-inventory funktionieren ebenfalls, siehe [Kompatibilität](./compatibility.md#befehle).

## Speichern

Geänderte Inventare werden alle `Config.Save.interval` Sekunden geschrieben (30, mindestens 5), außerdem wenn ein Spieler geht oder sich ausloggt, wenn die Ressource stoppt und wenn txAdmin den Server herunterfährt oder einen geplanten Neustart macht. Ein harter Absturz kostet höchstens die Änderungen eines Intervalls und nie nur eine Seite einer Verschiebung. Ein Stash wird beim Schließen nicht sofort gespeichert: Das übernimmt der nächste Speichervorgang.

> [!WARNING]
> Starte den Server über txAdmin neu oder fahre ihn darüber herunter (auch mit den geplanten Neustarts). Diese Wege warten auf das Speichern. Stoppt die Ressource auf andere Weise (zum Beispiel mit `stop di_inventory` oder `restart di_inventory`), wird das Speichern abgeschickt, aber nicht bestätigt, weil die Ressource weg ist, bevor die Datenbank antwortet. Starte `di_inventory` nicht allein neu, solange Spieler online sind.

## Seiten

- [Inventar wechseln](./switching.md): die Installation über ox_inventory, qb-inventory oder das eigene Inventar von ESX, was umgewandelt wird und der Weg zurück.
- [Items](./items.md): das Item-Format, Bilder, Rucksäcke, Westen, Langwaffen, Status und Haltbarkeit.
- [Konfiguration](./configuration.md): jede Option in `config.lua` mit ihrem Standardwert.
- [Anpassung](./customization.md): Sprachen, die offenen Dateien, Exports, Hooks und Events.
- [Kompatibilität](./compatibility.md): jeder Export und jedes Event von ox_inventory und qb-inventory und wo `di_inventory` abweicht.
