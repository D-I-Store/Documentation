---
order: 29
icon: i-lucide-leaf
---

# Drug Plants Props

Drug Plants Props (`di_drugplants_props`) ist ein Paket mit Weed-Pflanzen als Props: sechs Farben in je drei Wachstumsstufen. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Farbe | Klein | Mittel | Ausgewachsen |
| --- | --- | --- | --- |
| Grün | `di_weed_green_a` | `di_weed_green_b` | `di_weed_green_c` |
| Blau | `di_weed_blue_a` | `di_weed_blue_b` | `di_weed_blue_c` |
| Lila | `di_weed_purple_a` | `di_weed_purple_b` | `di_weed_purple_c` |
| Rot | `di_weed_red_a` | `di_weed_red_b` | `di_weed_red_c` |
| Gelb | `di_weed_yellow_a` | `di_weed_yellow_b` | `di_weed_yellow_c` |
| Dunkel | `di_weed_dark_a` | `di_weed_dark_b` | `di_weed_dark_c` |

- Die Bounding Boxes sind 1,0 m (klein), 1,55 m (mittel) und 2,9 m (ausgewachsen) hoch.
- Der Ursprung jedes Modells liegt an seinem Fuß, deshalb steht eine Pflanze auf dem Boden, wo ein Script sie hinsetzt.
- Alle 18 Modelle teilen sich ein Textur-Dictionary, `di_weed_txd`.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_drugplants_props`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_drugplants_props
```

## Mit dem Drug-Plants-Script

[Drug Plants](../drug-plants/README.md) nimmt ein Modell pro Stufe einer Sorte. Trage die drei Modelle einer Farbe in `stages` der Sorte in seiner `config.lua` ein:

```lua
stages = { 'di_weed_green_a', 'di_weed_green_b', 'di_weed_green_c' },
```

Mit einer Farbe pro Sorte bekommt jede Sorte ihr eigenes Aussehen. Mehr zu Sorten und Stufen: [Konfiguration: Sorten](../drug-plants/configuration.md#sorten).

## In anderen Scripts und Map-Editoren

Jedes Script und jeder Map-Editor findet die Modelle unter ihren Namen, sobald die Ressource läuft. Spawne eine Pflanze wie jedes andere Prop:

```lua
local model = `di_weed_purple_c`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local plant = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(plant)
```
