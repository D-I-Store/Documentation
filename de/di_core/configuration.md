---
order: 1
---

# Konfiguration

Jede Option in der `config.lua` von `di_core`, mit Standardwert und Wirkung. Starte `di_core` neu, wenn du die Datei änderst, und danach die Scripts, die es nutzen (oder den ganzen Server). Laufen di_farming, di_crafting, di_drugplants und di_methlab noch, legen sie ihre Items außerdem von selbst wieder an und bauen ihre Targets neu auf; ihre Config und die `di_core`-Version lesen sie nur bei ihrem eigenen Start.

## Übersicht

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Debug` | `false` | Gibt zusätzliche Debug-Zeilen in der Konsole aus. |
| `Config.Locale` | `'en'` | Sprache jedes D-I Store Scripts, dessen eigene Sprache auf `'auto'` steht. |
| `Config.Framework` | `'auto'` | Mit welchem Framework `di_core` arbeitet. |
| `Config.Inventory` | `'auto'` | Mit welchem Inventar `di_core` arbeitet. |
| `Config.Target` | `'auto'` | Mit welchem Target `di_core` arbeitet. |
| `Config.UI` | ox_lib für alles | Welches System Benachrichtigungen, Fortschrittsbalken und Hinweise anzeigt. |
| `Config.AdminAce` | `'command'` | Ace, das einen Spieler zum Admin macht. |
| `Config.AdminGroups` | `{ admin = true, superadmin = true }` | ESX-Gruppen, die als Admin zählen. |
| `Config.Accounts` | `cash`, `bank`, `black` | Kontonamen, die Scripts nutzen, zugeordnet zu jedem Framework. |
| `Config.Items.writeEsx` | `true` | Schreibt auf ESX die Items, die Scripts anlegen, in die SQL-Tabelle `items`. |
| `Config.Items.slots` | `{ qs = 40, fallback = 40 }` | Spieler-Slots von qs-inventory und eines älteren QBCore-Inventars ohne qb-inventory. |
| `Config.Vehicles.qbTrunks` | die Größen von qb-inventory | Kofferraumgröße pro Fahrzeugklasse bei qb-inventory. |
| `Config.SelfTest.item` | `'water'` | Item, das `/dicore_selftest` nutzt. |

## Debug

```lua
Config.Debug = false
```

`true` gibt Debug-Zeilen aus, zum Beispiel welchen Adapter `di_core` pro Kategorie gewählt hat (`using framework adapter "qbox"`). Lass es auf einem Live-Server aus.

## Sprache

```lua
Config.Locale = 'en'
```

Die Sprache jedes D-I Store Scripts, dessen eigenes `Config.Locale` auf `'auto'` steht. Jedes Script bringt Deutsch (`'de'`) und Englisch (`'en'`) mit. Jeder andere Sprachcode funktioniert, sobald ein Script dafür eine Datei in seinem Ordner `locales/` hat. Texte, die in dieser Datei fehlen, erscheinen auf Englisch.

Scripts lesen diesen Wert mit `GetLocale()`, siehe [API](./api.md#info).

## Systeme

```lua
Config.Framework = 'auto'
Config.Inventory = 'auto'
Config.Target = 'auto'
```

`'auto'` erkennt die laufende Ressource. Setze nur dann einen festen Wert, wenn die Erkennung die falsche wählt.

| Option | Werte |
|--------|-------|
| `Config.Framework` | `'auto'`, `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` |
| `Config.Inventory` | `'auto'`, `'di_inventory'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX-Standardinventar, qb-inventory auf QBCore) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

So entscheidet `'auto'`:

- **Framework:** `qbox`, wenn `qbx_core` läuft, `qbcore`, wenn `qb-core` läuft, `esx`, wenn `es_extended` läuft, sonst `standalone`. Qbox meldet sich auch unter dem Namen `qb-core`, deshalb ist ein Qbox-Server immer `qbox`.
- **Inventar:** zuerst `di_inventory` (auch während es noch startet; startet es erst nach `di_core`, wechselt `di_core` zu ihm und zeigt eine Zeile), dann `ox_inventory`, dann `qs_inventory`, dann das Inventar des Frameworks (das ESX-Standardinventar oder qb-inventory auf QBCore). Auf einem Standalone-Server ist ein fehlendes Inventar kein Fehler.
- **Target:** zuerst `ox_target`, dann `qb_target`. Das Target ist bei jedem Framework optional.

