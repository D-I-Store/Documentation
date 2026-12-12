---
order: 29
icon: i-lucide-leaf
---

# Drug Plants Props

Drug Plants Props (`di_drugplants_props`) is a pack of weed plants as props: six colours, each in three stages of growth. The resource streams the models and has no code of its own.

## Models

| Colour | Small | Medium | Grown |
| --- | --- | --- | --- |
| Green | `di_weed_green_a` | `di_weed_green_b` | `di_weed_green_c` |
| Blue | `di_weed_blue_a` | `di_weed_blue_b` | `di_weed_blue_c` |
| Purple | `di_weed_purple_a` | `di_weed_purple_b` | `di_weed_purple_c` |
| Red | `di_weed_red_a` | `di_weed_red_b` | `di_weed_red_c` |
| Yellow | `di_weed_yellow_a` | `di_weed_yellow_b` | `di_weed_yellow_c` |
| Dark | `di_weed_dark_a` | `di_weed_dark_b` | `di_weed_dark_c` |

- The bounding boxes are 1.0 m (small), 1.55 m (medium) and 2.9 m (grown) high.
- The origin of every model is at its foot, so a plant stands on the ground where a script puts it.
- All 18 models share one texture dictionary, `di_weed_txd`.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_drugplants_props`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_drugplants_props
```

## With the Drug Plants script

[Drug Plants](../drug-plants/README.md) takes one model per stage of a strain. Put the three models of one colour into `stages` of the strain in its `config.lua`:

```lua
stages = { 'di_weed_green_a', 'di_weed_green_b', 'di_weed_green_c' },
```

One colour per strain gives every strain its own look. More on strains and stages: [Configuration: Strains](../drug-plants/configuration.md#strains).

## In other scripts and map editors

Any script or map editor finds the models by their names once the resource runs. Spawn a plant like any other prop:

```lua
local model = `di_weed_purple_c`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local plant = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(plant)
```
