---
order: 1
---

# Konfiguration

Jede Option in der `config.lua` von `di_core`, mit Standardwert und Wirkung. Starte `di_core` neu, wenn du die Datei änderst, und danach die Scripts, die es nutzen (oder den ganzen Server). Laufen di_farming, di_crafting, di_drugplants und di_methlab noch, legen sie ihre Items außerdem von selbst wieder an und bauen ihre Targets neu auf; ihre Config und die `di_core`-Version lesen sie nur bei ihrem eigenen Start.

## Übersicht

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Debug` | `false` | Gibt zusätzliche Debug-Zeilen in der Konsole aus. |
| `Config.Locale` | `'en'` | Sprache jedes D.I-Store Scripts, dessen eigene Sprache auf `'auto'` steht. |
| `Config.Framework` | `'auto'` | Mit welchem Framework `di_core` arbeitet. |
| `Config.Inventory` | `'auto'` | Mit welchem Inventar `di_core` arbeitet. |
| `Config.Target` | `'auto'` | Mit welchem Target `di_core` arbeitet. |
| `Config.Interaction` | `'auto'` | Ob die Scripts mit der Taste E oder mit dem Target genutzt werden. |
| `Config.UI` | `'auto'` | Welches System Benachrichtigungen, Fortschrittsbalken und Hinweise anzeigt. |
| `Config.AdminAce` | `'command'` | Ace, das einen Spieler zum Admin macht. |
| `Config.AdminGroups` | `{ admin = true, superadmin = true }` | ESX-Gruppen, die als Admin zählen. |
| `Config.Accounts` | `cash`, `bank`, `black` | Kontonamen, die Scripts nutzen, zugeordnet zu jedem Framework. |
| `Config.Items.writeEsx` | `true` | Schreibt auf ESX die Items, die Scripts anlegen, in die SQL-Tabelle `items`. |
| `Config.Items.slots` | `{ qs = 40 }` | Spieler-Slots von qs-inventory. |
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

Die Sprache jedes D.I-Store Scripts, dessen eigenes `Config.Locale` auf `'auto'` steht. Jedes Script bringt Deutsch (`'de'`) und Englisch (`'en'`) mit. Jeder andere Sprachcode funktioniert, sobald ein Script dafür eine Datei in seinem Ordner `locales/` hat. Texte, die in dieser Datei fehlen, erscheinen auf Englisch.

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
| `Config.Framework` | `'auto'`, `'qbox'`, `'esx'`, `'standalone'` |
| `Config.Inventory` | `'auto'`, `'di_inventory'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX-Standardinventar) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

So entscheidet `'auto'`:

- **Framework:** `qbox`, wenn `qbx_core` läuft, `esx`, wenn `es_extended` läuft, sonst `standalone`.
- **Inventar:** zuerst `di_inventory` (auch während es noch startet; startet es erst nach `di_core`, wechselt `di_core` zu ihm und zeigt eine Zeile), dann `ox_inventory`, dann `qs_inventory`, dann das Inventar des Frameworks (das ESX-Standardinventar). Auf einem Standalone-Server ist ein fehlendes Inventar kein Fehler.
- **Target:** zuerst `ox_target`, dann `qb_target`. Das Target ist bei jedem Framework optional.

> [!WARNING]
> Ein fester Wert gilt unverändert, ohne Prüfung, ob die Ressource läuft. Ein Name, den `di_core` nicht kennt, lässt die Kategorie inaktiv. Beim Framework und beim Inventar auf Qbox oder ESX gibt die Konsole dann `unknown <category> "<name>" in config.lua` aus.

## Interaktion

```lua
Config.Interaction = 'auto'
```

Wie Spieler jedes D.I-Store Script nutzen, dessen eigene Interaktion auf `'auto'` steht: mit der Taste E (ein Hinweis, wenn sie davor stehen) oder mit dem Target (`Alt`, ox_target).

| Wert | Was passiert |
|------|--------------|
| `'auto'` | Die Taste E, solange [di_interact](../interact/README.md) in deinen Ressourcen liegt: sein Hinweis und die Umrandung dessen, was der Spieler benutzt. Ohne di_interact: das Target, wo eines läuft, sonst die Taste E. |
| `'key'` | Immer die Taste E, auch wenn ein Target läuft. |
| `'target'` | Immer das Target, solange eines läuft, sonst die Taste E. |

