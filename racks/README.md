---
order: 47
icon: i-lucide-server
---

# Server & Crypto Racks

Server & Crypto Racks (`di_racks`) are props for server rooms and crypto farms: a filled server cabinet, an open GPU mining frame, and three steel shelves with ASIC miners, mini desktop computers and small AI computers. The resource streams the models and has no code of its own.

## Models

| Model | What it is | Bounding box |
| --- | --- | --- |
| `di_serverrack` | a 42U server cabinet, open at the front: two switches with patch cables, cable managers, servers, blanks and cable bundles | 0.60 x 1.00 x 2.00 m |
| `di_cryptorack` | an open mining frame with sixteen graphics cards on two tiers, risers, two power supplies and a board | 0.76 x 0.56 x 1.05 m |
| `di_cryptorack_asic` | a steel shelf with twelve ASIC miners, their network and power cables and a power strip | 1.00 x 0.47 x 1.62 m |
| `di_shelf_minipc` | the same steel shelf with 96 small aluminium desktop computers in stacks, a switch on top and network cables | 1.00 x 0.46 x 1.66 m |
| `di_shelf_aibox` | the same steel shelf with 80 small AI desktop computers behind metal foam fronts, a switch on top and network cables | 1.00 x 0.46 x 1.66 m |

- Every model has collision, three levels of detail (up to 25, 60 and 120 m) and lit LEDs: status lights on the servers, switches, miners and computers, and blue fan rings on the graphics cards.
- The textures are inside the models, no extra texture dictionary. No brand names or logos are on the props.
- The origin of every model is on the floor in the middle. The front faces the heading minus 180 degrees: a player standing in front of a prop looks along its heading.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_racks`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_racks
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_cryptorack`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local rack = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(rack, heading)
FreezeEntityPosition(rack, true)
SetModelAsNoLongerNeeded(model)
```

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
