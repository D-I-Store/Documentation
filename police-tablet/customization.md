---
order: 4
---

# Customization

Change the texts, add a language, hook your billing, jail and log scripts into the tablet, read your own tables, call the tablet from other scripts and change the screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks of the tablet itself: who holds a tablet, extra rules, the death check, and what happens after charges, a status change or a license taken (fines, jail, logs). |
| `server/open/*.lua` | Server hooks that read your server: `persons.lua` (people, phone numbers, employees), `vehicles.lua` (owned vehicles), `licenses.lua` (licenses), `photo.lua` (the mugshot upload). |
| `client/open.lua` | Client hooks: an extra rule before the tablet opens, the death check, notifications, vehicle names. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

A text you leave out shows in English. The screen takes its texts from the same file, so there is nothing to translate in `html/`. The keys that start with `msg_` are the messages of the game (refusals, notifications, the key binding); the others are the labels of the screen.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.HasTablet(src)` | Whether the player holds a tablet. Asked on every request. Default: `Config.Open.item` in the inventory, or always when it is `false`. |
| `Open.CanUse(src, name)` | Before every request, after every built-in check (department, duty, rank, item). `name` is the request (`'persons.search'`, `'persons.charges'`, `'vehicles.status'`, ...) or `'open'`. Return `false` to refuse. A second value may name a locale key that starts with `msg_`, else the officer reads "You cannot use the tablet right now." |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No tablet then. Default: the ped's health, the death metadata of Qbox and QBCore (`isdead`, `inlaststand`) and the `isDead` / `dead` state bags. Change `OpenClient.IsDead` the same way. |
| `Open.OnCharges(src, person, added, removed, file)` | Charges were filed on a person's open file, or taken out of it. See [Fines and jail](#fines-and-jail). |
| `Open.OnStatus(src, subject, wanted, title, reason)` | A person or a vehicle was set wanted or not wanted. |
| `Open.OnLicenseRemoved(src, person, keys)` | Licenses were taken away from a person. |
| `Open.Log(src, action, data)` | Something happened on a tablet: for your logs or a Discord webhook. See [The log](#the-log). |

What an error in a hook does: the server console names it, and the hook counts as "no". An error in `Open.HasTablet` means no tablet, in `Open.IsDead` dead, in `Open.CanUse` refused. An error in `Open.OnCharges`, `Open.OnStatus`, `Open.OnLicenseRemoved` or `Open.Log` changes nothing: the action is saved already.

For your own refusal text, add a key to `locales/en.lua` and `de.lua` (for example `msg_jailed = 'Not from inside a cell.'`) and return it:

```lua
function Open.CanUse(src, name)
    if Player(src).state.jailed then return false, 'msg_jailed' end
    return true
end
```

### Fines and jail

`Open.OnCharges` runs after the open file changed. The tablet keeps the file; it fines and jails nobody itself.

| Argument | Content |
|----------|---------|
| `src` | The officer. |
| `person` | `{ id, identifier, source, name }`: the `#ID`, the character's identifier, the server id while they are online (else `nil`) and the name. |
| `added` | The new charges: a list of `{ law, label, category, fine, jail }` (jail in minutes). |
| `removed` | The charges taken out again, in the same form. |
| `file` | The open file now: `{ id, count, fine, jail }`, the sums of all its charges. |

What it returns is ignored. It runs before the officer's tablet gets its answer, so start a thread for anything slow. The examples below are in the file as comments; use one of them, not both.

A bill through your billing script:

```lua
function Open.OnCharges(src, person, added, removed, file)
    local fine = 0
    for _, charge in ipairs(added) do fine = fine + charge.fine end
    if fine > 0 and GetResourceState('my_billing') == 'started' then
        exports.my_billing:CreateBill(person.identifier, 'police', fine, ('File #%s'):format(file.id))
    end
end
```

Jail time through your jail script, when the person stands in front of the officer:

```lua
function Open.OnCharges(src, person, added, removed, file)
    local minutes = 0
    for _, charge in ipairs(added) do minutes = minutes + charge.jail end
    if minutes > 0 and person.source and GetResourceState('my_jail') == 'started' then
        exports.my_jail:Jail(person.source, minutes)
    end
end
```

