---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server.

## Server hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.GangOf(src)` | nothing | The gang from your own gang system: return the gang id of `Config.Gangs` and the grade. Return nothing to use `gang`, `job` and `ace` of `Config.Gangs`. |
| `Open.CanAttack(src, territory)` | `true` | An extra rule after all checks of the script. `territory = { id, label, owner }`. Return `false` and a text to refuse. |
| `Open.CanFight(src, territory)` | `true` | Whether a member inside the zone joins the fight, e.g. not while handcuffed. |
| `Open.IsDead(src)` | the state bags `isDead` and `dead` | Whether the player counts as dead or downed. |
| `Open.PlayerName(src)` | the character name | The name in kill messages and the log. |
| `Open.VehicleSpawned(src, vehicle, territory, side)` | nothing | A war car stands at its spot and the player sits in it, e.g. to give the keys of your key script. |
| `Open.WarStarted(war)` | nothing | An attack was announced. `war = { territory, label, attacker, defender }`. |
| `Open.WarEnded(territory, winner, loser, points, fighters)` | nothing | A war ended, e.g. to pay the winners. Not called when an admin stops a war. |
| `Open.Log(src, action, data)` | nothing | `'attack'`, `'fight'`, `'enlist'`, `'kill'`, `'death'`, `'vehicle'`, `'end'`, `'stop'`, `'owner'` and `'cooldown'`, for your logs. `src` is `0` for the server. |

### A reward for the winners

```lua
function Open.WarEnded(territory, winner, loser, points, fighters)
    if not winner then return end
    for _, fighter in ipairs(fighters) do
        if fighter.source and fighter.gang == winner then
            DI.AddMoney(fighter.source, 'cash', 1000 + fighter.kills * 250)
        end
    end
end
```

| Value | What it holds |
| --- | --- |
| `territory` | `{ id, label }` |
| `winner` | The gang id that holds the territory now, or `nil` when an unowned territory stays unowned. |
| `loser` | The other gang id, or `nil` when there was none. |
| `points` | `{ attacker, defender, attackerGang, defenderGang }` |
| `fighters` | Everybody who fought, as `{ identifier, name, gang, side, kills, deaths, source }`. `source` is `nil` for a fighter who is offline at the end. |

The kills and deaths of every fighter are also printed in the server console when a war ends.

### Keys for war cars

```lua
function Open.VehicleSpawned(src, vehicle, territory, side)
    if GetResourceState('qbx_vehiclekeys') == 'started' then
        exports.qbx_vehiclekeys:GiveKeys(src, vehicle)
    end
end
```

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.CanOpen(territory)` | `true` | An extra rule before the NPC menu opens. |
| `OpenClient.IsDead()` | the game's check and the state bags | Whether the player counts as dead or downed. When it turns true for a fighter, the client tells the server. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | the text UI of di_core | The "[E] Gang war" prompt. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | the notification of di_core | Messages of the client. |
| `OpenClient.GiveWeapons(weapons, ammo)` | game weapons | The war's weapons when the player joins the fight and after every respawn. |
| `OpenClient.TakeWeapons(weapons)` | game weapons | Takes them back when the war ends. |
| `OpenClient.Heal(armour)` | full health and the armour | When the player joins the fight and after every respawn. |
| `OpenClient.Revive(place)` | the game's revive | Brings a fallen fighter back: at the own spawn after the respawn time, or where they lie when the war ends. |
| `OpenClient.OnEnlist(war)`, `OpenClient.OnRelease()` | nothing | The player joined a fight or it ended for them. |

### Weapons and your inventory

The war's weapons are game weapons. With ox_inventory, `GiveWeapons` switches on its weapon wheel while the player fights, so the inventory leaves these weapons alone and the player's own weapons stay in the inventory. On ESX without ox_inventory, `TakeWeapons` gives the ESX loadout back afterwards. Change both hooks if your inventory handles weapons differently.

### Your death script

A fighter who falls lies down as always. After the respawn time the script calls `Revive` and puts them at their side's spawn. If your death script keeps its own death screen, add its revive event to `Revive`, and make sure `IsDead` (client and server) knows its state, e.g. a state bag it sets.

## Admin commands

| Command | What it does |
| --- | --- |
| `/gwstart <territory> <gang>` | Announces an attack by that gang. It skips the rank, the cooldown and the player counts, not the rules that keep two wars apart. |
| `/gwstop <territory>` | Ends the war without a winner. The holder and the cooldown stay as they were. |
| `/gwowner <territory> <gang or none>` | Sets the holder, not while a war runs there. |
| `/gwcooldown <territory>` | The territory may be attacked again at once. |

Without a valid territory or gang, a command lists the ids it knows. Rename the commands in `Config.Commands`.

## Exports

### Server

```lua
exports.di_gangwar:IsInWar(source)       -- true while the player fights in a war
exports.di_gangwar:GetWar(territoryId)   -- { territory, label, attacker, defender, phase, remaining, points, fighters } or nil
exports.di_gangwar:GetOwner(territoryId) -- the gang id that holds the territory, or nil
```

`phase` is `'prepare'` or `'fight'`, `remaining` the seconds until the fight starts or ends, `points` and `fighters` are `{ attacker, defender }`.

### Client

```lua
exports.di_gangwar:IsInWar()             -- true while the player fights in a war
exports.di_gangwar:GetOwner(territoryId) -- the gang id that holds the territory, or nil
```

> [!TIP]
> Use `IsInWar` in other scripts to block things during a fight, e.g. a garage menu or a phone call.

## The scoreboard

When [HUD](../hud/README.md) runs, its scoreboard shows the two gangs in their colours, the points and the time left, for fighters and for everybody inside the zone of a running fight. Without HUD the war still runs; the players get the messages only.