> [!WARNING]
> Ein fester Wert gilt unverändert, ohne Prüfung, ob die Ressource läuft. Ein Name, den `di_core` nicht kennt, lässt die Kategorie inaktiv. Beim Framework und beim Inventar auf Qbox, QBCore oder ESX gibt die Konsole dann `unknown <category> "<name>" in config.lua` aus.

## UI

```lua
Config.UI = {
    notify = 'ox_lib',
    progress = 'ox_lib',
    progressStyle = 'bar',
    textUI = 'ox_lib',
    events = { ... },
}
```

| Schlüssel | Standard | Werte |
|-----------|----------|-------|
| `notify` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'qbox'`, `'qbcore'`, `'event'`, `'custom'` |
| `progress` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'custom'` |
| `progressStyle` | `'bar'` | `'bar'`, `'circle'` (nur ox_lib) |
| `textUI` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'event'`, `'custom'` |
| `events` | Beispiele für okokNotify und cd_drawtextui | Event-Definitionen für den Provider `'event'` |

Was ein Provider nicht bietet, übernimmt ox_lib. [UI-Provider](./ui-providers.md) erklärt die Provider, die Tabelle `events` und deine eigenen Funktionen.

## Admins

```lua
Config.AdminAce = 'command'
Config.AdminGroups = { admin = true, superadmin = true }
```

Diese beiden Optionen steuern `IsAdmin()`. Ein Spieler zählt als Admin, wenn:

- das Ace aus `Config.AdminAce` für ihn erlaubt ist, oder
- bei ESX seine Gruppe mit `true` in `Config.AdminGroups` steht.

Das Standard-Ace `command` funktioniert ohne weiteres Zutun, weil die Standard-`server.cfg` von Qbox, QBCore und ESX `command` an `group.admin` vergibt. Setze `Config.AdminAce` auf `false`, um nur ESX-Gruppen zu nutzen. Qbox, QBCore und Standalone haben keine Gruppen und nutzen deshalb nur das Ace. Die Standard-`server.cfg` von QBCore vergibt `command` außerdem an `qbcore.god`.

## Konten

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', qbcore = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', qbcore = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money' },
}
```

Scripts nutzen immer die Namen links (`cash`, `bank`, `black`). Jeder Eintrag sagt, wie das Konto im jeweiligen Framework heißt:

- Ein **String** ist ein Framework-Konto, zum Beispiel `'money'` bei ESX.
- **`{ item = 'name' }`** bedeutet: Das Geld ist ein Inventar-Item. `di_core` liest dieses Item dann, fügt es hinzu und entfernt es, statt ein Framework-Konto zu nutzen. Ein Item ist 1 wert. Standardmäßig ist Schwarzgeld bei Qbox das Item `black_money`.
- **`{ item = 'name', worth = true }`** bedeutet: Das Geld sind Beutel eines Items, die ihren Wert jeweils im Metadaten-Feld `worth` tragen. Standardmäßig ist Schwarzgeld bei QBCore das eigene Markierte Geld von QBCore (`markedbills`, der Wert steht in `info.worth`).

Die Schlüssel in jedem Eintrag sind Framework-Namen: `qbox`, `qbcore`, `esx` und bei Bedarf `standalone`. Ein Framework ohne Schlüssel bekommt den Kontonamen unverändert. Kontonamen, die nicht in `Config.Accounts` stehen, gehen ebenfalls unverändert an das Framework.

