---
order: 33
icon: i-lucide-message-square
---

# Chat

Chat (`di_chat`) is the chat window of your server in the Cloud look. Players talk with the people around them, see coloured names and get suggestions while they type a command. It takes the place of FiveM's own chat, so the messages and command suggestions of your other scripts show in it.

## Features

- A window at the top left. It fades out a few seconds after the last line and comes back with the next one or when the input opens. A new line slides in.
- Local talk: a line reaches the players within 50 metres in the same routing bucket. You set the range, or `0` for everyone.
- A line reads `Name (#id): text`. Your rules colour the name: admins, an ace, a job (also only on duty) or a gang. Lines of the server start with `Server:` in the accent colour. Slanted badges in front of the name can be switched on.
- One key opens the input (default `T`, players rebind it). Enter sends, Escape closes, the arrow keys step through the lines the player sent.
- A line that starts with `/` is a command. While it is typed, the input lists the commands that fit, with their arguments and help text. Tab, Enter or a click takes one, and the syntax shows under the input with the argument being typed in white.
- The list holds what your scripts described (`chat:addSuggestion`, ox_lib commands), the server commands the player's aces allow and the commands of the game client.
- Staff commands: `/clearchat`, `/mute <id> [minutes]` and `/unmute <id>`, for admins of di_core.
- Messages of other scripts written for FiveM's chat (`chat:addMessage`, `exports.chat:addMessage`) show as lines.
- The server decides the name, its colour, who gets a line and who may write. A speed limit stops spam. Text is cleaned on the server and shown as text, never as markup.
- English and German included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_chat`: the exports and events use it.
2. Remove `ensure chat` from your `server.cfg`. FiveM's own chat must not run next to this one.
3. Start it after `ox_lib` and `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_chat
```

4. Restart your server.

A script that calls `exports.chat` while it starts (a chat theme, for example) has to start after `di_chat`. The simplest way: put `ensure di_chat` right behind `ensure di_core`, in front of your other scripts.

> [!WARNING]
> If FiveM's `chat` resource still runs, both windows show and the chat key opens both. The server console says so at the start of `di_chat`.

Notifications (a refusal, the answer to a staff command) follow di_core's `Config.UI`, like every D.I-Store script. The language follows di_core's `Config.Locale` unless you set one for the chat.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`.

## Quick start

Join your server and load a character.

1. Press `T`. The input opens at the top left.
2. Write a line and press Enter. It shows in the window with your character's name in front. Players within 50 metres see it too.
3. Press `T` and type `/`. The commands you may run are listed. Type on, pick one with the arrow keys and press Tab.
4. As an admin, type `/clearchat`: the window of every player is emptied.

> [!TIP]
> Players change the key in **Settings > Key Bindings > FiveM**. The key in `config.lua` is only the default for players who have not chosen their own.

## Pages

- [Configuration](./configuration.md): range, names, name colours, staff commands, suggestions and the look.
- [Other scripts](./compatibility.md): what works from FiveM's chat, exports and the open hook files.
