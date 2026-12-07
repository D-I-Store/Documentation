---
order: 1
---

# Konfiguration

Jede Option in der `config.lua` von `di_core`, mit Standardwert und Wirkung. Starte `di_core` (und danach die D-I Store Scripts) neu, wenn du die Datei änderst.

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
| `Config.Framework` | `'auto'`, `'qbox'`, `'esx'`, `'standalone'` |
| `Config.Inventory` | `'auto'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX-Standardinventar) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

So entscheidet `'auto'`:

- **Framework:** `qbox`, wenn `qbx_core` läuft, `esx`, wenn `es_extended` läuft, sonst `standalone`.
- **Inventar:** zuerst `ox_inventory`, dann `qs_inventory`, dann das Inventar des Frameworks (nur ESX hat eins). Auf einem Standalone-Server ist ein fehlendes Inventar kein Fehler.
- **Target:** zuerst `ox_target`, dann `qb_target`. Das Target ist bei jedem Framework optional.

> [!WARNING]
> Ein fester Wert gilt unverändert, ohne Prüfung, ob die Ressource läuft. Ein Name, den `di_core` nicht kennt, lässt die Kategorie inaktiv. Beim Framework und beim Inventar auf Qbox oder ESX gibt die Konsole dann `unknown <category> "<name>" in config.lua` aus.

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
| `notify` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'qbox'`, `'event'`, `'custom'` |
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
- **`{ item = 'name' }`** bedeutet: Das Geld ist ein Inventar-Item. `di_core` liest dieses Item dann, fügt es hinzu und entfernt es, statt ein Framework-Konto zu nutzen. Standardmäßig ist Schwarzgeld bei Qbox das Item `black_money`.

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
> Ein Item-Konto braucht ein Inventar. Ohne Inventar ist sein Kontostand `0`, und Hinzufügen oder Entfernen schlägt fehl.

## Selbsttest

```lua
Config.SelfTest = {
    item = 'water',
}
```

Das Item, das `/dicore_selftest` für den Item-Test einmal hinzufügt und wieder entfernt. Es muss in deinem Inventar existieren. Siehe [Selbsttest](./selftest.md).