`my_billing` and `my_jail` stand for your own resources: use the export their documentation names. `removed` holds the charges an officer withdrew: cancel the matching bill there when your billing script can.

### Status and licenses

`Open.OnStatus(src, subject, wanted, title, reason)`:

| Argument | Content |
|----------|---------|
| `src` | The officer, or `nil` when another script set the status (export `SetVehicleWanted`). |
| `subject` | A person: `{ kind = 'person', id, identifier, name }`. A vehicle: `{ kind = 'vehicle', id, plate, name }` (`name` is `''` when the server does not know the model's name). |
| `wanted` | `true` or `false`. |
| `title`, `reason` | The texts of the status. `reason` may be `''`. |

Example: a message to every officer on duty when someone is set wanted.

```lua
function Open.OnStatus(src, subject, wanted, title, reason)
    if not wanted then return end
    for _, officer in ipairs(DI.GetPlayersByJob({ 'police', 'fib', 'army' }, true)) do
        TriggerClientEvent('di_tablet:client:notify', officer, ('Wanted: %s (%s)'):format(subject.name, title), 'inform')
    end
end
```

`Open.OnLicenseRemoved(src, person, keys)`: `person` as in `Open.OnCharges`, `keys` the tile keys of `Config.Licenses` that were taken (`{ 'car', 'weapon' }`).

### The log

`Open.Log` gets one call per action. By default it prints a line to the console while `Config.Debug` is on. `action` names the action, `data` depends on it:

| `action` | `data` |
|----------|--------|
| `'charges'` | `profile`, `identifier`, `file`, `added`, `removed`, `fine`, `jail` (the sums of the file now). |
| `'close_file'` | `profile`, `identifier`, `file`, `charges` (how many it held). |
| `'status'` | `kind`, `profile`, `subject` (identifier or plate), `wanted`, `title`, `reason`. `src` is `nil` for the export `SetVehicleWanted`. |
| `'licenses'` | `profile`, `identifier`, `licenses` (the tile keys). |
| `'remark'` | `profile`, `identifier`, `remark` (`''` when it was removed). |
| `'photo'` | `profile`, `identifier`, `url`. |
| `'dispatch_accept'`, `'dispatch_close'` | `id`, `service`. |

`profile` is the `#ID`, `identifier` the character's identifier.

Example: every closed file in a Discord channel.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'close_file' then return end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('%s closed file #%s of #%s (%s charges)'):format(GetPlayerName(src) or src, data.file, data.profile, data.charges),
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

### People

`server/open/persons.lua`. A person is a table:

```lua
{ identifier = 'ABC12345', firstname = 'Diego', lastname = 'Belvedere',
  gender = 0,                -- 0 / 1, 'm' / 'f', 'male' / 'female', ...
  birthdate = '1990-04-12',  -- any text
  job = 'Mechanic',          -- the job's label, '' for none
  phone = '555-0142' }       -- '' when unknown
```

The tablet tidies these up itself: the gender becomes male, female or other, a birthdate it can read becomes `YYYY-MM-DD`. `identifier` is the character: the citizenid on Qbox and QBCore, the ESX identifier, the license on standalone.

| Hook | When it runs |
|------|--------------|
| `Open.SearchPersons(text, limit)` | The citizen search. Returns the people whose name holds `text`, at most `limit`. |
| `Open.GetPersons(identifiers)` | The people with these identifiers (a list of up to 200). People that do not exist (any more) are left out. |
| `Open.PersonPhone(identifier, person)` | The phone number on a profile, `''` for none. Default: di_phone's `GetPhoneNumberByIdentifier` while di_phone runs, else `person.phone`. |
| `Open.DepartmentMembers(job, limit)` | The members of a job who are offline, for the Employees app: a list of `{ identifier, name, grade }`. Members who are online come from the framework anyway, so returning them too is fine. |

Default: the `players` table of Qbox and QBCore (`charinfo`, the `job` column), ESX's `users` table, and on standalone the tablet's own table `di_tablet_people`, which it fills when a player joins (their FiveM name). On standalone `Open.DepartmentMembers` returns nobody.

> [!NOTE]
> On a Qbox server with several jobs per character, `Open.DepartmentMembers` only finds the characters who hold the job as their main job. To list every holder, read qbx_core's `player_groups` table there.

### Vehicles

`server/open/vehicles.lua`. A vehicle is a table:

```lua
{ plate = 'ABC 123',
  owner = 'ABC12345',          -- the owner's identifier, nil when unknown
  model = 'buffalo2',          -- the spawn name, '' when unknown
  hash = 1234567,              -- the model hash, or nil
  label = 'Bravado Buffalo S', -- '' lets the officer's game name the model from hash
  paint = 0 }                  -- color1 of the vehicle properties, nil when unknown
```

| Hook | When it runs |
|------|--------------|
| `Open.SearchVehicles(text, limit)` | The vehicle search. Returns the vehicles whose plate (or model) holds `text`, at most `limit`. |
| `Open.GetVehicles(plates)` | The vehicles with these plates (upper case, no spaces at the ends). Plates of no owned vehicle are left out. |
| `Open.PersonVehicles(identifier, limit)` | The vehicles a person owns, at most `limit`. |

Default: the `player_vehicles` table of Qbox and QBCore (search by plate and model, names from the vehicle list of qbx_core or qb-core), ESX's `owned_vehicles` (search by plate, names from esx_vehicleshop's `vehicles` table), on standalone di_garage's `di_garage_vehicles` while di_garage runs, else no vehicles. Plates the tablet set wanted are found either way.

