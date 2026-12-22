---
order: 4
---

# Mounting by hand

With `Config.Realistic.enabled = true` (the default), buying only pays for the parts. The screen closes, the engine goes off, and the parts wait to be mounted at the vehicle.

## How it runs

1. The mechanic gets out. A mark shows at every spot with work left.
2. Near a mark the prompt names the part: `[E] Mount: Spoilers`.
3. Pressing the key turns the mechanic to the vehicle, opens the hood, trunk or door where the part sits behind one, and runs a progress bar with an animation.
4. The server confirms the step. With the last step of a part, the part is put on the vehicle and written to your vehicle table.
5. When no part is left, the work is done and the vehicle is free again.

The vehicle stands still while it is worked on, and no shop opens its screen for it.

## Where a part is mounted

The `spot` of a line in `parts.lua` says where:

| Spot | Where the mechanic works | Steps |
|------|--------------------------|-------|
| `'front'` | In front of the vehicle. | 1 |
| `'rear'` | Behind the vehicle. | 1 |
| `'side'`, `'side_left'` | On the left side. | 1 |
| `'side_right'` | On the right side. | 1 |
| `'engine'` | At the engine, with the hood open. On a vehicle with its engine at the rear, behind it. | 1 |
| `'trunk'` | At the rear, with the trunk open. | 1 |
| `'interior'` | At the driver's door, with the door open. | 1 |
| `'wheels'` | At every wheel. | 4, on a bike 2 (new rims: 8 and 4) |
| `'paint'` | On the left and on the right side. | 2 |

Wheels, brakes, suspension, hydraulics, the wheel colour and the tyre smoke ship with the spot `'wheels'`: the mechanic goes from wheel to wheel.

## New rims

New rims are swapped like in a real shop:

1. First every old wheel comes off: `[E] Take the old wheel off (1/4)`. The wheel is gone from the vehicle and lies on the floor next to it.
2. Only when all of them are off do the marks for the new wheels show: `[E] Mount: Wheels (1/4)`. The new rims show with the first one.
3. If the work is called off before the last wheel, the old rims are back on.

The wheels that are off and the wheels on the floor are seen by the mechanic only. Everybody sees the new rims. `swapWheels.enabled = false` mounts new rims with one step per wheel.

## Options

`Config.Realistic`:

| Option | Default | Meaning |
|--------|---------|---------|
| `enabled` | `true` | `false` puts the parts on the vehicle the moment they are paid. |
| `key`, `keyLabel` | `38`, `'E'` | The mounting key and its name in the prompt. |
| `range` | `1.3` | Metres from a mark where the prompt shows. |
| `duration` | `{ default = 6000, wheels = 4500, paint = 8000, engine = 7000 }` | How long one step takes, in ms, per spot. `default` counts for every spot that is not named. |
| `canCancel` | `true` | A step can be broken off. It is done again then. |
| `marker` | `true` | The marks at the vehicle. `false` leaves only the prompt. |
| `leaveDistance` | `40.0` | Metres. Further away from the vehicle, the work ends. |
| `timeout` | `20` | Minutes. After that the work ends. |
| `cancelCommand` | `'canceltuning'` | The command that calls the work off. |
| `tool` | `false` | An item the mechanic needs for every step, for example `'toolbox'`. It is not used up. |
| `swapWheels` | `{ enabled = true, prop = 'prop_wheel_tyre' }` | New rims: every old wheel off first, then the new ones on (see above). `prop` is the old wheel on the floor, `false` leaves the floor empty. `enabled = false`: one step per wheel. |
| `animations` | see `config.lua` | What the mechanic does at a spot: an animation (`{ dict, clip, flag }`) or a scenario (`{ scenario = '...' }`), with a prop in the hand if you like. `fallback` plays instead when the game build of the server does not have the animation. The paint is sprayed with a can (game build 2802 or newer); on an older build its fallback only shakes the can. |

## Money back

Parts that were paid and not mounted are paid back to the account they were paid from when:

- the mechanic calls the work off with `/canceltuning`,
- the time is up or the mechanic is too far away,
- the vehicle is gone,
- the resource stops.

Parts that are already mounted stay on the vehicle and stay paid.

When the mechanic leaves the server in the middle of the work, the open parts of a vehicle in your Qbox or ESX table are written to it, so they are on it the next time it is taken out. A vehicle that still stands there gets them at once. For every other vehicle the server console names the amount that is owed, and `Open.Log` gets the action `'owed'`.

## Your own minigame

One step is the hook `OpenClient.Progress(options, part, vehicle)` in `client/open.lua`. It returns `true` when the step ran to its end. Put your own minigame or skill check there. The server only counts a step after a share of its time has passed (`Config.Security.stepSlack`), so set the `duration` of a spot to what your minigame takes at least.