Ein Script, das in seiner eigenen Config auf `'key'` oder `'target'` steht, behält das. di_interact zählt, sobald es in deinen Ressourcen liegt, auch während es erst nach den Scripts startet. Starte die Scripts nach einer Änderung neu. Scripts lesen den Wert mit `UseTarget()`, siehe [API](./api.md#info-1).

## UI

```lua
Config.UI = {
    notify = 'auto',
    progress = 'auto',
    progressStyle = 'bar',
    textUI = 'auto',
    events = { ... },
}
```

| Schlüssel | Standard | Werte |
|-----------|----------|-------|
| `notify` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'qbox'`, `'event'`, `'custom'` |
| `progress` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'custom'` |
| `progressStyle` | `'bar'` | `'bar'`, `'circle'` (nur ox_lib) |
| `textUI` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'event'`, `'custom'` |
| `events` | Beispiele für okokNotify und cd_drawtextui | Event-Definitionen für den Provider `'event'` |

`'auto'` nutzt [Progress & Prompt](../interact/README.md) (`di_interact`), solange diese Resource läuft, und sonst ox_lib. Was ein Provider nicht bietet, übernimmt ox_lib. [UI-Provider](./ui-providers.md) erklärt die Provider, die Tabelle `events` und deine eigenen Funktionen.

## Admins

```lua
Config.AdminAce = 'command'
Config.AdminGroups = { admin = true, superadmin = true }
```

Diese beiden Optionen steuern `IsAdmin()`. Ein Spieler zählt als Admin, wenn:

- das Ace aus `Config.AdminAce` für ihn erlaubt ist, oder
- bei ESX seine Gruppe mit `true` in `Config.AdminGroups` steht.

Das Standard-Ace `command` funktioniert ohne weiteres Zutun, weil die Standard-`server.cfg` von Qbox und ESX `command` an `group.admin` vergibt. Setze `Config.AdminAce` auf `false`, um nur ESX-Gruppen zu nutzen. Qbox und Standalone haben keine Gruppen und nutzen deshalb nur das Ace.

## Konten

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, esx = 'black_money' },
}
```

Scripts nutzen immer die Namen links (`cash`, `bank`, `black`). Jeder Eintrag sagt, wie das Konto im jeweiligen Framework heißt:

- Ein **String** ist ein Framework-Konto, zum Beispiel `'money'` bei ESX.
- **`{ item = 'name' }`** bedeutet: Das Geld ist ein Inventar-Item. `di_core` liest dieses Item dann, fügt es hinzu und entfernt es, statt ein Framework-Konto zu nutzen. Ein Item ist 1 wert. Standardmäßig ist Schwarzgeld bei Qbox das Item `black_money`.
- **`{ item = 'name', worth = true }`** bedeutet: Das Geld sind Beutel eines Items, die ihren Wert jeweils im Metadaten-Feld `worth` tragen. Kein Standardeintrag nutzt das, siehe [Items mit Wert](#items-mit-wert).

Die Schlüssel in jedem Eintrag sind Framework-Namen: `qbox`, `esx` und bei Bedarf `standalone`. Ein Framework ohne Schlüssel bekommt den Kontonamen unverändert. Kontonamen, die nicht in `Config.Accounts` stehen, gehen ebenfalls unverändert an das Framework.

Du kannst Konten hinzufügen. Jedes Konto, das hier steht, erscheint in `GetAccounts()` und in `player.money`.

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, esx = 'black_money' },
    crypto = { qbox = 'crypto' },
}
```

> [!NOTE]
> Ein Item-Konto braucht ein Inventar. Ohne Inventar ist sein Kontostand `0`, und Hinzufügen oder Entfernen schlägt fehl. Item-Konten von Offline-Spielern sind nicht verfügbar: Das Geld eines Offline-Spielers enthält nur Framework-Konten.

### Items mit Wert

Mit `worth = true` wird ein Konto in Beuteln eines Items gezahlt, so wie markiertes Geld funktioniert:

- Der Kontostand ist die Summe von `worth` über alle Beutel des Items, die der Spieler trägt.
- Eine Auszahlung fügt einen neuen Beutel mit dem Betrag als `worth` hinzu.
- Eine Zahlung nimmt Beutel, bis der Betrag gedeckt ist, und gibt das Wechselgeld als einen neuen Beutel zurück. Es gilt alles oder nichts: Schlägt ein Schritt fehl, gehen die schon genommenen Beutel zurück und die Zahlung scheitert.
- Ein Beutel ohne `worth` zählt `0`.

Beispiel: Schwarzgeld auf Qbox als markiertes Geld.

```lua
black = { qbox = { item = 'marked_bills', worth = true }, esx = 'black_money' },
```

## Items

```lua
Config.Items = {
    writeEsx = true,
    slots = { qs = 40 },
}
```

Scripts legen die Items, die sie brauchen, mit `RegisterItems` an, siehe [API: Item-Hub](./api.md#item-hub). Auf ESX kommen die Items beim Serverstart aus der SQL-Tabelle `items`: ESX liest sie für sein eigenes Inventar, und ox_inventory liest sie, wenn es auf ESX läuft. Mit `writeEsx = true` trägt `di_core` jedes fehlende Item in diese Tabelle ein (`INSERT IGNORE`: eine vorhandene Zeile wird nie geändert), und das Item ist nach dem nächsten Serverneustart nutzbar. Das Gewicht steht in der Einheit des Lesers: ganze kg (aufgerundet, mindestens 1) beim ESX-Standardinventar, Gramm bei ox_inventory. Mit `false` wird nichts geschrieben: Die Konsole zeigt die SQL-Zeilen, und du trägst sie selbst ein. Läuft kein oxmysql, wird ebenfalls nichts geschrieben.

`slots` ist die Zahl der Spieler-Slots von qs-inventory (`qs`). Bei qs-inventory wählt `di_core` den Slot für ein Item selbst, damit Items mit unterschiedlichen Metadaten ihre eigenen Stapel behalten, und nutzt nur die Slots 1 bis zu dieser Zahl. Stell sie auf die eigene Slot-Einstellung des Inventars: Ein kleineres Inventar bekäme sonst Items in Slots, die der Spieler nicht sieht. Ohne den Schlüssel ist sie 40.

## Selbsttest

```lua
Config.SelfTest = {
    item = 'water',
}
```

Das Item, das `/dicore_selftest` für den Item-Test einmal hinzufügt und wieder entfernt. Es muss in deinem Inventar existieren. Siehe [Selbsttest](./selftest.md).
