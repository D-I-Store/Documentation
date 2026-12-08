---
order: 2
---

# Belohnungen

Jeder Kisten-Typ hat eine Belohnungstabelle in `rewards`. Diese Seite erklärt Geld- und Item-Belohnungen, Chance und Menge, Item-Namen je Framework und die Belohnungen bei mehreren Boxen pro Drop.

## Die Belohnungstabelle

`rewards` ist eine Liste. Jeder Eintrag ist eine mögliche Belohnung und wird einzeln ausgewürfelt:

```lua
Config.Crates = {
    default = {
        label = 'Airdrop',
        rewards = {
            { type = 'money', account = 'cash', min = 500, max = 1500, chance = 1.0 },
            { type = 'item', name = { qbcore = 'water_bottle', default = 'water' }, min = 2, max = 4, chance = 1.0 },
            { type = 'item', name = { esx = 'bread', qbox = 'burger', qbcore = 'sandwich' }, min = 1, max = 3, chance = 0.5 },
            { type = 'item', name = 'bandage', min = 1, max = 2, chance = 0.5 },
            { type = 'money', account = 'black', min = 1000, max = 2500, chance = 0.25 },
        },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `type` | `'money'` oder `'item'`. |
| `account` | Nur Geld: `'cash'`, `'bank'` oder `'black'`. |
| `name` | Nur Item: der Item-Name in deinem Inventar oder ein Name je Framework. |
| `min` | Kleinste Menge. |
| `max` | Größte Menge. Lass es weg für eine feste Menge von `min`. |
| `amount` | Eine feste Menge. Sie gilt statt `min`, wenn `min` nicht gesetzt ist. |
| `chance` | Chance von `0.0` bis `1.0`, dass dieser Eintrag droppt. Lass sie weg für `1.0` (immer). |

Die `rewards`-Liste einer Kiste ersetzt die Liste in `Config.CrateDefaults`, die standardmäßig leer ist.

## Chance und Menge

Die Belohnungen einer Box werden einmal ausgewürfelt, wenn die Kiste zu fallen beginnt. Für jeden Eintrag gilt:

1. Der Eintrag muss seine `chance` bestehen. Mit `chance = 0.25` droppt er in etwa einer von vier Kisten.
2. Die Menge ist eine zufällige ganze Zahl zwischen `min` und `max`, beide eingeschlossen.
3. Bei einer Menge von `0` droppt nichts.

Mehrere Einträge können gleichzeitig droppen. Die Tabelle oben gibt immer Bargeld und Wasser, manchmal zusätzlich Brot, Verbände und Schwarzgeld.

## Geld-Belohnungen

```lua
{ type = 'money', account = 'bank', min = 1000, max = 3000, chance = 1.0 }
```

`account` ist einer der Kontonamen aus `Config.Accounts` in di_core (`cash`, `bank`, `black`). di_core ordnet sie deinem Framework zu, zum Beispiel `cash` zu `money` auf ESX und `black` zu markierten Scheinen auf QBCore (eine Tasche `markedbills`, die den Betrag trägt). Ohne `account` geht das Geld auf `cash`.

> [!WARNING]
> Kennt dein Framework den Kontonamen nicht, kann das Geld nicht ausgezahlt werden. Die Serverkonsole gibt eine Warnung aus und das Geld verfällt, damit die Box nicht unplünderbar bleibt. Prüfe bei dieser Warnung `Config.Accounts` in di_core.

## Item-Belohnungen

```lua
{ type = 'item', name = 'bandage', min = 1, max = 2, chance = 0.5 }
```

`name` ist der Item-Name genau so, wie dein Inventar ihn kennt. Items, die dein Inventar nicht kennt, werden übersprungen, und die Serverkonsole warnt einmal je Item-Name.

### Item-Namen je Framework

Wenn dein Framework oder Inventar dasselbe Item anders nennt, gib einen Namen je Framework an:

```lua
{ type = 'item', name = { esx = 'bread', qbox = 'burger', qbcore = 'sandwich', default = 'water' }, min = 1, max = 3 }
```

Das Script nutzt den Namen für das Framework, auf dem di_core läuft (`esx`, `qbox` oder `qbcore`), oder `default`, wenn dieses Framework keinen Eintrag hat. Fehlt beides, wird der Eintrag übersprungen.

Die Standard-Items von QBCore nennen das Wasser `water_bottle` und haben weder Brot noch Burger. Deshalb geben die fertigen Beutetabellen auf QBCore `water_bottle` und `sandwich`.

Dasselbe Format gilt für das `requiredItem` einer Kiste und für das Item eines Ruf-Items.

## Volles Inventar

Plündert der Spieler eine Box, zahlt das Script aus, was passt:

- Geld wird immer ausgezahlt.
- Items gibt es in der größten Menge, die der Spieler tragen kann. Der Rest bleibt in der Box.

Bleibt etwas zurück, sieht der Spieler `Inventar voll: Der Rest bleibt in der Kiste.` (oder `Inventar voll: Schaffe Platz und plündere erneut.`, wenn gar nichts gepasst hat) und kann die Box erneut plündern, sobald er Platz geschaffen hat. Die Box gilt erst als geplündert, wenn sie leer ist.

## Mehrere Boxen pro Drop

Mit `multipleLootboxes` bringt ein Drop mehrere Boxen, die nah beieinander landen:

```lua
Config.Crates = {
    military = {
        multipleLootboxes = { enabled = true, count = 4 }, -- radius 5.0 aus den Standardwerten
    },
}
```

- Jede Box fällt an ihrem eigenen Fallschirm und landet innerhalb von `radius` Metern um das Ziel.
- **Jede Box würfelt ihre eigenen Belohnungen** aus den `rewards` der Kiste. Vier Boxen bedeuten vier unabhängige Würfe auf die ganze Tabelle.
- Jede Box wird einzeln geplündert, also können mehrere Spieler denselben Drop gleichzeitig plündern.
- Der Drop hat einen Blip und eine Ankündigung.
- Der Drop endet, wenn jede Box leer ist oder seine `lifetime` abläuft.

Für jeden Kisten-Typ stellst du es in den Standardwerten ein:

```lua
Config.CrateDefaults = {
    multipleLootboxes = { enabled = true, count = 3, radius = 5.0 },
}
```

## Belohnungen für einen einzelnen Drop

Scripts können die Belohnungstabelle für einen einzelnen Drop über den Export ersetzen. Siehe [Anpassung](./customization.md#exporte).
