---
order: 51
icon: i-lucide-lock
---

# Weapon Locker

Weapon Locker (`di_weapon_locker`) is a steel weapons cabinet, 1.00 x 0.50 x 1.85 m, in three models: closed, open with long guns and open with gear. The resource streams the models and has no code of its own.

## Models

| Model | Shows |
| --- | --- |
| `di_weapon_locker` | doors shut, padlock hasp, "WEAPONS STORAGE" plate |
| `di_weapon_locker_open` | both doors open, Carbine Rifle, Assault Rifle, Special Carbine and Pump Shotgun standing in the rack, three ammunition cans on the shelf |
| `di_weapon_locker_gear` | both doors open, two body armour vests (olive and black) on hooks, three helmets on the shelf, three ammunition cans on the floor |

- The open doors reach about 0.45 m out in front of the cabinet and 0.2 m to each side.
- Every model has collision around the cabinet body and three levels of detail (up to 30, 80 and 150 m). The weapons, vests and helmets are left out of the farthest one.
- The cabinet uses the texture dictionary `di_weapon_locker_txd`. The weapons, vests and helmets are the game's own models with their textures, merged into the props.
- The doors face the heading minus 180 degrees: a player standing in front of the locker looks along its heading.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_weapon_locker`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_weapon_locker
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_weapon_locker`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local locker = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(locker, heading)
FreezeEntityPosition(locker, true)
SetModelAsNoLongerNeeded(model)
```

To open the locker, delete the closed model and spawn `di_weapon_locker_open` or `di_weapon_locker_gear` at the same place and heading.

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
