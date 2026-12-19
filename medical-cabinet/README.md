---
order: 53
icon: i-lucide-cross
---

# Medical Cabinet

Medical Cabinet (`di_medical_cabinet`) is a white steel medical supply cabinet with a green cross, 1.00 x 0.45 x 1.85 m, closed and open. Use it as a heal station or a loot spot: spawn the closed model, swap it for the `_open` model when a player opens it. The resource streams the models and has no code of its own.

## Models

| Model | What it shows |
| --- | --- |
| `di_medical_cabinet` | the closed cabinet with its double door |
| `di_medical_cabinet_open` | both doors open, four shelves with first aid kits and boxes of bandages, gauze, gloves, painkillers, saline and syringes |

- Every model has collision around the cabinet and three levels of detail (up to 30, 80 and 150 m).
- Both share one texture dictionary, `di_medical_cabinet_txd`: swapping closed for open loads no new textures.
- No real brand names and no red cross emblem are on the props.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_medical_cabinet`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_medical_cabinet
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_medical_cabinet`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local cabinet = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(cabinet, heading)
FreezeEntityPosition(cabinet, true)
SetModelAsNoLongerNeeded(model)
```

To open the cabinet, delete it and spawn `di_medical_cabinet_open` at the same place and heading.

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