`paint` may be a colour number of the game, a `{ r, g, b }` table or its JSON text: the tablet turns it into a colour word.

### Licenses

`server/open/licenses.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.GetLicenses(identifier, src)` | The tiles a person holds, as `{ car = true, weapon = true }`. `src` is their server id while they are online, else `nil`. Anything else counts as not held. |
| `Open.RemoveLicenses(identifier, src, keys)` | Takes these tiles' licenses away (`keys`, a list of tile keys the person holds). Return exactly `true` when they are gone; anything else refuses on the tablet. |

The defaults read the places named under [Licenses](./configuration.md#licenses).

### Mugshot upload

`server/open/photo.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.PhotoUploadReady()` | Whether mugshots can be uploaded at all. While it is not `true`, the officers see no camera button. Return `true`, or `false` and a reason for the console. Default: `'fivemanage'` with a key, or `'custom'` with an `https` address (and a key when `keyHeader` is set). |
| `Open.UploadPhoto(src, picture)` | Uploads one mugshot and returns its `https` address, or `nil` when it failed. `src` is the officer, `picture` a data address (`'data:image/jpeg;base64,...'`). Runs in its own thread: waiting is fine, but answer within `Config.Photos.uploadTimeout` seconds. The address must be on a host of `Config.Photos.hosts`, or the photo is refused. |

Example: your own storage service, with its key in the convar `my_upload_key` (set with `set`, never `setr`).

```lua
function Open.UploadPhoto(src, picture)
    local done, url = false, nil
    PerformHttpRequest('https://img.your.site/upload', function(status, body)
        local ok, answer = pcall(json.decode, body or '')
        if status == 200 and ok and type(answer) == 'table' then url = answer.link end
        done = true
    end, 'POST', json.encode({ file = picture }), { ['Content-Type'] = 'application/json', ['X-Key'] = GetConvar('my_upload_key', '') })
    local deadline = GetGameTimer() + 20000
    while not done and GetGameTimer() < deadline do Wait(100) end
    return url
end
```

Add `img.your.site` to `Config.Photos.hosts` then.

What an error in these hooks does (the server console names it every time):

- `Open.SearchPersons`, `Open.SearchVehicles`, `Open.PersonVehicles`: the officer reads "That did not work. Try again."
- `Open.GetPersons`: the person counts as not found.
- `Open.GetVehicles`: the vehicle shows with its plate only.
- `Open.PersonPhone`: no number on the profile.
- `Open.GetLicenses`: every tile shows as not held, and taking licenses is refused.
- `Open.RemoveLicenses`: taking licenses is refused.
- `Open.DepartmentMembers`: the Employees app lists the members who are online.
- `Open.PhotoUploadReady`: no camera button. `Open.UploadPhoto`: the photo fails.

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen()` | Before the tablet opens. Return `false` to block it, for example while handcuffed: `return not LocalPlayer.state.isCuffed`. The server checks the department, the duty, the rank and the item itself. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. The tablet does not open then, and an open one is put away. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The tablet was opened or put away, for example to hide your HUD meanwhile. |
| `OpenClient.Notify(message, kind)` | A message of the tablet outside the screen: a refusal when it does not open, and the messages a person gets when charges are filed against them or a license is taken. `kind` is `'inform'`, `'success'` or `'error'`. Default: di_core's notification. |
| `OpenClient.VehicleName(model)` | The name of a vehicle the server could not name. `model` is the model hash. Default: the game's maker and model name, for example `'Bravado Buffalo S'`. Return `''` when the game does not know the model. |

An error in a client hook is printed to the client console (F8), and the hook is skipped. A failing `CanOpen` blocks the tablet, a failing `IsDead` counts as dead.

## Server exports

```lua
-- Whether a character is set wanted (citizenid on Qbox and QBCore, the ESX identifier).
exports.di_tablet:IsPersonWanted('ABC12345')

-- Whether a vehicle is set wanted, by its plate (upper and lower case and spaces at the ends
-- do not matter). For plate readers and speed cameras.
exports.di_tablet:IsVehicleWanted('ABC 123')

-- Sets a vehicle wanted or not wanted, as an officer does on the tablet. The officer of the
-- entry is "System". The plate needs no owned vehicle. The title is needed (cut to
-- Config.Limits.title), the reason may be ''. Returns true when it was saved.
exports.di_tablet:SetVehicleWanted('ABC 123', true, 'Speeding', 'Speed camera on the highway: 182 km/h')

-- The open file of a character, or nil when there is none:
-- { id, count, fine, jail, charges = { { law, label, category, fine, jail, at }, ... } }
-- fine and jail are the sums of all its charges, jail in minutes, at an os.time().
local file = exports.di_tablet:GetOpenFile('ABC12345')

-- Opens the tablet of a player, as the item does. Optional: tab = an app of their department,
-- identifier = a character whose profile opens at once, plate = a vehicle whose profile opens
-- at once. Returns false when the player may not open it right now.
exports.di_tablet:OpenTablet(source, { tab = 'persons', identifier = 'ABC12345' })

-- Standalone only: gives a character a license of the tablet's own table (held = true), or
-- takes it away (held = false). key = a tile key of Config.Licenses. On Qbox, QBCore and ESX
-- the framework keeps the licenses: give them there. Returns true when it was saved.
exports.di_tablet:SetLicense('license:1a2b3c...', 'car', true)
```

All of them read the database: call them from a thread. `SetVehicleWanted` runs `Open.OnStatus` and `Open.Log` like an officer's change. There is no export that sets a person wanted: that stays the work of an officer.

Example: a speed camera.

```lua
-- In your speed camera script, on the server.
local plate = GetVehicleNumberPlateText(vehicle)
if speed > 150 then
    exports.di_tablet:SetVehicleWanted(plate, true, 'Speeding', ('Speed camera at the highway: %d km/h'):format(speed))
end
```

## Client exports

```lua
-- Opens the tablet as the item does. tab: 'persons', 'vehicles', 'wanted', 'laws',
-- 'dispatch' or 'employees'. The server checks the officer first, so it opens a moment later.
-- Returns false when it is open already.
exports.di_tablet:OpenTablet({ tab = 'dispatch' })

exports.di_tablet:CloseTablet()   -- puts it away
exports.di_tablet:IsOpen()        -- whether it is open
```

## Events

| Event | Side | What it does |
|-------|------|--------------|
| `di_tablet:client:notify` | client | `message, kind`: a message through `OpenClient.Notify`. Send it from the server with `TriggerClientEvent`, as in the `Open.OnStatus` example. |
| `di_tablet:client:toggle` | client | Opens or puts away the tablet, as the item does. Send it from the server with `TriggerClientEvent`. |
| `di_phone:server:dispatchChanged` | server | The tablet listens to this local event of di_phone and shows a new or changed call on the open tablets of the members of its service. |

The tablet fires no events of its own: for what happens on a tablet, use `Open.Log` and the hooks above.

## The tables

The tablet creates its tables on the first start.

| Table | One line per | Columns |
|-------|--------------|---------|
| `di_tablet_profiles` | person or vehicle the tablet ever showed | `id` (the `#ID`), `kind` (`'person'` or `'vehicle'`), `subject` (the character's identifier, or the plate), `wanted`, `photo`, `remark`, `remark_by` (the officer's name), `remark_at`, `created_at`, `updated_at` |
| `di_tablet_records` | file, status change or license taken | `id`, `profile` (the `id` of the profile), `kind` (`'charges'`, `'status'` or `'license'`), `open` (`1` for the open file), `wanted`, `title`, `reason`, `license`, `officer` (the officer's identifier, `'system'` for an export), `officer_name`, `officer_rank`, `created_at`, `updated_at`, `closed_at` |
| `di_tablet_charges` | charge of a file | `id`, `record` (the `id` of the file), `law`, `label`, `category`, `fine`, `jail`, `officer` (the officer's identifier), `officer_name`, `officer_rank`, `created_at` |
| `di_tablet_people` | player (standalone only) | `identifier`, `firstname`, `lastname`, `updated_at` |
| `di_tablet_licenses` | license held (standalone only) | `identifier`, `license` (the tile key), `created_at` |

Times are `os.time()` values. Files and status changes belong to a profile, not to an identifier: they follow the person and vehicle by their `#ID`.

### Deleted characters

These columns hold a character's identifier:

| Column | Whose identifier |
|--------|------------------|
| `di_tablet_profiles.subject` (where `kind = 'person'`) | The person the profile is about. |
| `di_tablet_records.officer`, `di_tablet_charges.officer` | The officer who wrote the entry. |
| `di_tablet_people.identifier`, `di_tablet_licenses.identifier` | The player (standalone). |

When a character is deleted, remove their profile, so that a new character with the same identifier does not inherit the wanted status, the mugshot and the files. Leave the `officer` columns alone: those lines are the files of other people, and they keep the officer's name for display.

**Qbox:** every new character gets a new citizenid, so nothing is inherited. To clear the profile anyway, add a line to `characterDataTables` in `qbx_core/config/server.lua`:

```lua
{'di_tablet_profiles', 'subject'},
```

The files of the profile then stay in `di_tablet_records` and `di_tablet_charges` without a profile, and no tablet shows them any more.

**QBCore:** every new character gets a new citizenid as well, so nothing is inherited. qb-core clears a fixed list of tables by their `citizenid` column (`playertables` in `qb-core/server/player.lua`), so it does not find the tablet's profiles. To clear them anyway, run the queries of the ESX example below from your character deletion code, with the citizenid of the deleted character.

**ESX:** esx_multicharacter only clears tables with an `identifier` or `owner` column, so it does not find the tablet's profiles. A new character in the same slot would inherit them. Run this from your character deletion code, with the identifier of the deleted character:

```lua
local identifier = 'char1:1a2b3c...'
MySQL.update.await([[
    DELETE c FROM di_tablet_charges c
    JOIN di_tablet_records r ON r.id = c.record
    JOIN di_tablet_profiles p ON p.id = r.profile
    WHERE p.kind = 'person' AND p.subject = ?
]], { identifier })
MySQL.update.await([[
    DELETE r FROM di_tablet_records r
    JOIN di_tablet_profiles p ON p.id = r.profile
    WHERE p.kind = 'person' AND p.subject = ?
]], { identifier })
MySQL.update.await("DELETE FROM di_tablet_profiles WHERE kind = 'person' AND subject = ?", { identifier })
```

## The screen

The screen is a Vue app: `html/` holds the built files the game loads, `web/` the source. The departments, the apps, the emblems, the penal code and the texts come from `config.lua` and `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

The build writes `html/` again. `pnpm dev` opens the tablet in a normal browser with sample data. The top of `web/src/dev.ts` lists the addresses for each state, for example `?tab=vehicles&lang=de`. The font is Inter (SIL Open Font License), bundled with the screen.
