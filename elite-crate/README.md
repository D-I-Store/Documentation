---
order: 45
icon: i-lucide-laptop
---

# Elite Crate

Elite Crate (`di_elite_crate`) is a locked crate with a laptop on top. A player hacks the laptop and a green countdown runs on its screen, the same for every player. At zero the screen shows OPEN and the server fires an event for your loot script.

## Model

| Model | Size | Triangles (high / medium / low / very low) | Visible up to |
| --- | --- | --- | --- |
| `di_elite_crate` | 1.05 x 1.01 x 1.25 m | 2385 / 949 / 371 / 219 | 25 / 60 / 120 / 250 m |

- The textures are inside the model: one set for the crate and one for the laptop, each with diffuse 2048, normal and specular 1024.
- The laptop screen is the texture `script_rt_di_elite_crate_screen`. GTA links a texture to a named render target only when its name starts with `script_rt_`. The script draws on the render target `di_elite_crate_screen`. The screen is 1024 x 512.

## Requirements

None. The resource runs standalone. [ox_target](https://overextended.dev/ox_target) is used when it runs, otherwise an E prompt. With [di_core](../di_core/README.md) running, the E prompt and the messages show in your server's UI (the Progress & Prompt look of [di_interact](../interact/README.md), ox_lib or what you set in di_core), otherwise in GTA's own help text and feed.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_elite_crate`.
2. Start it in your `server.cfg`:

```bash
ensure di_elite_crate
```

3. Place crates with your map editor, or spawn `di_elite_crate` from a script.
4. Test: `/elitecrate` spawns a crate in front of you. It needs the ace `command.elitecrate`. Turn it off on a live server with `Config.TestCommand = false`.

## How it works

- Interaction: ox_target when it runs, otherwise an E prompt within `Config.InteractDistance` (2 m). Set `Config.Interaction` to force one of them. With di_core the prompt outlines the crate and the messages carry the heading `Config.Text.title`.
- The server keeps every running hack, so a player who joins late sees the right time.
- A locked crate shows a padlock and the time the hack takes.
- While a hack runs the laptop shows an animated terminal: the timer on top, below it typed commands, progress bars, memory dumps and key cracking in six steps from CONNECT to OVERRIDE. When the crate opens it shows ACCESS GRANTED. Every player sees the same lines. All commands are made up.
- While a hack runs the laptop beeps every 3 seconds, in step with the countdown. Every player within 25 m hears it from the crate.
- After `Config.OpenTime` (5 minutes) the crate can be hacked again. With `0` it stays open until a restart.
- The screen shows the crate closest to you. GTA has one render target per name, so two crates next to each other show the same picture.

## Configuration

Everything is in `config.lua`.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Duration` | `15 * 60` | Seconds the hack takes. |
| `Config.OpenTime` | `5 * 60` | Seconds the crate shows OPEN before it can be hacked again. `0` keeps it open until a restart. |
| `Config.InteractDistance` | `2.0` | Metres from the crate to start the hack. |
| `Config.DrawDistance` | `20.0` | The screen is drawn while you are this close to a crate. |
| `Config.Interaction` | `'auto'` | `'auto'`: ox_target when it runs, else the E prompt. `'target'` or `'key'` force one of them. |
| `Config.Beep` | | The beep while a hack runs: `interval` (3 seconds), `distance` (25 m), and the GTA sound as `name` and `set`. `false` turns it off. |
| `Config.HackScreen` | `true` | The animated screen: padlock and terminal. `false` shows only the plain timer. |
| `Config.Screen` | | The look of the screen: `background`, `green` and `dim` colours (three numbers 0 to 255), and for the plain timer `font`, the size and line start of the timer (`timerScale`, `timerY`) and of the label below it (`labelScale`, `labelY`). A line start is `0` at the top of the screen and `1` at the bottom. |
| `Config.Text` | | The heading of the messages (`title`, used with di_core), the prompt, the target label, the messages and the three screen labels `LOCKED`, `HACKING` and `OPEN`. A long label is written smaller so it stays on the screen. `started` takes the minutes as `%d` (rounded up, at least 1). |
| `Config.TestCommand` | `true` | `/elitecrate` spawns a crate in front of you. Set `false` on a live server. |

Leave `Config.Model` and `Config.RenderTarget` as they are: they name the model and its screen.

## Events and exports (server)

```lua
AddEventHandler('di_elite_crate:unlocked', function(coords, startedBy)
    -- give loot, spawn guards, ... startedBy is the player id (nil when started by export)
end)

AddEventHandler('di_elite_crate:started', function(coords, startedBy) end)
AddEventHandler('di_elite_crate:reset', function(coords) end)

exports.di_elite_crate:StartHack(coords)            -- start a hack from your own script
local state, secondsLeft = exports.di_elite_crate:GetState(coords)  -- 'locked' | 'hacking' | 'open'
exports.di_elite_crate:Reset(coords)                -- lock the crate again
```

Two coordinates less than 0.5 m apart count as the same crate.

> [!WARNING]
> The server checks that the player stands near the coordinates they send. It cannot see map-placed props, so if a cheater could gain from a fake hack, check in your loot script that a crate really stands at `coords`.

## Built-in tests

With [di_core](../di_core/README.md) installed, `/ditest di_elite_crate` checks the config, the exports and events, and a hack on a crate in front of you. Without di_core the resource runs the same, only without the tests. See [Built-in tests](../di_core/ditest.md).
