---
order: 32
icon: i-lucide-hexagon
---

# Progress & Prompt

Progress & Prompt (`di_interact`) draws a progress bar and a key prompt at the bottom centre of the screen, each in the Cloud Roleplay and the CloudPVP look. It also shows notifications at the left edge and announcements to everybody at the top centre. Every D.I-Store script uses them once the resource runs, and your own scripts call them with one export.

## Features

- A progress bar in three looks: the Cloud Roleplay bar with a hexagon icon, the same bar without the hexagon, and the CloudPVP bar with a stopwatch, squares that fill smoothly and the percent beside them.
- A key prompt in two looks: the CloudPVP hexagon with an outline, the key in it and the text under it, and a Cloud Roleplay variant with the filled hexagon. `[E] Open the door` becomes the key `E` and the text by itself.
- A prompt without a key, such as "You need this here: Axe", shows an icon in the hexagon.
- An outline around what the prompt belongs to: the ATM, the pump, the plant, the door or the car you work on. It can be turned off, and its colour and style are yours to pick.
- Your own interaction system: while di_interact is installed, every D.I-Store script set to `'auto'` uses the E key with this prompt and outline instead of the target (ox_target). di_core's [`Config.Interaction`](../di_core/configuration.md#interaction) switches it.
- Notifications in four kinds (info, success, warning, error): a dark card with the hexagon of its kind, a title, the text and a small ring that empties while it shows. Up to five stack at the left edge, above the map.
- An announcement to everybody: a card at the top centre with a megaphone hexagon, for example for a restart. A new one replaces the old one.
- The bar takes the options of ox_lib's `progressBar`: duration, label, cancel key, animation or scenario, props in the hand and the controls it takes away.
- Prompt and bar share one column. When both show, the prompt sits above the bar, and each opens and closes with a short animation.
- You pick the looks, the accent colour, the icon, the positions, the sizes, the times and the cancel key in `config.lua`.
- Every size follows the height of the game window, so it looks the same at any resolution.
- No requirements: the resource runs on any server, with or without a framework. English and German included.

## Requirements

None for the resource itself. For D.I-Store scripts to use it by themselves: [di_core](../di_core/README.md) 0.7.0 or newer.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_interact`: the exports use it.
2. Start it in your `server.cfg`. The position in the file does not matter:

```bash
ensure di_interact
```

3. Restart your server.

D.I-Store scripts pick it up through di_core. Its `Config.UI.notify`, `Config.UI.progress` and `Config.UI.textUI` are `'auto'` by default: di_interact while it runs, ox_lib otherwise. If your di_core `config.lua` is older and still says `'ox_lib'` there, set them to `'auto'` (see [UI providers](../di_core/ui-providers.md)).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua` and `locales/*.lua`.

## Quick start

1. Start the resource and join your server.
2. Walk to a place of a D.I-Store script that shows a prompt, for example a spot of Farming in key mode. The hexagon with the key shows at the bottom centre.
3. Press the key: the progress bar of that script runs in the look you set.

To try it without another script, run this in a client script of your own:

```lua
exports.di_interact:ShowPrompt('[E] Open the door')
local done = exports.di_interact:Progress({ duration = 5000, label = 'Opening', canCancel = true })
exports.di_interact:HidePrompt()
exports.di_interact:Notify('The door is open.', 'success', 5000, 'Garage')
```

An announcement to everybody comes from a server script:

```lua
TriggerClientEvent('di_interact:client:announce', -1, 'Server', 'Restart in 10 minutes.', 15000)
```

## Pages

- [Configuration](./configuration.md): the looks, colour, icon, positions, the cancel key, the outline, the notifications and the announcement.
- [Exports](./exports.md): the prompt, the outline, the progress bar, notifications and announcements from your own scripts, and how di_core uses them.
