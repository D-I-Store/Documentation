---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_chat`).

## Language and key

```lua
Config.Locale = 'auto'
Config.Debug = false
Config.Key = 'T'
```

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Locale` | `'auto'` | `'auto'` uses di_core's `Config.Locale`. Or a fixed code: `'en'`, `'de'` or your own file in `locales/`. |
| `Config.Debug` | `false` | Prints debug lines to the console. |
| `Config.Key` | `'T'` | The key that opens the input. It is the default only: players change it in **Settings > Key Bindings > FiveM**. |

For your own language, copy `locales/en.lua`, name it after your code and change `Locales.en` to that code.

## What players write

```lua
Config.Chat = {
    range = 50.0,
    sameBucket = true,

    maxLength = 200,
    history = 100,
    fadeAfter = 10,

    name = 'character',
    showId = true,
    requireCharacter = true,

    burst = 4,
    perSecond = 1.0,

    log = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `range` | `50.0` | How far a line carries, in metres. `0` sends it to everyone. |
| `sameBucket` | `true` | Only players in the same routing bucket (instance) get a line. |
| `maxLength` | `200` | Characters of one line. A longer line is cut. |
| `history` | `100` | Lines the window keeps. Older ones go for good. |
| `fadeAfter` | `10` | Seconds the closed window stays after the last line. `0`: it stays. |
| `name` | `'character'` | The name in front of a line: `'character'` (the character's name through di_core) or `'account'` (the FiveM name). |
| `showId` | `true` | Shows the server id behind the name: `(#12)`. |
| `requireCharacter` | `true` | A player without a loaded character cannot write. Commands still work. |
| `burst`, `perSecond` | `4`, `1.0` | The speed limit: a player may send `burst` lines at once, then `perSecond` come back each second. |
| `log` | `true` | Prints every line to the server console as `[Chat] Name (id): "text"`. |

Every line is cleaned on the server: runs of whitespace become one space, control, zero-width and direction characters go, and a letter keeps at most three combining marks. The window shows a line as text and never as markup.

## Name colours and badges

```lua
Config.Tags = {
    { label = 'Admin', color = '#E5484D', admin = true },
    -- { label = 'Police', color = '#3461FF', job = { police = 0 }, onDuty = true },
    -- { label = 'VIP', color = '#D8AD5A', ace = 'di_chat.vip' },
}
Config.MaxTags = 2
```

The list is checked from the top, and the first entry that fits colours the player's name. With `Config.Look.badges = true` the labels also show as slanted badges in front of the name, at most `Config.MaxTags`. Each entry has a `label`, a `color` and one rule:

| Rule | Who it fits |
|------|-------------|
| `admin = true` | Admins of di_core (`Config.AdminAce`, and on ESX `Config.AdminGroups`). |
| `ace = 'di_chat.vip'` | Players with this ace, for example `add_ace group.vip di_chat.vip allow`. |
| `job = { police = 0 }` | Players with this job from this grade on. With `onDuty = true` only while on duty. |
| `gang = { ballas = 0 }` | Players in this gang from this grade on (Qbox). |

For a colour or badge from your own script, such as a level, use `Open.GetTags` in `server/open.lua` (see [Other scripts](./compatibility.md#hooks)).

## Staff commands

```lua
Config.Commands = {
    clear = 'clearchat',
    mute = 'mute',
    unmute = 'unmute',
}
```

| Command | What it does |
|---------|--------------|
| `/clearchat` | Empties the window of every player and writes a Server line. |
| `/mute <id> [minutes]` | The player cannot write. Without minutes the mute lasts until the resource restarts. |
| `/unmute <id>` | Lifts the mute. |

Admins of di_core and the server console may run them. Change a name, or set an entry to `false` to switch that command off. A mute is kept in memory by the player's license: a reconnect keeps it, a restart of the resource lifts it.

## Suggestions

```lua
Config.Suggestions = {
    enabled = true,
    registered = true,
    hide = { '^_', '^%+', '^%-', '^sv_', '^onesync' },
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `enabled` | `true` | Shows the list under the input while a command is typed. |
| `registered` | `true` | Also lists commands no script described: every server command the player's aces allow and every command of the game client. With `false` only described commands show. |
| `hide` | see above | Commands that are never listed, as [Lua patterns](https://www.lua.org/manual/5.4/manual.html#6.4.1) matched against the name. |

A command is "described" when a script called `chat:addSuggestion` for it, as ox_lib's `lib.addCommand` and both frameworks do. Its help text and arguments show in the list.

## Messages of other scripts

```lua
Config.Compat = {
    messages = true,
    legacyEvent = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `messages` | `true` | Shows what other scripts send to FiveM's chat. `false` drops those messages. |
| `legacyEvent` | `true` | Fires the old server event `chatMessage` for every line, as FiveM's chat did. A script that cancels it stops the line. |

See [Other scripts](./compatibility.md) for what exactly works.

## The look

```lua
Config.Look = {
    accent = '#09A4FC',
    left = 24,
    top = 42,
    width = 494,
    height = 169,
    badges = false,
    scale = 1.0,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `accent` | `'#09A4FC'` | `Server:` in front of server lines, the picked suggestion, the "Jump to latest" button and the Tab key. |
| `left`, `top` | `24`, `42` | Distance from the left and the top, in pixels of a 1080p screen. |
| `width` | `494` | The width of the window. |
| `height` | `169` | The height of the list of lines. 169 shows six lines. |
| `badges` | `false` | `true` shows the labels of `Config.Tags` as slanted badges in front of the name. |
| `scale` | `1.0` | The size of the whole window. |

Every size follows the height of the game window, so the chat looks the same at any resolution.
