---
order: 31
icon: i-lucide-shopping-bag
---

# Lootbags

Lootbags (`di_lootbags`) is a pack of seven loot bags as props, for dropped loot, rewards or decoration. The resource streams the models and has no code of its own.

## Models

`di_lootbag_01`, `di_lootbag_02`, `di_lootbag_03`, `di_lootbag_04`, `di_lootbag_05`, `di_lootbag_06`, `di_lootbag_07`

- Every bag has a bounding box of 0.53 x 0.74 x 0.30 m.
- The origin of every bag is at its bottom, so it lies on the ground where a script places it.
- All seven share one texture dictionary, `di_lootbag_txd`.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_lootbags`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_lootbags
```

## Using a model

Spawn a bag like any other prop:

```lua
local model = `di_lootbag_01`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local bag = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(bag)
```

A script that takes a model name in its config takes a bag as well, for example [Airdrops](../airdrops/configuration.md#models) for the crate on the ground. Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
