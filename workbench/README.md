---
order: 46
icon: i-lucide-hammer
---

# Workbench

Workbench (`di_workbench`) is a gunsmith workbench as one prop: weapons on the pegboard, tools, ammunition, a toolbox and a tool chest. The resource streams the model and has no code of its own.

## Model

| | |
| --- | --- |
| Model name | `di_workbench_a` |
| Size | 1.92 x 0.79 x 2.12 m, origin on the floor in the middle of the bench |
| Levels of detail | high up to 25 m, medium up to 60 m, low up to 120 m |
| Collision | table, back wall, roof, toolbox, pistol case and vise |
| Textures | all inside the model, no extra texture dictionary |

The front of the bench faces the heading minus 180 degrees: a player standing at the table looks along the heading of the prop.

### What is on the bench

- Pegboard: a carbine rifle, a pump shotgun and a pistol on hooks, two spanners, pliers, a hammer and two screwdrivers.
- Wall shelf: two boxes of ammunition.
- Table: a vise, a pistol case, two cartridge boxes, a pistol with its magazine and two suppressors on a mat, two spray cans, a rag, a mallet and a toolbox.
- Below the table: a tool chest, three ammunition cans and an open cartridge box.

The weapons, tools and boxes are the game's own models. They are part of the model and cannot be taken off the bench.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_workbench`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_workbench
```

## Using the model

Spawn it like any other prop, under the name `di_workbench_a`:

```lua
local model = `di_workbench_a`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local bench = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(bench, heading)
FreezeEntityPosition(bench, true)
SetModelAsNoLongerNeeded(model)
```

[Crafting](../crafting/README.md) takes any model for a bench. Set this one in the station's `prop`:

```lua
prop = { model = 'di_workbench_a' },
```

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the model by their names once the resource runs.
