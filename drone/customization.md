---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server.

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.Notify(message, kind)` | the notification of di_core | Messages of the client, e.g. "Stand on solid ground to launch the drone.". |
| `OpenClient.CanLaunch()` | `true` | An extra rule before the take-off. Return `false` and a message (or a locale key) to refuse. |
| `OpenClient.IsDead()` | ped health, Qbox's `isdead` / `inlaststand`, the `isDead` / `dead` state bags | Whether the player counts as dead or downed: no take-off then, and a flying drone lands. Asked twice a second while flying. |
| `OpenClient.OnTakeOff()` | blocks ox_inventory (`invBusy`) | The drone is in the air. |
| `OpenClient.OnLanded()` | unblocks ox_inventory | The flight is over. Undo what `OnTakeOff` did. |

### No take-off while handcuffed

```lua
function OpenClient.CanLaunch()
    if LocalPlayer.state.isCuffed then
        return false, 'You cannot fly a drone in handcuffs.'
    end
    return true
end
```

### Your own death system

```lua
function OpenClient.IsDead()
    return exports.my_ambulance:IsDown()
end
```

Change `Open.IsDead` in `server/open.lua` the same way, so the server agrees.

## Server hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.Notify(src, message, kind)` | the notification of di_core | Messages of the server, e.g. "Your drone was shot down.". |
| `Open.CanFly(src, allowed)` | `allowed` | Whether a player may fly. Asked only with `Config.Access.enabled = true`. `allowed` is the answer of `Config.Access`; return `true` or `false` to decide yourself. |
| `Open.CanLaunch(src)` | `true` | An extra rule before every take-off, e.g. no drones in a safe zone or during an event. Return `false` and a message (or a locale key) to refuse. |
| `Open.IsDead(src)` | ped health, Qbox's `isdead` / `inlaststand`, the `isDead` / `dead` state bags | Whether the player counts as dead or downed: no take-off then, and a flying drone is recalled. |
| `Open.OnTakeOff(src, netId)` | nothing | The drone is in the air. `netId` is the drone entity's network id. |
| `Open.OnLanded(src, reason)` | nothing | The flight is over. `reason`: `'landed'`, `'battery'`, `'shot_down'`, `'recalled'`, `'failed'` or `'dropped'`. |

### No drones near the prison

```lua
local PRISON = vector3(1690.0, 2600.0, 45.0)

function Open.CanLaunch(src)
    local coords = GetEntityCoords(GetPlayerPed(src))
    if #(coords - PRISON) < 250.0 then
        return false, 'Drones are not allowed near the prison.'
    end
    return true
end
```

### A log of every flight

```lua
function Open.OnTakeOff(src, netId)
    print(('%s launched a drone'):format(GetPlayerName(src)))
end

function Open.OnLanded(src, reason)
    print(('%s ended a flight: %s'):format(GetPlayerName(src), reason))
end
```

## Exports

### Client

| Export | Returns | What it does |
| --- | --- | --- |
| `exports.di_drone:IsFlying()` | `boolean` | Whether the player flies a drone right now. |
| `exports.di_drone:GetDrone()` | entity or `nil` | The drone entity while it flies. |
| `exports.di_drone:Land()` | nothing | Lands the player's drone. |

### Server

| Export | Returns | What it does |
| --- | --- | --- |
| `exports.di_drone:Launch(src)` | `true` or `false, reason` | Takes off for a player without an item. `Config.Access` and `Open.CanLaunch` still apply. |
| `exports.di_drone:Recall(src)` | `boolean` | Brings a player's drone down. `false` when they fly none. |
| `exports.di_drone:IsFlying(src)` | `boolean` | Whether a player has a drone in the air or taking off. |
| `exports.di_drone:GetDrone(src)` | network id or `nil` | The network id of a player's drone while it flies. |

Example: a police computer that launches the drone for the officer who clicks the button.

```lua
RegisterNetEvent('my_mdt:server:drone', function()
    local ok, reason = exports.di_drone:Launch(source)
    if not ok then print(('no take-off: %s'):format(reason)) end
end)
```

### Server events

For other resources on the server. Both are local server events (`AddEventHandler`): clients cannot send them.

| Event | Arguments | When |
| --- | --- | --- |
| `di_drone:tookOff` | `src, netId` | A drone is in the air. |
| `di_drone:landed` | `src, reason` | A flight is over, with the reasons of `Open.OnLanded`. |

## Texts

All texts are in `locales/en.lua` and `locales/de.lua`, including the item's name and description (used when `Config.Item.label` and `description` are `nil`) and the controls line of the readout (`hud_controls`).
