---
order: 53
icon: i-lucide-cross
---

# Medical Cabinet

Medical Cabinet (`di_medical_cabinet`) ist ein weißer Sanitätsschrank aus Stahl mit grünem Kreuz, 1,00 x 0,45 x 1,85 m, geschlossen und offen. Nutze ihn als Heilstation oder Loot-Ort: Spawne das geschlossene Modell und tausche es gegen das `_open`-Modell, wenn ein Spieler ihn öffnet. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Was es zeigt |
| --- | --- |
| `di_medical_cabinet` | den geschlossenen Schrank mit seiner Doppeltür |
| `di_medical_cabinet_open` | beide Türen offen, vier Ablagen mit Erste-Hilfe-Koffern und Schachteln mit Verbänden, Mull, Handschuhen, Schmerzmitteln, Kochsalzlösung und Spritzen |

- Jedes Modell hat Kollision um den Schrank und drei Detailstufen (bis 30, 80 und 150 m).
- Beide teilen sich ein Textur-Dictionary, `di_medical_cabinet_txd`: Der Wechsel von geschlossen zu offen lädt keine neuen Texturen.
- Auf den Props sind keine echten Markennamen und kein Rotes-Kreuz-Zeichen.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_medical_cabinet`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_medical_cabinet
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_medical_cabinet`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local cabinet = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(cabinet, heading)
FreezeEntityPosition(cabinet, true)
SetModelAsNoLongerNeeded(model)
```

Um den Schrank zu öffnen, lösche ihn und spawne `di_medical_cabinet_open` an derselben Stelle mit demselben Heading.

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
