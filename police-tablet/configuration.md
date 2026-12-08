---
order: 2
---

# Configuration

All settings of the tablet are in `config.lua`: how it is opened, the departments and their apps, the ranks, the penal code, the licenses, the mugshots and the limits. Every option has a comment there too.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the tablet. `'auto'` follows di_core's `Config.Locale`, or name a file of `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Prints what the script does to the console, and the default `Open.Log` prints every action. Leave it off on a live server. |
| `Config.RequireDuty` | `true` | A member must be on duty to use the tablet. `false`: on and off duty alike. |
| `Config.Currency` | `'$'` | Shown before every amount, as in `$ 1,500`. |

## Opening the tablet

```lua
Config.Open = {
    item = 'tablet',
    command = 'tablet',
    key = false,
    animation = true,
    prop = {
        model = 'prop_cs_tablet',
        dict = 'amb@code_human_in_bus_passenger_idles@female@tablet@base',
        name = 'base',
        bone = 60309,
        offset = vec3(0.03, 0.002, -0.0),
        rotation = vec3(10.0, 160.0, 0.0),
    },
}
```

| Option | Meaning |
|--------|---------|
| `item` | The item a member needs and uses to open the tablet. `false`: no item needed. See [Items](./items.md). |
| `command` | The command that opens and closes the tablet. `false`: no command. |
| `key` | The default key, for example `'F6'`. `false`: no key until the player sets one. Players can bind a key under **Settings > Key Bindings > FiveM** either way. |
| `animation` | The character holds a tablet in the hands while it is open. |
| `prop` | The object in the hands and the animation: `model`, the animation `dict` and `name`, the `bone` it sits on (60309 is the left hand), its `offset` and `rotation`. |

> [!NOTE]
> FiveM remembers a key binding per player. A changed default key only reaches players who have not used the tablet's key binding before.

## Departments

```lua
Config.Departments = {
    { job = 'police', label = 'Los Santos Police Department', logo = 'police',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'fib', label = 'Federal Investigation Bureau', logo = 'federal',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'army', label = 'San Andreas Army', logo = 'army',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'ambulance', label = 'Los Santos Medical Center', logo = 'medic',
      apps = { 'dispatch', 'employees' } },
    { job = 'mechanic', label = 'Los Santos Customs', logo = 'mechanic',
      apps = { 'dispatch', 'employees' } },
    { job = 'dmv', label = 'Department of Motor Vehicles', logo = 'dmv',
      apps = { 'dispatch', 'employees' } },
}
```

Every line is one department. Only players whose job is in this list can open the tablet.

