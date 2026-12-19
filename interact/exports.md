---
order: 2
---

# Exports

All exports are client exports. D.I-Store scripts do not call them directly: they go through di_core, see [With di_core](#with-di_core).

## The prompt

| Export | Returns |
|--------|---------|
| `ShowPrompt(text, options?)` | Nothing. Shows the prompt, or changes it when one shows already. |
| `HidePrompt()` | Nothing. Hides the prompt. Call it when the player walks away. |
| `IsPromptVisible()` | `true` while a prompt shows. |

`text` is a string or a table:

```lua
exports.di_interact:ShowPrompt('[E] Open the door')                      -- the key E and the text
exports.di_interact:ShowPrompt({ key = 'E', label = 'Open the door' })   -- the same
exports.di_interact:ShowPrompt('You need this here: Axe')                -- no key: an icon in the hexagon
```

A string that starts with a key in square brackets is split into the key and the text. `options` may hold `key` and `icon` and wins over what the text says. `icon` is `'info'`, `'stopwatch'` or a picture address (see [Your own icon](./configuration.md#your-own-icon)).

`options.entity` is the prop, person or vehicle the prompt belongs to. A prop or a vehicle gets the outline while the prompt shows (a person never) and loses it with `HidePrompt` (see [The outline](./configuration.md#the-outline)):

```lua
exports.di_interact:ShowPrompt('[E] Open the trunk', { entity = vehicle })
```

One prompt shows at a time. A second call replaces the first.

## The outline without a prompt

| Export | Returns |
|--------|---------|
| `Outline(entity)` | Nothing. Outlines this entity, for example for your own target. `Outline(nil)` takes it away. |
| `ClearOutline()` | Nothing. Takes the outline of `Outline` away. |

One entity has the outline at a time. A prompt with an `entity` takes it over, and `HidePrompt` leaves an outline of `Outline` alone. `Config.Outline` decides as everywhere whether it draws and in which colour.

## A progress bar that waits

| Export | Returns |
|--------|---------|
| `Progress(options, after?)` | `true` when the bar ran to its end, `false` when it was cancelled or could not start. |
| `CancelProgress()` | Nothing. Cancels the running bar. |
| `IsProgressActive()` | `true` while a bar runs or shows. |

`options` use the format of ox_lib's `progressBar`:

```lua
local done = exports.di_interact:Progress({
    duration = 5000,          -- milliseconds
    label = 'Repairing',
    canCancel = true,         -- the cancel key of config.lua ends it
    useWhileDead = false,
    disable = { move = true, car = true, combat = true, mouse = false, sprint = true },
    anim = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 49 },   -- or { scenario = 'PROP_HUMAN_BUM_BIN' }
    prop = { model = 'prop_tool_wrench', bone = 60309, pos = vec3(0.0, 0.0, 0.0), rot = vec3(0.0, 0.0, 0.0) },
    icon = 'stopwatch',       -- optional, for this bar only
})
if done then
    -- the player waited until the end
end
```

The call waits until the bar ends. It returns `false` at once when another bar runs, or when the player is dead and `useWhileDead` is not set. The player dying ends a running bar the same way. `prop` is one prop or a list of props. They exist in the player's own game only.

With a function as the second argument the call returns at once and the function gets the result:

```lua
exports.di_interact:Progress({ duration = 5000, label = 'Repairing' }, function(done)
    print(done)
end)
```

## A progress bar that only shows

For a script that keeps the time itself, for example on the server:

| Export | Returns |
|--------|---------|
| `ShowProgress(info)` | `true` when the bar shows, `false` while a waiting bar runs. |
| `HideProgress()` | Nothing. Hides it. |

```lua
exports.di_interact:ShowProgress({
    label = 'Chopping',
    hint = '[X] Stop',        -- small, under the squares
    duration = 8000,          -- the bar fills over this time
    icon = 'stopwatch',       -- optional
})
-- later, when your script says the work is done:
exports.di_interact:HideProgress()
```

This bar plays no animation and takes no controls away. It fills over `duration` and stays full until you hide it.

## Notifications

| Export | Returns |
|--------|---------|
| `Notify(message, kind?, duration?, title?)` | Nothing. Shows a card at the left edge. |

```lua
exports.di_interact:Notify('The door is open.', 'success', 5000, 'Garage')
exports.di_interact:Notify({ title = 'Garage', description = 'The door is open.', type = 'success' })   -- ox_lib's format works too
```

`kind` is `'inform'` (or `'info'`), `'success'`, `'warning'` or `'error'`; anything else is `'inform'`. `duration` is in milliseconds and defaults to `Config.Notify.duration`. Without a title the card takes the name of its kind as its heading (Info, Success, Warning, Error) and the text stands under it; with `Config.Notify.kindTitle = false` the text takes the heading line.

From a server script:

```lua
TriggerClientEvent('di_interact:client:notify', source, 'The door is open.', 'success', 5000, 'Garage')
```

## The announcement

| Export | Returns |
|--------|---------|
| `Announce(title, message, duration?)` | Nothing. Shows the card at the top centre. |

An announcement is meant for everybody, so it usually comes from the server:

```lua
TriggerClientEvent('di_interact:client:announce', -1, 'Server', 'Restart in 10 minutes.', 15000)
```

`duration` is in milliseconds and defaults to `Config.Announce.duration`. The [Admin Menu](../admin-menu/README.md) sends its announcements this way while di_interact runs.

## With di_core

di_core 0.7.0 and newer knows di_interact as a UI provider. In di_core's `config.lua`:

```lua
Config.UI = {
    notify = 'auto',     -- di_interact while it runs, ox_lib otherwise
    progress = 'auto',
    textUI = 'auto',
}
```

`'auto'` is the default. `'di_interact'` asks for it by name and still falls back to ox_lib while the resource is stopped. `'ox_lib'` keeps ox_lib although di_interact runs.

In a script that uses di_core, call the bridge and not the exports, so the server owner's choice counts:

| di_core | di_interact |
|---------|-------------|
| `DI.Notify(message, kind, duration, title)` (client), `DI.Notify(src, message, kind, duration, title)` (server) | `Notify` |
| `DI.ShowTextUI(text, options)` | `ShowPrompt`. `options.entity` gets the outline, also while another system draws the prompt itself. |
| `DI.HideTextUI()` | `HidePrompt` |
| `DI.Progress(options)` | `Progress` |
| `DI.CancelProgress()` | `CancelProgress` |
| `DI.IsProgressActive()` | `IsProgressActive` |
| `DI.ShowProgress(info)` | `ShowProgress` |
| `DI.HideProgress()` | `HideProgress` |

`DI.ShowProgress` returns `false` when the chosen provider has no bar that only shows (ox_lib has none). A script draws its own bar then: this is how Farming keeps its own bar on a server without di_interact.
