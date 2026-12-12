---
order: 5
---

# Customization

Change the texts, add a language, hook your own code into the phone, call it from other scripts, add your own apps and change the screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks of the phone itself: who holds a phone, extra rules, the death check, the number of a new phone, the picture of a player, staff, the log. |
| `server/open/*.lua` | Server hooks of single apps, one file per app: `bank`, `camera`, `dispatch`, `faction`, `lifeinvader`, `messages`, `overview`, `picta`, `radio`, `shade`, `squawk`. |
| `client/open.lua` | Client hooks: an extra rule before the phone comes out, the death check, the voice of calls and the radio, your own apps, waypoints, notifications. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

A text you leave out shows in English. The screen takes its texts from the same file, so there is nothing to translate in `html/`.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.HasPhone(src)` | Whether the player holds a phone. Default: `Config.Open.item` in the inventory, or always when it is `false`. Change it for phones as items with metadata, or a phone that can be taken away. |
| `Open.CanUse(src, name)` | Before every request of the phone, after every built-in check. `name` is the request (`'messages:send'`, `'bank:transfer'`, `'call:start'`, ...). Return `false` and a message to refuse, for example no phone in jail. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No phone then. Default: the ped's health, the death metadata of Qbox and QBCore (`isdead`, `inlaststand`) and the `isDead` / `dead` state bags. Change `OpenClient.IsDead` the same way. |
| `Open.NewNumber(src, player)` | The number a new phone gets, as digits, or `nil` to let the phone make one. `player` is di_core's player. See [Numbers](./replacing.md#numbers). |
| `Open.GetAvatar(src, player)` | The picture of a player in Settings, as an address, or `nil` for the default face. For example a mugshot your character script stores. |
| `Open.IsStaff(src)` | Whether the player is staff in the social apps. Default: the ace `di_phone.staff`, or di_core's admins. |
| `Open.Log(src, action, data)` | Something happened on a phone: for your logs or a Discord webhook. See below. |

What an error in a hook does: the server console names it, and the hook counts as "no". An error in `Open.HasPhone` means no phone, in `Open.IsDead` dead, in `Open.CanUse` refused, in `Open.IsStaff` no staff.

Example: no phone in jail.

```lua
function Open.CanUse(src, name)
    if Player(src).state.jailed then return false, 'No signal in here.' end
    return true
end
```

### The log

`Open.Log` gets one call per action. `action` names it, `data` depends on it:

| `action` | When |
|----------|------|
| `'call'` | A call ended: `from`, `to`, `answered`, `duration`. |
| `'message'` | A message was sent: `from`, `to`, `kind`, `text`, `delivered`. `src` is `0` for a message of the `SendMessage` export. |
| `'transfer'` | Money was sent in the Bank app: `from`, `to`, `toName`, `amount`, `offline`. |
| `'photo'` | The camera saved a photo: `url`. |
| `'dispatch'` | A call was sent, accepted or closed: `what`, `id`, `service`, and `text` when sent. |
| `'faction'` | A manager changed a rank, a payday, a right, or dismissed a member: `action`, `kind`, `faction`, `member` and the change. |
| `'radio'` | A player joined, left or was taken off a frequency: `action`, `frequency`. |
| `'overview_remove_key'` | A key was taken back: `kind`, `key`, `holder`. |
| `'picta_profile'`, `'picta_post'`, `'picta_staff_remove'` | Picta: a profile saved, a post, a removal by staff. |
| `'squawk_profile'`, `'squawk_post'`, `'squawk_delete'`, `'squawk_remove'`, `'squawk_remove_avatar'` | Squawk: a profile saved, a post or reply, a post deleted by its author or removed by staff, a picture removed by staff. |
| `'amora_profile'`, `'amora_delete'`, `'amora_match'`, `'amora_message'`, `'amora_unmatch'`, `'amora_report'` | Amora: what players do. |
| `'amora_dismiss'`, `'amora_remove_profile'`, `'amora_remove_photo'` | Amora: what staff do. |
| `'shade_create'`, `'shade_join'`, `'shade_message'`, `'shade_leave'` | Shade: rooms, aliases and messages. `src` is the player behind the alias. |

Example: every transfer in a Discord channel.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'transfer' then return end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('%s sent $%s to %s'):format(GetPlayerName(src) or src, data.amount, data.toName),
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

### Messages

`server/open/messages.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.OnMessage(src, data)` | A player sent a message (a text, a location or a photo), after it was stored. `data` holds `from`, `to` (as the phone shows them), `kind`, `text` and `delivered` (`false` when no character has the number). Messages of the `SendMessage` export do not come here. |

Use it for numbers of services, for example a taxi number that answers:

```lua
function Open.OnMessage(src, data)
    if data.to == '555-0100' then
        exports.di_phone:SendMessage({ name = 'Taxi', number = '555-0100' }, data.from, 'A car is on its way.')
    end