| Field | Meaning |
|-------|---------|
| `job` | The job name. Change it to the name your server uses. |
| `label` | The name at the top left (up to 60 characters). Without it, the framework's label of the job. |
| `logo` | The emblem: a built-in one or the `https` address of a picture of your own. |
| `apps` | The apps of the side bar, in their order. Without the field, the department gets all six. |
| `grades` | Optional: other minimum ranks for this department than `Config.Grades`, see [Ranks](#ranks). |

### Apps

| App | Meaning |
|-----|---------|
| `'persons'` | People, their files, charges, status, licenses, remarks and mugshots. |
| `'vehicles'` | Vehicles and their status. |
| `'wanted'` | The wanted people and vehicles. |
| `'laws'` | The penal code. |
| `'dispatch'` | The calls of di_phone's Dispatch app. |
| `'employees'` | The members of the department, online and offline. |

Without `'persons'` a department can do none of the police actions: no charges, no status (of people or of vehicles), no licenses, no remarks, no mugshots. The other apps also work on their own:

| App | What the department can do with it alone |
|-----|------------------------------------------|
| `'vehicles'` | Search vehicles, open their profiles and the entries of their history. Setting a vehicle wanted needs `'persons'` as well. |
| `'wanted'` | See the wanted list. A click on a row opens the profile only with `'persons'` (people) or `'vehicles'` (vehicles). |
| `'laws'` | Read the penal code. |
| `'dispatch'`, `'employees'` | Everything these apps do. |

The server checks the app of every request: a department without the app is refused, whatever its page sends.

`'dispatch'` only shows while di_phone runs and the player is a member of at least one of its dispatch services (`Config.Dispatch.services` in di_phone's `config.lua`, decided by di_phone's `Open.IsDispatchMember`). The default services of di_phone cover the jobs of the default departments. For a department you add, add a service with its job in di_phone too. A department whose only app is `'dispatch'` cannot open the tablet while that app does not show: the member gets a message instead of an empty tablet.

### Emblems

The built-in emblems are `'police'`, `'federal'`, `'army'`, `'sheriff'`, `'state'`, `'justice'`, `'medic'`, `'fire'`, `'mechanic'` and `'dmv'`. They are our own drawings, not the seals of real agencies. An unknown name shows the `'police'` emblem.

Your own picture works too: an `https` address of up to 512 characters, shown round.

```lua
{ job = 'sheriff', label = 'Blaine County Sheriff', logo = 'https://your.site/sheriff.png',
  apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
```

### Example: a sheriff with stricter ranks

```lua
{ job = 'sheriff', label = 'Blaine County Sheriff', logo = 'sheriff',
  apps = { 'persons', 'vehicles', 'wanted', 'laws', 'employees' },
  grades = { editCharges = 3, closeFile = 3, licenses = 3 } },
```

## Ranks

```lua
Config.Grades = {
    open = 0,
    search = 0,
    charges = 0,
    status = 0,
    editCharges = 2,
    closeFile = 2,
    licenses = 2,
    photo = 0,
    remark = 0,
}
```

The lowest job grade that may do each thing. `0` means every grade of the department. The `grades` field of a department overrides single entries for that department; what it leaves out comes from here.

| Key | What it allows |
|-----|----------------|
| `open` | Open the tablet at all. Every request needs it. |
| `search` | Look up people, vehicles, files and the wanted list. |
| `charges` | Add charges to a person's open file. |
| `status` | Set a person or a vehicle wanted or not wanted. |
| `editCharges` | Take a charge out of an open file again. |
| `closeFile` | Close an open file. |
| `licenses` | Take licenses away. |
| `photo` | Take a mugshot of a person standing next to the officer. |
| `remark` | Write the remark (a free note of the officers) on a person. |

A key set to `false`, or left out of both lists, means nobody may do it. The tablet hides the buttons a rank may not use, and the server refuses the request anyway. Dispatch and Employees need nothing but `open`. Which key guards which button: [The apps](./apps.md#ranks).

## Limits

```lua
Config.Limits = {
    title = 40,
    reason = 500,
    search = 2,
    remark = 1000,
}
```

| Option | Range | Meaning |
|--------|-------|---------|
| `title` | 1 to 100 | The longest title of a status, in characters. |
| `reason` | 0 to 2000 | The longest reason of a status. |
| `search` | 1 to 10 | The fewest characters a search needs. A search for an `#ID` needs no minimum. |
| `remark` | 0 to 5000 | The longest remark on a person. |

A value outside its range falls back to the default.

## Messages to the person

```lua
Config.NotifyTarget = {
    charges = true,
    licenses = true,
}
```

A person who is online gets a short message when charges are filed against them ("Police: 2 charge(s) were filed against you. Fine: $ 1,900, jail: 10 min.") or a license is taken away. The message goes through `OpenClient.Notify` in `client/open.lua`. `false` turns one of them off.

## The penal code

```lua
Config.Categories = {
    { id = 'traffic', label = 'Traffic' },
    { id = 'property', label = 'Property' },
    { id = 'violence', label = 'Violence' },
    { id = 'drugs', label = 'Drugs and weapons' },
    { id = 'order', label = 'Public order' },
}

Config.Laws = {
    { id = 't101', category = 'traffic', label = '§ 101 Speeding', fine = 500, jail = 0 },
    { id = 't102', category = 'traffic', label = '§ 102 Running a red light', fine = 400, jail = 0 },
    -- ... 26 laws in all
}
```

The categories are the tabs of the Laws app and of the charges panel, in their order. A category needs an `id` of its own (up to 40 characters) and a `label`.

Every law:

| Field | Meaning |
|-------|---------|
| `id` | A name of its own: letters, digits, `_` and `-`, up to 40 characters. Files store it, so do not give it to another law later. |
| `category` | The `id` of a line of `Config.Categories`. |
| `label` | The text the officers see, up to 120 characters. |
| `fine` | The fine, a whole amount of money (0 to 100,000,000). |
| `jail` | The jail time in minutes, a whole number (0 to 100,000). |

A line with a missing or doubled `id`, an unknown category or a fine or jail time that is no whole number is left out, and the server console names it at the start.

A charge copies the label, the fine and the jail time of its law when it is filed. Changing a law later never changes old files. Taking a law out of the list keeps it in the files that hold it, but it can no longer be filed.

To write your own penal code, replace both lists. One category and a few laws are enough:

```lua
Config.Categories = {
    { id = 'misdemeanor', label = 'Misdemeanors' },
    { id = 'felony', label = 'Felonies' },
}

Config.Laws = {
    { id = 'm1', category = 'misdemeanor', label = 'PC 1.01 Jaywalking', fine = 150, jail = 0 },
    { id = 'm2', category = 'misdemeanor', label = 'PC 1.02 Public intoxication', fine = 500, jail = 5 },
    { id = 'f1', category = 'felony', label = 'PC 2.01 Bank robbery', fine = 20000, jail = 120 },
}
```

> [!IMPORTANT]
> The tablet does not fine or jail anyone itself. It records the charges. Hand them to your billing or jail script in `Open.OnCharges`, see [Customization](./customization.md#fines-and-jail).

All departments with the Persons app share one penal code.

## Licenses

```lua
Config.Licenses = {
    { key = 'car', icon = 'car', qbox = 'driver', qbcore = 'driver', esx = 'drive' },
    { key = 'truck', icon = 'truck', qbox = false, qbcore = false, esx = 'drive_truck' },
    { key = 'bike', icon = 'bike', qbox = false, qbcore = false, esx = 'drive_bike' },
    { key = 'boat', icon = 'boat', qbox = false, qbcore = false, esx = false },
    { key = 'heli', icon = 'heli', qbox = false, qbcore = false, esx = false },
    { key = 'plane', icon = 'plane', qbox = false, qbcore = false, esx = false },
    { key = 'weapon', icon = 'weapon', qbox = 'weapon', qbcore = 'weapon', esx = 'weapon' },
}
```

The license tiles of a person, in their order. Each tile:

| Field | Meaning |
|-------|---------|
| `key` | The tile's own name: letters, digits and `_`, up to 30 characters. |
| `icon` | `'car'`, `'truck'`, `'bike'`, `'boat'`, `'heli'`, `'plane'`, `'weapon'`, `'taxi'`, `'hunting'` or `'business'`. |
| `label` | Optional: the text under the tile. Without it, the text comes from the locale files (`msg_license_<key>`), so it follows the language. |
| `qbox` | The name in Qbox's `metadata.licences`, or `false`: Qbox has no such license. |
| `qbcore` | The name in QBCore's `metadata.licences`, or `false`. Left out: the same as `qbox`. |
| `esx` | The `type` in ESX's `user_licenses` table (esx_license), or `false`. |

Where the licenses are kept:

| Framework | Where |
|-----------|-------|
| Qbox, QBCore | `metadata.licences` of the character. Through di_core while they are online, else in the `players` table. |
| ESX | The `user_licenses` table of esx_license, online or not. |
| Standalone | The tablet's own table `di_tablet_licenses`, under the tile's key. Fill it with the export `SetLicense`, see [Customization](./customization.md#server-exports). |

A tile the framework has no license for always shows as not held. The tablet only takes licenses away: giving them is the work of your license or DMV script. To read them from somewhere else, change `Open.GetLicenses` and `Open.RemoveLicenses` in `server/open/licenses.lua`.

Example: a hunting license that Qbox keeps under `hunting`. Without `qbcore`, QBCore uses the same name.

```lua
{ key = 'hunting', icon = 'hunting', qbox = 'hunting', esx = 'hunting' },
```

QBCore also knows a `business` license. It has no tile by default. To show it:

```lua
{ key = 'business', icon = 'business', qbox = false, qbcore = 'business', esx = false },
```

## Mugshots

An officer takes a photo of a person who stands next to them. The server uploads it, so the key of the upload service never reaches a player's game. Mugshots need the resource [screenshot-basic](https://github.com/citizenfx/screenshot-basic).

```lua
Config.Photos = {
    enabled = true,
    distance = 4.0,
    timeout = 30,
    cooldown = 10,

    upload = 'fivemanage',
    keyConvar = 'di_tablet_photo_key',
    fallbackConvar = 'di_phone_photo_key',
    custom = {
        url = '',
        keyHeader = 'Authorization',
        keyPrefix = '',
        field = 'image',
        answer = 'url',
    },
    hosts = { 'fivemanage.com', 'fmfile.com' },
    uploadTimeout = 30,

    format = 'jpg',
    quality = 0.85,
    maxKB = 1500,
    sendRate = 400,
    cameraDistance = 0.9,
    cameraFov = 35.0,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false`: no mugshots at all. |
| `distance` | How close (metres) the person must stand to the officer, measured on the server (1 to 30). |
| `timeout` | Seconds the officer's game has to take the picture and send it after the server agreed (5 to 300). |
| `cooldown` | Seconds an officer waits between two photos (0 to 600). |
| `upload` | Where the photos go: `'fivemanage'`, `'custom'` (your own endpoint) or `false` (no photos). |
| `keyConvar` | The server convar that holds the key of the upload service. |
| `fallbackConvar` | The convar read when `keyConvar` is empty: the key of di_phone, so one key serves both. |
| `custom` | Your own endpoint, see below. |
| `hosts` | The hosts a picture address may come from, see below. |
| `uploadTimeout` | Seconds the upload may take before it counts as failed (5 to 120). |
| `format`, `quality` | `'jpg'` or `'webp'`, and the quality from `0.3` to `1.0` (lower is smaller). |
| `maxKB` | The largest picture the server takes, in kilobytes as the game sends it (100 to 8000). |
| `sendRate` | Kilobytes per second the game sends a picture with (50 to 4000). |
| `cameraDistance`, `cameraFov` | The camera: metres in front of the face, and the field of view. |

The officers only see the camera button while mugshots are on, screenshot-basic runs and the upload is set up (`Open.PhotoUploadReady`).

### The key

Put the key of your upload service into `server.cfg` with `set`:

```bash
set di_tablet_photo_key "your key"
```

> [!WARNING]
> Never use `setr` for the key. `setr` sends the value to every player's game.

When `di_tablet_photo_key` is empty, the tablet uses `di_phone_photo_key`, the key of the [Phone](../phone/photos.md). A server that runs both needs one Fivemanage key.

### Your own endpoint

With `upload = 'custom'`, the server sends a `POST` to `custom.url` (an `https` address) with a JSON body:

```json
{ "image": "data:image/jpeg;base64,...", "filename": "mugshot-1765190000-12.jpg" }
```

| Option | Meaning |
|--------|---------|
| `url` | The `https` address that takes the photo. |
| `keyHeader` | The header the key goes into. `''`: no key is sent. |
| `keyPrefix` | Put before the key, for example `'Bearer '`. |
| `field` | The field of the body that holds the picture. |
| `answer` | Where the address of the picture is in the JSON answer: `'url'` reads `answer.url`, `'data.url'` reads `answer.data.url`. |

For any other upload, replace `Open.UploadPhoto` in `server/open/photo.lua`, see [Customization](./customization.md#mugshot-upload).

### Hosts

Only `https` addresses on a host of `hosts`, or a subdomain of one, without a port, are stored and shown. The two default hosts are Fivemanage's. Add the host of your own service when you use one. `'*'` lets every `https` address pass.

> [!NOTE]
> An address on another host could log the IP address of every officer who looks at the picture. Keep the list short.

## Security

```lua
Config.Security = {
    perSecond = 8,
    burst = 30,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

The page sends one request per action, and the server answers every one of them. A player may send `burst` requests at once, refilled by `perSecond`. Above that, the tablet answers "Not so fast."

A player who sends more than `invalidLimit` malformed requests within `invalidWindow` seconds is ignored for that long, and the server console names them. Malformed means a request the tablet's page never sends: an unknown request, a wrong kind of value, a license tile that does not exist. Refusals in normal use do not count (a rank that may not, a person who is not online).

On every request the server also checks that the player has a loaded character, belongs to a department, is on duty, has the rank, holds the tablet (`Open.HasTablet`), is not dead or downed (`Open.IsDead`), passes `Open.CanUse` and that the department has the app the request belongs to. An officer can never change their own file, status, licenses, remark or mugshot.

## Database

The tablet creates its tables on the first start. All of them start with `di_tablet_`: `di_tablet_profiles`, `di_tablet_records` and `di_tablet_charges`, and on standalone also `di_tablet_people` and `di_tablet_licenses`. There is no SQL file to import. What each table holds: [The tables](./customization.md#the-tables).

When a table cannot be created, the console says so and the tablet stays off.
