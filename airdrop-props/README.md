---
order: 30
icon: i-lucide-package
---

# Airdrop Props

Airdrop Props (`di_airdrop_props`) is a pack of props for supply drops: a crate on its parachute for the fall, the same crate for the ground, and a supply signal. The resource streams the models and has no code of its own.

## Models

| Model | What it is | Bounding box |
| --- | --- | --- |
| `di_airdrop_crate_chute` | The supply crate hanging on its parachute, for the fall. | 7.1 x 4.2 x 6.5 m |
| `di_airdrop_crate` | The same crate without the parachute, for the ground. | 2.4 x 2.4 x 1.9 m |
| `di_supply_signal` | A small supply signal for the hand, for example for an item that calls a drop. | 0.08 x 0.08 x 0.18 m |

Each model has its own texture dictionary: `di_airdrop_crate_chute_txd`, `di_airdrop_crate_txd` and `di_supply_signal_txd`.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_airdrop_props`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_airdrop_props
```

## With the Airdrops script

[Airdrops](../airdrops/README.md) takes one model for the fall and one for the ground. Set them in its `config.lua`, under `Config.CrateDefaults` or in a single crate type:

```lua
models = {
    falling = 'di_airdrop_crate_chute',
    landed = 'di_airdrop_crate',
    parachute = false,
},
```

> [!IMPORTANT]
> Keep `parachute = false`. The falling model has its parachute built in, so the parachute of the game would show a second one.

More on crate models: [Configuration: models](../airdrops/configuration.md#models).

## In other scripts and map editors

Any script or map editor finds the models by their names once the resource runs. Spawn one like any other prop:

```lua
local model = `di_airdrop_crate`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local crate = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(crate)
```
