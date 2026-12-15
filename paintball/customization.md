---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server.

## Server hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.CanPlay(src)` | `true` | An extra rule before a player may open the list or join, e.g. not while handcuffed. Return `false` and a text to refuse. |
| `Open.CanCreate(src, data)` | `true` | An extra rule before a player may create a lobby. `data = { name, max, map, weapons }`. |
| `Open.IsDead(src)` | the state bags `isDead` and `dead` | Whether the player counts as dead or downed. |
| `Open.PlayerName(src)` | the character name | The name other players see when they hit or are hit. |
| `Open.RoundEnded(lobby, winner, players)` | nothing | A round ended, e.g. to pay the winners. |
| `Open.Log(src, action, data)` | nothing | `'create'`, `'join'`, `'leave'`, `'out'` and `'round'`, for your logs. |

### A reward for the winners

```lua
function Open.RoundEnded(lobby, winner, players)
    if not winner then return end
    for _, player in ipairs(players) do
        if player.team == winner then
            DI.AddMoney(player.source, 'cash', 250)
        end
    end
end
```

`lobby` is `{ id, name, map, score = { team 1, team 2 } }`, `winner` is `1`, `2` or `nil` for a draw, `players` is everybody in the lobby at the end as `{ source, team }`.

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.CanOpen(point)` | `true` | An extra rule before the list opens. |
| `OpenClient.IsDead()` | the game's check and the state bags | Whether the player counts as dead or downed. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | the text UI of di_core | The "[E] Paintball" prompt. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | the notification of di_core | Every message of the script. |
| `OpenClient.GiveWeapons(weapons, ammo)` | game weapons | The lobby's weapons when the player comes into the arena. |
| `OpenClient.TakeWeapons(weapons)` | game weapons | Takes them back when the player leaves. |
| `OpenClient.Revive(spawn)` | the game's revive | A player died in the arena by something other than a hit (a fall from high up). |
| `OpenClient.OnEnter(lobby)`, `OpenClient.OnLeave()` | nothing | The player came into the arena or left it. |

### Weapons and your inventory

The weapons of a lobby are game weapons. With ox_inventory, `GiveWeapons` switches on its weapon wheel while the player is in the arena, so the inventory leaves these weapons alone and the player's own weapons stay in the inventory. On ESX without ox_inventory, `TakeWeapons` gives the ESX loadout back afterwards. Change both hooks if your inventory handles weapons differently.

### Your death script

`noDamage` heals every damage in the arena at once, so a death there is rare. If it happens, `Revive` brings the player back with the game's revive (and esx_ambulancejob's when it runs) and the script puts them at a spawn. Add the revive event of your death script there if it keeps its own death screen.

## Exports

### Server

```lua
exports.di_paintball:IsInArena(source)  -- true while the player plays paintball
exports.di_paintball:GetLobby(source)   -- { id, name, map, team } or nil
exports.di_paintball:Leave(source)      -- takes the player out of the arena
```

### Client

```lua
exports.di_paintball:IsInArena()  -- true while the player plays paintball
exports.di_paintball:Leave()      -- leaves the arena
```

> [!TIP]
> Use `IsInArena` in other scripts to block things in the arena, e.g. a phone call or a garage menu.

## The scoreboard

When [HUD](../hud/README.md) runs, the score of the two teams and the time left show on its scoreboard at the top centre, in the colours of `Config.Teams`. Without HUD, the round still runs; the players get the messages only.
