---
order: 2
---

# Konfiguration

Alle Einstellungen von Banking stehen in `config.lua`: das Fenster, was die Bank anbietet, die Limits, die Geldautomaten und Schalter und die Sicherheit.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und im Bank-Fenster. `'auto'` nutzt `Config.Locale` aus di_core. |
| `Config.Debug` | `false` | Schreibt in die F8- und die Serverkonsole, was das Script tut. |

## Das Bank-Fenster

```lua
Config.Look = {
    bankName = 'FLEECA',
    bankSuffix = 'Bank',
    accent = '#dcf140',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Bedeutung |
|--------|-----------|
| `bankName`, `bankSuffix` | Der Titel: `bankName` fett in der Akzentfarbe, `bankSuffix` daneben in Weiß. Zum Beispiel `'MAZE'` und `'Bank'`. |
| `accent` | Die Farbe der Karte mit dem Guthaben, des aktiven Reiters, der Buttons und der Hervorhebungen. |
| `currency` | Steht vor jedem Betrag. |
| `numberLocale` | Wie Tausender getrennt werden: `'en-US'` zeigt `1,000`, `'de-DE'` zeigt `1.000`. |

## Was die Bank anbietet

```lua
Config.Features = {
    deposit = true,
    withdraw = true,
    transfer = true,
    history = true,
}
```

`false` blendet diesen Reiter oder diese Seite überall aus. Sind `deposit` und `withdraw` beide aus, verschwindet die Seite **Kontomanagement**.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.CloseAfter` | `{ deposit = true, withdraw = true, transfer = false }` | Das Fenster schließt nach einer erfolgreichen Einzahlung, Auszahlung oder Überweisung. Die Benachrichtigung zeigt weiterhin, was passiert ist. `false` lässt es mit dem neuen Kontostand offen. |
| `Config.QuickAmounts` | `{ 1000, 5000, 10000, 50000, 100000 }` | Die Schnell-Buttons im Reiter zum Einzahlen und Auszahlen. Danach folgt der Button **Gesamt**: beim Einzahlen das ganze Bargeld, beim Auszahlen der ganze Kontostand. |
| `Config.MaxAmount` | `10000000` | Der höchste Betrag einer Einzahlung, Auszahlung oder Überweisung. |
| `Config.HistoryShown` | `50` | Transaktionen, die der Verlauf zeigt. |
| `Config.HistoryKept` | `100` | Transaktionen, die pro Charakter in der Datenbank bleiben. Ältere werden gelöscht. |

## Überweisungen

```lua
Config.Transfer = {
    notifyRecipient = true,
    senderName = 'character',
}
```

| Option | Bedeutung |
|--------|-----------|
| `notifyRecipient` | Der Empfänger bekommt eine Benachrichtigung mit dem Absender und dem Betrag. |
| `senderName` | Wen die Benachrichtigung nennt: `'character'` (den Charakternamen des Absenders) oder `'bankId'` (seine Bank-ID). |

> [!NOTE]
> Der Empfänger muss online sein und seinen Charakter geladen haben, weil das Framework nur das Geld eines geladenen Charakters ändern kann. Eine Überweisung an jemanden, der offline ist, antwortet „Der Empfänger ist nicht online.“ und bewegt nichts.

## Geldautomaten

```lua
Config.Atms = {
    enabled = true,
    models = { 'prop_atm_01', 'prop_atm_02', 'prop_atm_03', 'prop_fleeca_atm' },
    range = 1.5,
    allow = { deposit = true, withdraw = true, transfer = true, history = true },
}
```

Jeder Automat der Karte mit einem dieser Modelle öffnet die Bank. `range` ist, wie nah der Spieler stehen muss. `allow` begrenzt, was ein Automat anbietet, zum Beispiel `deposit = false` für Automaten, die nur auszahlen. Die Schalter bieten weiterhin alles aus `Config.Features`.

## Schalter

Mit `preset = 'auto'` übernimmt Banking die Schalter, Bankangestellten und Blips der Bank, die dein Framework mitbringt:

| Framework | Preset | Schalter |
|-----------|--------|----------|
| ESX | `esx` | die acht Banken von esx_banking, mit dessen Bankangestelltem und Blip-Farbe |
| QBCore | `qbcore` | die acht Banken von qb-banking, mit dessen Blip. qb-banking hat keine Bankangestellten, deshalb bekommt jeder Schalter einen |
| Qbox, Standalone | `qbox` | die acht Banken von Renewed-Banking, mit dessen Bankangestellten und Blip-Farbe |

