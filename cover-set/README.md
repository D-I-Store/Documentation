---
order: 52
icon: i-lucide-shield
---

# Cover Set

Cover Set (`di_cover_set`) is six cover props for arenas, gang war maps and bases. The resource streams the models and has no code of its own.

## Models

| Model | Size (w x d x h) | What it is |
| --- | --- | --- |
| `di_cover_sandbags_low` | 1.60 x 0.62 x 0.54 m | four rows of sandbags, crouch cover |
| `di_cover_sandbags` | 1.60 x 0.62 x 1.05 m | eight rows of sandbags, waist-high cover |
| `di_cover_sandbags_corner` | 1.60 x 1.60 x 1.05 m | an L-shaped corner of the same wall |
| `di_cover_barrier` | 2.00 x 0.61 x 0.81 m | precast concrete road barrier with warning stripes |
| `di_cover_hedgehog` | 1.60 x 1.60 x 1.19 m | three rusted steel beams crossed as a tank trap |
| `di_cover_wire` | 3.00 x 0.91 x 0.93 m | a coil of barbed wire on three steel pickets |

- Every sandbag is modelled on its own and set in staggered rows with a small random turn, so the walls do not look stamped.
- Two walls side by side line up at 1.60 m; the corner closes a run of straight walls.
- Every model stands with its origin on the ground and has collision (the corner and the barrier have two boxes that follow their shape) and levels of detail up to 40, 100 and 200 m.
- All six share one texture dictionary, `di_cover_txd`.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_cover_set`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_cover_set
```

## Using the models

Spawn them like any other prop, by their names:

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

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
