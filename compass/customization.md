---
order: 3
---

# Customization

Change the texts, add a language and hook your own code into Compass & Ping. Everything here stays editable when the resource is escrowed.

## What stays editable

These files are excluded from escrow:

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language. |
| `server/open.lua` | Server hooks: extra ping rules, who else sees a ping, a callback per ping, the death check. |
| `client/open.lua` | Client hooks: notifications, extra ping and compass rules, the death check, a callback per ping. |
| `client/textures.lua`, `client/atlas.lua` | The compass picture and where each part of it lies. See [The compass picture](#the-compass-picture). |

Everything else is escrowed.

## Languages

English and German ship with the script. `Config.Locale` in `config.lua` picks the language:

```lua
Config.Locale = 'auto'  -- the language set in di_core (Config.Locale there)
Config.Locale = 'de'    -- German for the compass only
```

`'auto'` follows di_core, so one setting there covers every D.I-Store script. If no file exists for the code, the script uses English and prints a warning in the console.

### Add a language

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/nl.lua`.
2. In the copy, change `Locales.en` to `Locales.nl` and translate the texts on the right.
3. Set `Config.Locale = 'nl'` in `config.lua`, or in di_core's `config.lua` for all scripts.
4. Restart `di_compass`.

Keep every `%s`: it is replaced with a number. A text you leave out shows in English, and the console names it once.

> [!NOTE]
> The compass draws the distance from its own picture, which holds the digits, a space and the letters `m` and `м`. Other letters in your `distance` text show under the diamond in the world, but not on the compass.

### Texts

| Key | English text |
|-----|--------------|
| `keybind` | `Ping (mark a spot)` |
| `blip_location` | `Ping` |
| `blip_enemy` | `Enemy ping` |
| `distance` | `%s m` |
| `compass_shown` | `Compass shown.` |
| `compass_hidden` | `Compass hidden. Type the command again to show it.` |
| `compass_command` | `Show or hide the compass` |
| `ping_rate_limited` | `Too many pings. Wait a moment.` |

`keybind` is the key's name in **Settings > Key Bindings > FiveM**. `ping_rate_limited` is the notice for a player past `Config.Ping.rateLimit`.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanPing(src, kind, position)` | Before a ping is placed, after every built-in check. Return `false` to refuse, for example while the player is handcuffed. |
| `Open.GetAudience(src)` | When a ping is placed. Returns extra server ids that see it. See [Who sees a ping](./sharing.md#your-own-party-or-squad-script). |
| `Open.OnPing(src, mark, recipients)` | After a ping was placed. `mark` holds `id`, `ownerId`, `ownerName`, `kind`, `position`, `durationMs` and `onMate`. `ownerId` is for the server only: no player gets it. `recipients` holds the server ids that got it. Strangers among them got the mark without the name (see [Teammates and strangers](./sharing.md#teammates-and-strangers)). `onMate` is `true` on an enemy ping that marked a teammate and became a location ping. |
| `Open.IsDead(src)` | Whether the player counts as dead. By default it checks the ped's health, the death metadata of Qbox and the `isDead` / `dead` state bags. If your death script uses another check, add it here. |

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.Notify(message, kind)` | Messages to the player, for example from `/compass` or past the ping rate limit. Uses di_core's notification by default. |
| `OpenClient.CanPing()` | Before the ping key does anything. Return `false` to block it. |
| `OpenClient.CanShowCompass()` | Twice a second. Return `false` to hide the compass, for example when your HUD's compass setting is off. |
| `OpenClient.IsDead()` | Whether this player is dead or downed. By default it checks the ped's health, the `isDead` / `dead` state bags and the death metadata of Qbox (`isdead`, `inlaststand`), like `Open.IsDead` on the server. |
| `OpenClient.OnPing(mark)` | A ping reached this player, their own included. `mark` is the same as in `Open.OnPing`, but without `ownerId`: on the player's own ping it holds `mine = true` instead. `ownerName` is empty when this player is a stranger to the pinger. |

## Exports and events

### Client

```lua
-- Hide the compass while your full-screen UI is open, show it again afterwards.
TriggerEvent('di_compass:setVisible', false)
TriggerEvent('di_compass:setVisible', true)

exports.di_compass:SetCompassVisible(false)  -- the same as an export
exports.di_compass:IsCompassVisible()        -- whether it is on screen right now
exports.di_compass:GetPings()                -- the pings this player sees
```

`GetPings` returns a list of `{ id, mine, ownerName, kind, position, expiresIn }`, with `expiresIn` in milliseconds. `mine` is `true` on the player's own pings; other players never get the pinger's server id. `ownerName` is empty for pings of players this player is a stranger to.

### Server

```lua
-- Place a ping for a player, with the server's checks of a key press.
local id, reason = exports.di_compass:Ping(source, 'location', vec3(x, y, z))

exports.di_compass:RemovePings(source)  -- takes all of the player's pings down, returns how many
exports.di_compass:GetPings(source)     -- list of { id, kind, position, expiresIn }
```

`Ping` returns the ping id, or `nil` and the reason it was refused. It runs the server's checks of a key press: pings switched on (`Config.Ping.enabled`), the kind, the cooldown and the rate limit, a loaded character, alive, the vehicle rule, the range and `Open.CanPing`. It skips the request budget, which only paces key presses, and the client's checks (`OpenClient.CanPing`, the pause menu).

## The compass picture

The compass is one picture, `textures/compass.png`, drawn pixel for pixel. `client/atlas.lua` says where each part lies: the strip, the needle and the digits. A picture with a different layout needs a new atlas.

The pictures are embedded in `client/textures.lua`, because the FiveM client for GTA V Enhanced cannot load a resource file as a texture. After you change a picture in `textures/`, embed it again:

```bash
powershell -ExecutionPolicy Bypass -File textures\embed.ps1
```

The ping colours come from `Config.Kinds`, not from the picture.