Du kannst Konten hinzufügen. Jedes Konto, das hier steht, erscheint in `GetAccounts()` und in `player.money`.

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', qbcore = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', qbcore = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money' },
    crypto = { qbox = 'crypto', qbcore = 'crypto' },
}
```

> [!NOTE]
> Ein Item-Konto braucht ein Inventar. Ohne Inventar ist sein Kontostand `0`, und Hinzufügen oder Entfernen schlägt fehl. Item-Konten von Offline-Spielern sind nicht verfügbar: Das Geld eines Offline-Spielers enthält nur Framework-Konten.

### Schwarzgeld auf QBCore

Mit dem Standardeintrag ist Schwarzgeld auf QBCore Markiertes Geld, so wie QBCore es in seinen eigenen Scripts auszahlt:

- Der Kontostand ist die Summe von `worth` über alle Beutel `markedbills`, die der Spieler trägt.
- Eine Auszahlung fügt einen neuen Beutel mit dem Betrag als `worth` hinzu.
- Eine Zahlung nimmt Beutel, bis der Betrag gedeckt ist, und gibt das Wechselgeld als einen neuen Beutel zurück. Es gilt alles oder nichts: Schlägt ein Schritt fehl, gehen die schon genommenen Beutel zurück und die Zahlung scheitert.
- Ein Beutel ohne `worth` zählt `0`.

Führt dein Server Schwarzgeld stattdessen als Konto, trage es in `QBCore.Config.Money.MoneyTypes` in `qb-core/config.lua` ein (zum Beispiel `blackmoney = 0`) und ordne es zu:

```lua
black = { qbox = { item = 'black_money' }, qbcore = 'blackmoney', esx = 'black_money' },
```

QBCore lässt das Bankkonto unter null fallen (bis `QBCore.Config.Money.MinusLimit`). `di_core` nicht: `RemoveMoney` lehnt jeden Betrag über dem Kontostand ab, wie auf Qbox und ESX.

## Items

```lua
Config.Items = {
    writeEsx = true,
    slots = { qs = 40, fallback = 40 },
}
```

Scripts legen die Items, die sie brauchen, mit `RegisterItems` an, siehe [API: Item-Hub](./api.md#item-hub). Auf ESX kommen die Items beim Serverstart aus der SQL-Tabelle `items`: ESX liest sie für sein eigenes Inventar, und ox_inventory liest sie, wenn es auf ESX läuft. Mit `writeEsx = true` trägt `di_core` jedes fehlende Item in diese Tabelle ein (`INSERT IGNORE`: eine vorhandene Zeile wird nie geändert), und das Item ist nach dem nächsten Serverneustart nutzbar. Das Gewicht steht in der Einheit des Lesers: ganze kg (aufgerundet, mindestens 1) beim ESX-Standardinventar, Gramm bei ox_inventory. Mit `false` wird nichts geschrieben: Die Konsole zeigt die SQL-Zeilen, und du trägst sie selbst ein. Läuft kein oxmysql, wird ebenfalls nichts geschrieben.

`slots` ist die Zahl der Spieler-Slots von qs-inventory (`qs`) und eines älteren QBCore-Inventars ohne qb-inventory (`fallback`). Bei diesen Inventaren wählt `di_core` den Slot für ein Item selbst, damit Items mit unterschiedlichen Metadaten ihre eigenen Stapel behalten, und nutzt nur die Slots 1 bis zu dieser Zahl. Stell sie auf die eigene Slot-Einstellung des Inventars: Ein kleineres Inventar bekäme sonst Items in Slots, die der Spieler nicht sieht. Bei `fallback` gilt `QBCore.Config.Player.MaxInvSlots` von qb-core, wenn es das gibt. Ohne den Schlüssel sind beide 40. qb-inventory selbst nennt `di_core` seine Slot-Zahl.

## Fahrzeuge

```lua
Config.Vehicles = {
    qbTrunks = {
        [0] = { slots = 30, maxweight = 38000 },   -- Compacts
        [1] = { slots = 40, maxweight = 50000 },   -- Sedans
        -- ... one line per class up to 22
        [13] = { slots = 0, maxweight = 0 },       -- Cycles: no trunk
    },
}
```

Die Kofferraumgröße pro Fahrzeugklasse bei qb-inventory (QBCore): `slots`, dazu `maxweight` in Gramm. `Trunk` nutzt sie für einen Kofferraum, den seit dem Start noch kein Spieler geöffnet hat, siehe [API: Item-Hub](./api.md#item-hub). `slots = 0` oder eine fehlende Klasse heißt, dass die Klasse keinen Kofferraum hat, und `Trunk` liefert `nil`. `config.lua` bringt die Standardgrößen von qb-inventory für alle 23 Klassen mit: Gleiche sie an die Kofferraumgrößen deines qb-inventory an. Ohne diesen Schlüssel (eine ältere `config.lua`) gelten dieselben Standardwerte.

## Selbsttest

```lua
Config.SelfTest = {
    item = 'water',
}
```

Das Item, das `/dicore_selftest` für den Item-Test einmal hinzufügt und wieder entfernt. Es muss in deinem Inventar existieren. Fehlt es, aber das Item `water_bottle` existiert (der Name in den Standard-Items von QBCore), nutzt der Selbsttest `water_bottle`. Siehe [Selbsttest](./selftest.md).
