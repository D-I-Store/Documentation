---
order: 50
icon: i-lucide-box
---

# Military Crates

Military Crates (`di_military_crates`) are three olive wooden military crates, each closed and open. They match the [Military Airdrop Pallet](../airdrop-v2/README.md) and work as loot boxes: spawn the closed model, swap it for the `_open` model when a player loots it. The resource streams the models and has no code of its own.

## Models

| Model | Size (w x d x h) | Open shows |
| --- | --- | --- |
| `di_milcrate_rifle` / `di_milcrate_rifle_open` | 1.15 x 0.45 x 0.42 m | rifles in a foam tray |
| `di_milcrate_supply` / `di_milcrate_supply_open` | 0.85 x 0.60 x 0.55 m | rations and medical kits |
| `di_milcrate_ammo` / `di_milcrate_ammo_open` | 0.62 x 0.40 x 0.30 m | four ammunition cans |

- An open crate has its lid hinged back, so it stands about twice as high as the closed one.
- Every model has collision around the crate body and three levels of detail (up to 25, 60 and 120 m).
- All six share one texture dictionary, `di_milcrates_txd`: swapping closed for open loads no new textures.
- No real brand names, flags or insignia are on the props.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_military_crates`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_military_crates
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_milcrate_supply`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local crate = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(crate, heading)
FreezeEntityPosition(crate, true)
SetModelAsNoLongerNeeded(model)
```

To open a crate, delete it and spawn its `_open` model at the same place and heading.

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
