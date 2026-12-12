---
order: 15
icon: i-lucide-id-card
---

# ID Card

ID Card (`di_idcard`) gives every character an identity card. A player shows it with a command, a key or an item, and the people standing next to them see it on screen for a few seconds.

## Features

- The card: photo, first and last name, origin, date of birth, gender, job, up to eight license squares, a signature and a barcode.
- Fills itself from your framework: names and dates come from the character, the license squares light up from the `licences` metadata of Qbox and QBCore or from esx_license.
- The photo is the game's own portrait of the character. No screenshot service and no upload are needed.
- The card appears without taking the cursor. It goes away after a few seconds or with Backspace.
- Show it to everyone nearby or only to the closest player. `/idcard` shows it only to the player.
- A command, a key binding, a usable item and exports for your own menus.
- Your own seal, accent colour, position and size. Every line can be hidden or replaced.
- The server builds every card and decides who stands close enough to see it. A client cannot change what a card says or ask for the card of another player.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- OneSync, as on every current server: the server measures who stands next to the player.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_idcard`.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_idcard
```

3. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The pictures in `images/` and the card (`html/`, its source in `web/`) are never escrowed.

## Quick start

1. Type `/idcard`. Your own card appears in the middle of the screen and goes away after 8 seconds, or earlier with Backspace.
2. Stand next to another player and type `/showid`. Both of you see your card, and a notification tells you how many people see it.
3. Set a key for both commands under **Settings > Key Bindings > FiveM**.

## What each framework fills in

| Line | Qbox | QBCore | ESX | Standalone |
|------|------|--------|-----|------------|
| First and last name | Character | Character | Character | The FiveM name |
| Origin | Nationality | Nationality | From `di_charcreator`, else `-` (see `Config.Card.nationality`) | From `di_charcreator`, else `-` |
| Date of birth | Character | Character | Character | `-` |
| Gender | Character | Character | Character | `-` |
| Top right line | Citizen ID | Citizen ID | Height | Hidden |
| Job | Job label | Job label | Job label | `-` |
| Licenses | `licences` metadata | `licences` metadata | esx_license | None held |

You can hide every line, and you can fill every line yourself with a hook. See [Configuration](./configuration.md#the-lines-of-the-card) and [Customization](./customization.md#server-hooks).

## Pages

- [Configuration](./configuration.md): the card, its lines, licenses, the photo, commands, keys, who sees it and the item.
- [Customization](./customization.md): languages, your own seal, hooks, exports and the card itself.
