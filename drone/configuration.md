---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_drone`).

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |

## The item

Using the item takes off. The item has to stay in the inventory until the drone is in the air.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Item.name` | `'drone'` | The item's name. `false`: no item (then use `Config.Command` or the export `Launch`). |
| `Config.Item.register` | `true` | di_core adds the item to your inventory where it can (di_inventory, the ESX items table) and prints a ready entry for the others (ox_inventory, qs-inventory). `false`: you add it yourself. |
| `Config.Item.label` | `nil` | The item's name in the inventory. `nil` takes the locale text (`item_label`: "Drone" / "Drohne"). |
| `Config.Item.description` | `nil` | The item's description. `nil` takes the locale text (`item_description`). |
| `Config.Item.weight` | `2000` | The weight in grams. |
| `Config.Item.consume` | `false` | `true`: one flight per item, the item goes once the drone is in the air. `false`: the drone is reusable and the player keeps the item. |
| `Config.Item.lostWhenShotDown` | `true` | With `consume = false`: a drone that is shot down takes the item with it. |

A take-off that never gets the drone up (the model does not load, the pilot dies meanwhile) always keeps the item.

While a kept drone flies, the server checks every second that the pilot still has the item. A pilot who hands it away meanwhile is recalled.

## Command

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Command` | `false` | A command that takes off without an item, e.g. `'drone'`. `false`: no command. |

> [!WARNING]
> `Config.Access` applies to the command too. With `Config.Access.enabled = false` everybody could fly with the command. Limit it to a job, an ace or the admins.

## Access

With `enabled = false` everybody with the item may fly. With `enabled = true` a player needs any one of the rules; leave out what you do not use. The server checks them before every take-off.

| Option | Example | What it does |
| --- | --- | --- |
| `Config.Access.enabled` | `false` | Switches the rules on. |
| `Config.Access.jobs` | `{ police = 2 }` | `'police'`, `{ 'police', 'sheriff' }` or job name = lowest grade. |
| `Config.Access.gangs` | `'ballas'` | The same for gangs (Qbox; ESX has no gangs). |
| `Config.Access.ace` | `'drone.fly'` | An ace, e.g. `add_ace group.police drone.fly allow`. |
| `Config.Access.admins` | `false` | `true`: everybody di_core counts as admin. |

Example: only police from grade 2 on may fly.

```lua
Config.Access = {
    enabled = true,
    jobs = { police = 2 },
}
```

## Cooldown

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Cooldown` | `0` | Seconds after a flight before the same player can take off again, like charging the battery. |
| `Config.FailedLaunchCooldown` | `30` | Seconds to wait after a take-off that never got the drone up. |

## The drone

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Model` | `'reh_prop_reh_drone_02a'` | The prop everyone sees. It needs game build 2699 or newer; on an older build take e.g. `'ch_prop_casino_drone_02a'`. |
| `Config.Drone.flightTime` | `150` | Seconds one battery lasts. Then the drone lands by itself. |
| `Config.Drone.maxDistance` | `120.0` | Metres the drone may fly from where it took off, in any direction. From 85 % of it the readout warns of a weak signal. |
| `Config.Drone.maxHits` | `5` | Hits it takes; the last one brings it down. `0`: it cannot be shot down. |
| `Config.Drone.spawnHeight` | `2.0` | Metres above the pilot where it starts (less under a low ceiling). |
| `Config.Drone.radius` | `0.6` | Its body for collisions: it stops this far from walls and slides along them. |

## Flight

Speeds in metres per second.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Flight.speed` | `14.0` | Cruise speed. |
| `Config.Flight.boostMultiplier` | `2.2` | Speed factor with Shift held. |
| `Config.Flight.verticalSpeed` | `7.0` | Climbing and sinking. |
| `Config.Flight.accel` | `4.0` | How quickly it reaches the speed the keys ask for. |
| `Config.Flight.brake` | `6.0` | How hard it stops without keys. |
| `Config.Flight.tilt` | `18.0` | Degrees the nose and wings dip into the move at full speed. |
| `Config.Flight.tiltRate` | `6.0` | How quickly the tilt settles. |
| `Config.Flight.bobHeight` | `0.06` | Metres it bobs while it hovers. |
| `Config.Flight.bobTime` | `2200` | Milliseconds of one bob. |
| `Config.Flight.bobFadeSpeed` | `2.0` | From this speed on it does not bob. |
| `Config.Flight.minClearance` | `1.2` | It never sinks closer to the ground than this. |