end
```

### Bank

`server/open/bank.lua`. The account is the framework's bank money, which di_core moves. These hooks reach what di_core has no function for.

| Hook | When it runs |
|------|--------------|
| `Open.BankFindCharacters(firstName, lastName)` | A transfer looks for the receiver. Returns every character with that name, online or not, as `{ identifier, firstName, lastName }`. Default: the `players` table of Qbox and QBCore and ESX's `users` table. Standalone: `{}` (only online players). |
| `Open.BankCreditOffline(identifier, amount)` | Puts money on the account of a character who is offline. Return exactly `true` when it is there; anything else gives the sender the money back. Default: the bank value of `players.money` (Qbox and QBCore) or ESX's `users.accounts`. |
| `Open.BankOtherHistory(identifier, limit)` | Lines of another bank script, shown next to the phone's own. Default: di_banking's history while it runs. |

### Camera

`server/open/camera.lua`: `Open.PhotoUploadReady` and `Open.UploadPhoto`. See [Photos](./photos.md#your-own-upload-code).

### Dispatch

`server/open/dispatch.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.IsDispatchMember(src, service)` | Whether a player is a member of a service: they see its calls and work on them. `service` is the line of `Config.Dispatch.services`. Return exactly `true` for a member. Default: the jobs of the line, and on duty with `duty = true`. Asked on every request, so a player who leaves the job loses access at once. |
| `Open.OnDispatchCall(call)` | A new call, from a player or the `SendDispatch` export. For your MDT or a log. `call` holds `id`, `service`, `text`, `name`, `number`, `coords` (a `vector3` or `nil`), `at` and `source`. Runs in a thread of its own. |
| `Open.OnDispatchUpdate(call, src)` | A member accepted or closed a call. `call` holds `id`, `service`, `status` (`'accepted'` or `'done'`) and `acceptedBy`. |

Example: gang members as members of a service.

```lua
function Open.IsDispatchMember(src, service)
    if service.id == 'lost' then return DI.HasGang(src, 'lostmc') == true end
    if service.jobs == nil then return false end
    if not DI.HasJob(src, service.jobs) then return false end
    if service.duty and not DI.IsOnDuty(src) then return false end
    return true
end
```

### Export

`server/open/export.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.GetExportPrices(src)` | The Export app was opened by `src`. Return the goods as a list of `{ item, price, label?, description?, image? }`, as in `Config.Export.items`. Default: `Config.Export.items`. |

Example: an export script with prices of its own.

```lua
function Open.GetExportPrices(src)
    return exports['my-export']:GetPrices()
