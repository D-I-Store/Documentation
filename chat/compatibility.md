---
order: 2
---

# Other scripts

`di_chat` takes the place of FiveM's `chat` resource. Its `fxmanifest.lua` says `provide 'chat'`, so a script that needs `chat` as a dependency starts with it, and the exports of FiveM's chat answer under the name `chat` too: `exports.chat:addMessage(...)` reaches this resource.

A theme made for FiveM's chat (`chat_theme` in a manifest, such as `qbx_chat_theme`) has no effect: this window has its own look, set in `Config.Look`.

## What works from FiveM's chat

| From other scripts | Here |
|--------------------|------|
| `TriggerEvent('chat:addMessage', message)` and `TriggerClientEvent('chat:addMessage', target, message)` | Shows a line. |
| `exports.chat:addMessage(message)` (client) and `exports.chat:addMessage(target, message)` (server) | Shows a line. |
| The client event `chatMessage` (author, colour, text) | Shows a line. |
| `chat:addSuggestion`, `chat:addSuggestions`, `chat:removeSuggestion` and the exports `addSuggestion` and `removeSuggestion` | The command shows in the suggestions with its help text and arguments. |
| `chat:clear` | Empties the window of that player. |
| The server event `chatMessage` (source, name, text) | Fired for every line a player writes. A handler that calls `CancelEvent()` stops the line. Switch it off with `Config.Compat.legacyEvent`. |
| `exports.chat:registerMessageHook(hook)` (server) | The hook runs for every line. `cancel()` stops it, `updateMessage({ args = { name, text } })` changes the text. |

A `message` is a text or a table as FiveM's chat takes it:

```lua
TriggerEvent('chat:addMessage', { color = { 47, 158, 110 }, args = { 'Bank', 'You received $250' } })
TriggerEvent('chat:addMessage', { args = { 'The server restarts in 10 minutes' } })
```

With two entries in `args`, the first is the name in front, in `color`. With one, the line is only the text.

### What differs

- **Templates.** FiveM's chat lets a script send markup (`template`, `chat:addTemplate`). This window never renders markup, so a script cannot put pictures or its own layout into the chat. The text of the template is shown with its `{0}`, `{1}` filled in, and the tags are left out.
- **Colour codes.** `^1` and the other console codes are taken out of a message. The colour of a name comes from `color`.
- **Modes.** `registerMode` adds no channel: the chat has one. `setRouting` and `setSeObject` of a message hook have no effect. Who gets a line is set by `Config.Chat.range` and `Open.GetAudience`.
- **Commands.** A line that starts with `/` is run as a command on the player's game, as in FiveM's chat. It never reaches the server as a chat line.
- **ESX and esx_rpchat.** `esx_rpchat` cancels the server event `chatMessage` for every line and sends the line itself to all players as an OOC line. With it running, a player's line never shows as a line of this chat (no range, no tags). Either set `Config.Compat.legacyEvent = false` or stop `esx_rpchat`; its commands (`/me`, `/do`, `/twt` and so on) keep working without the event.

## Exports

Server:

| Export | Returns |
|--------|---------|
| `SystemMessage(text, target?)` | `true` when sent. A line with `Server:` in front, to one player or, without `target`, to everyone. |
| `Clear()` | Nothing. Empties the window of every player and writes a Server line. |
| `Mute(source, minutes?)` | `true` when muted. Without minutes until the resource restarts. |
| `Unmute(source)` | `true` when a mute was lifted. |
| `IsMuted(source)` | `true` while the player is muted. |

```lua
exports.di_chat:SystemMessage('The server restarts in 5 minutes')
exports.di_chat:SystemMessage('Welcome back', source)
```

Client:

| Export | Returns |
|--------|---------|
| `IsOpen()` | `true` while the input is open. |
| `Open()` | Nothing. Opens the input, if nothing else has the cursor. |
| `Close()` | Nothing. Closes the input. |
| `Clear()` | Nothing. Empties this player's window. |
| `AddLine(text)` | Nothing. A line with `Server:` in front that only this player sees. |

## Hooks

Two files stay editable when the resource is escrowed.

`server/open.lua`:

| Hook | Called |
|------|--------|
| `Open.CanSend(src, text)` | Before a line is shown, after the built-in checks. Return `false` to refuse it, and a text as the second value to tell the player why. |
| `Open.GetTags(src, tags)` | For the name colour and badges of a line. `tags` is what `Config.Tags` gave. Return another list to change it. |
| `Open.GetAudience(src, recipients)` | For who gets a line. `recipients` is the list of server ids `Config.Chat` picked. Return another list to change it. |
| `Open.OnMessage(src, name, text, recipients)` | After a line was shown: the place for your own log or a Discord webhook. |

A word filter:

```lua
function Open.CanSend(src, text)
    if text:lower():find('badword', 1, true) then
        return false, 'Watch your language.'
    end
    return true
end
```

A colour or badge from your own script:

```lua
function Open.GetTags(src, tags)
    tags[#tags + 1] = { label = 'Lvl ' .. exports['my_levels']:Get(src), color = '#3461FF' }
    return tags
end
```

`client/open.lua`:

| Hook | Called |
|------|--------|
| `OpenClient.CanOpen()` | Before the input opens. Return `false` to keep it shut, for example while handcuffed. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The input opened or closed, for example to hide a part of your HUD meanwhile. |

## Security

- The server decides the name, its colour, who gets a line and who is muted. A game client only sends the text.
- Every line is cleaned on the server and shown as text. Markup in a line, a name or a message of another script is never rendered.
- The speed limit and the mute are checked on the server.
- The console line quotes the text and breaks colour codes, so a line cannot dress up as another log entry.