```lua
Config.Branches = {
    enabled = true,
    preset = 'auto',
    range = 3.0,
    targetRadius = 1.0,
    blip = { enabled = true, sprite = nil, color = nil, scale = nil, shortRange = true },
    tellers = {
        enabled = true,
        scenario = 'PROP_HUMAN_STAND_IMPATIENT',
        spawnDistance = 60.0,
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `preset` | `'auto'`, `'esx'`, `'qbox'`, `'qbcore'` oder `'custom'` (deine eigene Liste). |
| `range` | Meter um den Bankangestellten, in denen die Bank öffnet. Der Spieler steht auf der anderen Seite des Schalters. |
| `targetRadius` | Nur im Target-Modus: die Größe in Metern der Stelle um den Bankangestellten, auf die der Spieler zielt. Die Option erscheint trotzdem nur innerhalb von `range` um den Bankangestellten. |
| `blip` | Der Blip jedes Schalters auf der Karte. Werte, die auf `nil` bleiben, kommen aus dem Preset. Setze einen, um ihn für jeden Schalter zu ändern ([Blips](https://docs.fivem.net/docs/game-references/blips/)). |
| `tellers` | Der Bankangestellte hinter jedem Schalter: `enabled`, das `scenario` im Leerlauf und ab welcher Entfernung er erscheint. |

`Config.BranchPresets` enthält die Schalter jedes Presets, ein Eintrag pro Schalter: eine `id`, ein `name`, wo der Bankangestellte steht (`vec4` mit der Blickrichtung) und sein Modell. `teller = false` lässt diesen Schalter ohne Bankangestellten.

### Eigene Schalter

Setze `preset = 'custom'` und fülle `Config.BranchPresets.custom`:

```lua
Config.Branches.preset = 'custom'

Config.BranchPresets.custom = {
    blip = { sprite = 108, color = 2, scale = 0.8 },
    list = {
        { id = 'maze_bank', name = 'Maze Bank Tower', coords = vec4(-75.0, -826.5, 243.4, 70.0), teller = 'u_m_m_bankman' },
    },
}
```

## Öffnungsanimation

```lua
Config.OpenAnimation = {
    enabled = false,
    atmScenario = 'PROP_HUMAN_ATM',
    branchScenario = 'WORLD_HUMAN_HANG_OUT_STREET',
    duration = { 3000, 5000 },
    canCancel = true,
}
```

Standardmäßig öffnet das Fenster sofort, wenn der Spieler die Taste drückt. Mit `enabled = true` benutzt der Spieler zuerst den Geldautomaten oder spricht mit dem Bankangestellten, für eine zufällige Zeit zwischen den beiden Werten (Millisekunden), mit einem Fortschrittsbalken aus `Config.UI` von di_core. Bricht er ab, öffnet nichts. Ein Szenario auf `false` spielt dort keine Animation, nur den Balken.

| Option | Bedeutung |
|--------|-----------|
| `atmScenario` | Die Animation an einem Geldautomaten. |
| `branchScenario` | Die Animation an einem Schalter, während der Spieler mit dem Bankangestellten spricht. |

Beide erwarten den Namen eines GTA-Szenarios, zum Beispiel `WORLD_HUMAN_STAND_IMPATIENT`. `false` spielt an dieser Art von Ort keine Animation, nur den Balken.

Ein Spieler, der tot oder am Boden ist, bekommt „Du kannst die Bank gerade nicht benutzen.“, bevor eine Animation startet (`OpenClient.IsDead`, siehe [Anpassung](./customization.md#client-hooks)).

## Interaktion

Einstellungen in `Config.Interaction`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `method` | `'key'` | `'key'` (eine Taste am Automaten oder Schalter drücken) oder `'target'` (ox_target oder qb-target über di_core). |
| `key` | `38` | Control-ID der Taste, `38` ist `E`. Siehe die [Liste der FiveM-Controls](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | `'E'` | Name der Taste im Hinweis. |
| `atmIcon`, `branchIcon` | `'fa-solid fa-credit-card'`, `'fa-solid fa-building-columns'` | Icons der Target-Optionen. |

Im Target-Modus erscheint die Option in derselben Entfernung wie der Tasten-Hinweis: `Config.Atms.range` um den Automaten, `Config.Branches.range` um den Bankangestellten. ox_target und qb-target messen ihre eigene Entfernung ab dem Punkt, auf den der Spieler zielt. Deshalb prüft Banking die echte Entfernung selbst.

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 1.5,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Der Server prüft jede Anfrage selbst:

- Der Spieler steht an dem Geldautomaten oder Schalter, an dem die Bank geöffnet wurde (dessen Reichweite plus `rangeTolerance`), lebt und hat einen Charakter geladen. Geht er weiter weg, schließt das Fenster. Spiel und Server nutzen dieselbe Entfernung.
- Der Betrag ist eine ganze Zahl von 1 bis `Config.MaxAmount`, und der Spieler hat ihn.
- Ein Ort tut nur, was er anbietet (`Config.Features`, `Config.Atms.allow`).
- Eine Anfrage zur selben Zeit pro Spieler. `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde.
- Eine Überweisung geht an den Charakter, dem die Bank-ID gehört. Hat der Empfänger inzwischen den Charakter gewechselt, wird sie mit „Der Empfänger ist nicht online.“ abgelehnt und bewegt nichts.
- Eine Überweisung zieht das Geld zuerst ab und schreibt es dann gut. Wird die Gutschrift abgelehnt, geht das Geld zurück.

