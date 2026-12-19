---
order: 49
icon: i-lucide-package-open
---

# Military Airdrop Pallet

Military Airdrop Pallet (`di_airdrop_v2`) is a military airdrop as props: a wooden pallet with olive supply crates and ammunition cans, held down by cargo straps. It comes under its parachute for the fall, on the ground, and opened. The resource streams the models and has no code of its own.

## Models

| Model | What it is | Bounding box |
| --- | --- | --- |
| `di_airdrop_v2_chute` | the strapped pallet under a round olive and tan parachute, for the fall | 6.01 x 6.01 x 7.83 m |
| `di_airdrop_v2` | the same pallet on the ground, still strapped | 1.60 x 1.21 x 1.06 m |
| `di_airdrop_v2_open` | the opened drop: straps cut, the two top crates open with weapons and supplies inside, a few cans taken out, the lids beside the pallet | 2.47 x 2.57 x 1.06 m |

- Every model has collision around the pallet and its load (not around the parachute) and three levels of detail. The parachute model stays visible up to 400 m, the ground models up to 200 m.
- All three models share one texture dictionary, `di_airdrop_v2_txd`: when a drop lands and is opened, the game swaps the model but keeps the textures it already loaded.
- No real flags, insignia or brand names are on the props.
- The origin of every model is on the floor in the middle of the pallet; for the parachute model that is the bottom of the pallet. The front, with the ratchets and the "SUPPLY DROP" stencils, faces the heading minus 180 degrees.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_airdrop_v2`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_airdrop_v2
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_airdrop_v2_chute`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local drop = CreateObject(model, coords.x, coords.y, coords.z + 150.0, false, false, false)
SetEntityHeading(drop, heading)
```

A typical drop lets `di_airdrop_v2_chute` sink slowly to the ground, then deletes it and spawns `di_airdrop_v2` at the same place and heading. When a player opens the drop, swap that for `di_airdrop_v2_open`. A script that takes model names in its config takes these as well, for example [Airdrops](../airdrops/configuration.md#models).

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
