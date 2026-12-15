---
order: 2
---

# UI providers

Every D.I-Store script shows its notifications, progress bars and prompts through `di_core`. You choose the system once in `Config.UI`, and all scripts follow.

## Config.UI

```lua
Config.UI = {
    notify = 'auto',         -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'qbox' | 'event' | 'custom'
    progress = 'auto',       -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'custom' (needs a result, so no 'event')
    progressStyle = 'bar',   -- ox_lib only: 'bar' | 'circle'
    textUI = 'auto',         -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'event' | 'custom'
    events = { ... },        -- used with 'event', see below
}
```

| Key | What it controls |
|-----|------------------|
| `notify` | Notifications (`Notify` on client and server). |
| `progress` | Progress bars (`Progress`, `CancelProgress`, `IsProgressActive`, `ShowProgress`, `HideProgress`). |
| `progressStyle` | `'bar'` or `'circle'`, only for the ox_lib progress. |
| `textUI` | Prompts such as `[E] Open` (`ShowTextUI`, `HideTextUI`). |
| `events` | Event names and arguments for the `'event'` provider. |

Anything a provider does not offer falls back to ox_lib. A provider name `di_core` does not know prints `Config.UI.<key> = "<name>" is unknown, using ox_lib` in the client console (F8) and uses ox_lib.

## Providers

| Provider | Notify | Progress | Text UI |
|----------|--------|----------|---------|
| `auto` (default) | di_interact while it runs, else ox_lib | di_interact while it runs, else ox_lib | di_interact while it runs, else ox_lib |
| `di_interact` | its notifications | its progress bar | its key prompt |
| `ox_lib` | `lib.notify` | `lib.progressBar` or `lib.progressCircle` | `lib.showTextUI` |
| `esx` | `esx_notify` | `esx_progressbar` | `esx_textui` |
| `qbox` | `qbx_core` notify | ox_lib | ox_lib |
| `event` | your client or server event | ox_lib | your event |
| `custom` | your function | your function | your function |

### auto and di_interact

`'auto'` is the default for `notify`, `progress` and `textUI`. It uses [Progress & Prompt](../interact/README.md) (`di_interact`) while that resource is started and ox_lib otherwise, so you install di_interact and change nothing here. `'di_interact'` asks for it by name and still uses ox_lib while the resource is stopped. Set `'ox_lib'` to keep ox_lib although di_interact runs.

If your `config.lua` is from a di_core before 0.7.0, it still says `'ox_lib'` there. Change `notify`, `progress` and `textUI` to `'auto'` to use di_interact.

### ox_lib

The default for notifications. Progress uses `lib.progressBar`, or `lib.progressCircle` when `progressStyle = 'circle'`. All progress options of ox_lib work.

### esx

Uses ESX's own resources: `ESX.ShowNotification`, `ESX.Progressbar` and `ESX.TextUI`. It needs `es_extended`.

- Notify types: `success` and `error` stay as they are, `inform` and `warning` are shown as `info`.
- Progress: only the label, the duration, the animation (`anim.dict`/`anim.clip` or `anim.scenario`) and freezing the player (`disable.move`) are passed on. esx_progressbar ignores `canCancel`, `useWhileDead`, `disable.car`, `disable.combat` and `prop`. Use `ox_lib` or `custom` when you need them.
- Text UI: the prompt is shown with the type `info`. Extra options are ignored.

### qbox

Notifications go through `qbx_core`'s `Notify`. When a script passes a title, the title is the first line and the message is the caption. Qbox itself uses ox_lib for progress bars and prompts, so `di_core` does the same.

### event

For notify and prompt resources that listen to an event. You need no code, only the event name and the order of its arguments in `Config.UI.events`.

### custom

Your own functions in `custom/client.lua`. Use it for any resource that has an export, and for every progress bar that is not ox_lib or ESX.

## Your own events

Set `notify` and/or `textUI` to `'event'` and describe the events in `Config.UI.events`:

```lua
Config.UI = {
    notify = 'event',
    textUI = 'event',
    -- ...
    events = {
        notify = {
            name = 'okokNotify:Alert',
            args = { '$title', '$message', '$duration', '$type' },
            types = { inform = 'info', success = 'success', error = 'error', warning = 'warning' },
        },
        -- Example with one table argument:
        -- notify = { name = 'mythic_notify:client:SendAlert', args = { { type = '$type', text = '$message', length = '$duration' } } },
        showTextUI = { name = 'cd_drawtextui:ShowUI', args = { 'show', '$text' } },
        hideTextUI = { name = 'cd_drawtextui:HideUI', args = {} },
    },
}
```

