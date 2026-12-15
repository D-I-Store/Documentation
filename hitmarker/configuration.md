---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_hitmarker`). A wrong value falls back to its default, and the console says so.

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |
| `Config.Debug` | `false` | Prints every counted hit (F8 console) and every confirmation (server console). |
| `Config.Command` | `'hitmarker'` | The command that opens the settings menu. `false`: no command; open the menu with the export `OpenMenu`. |

## Which hits count

Only hits the player lands with their own ped count: not a ram with a car, not the player's own ped, not a car, not a body that was dead before the hit.

```lua
Config.Targets = {
    players = true,
    peds = true,
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `players` | `true` | Hits on other players count. |
| `peds` | `true` | Hits on every other ped count: NPCs and animals. |

## The damage numbers

```lua
Config.Numbers = {
    duration = 600,
    height = 1.0,
    scale = 0.4,
    pop = 0.5,
    rise = 0.15,
    drift = 0.3,
    max = 12,
    maxDamage = 999,
    outline = true,
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `duration` | `600` | Milliseconds a number stays on screen. |
| `height` | `1.0` | Metres above the victim's hips where a number starts: over the head. |
| `scale` | `0.4` | The text size of a number. |
| `pop` | `0.5` | How much larger a number starts: `0.5` is 50 % larger, shrinking to its size while it fades. `0`: no pop. |
| `rise` | `0.15` | Metres a number rises while it fades. |
| `drift` | `0.3` | Metres a number drifts to the side at most, to a random side, so numbers of quick hits do not cover each other. `0`: straight up. |
| `max` | `12` | Numbers on screen at once (1–32). A new one replaces the oldest. |
| `maxDamage` | `999` | The highest number shown. A number is always whole; a hit whose damage reads as none still shows `1`, so the player sees that it landed. |
| `outline` | `true` | A dark outline around the numbers, readable on a bright sky as on a dark wall. |

> [!NOTE]
> Each number on screen takes one of the 32 draw origins GTA allows a frame. Every other script that draws text in the world (name tags, markers with text) shares them. Keep `max` at 12 or less.

## Hits on a ped another client owns

The shooter's game sees only the synced health of a ped another client owns, which is every other player and the NPCs near other players. Several hits arrive there as one (three hits of 24 show 72), a kill as the whole health bar. With the confirmation on, the server reads what each hit really dealt and tells the shooter, so the number is right. The sound plays at once either way.

```lua
Config.Confirm = {
    enabled = true,
    timeout = 1000,
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Ask the server for the damage of these hits. `false`: the number shows what the shooter's game saw, at once. |
| `timeout` | `1000` | Milliseconds the number waits for the server. Without an answer in time it shows what the shooter's game saw. `0`: it shows nothing then. |

The server only answers players who have their damage numbers on. A hit another resource cancelled before di_hitmarker saw it (an anticheat that drops a hit) is never confirmed: start di_hitmarker after your anticheat. With `timeout` above `0` such a hit still shows the shooter's own reading after the timeout; set `0` to show only confirmed numbers. To keep hits quiet in certain places, use the hook `Open.CanConfirm` (see [Customization](./customization.md#server-hooks)).

## Sounds

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Volume` | `0.1` | How loud every hit sound plays, `0.0` to `1.0`, in game and in the menu's preview. |
| `Config.Sounds` | three sounds | The sounds a player can pick for a hit and for a headshot. |
| `Config.ArmourCrackSound` | `'armorbreak.wav'` | The sound of the hit that breaks the victim's armour. It goes with the player's hit sound switch. `false`: that hit plays the hit sound. |

```lua
Config.Sounds = {
    { id = 'classic', label = 'Classic', file = 'hitmarker.webm' },
    { id = 'popSoft', label = 'Pop Soft', file = 'hit-pop-soft.wav' },
    { id = 'popDrop', label = 'Pop Drop', file = 'hit-pop-drop.wav' },
}
```

| Field | What it does |
| --- | --- |
| `id` | A short unique name. The player's settings save it; `Config.Defaults` uses it. |
| `label` | The name in the menu. |
| `file` | The file in `html/sounds/`: a `.wav`, `.ogg`, `.mp3` or `.webm`, a plain file name. |

How to add your own sound is on the [Customization](./customization.md#your-own-sounds) page.

## Fonts

The fonts a player can pick for the numbers: GTA's own text fonts.

```lua
Config.Fonts = {
    { id = 4, label = 'Chalet Comprime' },
    { id = 0, label = 'Chalet London' },
    { id = 1, label = 'House Script' },
    { id = 2, label = 'Monospace' },
    { id = 7, label = 'Pricedown' },
}
```

| Field | What it does |
| --- | --- |
| `id` | The game's font id. |
| `label` | The name in the menu. |

## Colours

The colours a player can pick for each kind of hit. There is no free colour input in the menu: players pick from this palette.

```lua
Config.Colors = {
    { hex = '#ffffff', label = 'color_white' },
    { hex = '#ff3232', label = 'color_red' },
    { hex = '#ff8c1a', label = 'color_orange' },
    { hex = '#ffe14d', label = 'color_yellow' },
    { hex = '#42ff48', label = 'color_green' },
    { hex = '#00e5ff', label = 'color_cyan' },
    { hex = '#3461ff', label = 'color_blue' },
    { hex = '#c04dff', label = 'color_purple' },
}
```

| Field | What it does |
| --- | --- |
| `hex` | The colour as `#rrggbb`. |
| `label` | The name in the menu: a text of the locales (`color_red`, translated for each language) or your own text (`'Pink'`). |

A player keeps a colour you later take out of the palette; the menu shows its hex code until they pick another one.

## Settings of a new player

What a player starts with, and what **Reset to default** in the menu brings back. Every player's own settings are saved on their PC (a resource KVP), per server.

```lua
Config.Defaults = {
    numbers = true,
    hitSound = true,
    hitSoundId = 'popSoft',
    headshotSound = true,
    headshotSoundId = 'popDrop',
    font = 4,
    colors = {
        health = '#42ff48',
        armor = '#3461ff',
        headshot = '#ff3232',
    },
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `numbers` | `true` | Damage numbers over the victim. |
| `hitSound` | `true` | A sound for every hit, and the armour crack sound. |
| `hitSoundId` | `'popSoft'` | The hit sound: an `id` of `Config.Sounds`. |
| `headshotSound` | `true` | An own sound for a headshot. Off: a headshot plays the hit sound. |
| `headshotSoundId` | `'popDrop'` | The headshot sound: an `id` of `Config.Sounds`. |
| `font` | `4` | An `id` of `Config.Fonts`. |
| `colors.health` | `'#42ff48'` | A hit on health. |
| `colors.armor` | `'#3461ff'` | A hit on a victim that still wears armour after it. |
| `colors.headshot` | `'#ff3232'` | A hit on the head. It wins over the armour colour. |

A change of `Config.Defaults` reaches every player who never changed a setting. A player who changed any setting has all of them saved and keeps them until they pick **Reset to default**.

## Texts

Every text is in `locales/en.lua` and `locales/de.lua`. Change them there; both files stay editable when the resource is escrowed.