Wer mehr als `invalidLimit` fehlerhafte Anfragen in `invalidWindow` Sekunden schickt, wird so lange ignoriert. Fehlerhaft ist eine Anfrage, die das Bank-Fenster nie schickt:

- die Bank an einem Schalter öffnen, der nicht in der Konfiguration steht, an einem Geldautomaten ohne lesbare Position oder an einer Art von Ort, die abgeschaltet ist,
- eine Einzahlung, Auszahlung oder Überweisung, die abgelehnt wird, weil ihr Betrag keine endliche Zahl ist (Text, nichts, unendlich),
- eine Überweisung, deren Bank-ID weder Text noch Zahl ist, länger als 32 Zeichen ist oder keine 7 Ziffern hat.

Ablehnungen im normalen Gebrauch zählen nicht: ein Betrag unter 1 oder über `Config.MaxAmount`, zu wenig Geld, eine unbekannte Bank-ID, ein Empfänger, der offline ist.

Öffnet die Bank nicht, sieht der Spieler immer, warum (zum Beispiel „Du kannst die Bank gerade nicht benutzen.“ am Boden oder „Bitte warte einen Moment.“ nach zu vielen Anfragen), und kann es sofort erneut versuchen.

Die Position eines Geldautomaten kommt aus dem Spiel des Spielers, weil der Server die Props der Karte nicht kennt. Der Server hält den Spieler bei jeder Anfrage an dieser Position fest.

## Datenbank

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Database.accounts` | `'di_banking_accounts'` | Eine Zeile pro Charakter: die Bank-ID. |
| `Config.Database.transactions` | `'di_banking_transactions'` | Der Verlauf. |

Beide Tabellen werden beim ersten Start angelegt. Ändere die Namen nur davor.

### Gelöschte Charaktere

Eine Bank-ID und ihr Verlauf gehören zum Identifier des Charakters (Qbox und QBCore: die Citizen-ID, ESX: `char1:license` und so weiter).

- **ESX:** Der Identifier eines Charakters ist sein Slot. Ein neuer Charakter in einem frei gewordenen Slot bekommt also denselben Identifier. Lädt es_extended einen ganz neuen Charakter, löscht Banking die Bank-ID und den Verlauf, die noch unter seinem Identifier gespeichert sind. Der neue Charakter startet mit einer neuen Bank-ID und einem leeren Verlauf. `esx_multicharacter` löscht beide Zeilen ebenfalls, wenn ein Charakter gelöscht wird: Es leert jede Tabelle mit einer Spalte `identifier`, die bei seinem Start existiert hat. Die Tabellen von Banking zählen also ab dem zweiten Serverstart dazu.
- **Qbox:** Jeder neue Charakter bekommt eine neue, zufällige Citizen-ID und erbt deshalb keine Bank. Die Zeilen eines gelöschten Charakters bleiben in den Tabellen und schaden nicht. Um sie mitzulöschen, füge `{'di_banking_accounts', 'identifier'}` und `{'di_banking_transactions', 'identifier'}` zu `characterDataTables` in `qbx_core/config/server.lua` hinzu (mit deinen Namen, falls du `Config.Database` geändert hast).
- **QBCore:** Auch hier bekommt jeder neue Charakter eine neue, zufällige Citizen-ID und erbt deshalb keine Bank. Die Zeilen eines gelöschten Charakters bleiben in den Tabellen und schaden nicht. Die Liste der Tabellen, die qb-core beim Löschen leert, steht fest in seinem Code und kennt nur Spalten `citizenid`. Um die Zeilen mitzulöschen, rufe aus deinem Charakter-Script den Export `ResetAccount` auf.
- **Andere Charakter-Scripts:** Rufe den Export `ResetAccount` auf, wenn ein Charakter gelöscht wird ([Anpassung](./customization.md#server-exports)).