Each entry has these fields:

| Field | Meaning |
|-------|---------|
| `name` | The event name. |
| `args` | The arguments, in the order the event expects them. |
| `types` | `notify` only: maps the `di_core` types (`inform`, `success`, `error`, `warning`) to your resource's type names. A type without a mapping is sent as it is. |
| `server` | `true` sends a server event instead of a client event. |

Inside `args`, these placeholders are filled in. Anything else is sent as written. Tables are filled in the same way, so one table argument works too.

| Placeholder | Value |
|-------------|-------|
| `$message` | The notification text. |
| `$title` | The notification title, or an empty string. |
| `$type` | The notification type, after `types`. |
| `$duration` | The duration in milliseconds, `5000` when the script passes none. |
| `$text` | The prompt text (`showTextUI`). |

When an entry is missing or has no `name`, that call falls back to ox_lib.

> [!NOTE]
> There is no `'event'` option for progress bars. A script waits for the bar and needs to know whether the player completed or cancelled it, and an event cannot report that. Use `'custom'` instead.

## Your own functions

Set any `Config.UI` entry to `'custom'` and edit `custom/client.lua`. The file stays editable when `di_core` is escrowed. Each function you leave out falls back to ox_lib.

The file defines `DI.UI.custom` with these functions:

| Function | Called for |
|----------|------------|
| `notify(message, kind, duration, title)` | Notifications. `kind` is `'inform'`, `'success'`, `'error'` or `'warning'`, `duration` is in milliseconds, `title` is optional. |
| `progress(options)` | Progress bars. Must wait until the bar ends and return `true` (completed) or `false` (cancelled). |
| `cancelProgress()` | Cancelling the running progress bar. |
| `isProgressActive()` | Must return `true` while a progress bar runs. |
| `showTextUI(text, options)` | Showing a prompt such as `[E] Loot airdrop`. |
| `hideTextUI()` | Hiding the prompt. |

The `options` of `progress` use the ox_lib progressBar format:

```lua
{
    duration = 5000,          -- ms
    label = 'Opening crate',
    canCancel = true,
    useWhileDead = false,
    disable = { move = true, car = true, combat = true, mouse = false, sprint = true },
    anim = { dict = ..., clip = ..., flag = ... },   -- or { scenario = ... }
    prop = { model = ..., bone = ..., pos = ..., rot = ... },
}
```

### Notify example

The shipped file calls ox_lib and has examples for other resources in comments. To use okokNotify, uncomment its line and remove the ox_lib call:

```lua
notify = function(message, kind, duration, title)
    exports['okokNotify']:Alert(title or 'Info', message, duration or 5000, kind == 'inform' and 'info' or kind)
end,
```

The file has the same kind of example for `mythic_notify` and `brutal_notify`:

```lua
-- mythic_notify:
-- exports['mythic_notify']:DoHudText(kind == 'error' and 'error' or 'inform', message)

-- brutal_notify:
-- exports['brutal_notify']:SendAlert(title or 'Info', message, duration or 5000, kind == 'inform' and 'info' or kind)
```

### Progress example

A progress function must block until the bar ends. For a callback based resource, wait on a promise:

```lua
progress = function(options)
    local p = promise.new()
    exports['progressbar']:Progress({
        name = 'di_progress', duration = options.duration, label = options.label,
        useWhileDead = options.useWhileDead, canCancel = options.canCancel,
        controlDisables = { disableMovement = options.disable and options.disable.move,
                            disableCarMovement = options.disable and options.disable.car,
                            disableCombat = options.disable and options.disable.combat },
        animation = options.anim and { animDict = options.anim.dict, anim = options.anim.clip } or nil,
    }, function(cancelled) p:resolve(not cancelled) end)
    return Citizen.Await(p)
end,
```

If you replace `progress`, replace `cancelProgress` and `isProgressActive` as well, so they talk to the same resource.

### Text UI example

For cd_drawtextui:

```lua
showTextUI = function(text, options)
    TriggerEvent('cd_drawtextui:ShowUI', 'show', text)
end,

hideTextUI = function()
    TriggerEvent('cd_drawtextui:HideUI')
end,
```

> [!TIP]
> Check the documentation of the resource you use for its exact export or event. The examples follow the common versions of those resources.
