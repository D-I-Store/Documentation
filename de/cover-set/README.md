---
order: 52
icon: i-lucide-shield
---

# Cover Set

Cover Set (`di_cover_set`) sind sechs Deckungs-Props für Arenen, Gangwar-Maps und Basen. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Größe (B x T x H) | Was es ist |
| --- | --- | --- |
| `di_cover_sandbags_low` | 1,60 x 0,62 x 0,54 m | vier Reihen Sandsäcke, Deckung in der Hocke |
| `di_cover_sandbags` | 1,60 x 0,62 x 1,05 m | acht Reihen Sandsäcke, hüfthohe Deckung |
| `di_cover_sandbags_corner` | 1,60 x 1,60 x 1,05 m | eine L-förmige Ecke derselben Wand |
| `di_cover_barrier` | 2,00 x 0,61 x 0,81 m | Betonfertigteil-Straßensperre mit Warnstreifen |
| `di_cover_hedgehog` | 1,60 x 1,60 x 1,19 m | drei rostige Stahlträger, als Panzersperre gekreuzt |
| `di_cover_wire` | 3,00 x 0,91 x 0,93 m | eine Rolle Stacheldraht auf drei Stahlpfosten |

- Jeder Sandsack ist einzeln modelliert und in versetzten Reihen mit einer kleinen zufälligen Drehung gesetzt, damit die Wände nicht gestempelt aussehen.
- Zwei Wände nebeneinander schließen bei 1,60 m an. Die Ecke schließt eine Reihe gerader Wände ab.
- Jedes Modell steht mit seinem Ursprung auf dem Boden und hat Kollision (die Ecke und die Barriere haben zwei Boxen, die ihrer Form folgen) und Detailstufen bis 40, 100 und 200 m.
- Alle sechs teilen sich ein Textur-Dictionary, `di_cover_txd`.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_cover_set`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_cover_set
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_cover_sandbags`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local wall = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(wall, heading)
PlaceObjectOnGroundProperly(wall)
FreezeEntityPosition(wall, true)
SetModelAsNoLongerNeeded(model)
```

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