end
```

The app cleans every field: a row without an item name or a whole price is left out, and at most 200 rows show.

### Faction

`server/open/faction.lua`. Online members change through di_core. These hooks reach members who are offline.

| Hook | When it runs |
|------|--------------|
| `Open.FactionMembers(kind, name, limit)` | Every member of a job or gang, online or not, as `{ identifier, name, grade }`. Default: the `players` table of Qbox and QBCore (the main job of a character) and ESX's `users` table. |
| `Open.FactionSetGrade(kind, name, identifier, grade)` | Gives an offline member another grade. Return exactly `true` when saved. Default: qbx_core's `SetJob` / `SetGang` on Qbox, the `job` / `gang` column of the `players` table on QBCore (built as qb-core builds it; a grade QBCore does not know is refused), the `users` table on ESX, refused on standalone. On QBCore and ESX only while the member still has that job or gang. |
| `Open.FactionDismiss(kind, name, identifier)` | Removes an offline member. Return exactly `true` when saved. Default: as above, to `Config.Faction.dismissJob` (or `dismissGang`). |
| `Open.OnFactionPayday(kind, name, identifier, payday, src)` | A manager set a payday. `payday` is a whole number, or `nil` for the pay of the rank. Hand it to your salary script here, or let that script ask `GetFactionPayday`. |

> [!NOTE]
> On a Qbox server with several jobs per character, `Open.FactionMembers` only finds the characters who hold the job as their main job. To list every holder, read qbx_core's `player_groups` table there (`exports.qbx_core:GetGroupMembers(name, kind)`).

### LifeInvader

`server/open/lifeinvader.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.GetLifeInvaderAds()` | The ads that run right now, as a list of `{ id, kind, text, name, number, at, expires }`. `kind` is `'offer'` or `'request'`, `name` the advertiser as shown and `number` the phone number (`''` for none). Default: di_lifeinvader's `GetAds` export. |

The app reads the ads every `Config.LifeInvader.refresh` seconds. di_lifeinvader also fires the local server event `di_lifeinvader:server:changed` whenever its ads change, and the phone then reads them at once. Another ad script can fire the same event:

```lua
TriggerEvent('di_lifeinvader:server:changed')
```

### Overview

`server/open/overview.lua`. The lists come from your other resources. Every hook has a default for the common ones; change a hook to read your own.

| Hook | When it runs |
|------|--------------|
| `Open.OverviewVehicles(src, identifier, limit)` | The vehicles of a player. Default: di_garage, else the `player_vehicles` table of Qbox and QBCore or ESX's `owned_vehicles`. |
| `Open.OverviewHouses(src, identifier, limit)` | The houses of a player. Default: qbx_properties, qb-houses or esx_property. |
| `Open.OverviewWarehouses(src, identifier, limit)` | The warehouses of a player. Default: none. |
| `Open.OverviewLocate(src, kind, entry, identifier)` | Where an entry is, for the waypoint. Return `{ x, y, z }`, or `false` and a text. |
| `Open.OverviewKeyHolders(src, kind, entry, identifier)` | Who holds a key: a list of identifiers, or of `{ identifier, name }`. |
| `Open.OverviewRemoveKey(src, kind, entry, holder, identifier)` | Takes a key back. Return exactly `true` when it is gone. |

An entry of a list is a table with a `key` (what your resource knows it by, an id or a plate; it never reaches the player's game), an optional `id` (the number the phone shows) and the fields of the list:

| List | Fields |
|------|--------|
| Vehicles | `plate`, `name` (or `nil` to let the game name the model), `model`, `modelName` |
| Houses | `name`, `tenants`, `tenantSlots`, `parked`, `garageSlots`, `coords`, `holders` |
| Warehouses | `name`, `slots`, `coords`, `holders` |

Every other field you add stays on the server and comes back to the other hooks as `entry`. The phone only acts on an entry that is in the player's own list right now, and on a key holder that is in the entry's list right now.

Example: warehouses from your own table.

```lua
function Open.OverviewWarehouses(src, identifier, limit)
    local out = {}
    local rows = MySQL.query.await('SELECT id, label, slots, x, y, z FROM my_warehouses WHERE owner = ? LIMIT ?', { identifier, limit })
    for _, row in ipairs(rows or {}) do
        out[#out + 1] = { key = row.id, id = row.id, name = row.label, slots = row.slots, coords = { x = row.x, y = row.y, z = row.z } }
    end
    return out
end
```

### Radio

`server/open/radio.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.HasRadio(src)` | Whether the player has what the radio needs besides the phone. Checked when they join and every few seconds after. Default: `Config.Radio.item`. |
| `Open.CanJoinRadio(src, frequency)` | An extra rule before a player joins, after the reserved ranges. Return `false` and a text to refuse. |
| `Open.GuardRadioChannels(channels, check, started)` | Guards the reserved frequencies inside the voice script, so a modified game cannot join one past the phone. Runs at the start and whenever another resource starts. Default: pma-voice's `addChannelCheck`. For another voice script, register its check here. |

### Social apps

| Hook | File | When it runs |
|------|------|--------------|
| `Open.PictaCheckText(src, kind, text)` | `picta.lua` | Before a name, bio, caption or comment goes out. Return `false` and a message to refuse, for a word filter. |
| `Open.OnPictaPost(src, post)` | `picta.lua` | A player posted a photo: `id`, `handle`, `photo`, `caption`. |
| `Open.SquawkCanPost(src, text, photo)` | `squawk.lua` | Before a post or a reply goes out. Return `false` and a message to refuse. An error refuses the post. |
| `Open.CanUseShade(src)` | `shade.lua` | Before every request of Shade. Return `false` and a text to refuse. Default: `Config.Shade.item`. |

Example: Shade only at night.

```lua
function Open.CanUseShade(src)
    local hour = os.date('*t').hour
    if hour >= 6 and hour < 22 then return false, 'Shade only works at night.' end
    return true
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen()` | Before the phone comes out. Return `false` to block it, for example while handcuffed. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. The phone does not come out then, and an open one is put away. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The phone came out or was put away, for example to hide your HUD meanwhile. |
| `OpenClient.SetCallChannel(channel)` | Puts the player into the voice channel of a call, or out of it (`0`). Default: pma-voice. |
| `OpenClient.SetCallMuted(channel, muted)` | Mutes the player in a call. Default: leaves the call's channel while muted, because pma-voice has no call mute. |
| `OpenClient.SetRadioChannel(frequency)` | Puts the player on a radio frequency (MHz), or off it (`0`). Default: pma-voice. |
| `OpenClient.SetRadioMode(mode, frequency)` | `'ptt'` or `'voice'`. Default: nothing, see `Config.Radio.voiceActivation`. |
| `OpenClient.OpenCustomApp(id)` | An app of your own was tapped. See below. |
| `OpenClient.OpenCamera()` | The camera button of the lock screen. Default: opens the Camera app. |
| `OpenClient.Notify(message, kind)` | A message of the phone outside the screen, for example "You have no phone." Default: di_core's notification. |
| `OpenClient.SetMessageWaypoint(x, y)` | A shared location was tapped. Default: the map's waypoint. |
| `OpenClient.OverviewWaypoint(x, y)` | The waypoint of the Overview app. Default: the map's waypoint. |
| `OpenClient.OverviewVehicleName(model, modelName)` | The name of a vehicle the server could not name. Default: the game's maker and model name. |

An error in a client hook is printed to the client console (F8), and the hook is skipped. A failing `CanOpen` blocks the phone, a failing `IsDead` counts as dead.

Example: another voice script for calls.

```lua
function OpenClient.SetCallChannel(channel)
    exports['my-voice']:setCallChannel(channel)
end
```

## Your own apps

An app of your own is a line in `Config.Apps`:

```lua
{ id = 'taxi', label = 'Taxi', icon = 'https://your.site/taxi.png' },
```

The icon shows on the home screen with the label under it. A tap calls `OpenClient.OpenCustomApp` with the id. What happens then is yours: close the phone and open a menu, start an event, open another resource's screen.

```lua
function OpenClient.OpenCustomApp(id)
    if id == 'taxi' then
        exports.di_phone:ClosePhone()
        TriggerEvent('my-taxi:openMenu')
        return
    end
end
```

Your app can also show banners with `SendNotification` and the id of its line.

## Server exports

```lua
-- The number of an online player as shown ("555-0142"), or nil.
exports.di_phone:GetPhoneNumber(source)

-- The number of a character, online or not, as shown ("555-0142"), or nil when they never had
-- a phone. identifier = the citizenid on Qbox and QBCore, the ESX identifier. Reads the database: call it
-- from a thread.
exports.di_phone:GetPhoneNumberByIdentifier('ABC12345')

-- The server id of the online player with this number, or nil.
exports.di_phone:GetSourceByNumber('555-0142')

-- Whether the player holds a phone right now.
exports.di_phone:HasPhone(source)

-- Whether the player is in a call or one is ringing.
exports.di_phone:IsInCall(source)

-- A banner on a player's phone with their notification sound. app = the icon it shows and the
-- app a tap opens (an id of Config.Apps). False when they have no phone, flight mode or are offline.
exports.di_phone:SendNotification(source, { app = 'messages', title = 'Bank', text = 'Your loan was approved.' })
```

### Messages

```lua
-- A service: the chat shows "Mechanic". Its number is made from the name, so all its texts
-- land in one chat.
exports.di_phone:SendMessage('Mechanic', '555-0142', 'Your car is repaired.')

-- A service with a number of its own, which a player can save as a contact.
exports.di_phone:SendMessage({ name = 'Mechanic', number = '555-0100' }, '555-0142', 'Your car is repaired.')

-- As the phone of a player: it shows in their chat as their own message.
exports.di_phone:SendMessage('555-0199', '555-0142', 'See you at the pier.')

-- Unread messages of an online player, in all chats.
local unread = exports.di_phone:GetUnreadMessages(source)
```

`SendMessage` returns the id of the message, or `nil` and a reason: `'not_ready'`, `'invalid_from'`, `'invalid_to'`, `'self'`, `'empty'`, `'unknown_number'` or `'internal'`. No cooldown applies. Call both from a thread: they wait for the database.

### Bank

```lua
-- A line in the Bank app for money your script moved with the framework. Moves no money itself.
-- target: a server id or a character identifier. kind: 'deposit', 'withdraw', 'incoming', 'outgoing'.
if DI.RemoveMoney(source, 'bank', 250, 'clothing store') then
    exports.di_phone:AddBankTransaction(source, 'outgoing', 'Clothing store', 250)
end
```

### Dispatch

```lua
-- A dispatch call from a script, for example a robbery alarm.
local id, reason = exports.di_phone:SendDispatch({
    service = 'police',                          -- an id of Config.Dispatch.services
    text = 'Silent alarm at the jeweller',
    coords = vector3(-630.0, -236.0, 38.0),      -- where the waypoint leads
    name = 'Alarm system',                       -- optional: who the members see as the caller
    number = '',                                 -- optional: shown under the name
    source = nil,                                -- optional: a player the call comes from
})
```

It returns the id of the call, or `false` and `'service'`, `'text'` or `'coords'`. With `source`, the player's name, number and position fill what is left out, and the call shows in their own list. No cooldown applies.

The calls can also be worked on from another screen, for example the [Police Tablet](../police-tablet/README.md). These exports act as the player `src`, check on every call that they are a member of the call's service (`Open.IsDispatchMember`) and need no phone:

```lua
-- The services the player is a member of right now, in the order of Config.Dispatch.services:
-- { { id = 'police', name = 'Los Santos\nPolice Department' }, ... }. The name keeps its line break.
local services = exports.di_phone:GetDispatchServices(src)

-- Every call of those services, newest first, as the members see it:
-- { { id, service, status, name, number, text, at, acceptedBy, acceptedAt }, ... }
-- status is 'open', 'accepted' or 'done'.
local calls = exports.di_phone:GetDispatchCalls(src)

-- Accepts an open call, or closes an accepted one. Returns the call as above, or false and a reason.
local call, reason = exports.di_phone:AcceptDispatch(src, id)
local call, reason = exports.di_phone:CloseDispatch(src, id)

-- Where a call came from, for a waypoint: { x, y, z }, or false and a reason.
local position, reason = exports.di_phone:GetDispatchPosition(src, id)
```

| Reason | Meaning |
|--------|---------|
| `'dispatch_error_member'` | The player is no member of the call's service. |
| `'dispatch_error_gone'` | No call has this id (any more), or `src` or `id` is no valid number. |
| `'dispatch_error_taken'` | `AcceptDispatch`: the call is not open any more, someone accepted it first. |
| `'dispatch_error_not_accepted'` | `CloseDispatch`: only an accepted call can be closed. |
| `'dispatch_error_position'` | `GetDispatchPosition`: the call has no position. |

Accepting and closing work exactly as in the app: the other members and the caller see the change, the caller gets a banner (`Config.Dispatch.notifySender`), and `Open.OnDispatchUpdate` and `Open.Log` run. The name shown under "accepted by" is the player's character name.

### Faction

```lua
-- The payday a manager set, or nil for the pay of the rank. For your salary script.
local payday = exports.di_phone:GetFactionPayday(source)
local payday = exports.di_phone:GetFactionPayday('ABC12345', 'police')   -- any character and job

-- Whether an online player has a right: 'storage', 'bank' or 'manage'. A boss grade has every right.
if exports.di_phone:HasFactionRight(source, 'storage') then
    -- open the faction storage
end
```

Call both from a thread: they read the database.

### Gallery and Picta

```lua
-- A photo into a character's Gallery (an address on a host of Config.Photos.hosts).
-- target: a server id or a character identifier. Returns the id, or nil and
-- 'not_ready', 'invalid_target', 'invalid_url', 'full' or 'internal'.
exports.di_phone:AddPhoto(source, 'https://r2.fivemanage.com/.../photo.jpg')

-- The photos of a character, newest first: { { id, url, at }, ... }.
local photos = exports.di_phone:GetPhotos(source)

-- A Picta profile by player or by handle, or nil:
-- { id, handle, name, bio, avatar, posts, followers, following }.
local profile = exports.di_phone:GetPictaProfile('diego.b')
```

### Radio and Overview

```lua
-- The frequency (MHz) a player is on, or nil.
exports.di_phone:GetRadioFrequency(source)

-- Takes a player off their frequency, for example when they are cuffed.
exports.di_phone:LeaveRadio(source)

-- Something a player owns changed: an open Overview app reads its lists again.
exports.di_phone:RefreshOverview(source)
```

## Client exports

```lua
exports.di_phone:OpenPhone()             -- takes the phone out
exports.di_phone:OpenPhone('messages')   -- takes it out on an app
exports.di_phone:ClosePhone()            -- puts it away
exports.di_phone:IsOpen()                -- whether it is out

-- Opens the game camera at once, as the shutter of the Camera app does. true: the front camera.
-- Call it from a thread. Returns true when it opened.
exports.di_phone:OpenCamera(false)
```

`OpenPhone` follows the same rules as the key: no phone without the item, none while dead.

## Events

The phone listens to the local server event `di_lifeinvader:server:changed` and reads the ads again then (see [LifeInvader](#lifeinvader)).

It fires one local server event: `di_phone:server:dispatchChanged`, whenever a dispatch call is made, accepted or closed. It carries the call as the members see it (`id`, `service`, `status`, `name`, `number`, `text`, `at`, `acceptedBy`, `acceptedAt`), without the position. Calls that run out of time go without the event. A client cannot send it, so other resources can trust it:

```lua
AddEventHandler('di_phone:server:dispatchChanged', function(call)
    print(('Call #%s of %s is now %s'):format(call.id, call.service, call.status))
end)
```

For everything else that happens on a phone, use `Open.Log` and the hooks above.

## The screen

The screen is a Vue app: `html/` holds the built files the game loads, `web/` the source. The apps, the dock, the wallpapers, the sounds and the texts come from `config.lua` and `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

The build writes `html/` again. `pnpm dev` opens the phone in a normal browser with sample data. The top of `web/src/dev.ts` lists the addresses for each state, for example `?app=bank&lang=de`. The font is Inter (SIL Open Font License), bundled with the screen.