## Camera

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Camera.distance` | `3.5` | The chase view sits this far behind the drone ... |
| `Config.Camera.height` | `0.9` | ... and this far above it. |
| `Config.Camera.follow` | `12.0` | How quickly the chase view follows (higher: tighter). |
| `Config.Camera.wallPull` | `0.2` | Past a wall the chase view sits this share of the way back to the drone. |
| `Config.Camera.gimbalDrop` | `0.35` | The gimbal view hangs this far under the drone. |
| `Config.Camera.easeTime` | `500` | Milliseconds the view takes to ease in from the player and back. |
| `Config.Camera.sensitivity` | `8.0` | Mouse look. Zooming in slows it down with the view. |
| `Config.Camera.pitchMin` / `pitchMax` | `-70.0` / `35.0` | How far the camera tilts down and up. |
| `Config.Camera.fov` | `60.0` | Field of view at take-off. |
| `Config.Camera.fovMin` / `fovMax` | `20.0` / `70.0` | Zoomed in and out fully. |
| `Config.Camera.fovStep` | `5.0` | One step of the mouse wheel. |
| `Config.Camera.timecycle` | `'heliGunCam'` | The screen filter while flying, in the normal view. `false`: none. |

## Vision

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Vision` | `{ 'normal', 'night', 'thermal' }` | The camera's modes, in the order the vision key (H) goes through them. The first one is the view at take-off. |

| Mode | What the pilot sees |
| --- | --- |
| `'normal'` | The plain view, with the filter of `Config.Camera.timecycle`. |
| `'night'` | Night vision: the dark turns bright and green. |
| `'thermal'` | Thermal vision: people, animals and running engines glow white, as in the game's police helicopter. |

Leave a mode out to drop it, for example `{ 'normal', 'night' }` for a drone without thermal vision. With only `{ 'normal' }` there is no vision key, and the readout shows neither the vision line nor the key.

## The pilot

The pilot stays where they launched, frozen and open to attack. Meanwhile they hold a tablet, so everyone sees who is flying.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Pilot.animation` | `{ dict = 'amb@world_human_tourist_map@male@base', name = 'base' }` | The animation the pilot plays. `false`: the pilot just stands still (and holds no tablet). |
| `Config.Pilot.prop.model` | `'prop_cs_tablet'` | The prop in the pilot's hand. |
| `Config.Pilot.prop.bone` | `28422` | The bone it sits on (the right hand). |
| `Config.Pilot.prop.offset` / `rotation` | `vector3(0.0, -0.03, 0.0)` / `vector3(20.0, -90.0, 0.0)` | Where it sits in the hand. |

## Crash

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Crash.fallTime` | `3000` | Milliseconds a shot-down drone falls before it is cleared. |
| `Config.Crash.fallSpeed` | `4.0` | It falls at least this fast (metres per second). |

## Readout

The pilot's readout on the left edge and the controls line at the bottom, in the game's own text. Positions are shares of the screen (0 = left or top, 1 = right or bottom).

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Hud.enabled` | `true` | `false`: no readout at all. |
| `Config.Hud.font` / `scale` | `4` / `0.32` | The game font and the text size. |
| `Config.Hud.x` | `0.018` | The left edge of the readout. |
| `Config.Hud.title`, `battery`, `altitude`, `distance`, `hull` | `0.62` to `0.75` | The height of each line. |
| `Config.Hud.vision` | `0.78` | The height of the vision line. `false`: no vision line. |
| `Config.Hud.controls` | `0.93` | The height of the controls line. `false`: no controls line. |
| `Config.Hud.controlsScale` | `0.34` | Its text size. |
| `Config.Hud.lowBattery` | `20` | Percent: from here the battery line warns. |
| `Config.Hud.weakSignal` | `0.85` | Share of `maxDistance`: from here the range line warns. |

## Controls

GTA control ids, see the [FiveM controls list](https://docs.fivem.net/docs/game-references/controls/). Every other game control rests while flying, so Escape lands instead of opening the pause menu.

| Option | Default | Key |
| --- | --- | --- |
| `forward` / `back` | `32` / `33` | W / S |
| `left` / `right` | `34` / `35` | A / D |
| `ascend` / `descend` | `22` / `36` | Space / Ctrl |
| `boost` | `21` | Shift |
| `lookX` / `lookY` | `1` / `2` | Mouse |
| `zoomIn` / `zoomOut` | `241` / `242` | Mouse wheel |
| `camera` | `0` | V |
| `vision` | `74` | H: normal, night or thermal vision (`Config.Vision`) |
| `land` | `{ 194, 200 }` | Backspace, Escape |
| `pause` | `{ 199, 200 }` | The pause menu's keys, shut while flying |
| `keep` | `{ 249 }` | Controls that stay on while flying: N (push to talk) |

> [!TIP]
> When you change a key, change the controls line in `locales/en.lua` and `locales/de.lua` too (`hud_controls`, and `hud_controls_vision` for the vision key).
