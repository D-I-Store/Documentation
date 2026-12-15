---
order: 4
---

# Customization

Change the texts, add a language, connect your housing, garage, medical and inventory scripts, write to the log from other scripts and change the screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `config_server.lua` | Settings only the server reads: the Discord webhooks, also the one for screenshots. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks of the menu itself: who may open it, revive, the announcement, the restart, vehicle keys, hunger and thirst, mute, screenshots, duty, your own numbers, and what happens after a log entry or an action. |
| `server/open/lists.lua` | Server hooks that read your server: vehicles (also giving one and changing a plate), faction members and their bank, houses and warehouses. |
| `server/open/storage.lua` | Server hooks for trunks, storages and the inventory of a player. |
| `server/open/world.lua` | Server hooks for the weather and the time. |
| `client/open.lua` | Client hooks: an extra rule before the menu opens, notifications, vehicle names, the fallback revive, the hint of a tool, the look of a player after a ped change, duty, and the weather script in the game. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

A text you leave out shows in English. The screen takes its texts from the same file, so there is nothing to translate in `html/`. In the texts of the log (`logtext_...`), `**` around a part shows it in white.

## Server hooks

### The menu itself

| Hook | When it runs | What you return |
|------|--------------|-----------------|
| `Open.CanOpen(src, staff)` | Before the menu opens. | `false` to refuse (and optionally a text key that starts with `msg_`). |
| `Open.Revive(src)` | A team member revives a player. Default: qbx_medical, esx_death or esx_ambulancejob. | `true` when the player was revived. `false`: the menu heals the player in their own game. |
| `Open.Announce(text, staff)` | An announcement is posted. Default: the announcement card of [Progress & Prompt](../interact/README.md) while it runs, a notification of di_core for everyone otherwise. | Nothing. |
| `Open.Restart(reason)` | Right before the players are kicked and the server stops. | Nothing. Save what must be saved here. |
| `Open.GiveKeys(src, entity, netId, plate)` | A team member spawned a vehicle with the tools page. Default: qbx_vehiclekeys, and on ESX the event `esx_garage:giveKeys`. | Nothing. Call your key script here. |
| `Open.Log(entry)` | After every log entry. `entry` = `{ type, at, name, ref, license, text }`. | Nothing. Send it to your own logging here. Discord needs no hook, see [Discord webhooks](./configuration.md#discord-webhooks). |
| `Open.FillNeeds(src)` | A team member fills hunger and thirst of a player. Default: the metadata of Qbox, esx_status on ESX. | `true` when it is done. |
| `Open.Mute(src, on)` | After a player was muted or unmuted. The menu has already muted them in the voice chat of the game (which pma-voice uses) and stops their chat messages. | Nothing. A voice script that keeps its own list goes here. |
| `Open.Screenshot(src, options, done)` | A team member asks for a picture of a player's screen. `options` = `{ maxWidth, maxHeight }`. Default: screencapture, else screenshot-basic. | Call `done(image)` with the picture as a data address (`data:image/webp;base64,...`), or `done(nil)`. Return `false` when no screenshot resource runs. |
| `Open.ScreenshotUpload(src, address, file, text)` | A screenshot goes to the webhook of `ServerConfig.Webhooks.screenshots`. Default: screencapture takes and uploads it. | Nothing. |
| `Open.Duty(src, staff, on)` | A team member went on or off duty. The tag, the log entry and the tools are done already. | Nothing. A duty outfit or a message in your Discord goes here. |
| `Open.OnAction(action, staff, target, details)` | After a team member did something to a player. `details` holds `reason`, `until`, `rank`, `dimension`, `text`, for money, items and jobs `mode`, `account`, `item`, `amount`, `kind`, `job` and `grade`, and for the newer actions `health`, `armor`, `seconds` (jail), `model`, `plate` (give vehicle) and `detail` (the fun row). | Nothing. |

`staff` is `{ src, license, name, rank = { id, label, level }, level }`. `target` is `{ src, name, account, license, identifier }`. A target who is not on the server has no `src` and `offline = true`.

### Weather and time

`server/open/world.lua` holds the two hooks the dashboard asks first:

| Hook | When it runs | What you return |
|------|--------------|-----------------|
| `Open.SetWeather(weather, staff)` | A team member picked a weather type (`'RAIN'`). Default: Renewed-Weathersync. | `true` when your weather script took it. `false`: the menu keeps the weather in step itself. |
| `Open.SetTime(hour, minute, staff)` | A team member set the time. Default: Renewed-Weathersync. | `true` when your weather script took it. `false`: the menu keeps the time in step itself. |

```lua
function Open.SetWeather(weather, staff)
    if GetResourceState('my_weather') == 'started' then
        exports.my_weather:SetWeather(weather)
        return true
    end
    return false
end
```

While the menu keeps weather or time in step itself, a weather script in the game has to stand back. `OpenClient.WorldSync(kind, own)` in `client/open.lua` tells it: `kind` is `'weather'` or `'time'`, `own` is `true` when the menu takes over and `false` when it lets go. The default pauses esx_weather.

### Your own numbers and values

`Open.DashboardTiles(staff)` adds numbers to the dashboard, `Open.PlayerInfo(src, staff)` adds values to a player's page. Both return a list:

```lua
function Open.DashboardTiles(staff)
    return {
        { label = 'Houses', value = MySQL.scalar.await('SELECT COUNT(*) FROM houses') },
        { label = 'Company money', value = 250000, kind = 'money' },
    }
end
```

`kind` is `'number'` (the default), `'money'`, `'text'` or `'date'` (the value is a Unix time).

### Vehicles

`server/open/lists.lua` reads the owned vehicles: `player_vehicles` on Qbox, `owned_vehicles` on ESX, and di_garage's own table while di_garage keeps the vehicles there.

| Hook | What it returns |
|------|-----------------|
| `Open.Vehicles(search, limit)` | A list of vehicles: `{ key, id, plate, model, hash, garage, out, owner }`. `key` identifies the vehicle for the other hooks, `id` is what the list shows. |
| `Open.GetVehicle(key)` | One vehicle, or `nil`. |
| `Open.CountVehicles()`, `Open.CountVehiclesOf(identifier)` | The numbers of the dashboard and of a player's page. |
| `Open.CountCharacters()`, `Open.MoneyInCirculation()` | The dashboard numbers "registered" and "money". Return `nil` and the menu counts the accounts it has seen, or the money of the players who are online. |
| `Open.ParkVehicle(vehicle)` | `true` when the vehicle is parked. The menu takes it off the map after that, so a vehicle that could not be parked stays where it is. |
| `Open.CharNames(identifiers)` | The character names behind a list of identifiers: `{ [identifier] = 'First Last' }`. |
| `Open.GiveVehicle(target, model, plate, kind)` | Gives a player a vehicle for good. `target` = `{ src, name, license, identifier }`, `plate` is `nil` for any, `kind` what the game says the model is (`'automobile'`, `'bike'`, `'boat'` ...). Returns the plate, or `false` and a text key that starts with `msg_`. |
| `Open.ChangePlate(old, new, entity)` | A team member changes the plate of a vehicle. Write the new plate where your server keeps it. Return `false` (and optionally a text key that starts with `msg_`) to refuse, for example when the plate is taken. A vehicle nobody owns needs nothing. By default the trunk and the glovebox of ox_inventory or di_inventory follow the plate. |

A vehicle without a `model` text is named by the game of the team member from its `hash` (`OpenClient.VehicleName` in `client/open.lua`).

### Factions

| Hook | What it returns |
|------|-----------------|
| `Open.FactionMembers(name, kind, limit)` | The members in the database, also those who are offline: `{ identifier, name, grade, license }`. `license` is optional: with it a team member who is away is protected from being removed by a lower rank. The menu adds the players who are online itself. |
| `Open.FactionCounts(kind)` | `{ [name] = members }`, or `nil` to count the players who are online. |
| `Open.FactionLeaders(kind, bosses)` | `{ [name] = 'First Last' }`. `bosses` names the boss grades of every faction. |
| `Open.FactionBank(name, kind)` | The money of the faction, or `nil` for `-`. Default: Renewed-Banking, or the society account of esx_addonaccount. |
| `Open.FactionKick(name, kind, identifier, src, fallback)` | `true` when the character left the faction. `src` is `nil` while the character is offline. |

`kind` is `'job'` or `'gang'`.

### Houses and warehouses

Every housing script keeps its houses differently, so these two pages have no default. Switch them on in `Config.Pages` and fill the two hooks in `server/open/lists.lua`:

```lua
function Open.Properties(kind, search, limit)
    -- kind is 'house' or 'warehouse'
    local rows = MySQL.query.await('SELECT id, label, owner FROM houses WHERE label LIKE ? LIMIT ?',
        { '%' .. search .. '%', limit })
    local out = {}
    for _, row in ipairs(rows) do
        out[#out + 1] = { id = tostring(row.id), name = row.label, owner = row.owner or '-', tenants = '-', keys = '-' }
    end
    return out
end

function Open.PropertyAction(kind, id, action, staff)
    if action == 'goto' then
        local row = MySQL.single.await('SELECT x, y, z FROM houses WHERE id = ?', { id })
        return row and vector3(row.x, row.y, row.z) or nil
    end
    if action == 'remove' then
        return MySQL.update.await('DELETE FROM houses WHERE id = ?', { id }) > 0
    end
end
```

The storage of a house or warehouse opens when `Config.Storages.house` or `Config.Storages.warehouse` names its inventory id.

### Trunks and storages

`server/open/storage.lua` reads di_inventory or ox_inventory, whichever runs. For another inventory, change its three functions:

| Hook | What it returns |
|------|-----------------|
| `Open.StorageId(kind, target, netId)` | The inventory id of a storage, or `nil`. `kind` is `'vehicle'`, `'faction'`, `'house'`, `'warehouse'` or `'player'`; `target` the plate, the faction name, the id or the server id of the player. Without di_inventory and ox_inventory the inventory of a player is read through di_core. |
| `Open.GetStorage(id)` | `{ weight, maxWeight, size, slots = { { slot, name, label, count, image }, ... } }` (weights in grams), or `nil`. |
| `Open.RemoveFromStorage(id, slot)` | `true` when everything in that slot is gone. |

## Client hooks

| Hook | What it does |
|------|--------------|
| `OpenClient.CanOpen()` | Return `false` to keep the menu closed (a cutscene, another menu of yours). |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Run when the menu opened and closed. Hide your HUD here. |
| `OpenClient.Notify(message, kind)` | Every message of the menu for the player: the answer of an action, a refusal, a ticket notice. Default: the notification of di_core. |
| `OpenClient.VehicleName(hash)` | The name of a vehicle model the server could not name. |
| `OpenClient.Revive()` | Brings the player back on their feet when no medical script did it. |
| `OpenClient.ToolHint(text)` | The keys of noclip while it is on, `nil` when it went off. Default: the text box of ox_lib. |
| `OpenClient.VehicleSpawned(vehicle)` | Runs after a team member spawned a vehicle. Fill the tank of your fuel script here. |
| `OpenClient.WorldSync(kind, own)` | The menu starts or stops keeping the weather or the time in step itself, see [Weather and time](#weather-and-time). |
| `OpenClient.ResetPed(model)` | Gives the player their own character back after a team member changed their ped. `model` is the model they had before. Default: illenium-appearance (Qbox), esx_skin with skinchanger (ESX), and the look di_charcreator stores. Call your clothing script here. |
| `OpenClient.Duty(on)` | Runs when this team member went on or off duty. A duty outfit or a sound goes here. |
| `OpenClient.Spectate(target)` | Runs when this team member starts watching a player, again for every next player, and with `target = nil` when the watching ends. Default: with [di_tracer](../tracer/README.md) started, the team member sees the watched player's tracers. |

## Exports

Server:

| Export | What it does |
|--------|--------------|
| `exports.di_admin:Log(kind, source, text)` | Writes an entry to the log page. `kind` is a kind of `Config.Logs.types`. `source` is a server id, or `{ name, ref, license }` for somebody who left. `**` around a part of the text shows it in white. |
| `exports.di_admin:IsStaff(source)` | `true` when the player has a team rank. |
| `exports.di_admin:GetRank(source)` | `{ id, label, level }`, or `nil`. |
| `exports.di_admin:HasPermission(source, name)` | `true` when the player's rank may do an action of `Config.Permissions`. |
| `exports.di_admin:Ban(source, reason, seconds)` | Bans a connected player and returns the id of the ban. Without `seconds` the ban is for ever. |

```lua
-- a jail script writes to the log page
exports.di_admin:Log('jail', source, ('was jailed by **%s**\n**For %s minutes**'):format(officerName, minutes))

-- a command of yours only the team may use
if exports.di_admin:HasPermission(source, 'kick') then ... end
```

Client: `exports.di_admin:Open()`, `exports.di_admin:Close()` and `exports.di_admin:IsOpen()`.

## Tables

The menu creates its tables on the first start: `di_admin_staff` (ranks set in the menu), `di_admin_accounts` (every account that was on the server, with the last login), `di_admin_bans`, `di_admin_warns`, `di_admin_blocks`, `di_admin_tickets`, `di_admin_ticket_lines`, `di_admin_reports`, `di_admin_notes`, `di_admin_teamchat`, `di_admin_logs`, `di_admin_kicks` (for the history of an account), `di_admin_identifiers` (the identifiers and hardware tokens an account came with, for the linked accounts) and `di_admin_jail`. An update adds the columns a table of an older version lacks by itself.

## The screen

The screen is built with Vue. Its source is in `web/`:

```bash
cd web
pnpm install
pnpm dev     # the screen in your browser, with sample data
pnpm build   # writes html/
```
