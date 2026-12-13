---
order: 2
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed.

## General

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Locale` | `'auto'` | The language. `'auto'` takes the language of di_core. Or the code of a file in `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Prints what the menu does to the console. |
| `Config.Open.command` | `'admin'` | The chat command. `false` for none. |
| `Config.Open.key` | `'F9'` | The default key. `false` for none. Players change it in the key settings of the game. |
| `Config.Dim` | `true` | Darkens the game behind the menu. |
| `Config.MaxRows` | `200` | Lists show at most this many rows. The search narrows them down. |

## Team ranks

`Config.Ranks` lists the ranks of your team, the lowest first. `id` is what the config, the database and the ace use; `label` is what the menu shows. The level of a rank is its place in the list.

```lua
Config.Ranks = {
    { id = 'helper', label = 'Helper' },
    { id = 'supporter', label = 'Supporter' },
    { id = 'administrator', label = 'Administrator' },
    { id = 'manager', label = 'Manager' },
    { id = 'owner', label = 'Owner' },
}
```

A player gets a rank in four ways. The highest one counts:

| Way | How |
|-----|-----|
| `Config.GroupRanks` | The team groups your framework already has: the group of a player on ESX, the aces `admin`, `mod` and `support` on Qbox. See below. |
| `ServerConfig.Staff` | A fixed list in `config_server.lua`: any identifier of the player and the rank id. The file never reaches the game of a player, so the identifiers of your team stay on the server. |
| The menu | **Set Rank** on a player's page. It is kept in the database. |
| An ace | `di_admin.rank.<id>`, for example `add_ace group.admin di_admin.rank.administrator allow` in `server.cfg`. |

```lua
-- config_server.lua
ServerConfig.Staff = {
    ['license:0123456789abcdef0123456789abcdef01234567'] = 'owner',
    ['discord:123456789012345678'] = 'manager',
}
```

### Ranks from ESX and Qbox

The team your server already has is the team of the menu, without any setup:

```lua
Config.GroupRanks = {
    esx = { superadmin = 'owner', admin = 'owner', mod = 'supporter' },
    qbox = { admin = 'owner', mod = 'supporter', support = 'helper' },
}
```

| Framework | What is read | Default |
|-----------|--------------|---------|
| ESX | The group of the player, set with `/setgroup` and kept in the `group` column of `users`. | `superadmin` and `admin` are Owner, `mod` is Supporter. |
| Qbox | The aces of Qbox's `permissions.cfg`: `group.admin` holds `admin`, `group.mod` holds `mod`, `group.support` holds `support`. | `admin` is Owner, `mod` is Supporter, `support` is Helper. |

Left stands the group or ace, right the id of a rank from `Config.Ranks`. A group of your own is one more line, and `false` in place of a rank gives a group no rank. A changed group counts within a few seconds, nobody has to reconnect.

With the `server.cfg` both frameworks ship, an admin can run every command of the server, also the ones that hand out groups. That is why an admin is an Owner by default. When you give admins a lower rank here, also take `command` away from `group.admin` in your `server.cfg`, or the lower rank only holds inside the menu.

`Config.AdminRank` (default `'owner'`) is the rank of a di_core admin whose group has no line in `Config.GroupRanks`: every admin of a standalone server, or somebody who only is an admin through the ace of di_core's `Config.AdminAce`. `false`: admins get no rank this way.

On ESX the group of a player is only known once their character is loaded. While the server is locked, a team member who connects is let in by the rank their account had when it was last on the server.

A team member hands out the ranks below their own. Only the highest rank can hand out the highest rank. A rank from a group, from `ServerConfig.Staff` or from an ace cannot be taken away in the menu: change the group, the config or the ace.

With `Config.ProtectStaff = true` (the default), a team member cannot use these actions on another member of the same or a higher rank: ban, kick, warn, freeze, bring, rank, dimension, faction block, money, items, job, health, mute, jail, give vehicle, screenshot, the inventory and every tile of the fun row. Adding a player to a faction and removing a member on the factions page follow the same rule.

The rule also holds for a member who is not on the server. The menu remembers the rank an account had when it was last there, so a rank that comes from an ace, from di_core or from a Discord id protects them while they are away. Nobody can lift a ban, warning, faction block or jail time that was given to themselves.

## Pages

`Config.Pages` names the lowest rank that sees a page. `false` switches a page off for everyone.

```lua
Config.Pages = {
    dashboard = 'helper',
    players = 'helper',
    tools = 'helper',
    vehicles = 'supporter',
    houses = false,
    warehouses = false,
    factions = 'administrator',
    team = 'helper',
    tickets = 'helper',
    reports = 'helper',
    sanctions = 'administrator',
    logs = 'manager',
    resources = 'owner',
}
```

Houses and warehouses are off: they show what the hooks `Open.Properties` and `Open.PropertyAction` return for your housing script, see [Customization](./customization.md#houses-and-warehouses).

## Permissions

`Config.Permissions` names the lowest rank that may do something. `false`: nobody may, and the menu hides it.

| Key | Default | What it allows |
|-----|---------|----------------|
| `ban` | `administrator` | Ban a player. |
| `kick` | `supporter` | Kick a player. |
| `warn` | `helper` | Warn a player. |
| `freeze` | `supporter` | Freeze and unfreeze a player. |
| `spectate` | `helper` | Watch a player. |
| `goto` | `helper` | Go to a player (also from a ticket and a report). |
| `get` | `supporter` | Bring a player. |
| `revive` | `supporter` | Revive a player. |
| `rank` | `owner` | Set and take away team ranks. |
| `message` | `helper` | Send a player a message. |
| `dimension` | `administrator` | Put a player into another routing bucket. |
| `factionblock` | `administrator` | Block a player from factions. |
| `money`, `item`, `job` | `manager`, `manager`, `administrator` | Give, take or set money, give or take items, set the job (or the gang). |
| `offline` | `administrator` | The list of offline players and the actions on them. |
| `notes`, `noteRemove` | `helper`, `administrator` | Read and write notes on a player, and take away the notes of others. |
| `inventory`, `screenshot`, `health`, `needs`, `mute` | `administrator`, `supporter`, `administrator`, `supporter`, `supporter` | The "more actions" of a player's page: look into the inventory, take a screenshot, set health and armour, fill hunger and thirst, mute. |
| `jail`, `unjail` | `supporter`, `supporter` | Put a player into the admin jail, and let them out (also on the sanctions page). |
| `givecar` | `manager` | Give a player a vehicle for good. |
| `history` | `supporter` | The history of an account and its linked accounts. |
| `ped`, `ragdoll`, `launch`, `fire`, `explode`, `drunk`, `cage`, `tires`, `eject` | `administrator` each | The fun row of a player's page, one right per tile. |
| `unban`, `unwarn`, `unblock` | `manager`, `administrator`, `administrator` | The commands that lift a ban, a warning and a faction block. |
| `restart`, `announce` | `owner`, `manager` | Restart the server (and cancel the countdown), post an announcement. |
| `kickAll`, `reviveAll`, `clearVehicles`, `clearChat`, `lockServer` | `owner`, `manager`, `manager`, `supporter`, `owner` | The other server buttons of the dashboard. |
| `weather`, `time` | `administrator`, `administrator` | Set the weather and the time of day. |
| `noclip`, `invisible`, `godmode`, `names`, `blips`, `heal` | `supporter`, `administrator`, `administrator`, `helper`, `supporter`, `supporter` | The tools of the tools page. |
| `waypoint`, `teleport`, `coords` | `supporter`, `supporter`, `helper` | Jump to the map marker; teleport to coordinates, to a place and back; copy your own position. The marker can be set anywhere, so `waypoint` already lets a member reach every place. |
| `vehicleSpawn`, `vehicleRepair`, `vehicleFlip`, `vehicleTune`, `vehiclePlate`, `vehicleDelete` | `administrator`, `supporter`, `supporter`, `administrator`, `administrator`, `supporter` | The vehicle tools of the tools page. |
| `cleanup` | `administrator` | Delete vehicles, peds and objects around you. That includes what other scripts placed there (a shop ped, a prop), so give it to ranks you trust. |
| `resources` | `owner` | Start, stop and restart a resource. |
| `teamChat` | `helper` | Read and write the team chat. |
| `vehicleInventory`, `vehicleGoto`, `vehicleGet`, `vehiclePark` | `administrator`, `supporter`, `supporter`, `supporter` | The menu of a vehicle. |
| `propertyStorage`, `propertyGoto`, `propertyRemove` | `administrator`, `supporter`, `manager` | The menu of a house or warehouse. |
| `factionStorage`, `factionMembers`, `factionKick`, `factionAdd` | `administrator`, `administrator`, `manager`, `manager` | The menu of a faction, removing a member, and putting a player into the faction. |
| `removeItems` | `manager` | Take items out of a trunk or storage. |
| `ticketClose`, `ticketDelete` | `helper`, `manager` | Close and delete a ticket. |
| `reportRemove` | `supporter` | Remove a report. |

## Dashboard

`Config.Dashboard` lists the numbers of the dashboard in their order, three in a row. Take out what you do not want.

| Key | Number |
|-----|--------|
| `registered` | Characters in the database (standalone: accounts the menu has seen). |
| `online` | Players on the server. |
| `money` | Cash and bank of all characters. |
| `team` | Team members online. |
| `factionMembers` | Players online in a faction. |
| `state` | Players online in one of the jobs of `Config.Factions.state`. |
| `civilians` | Players online without a faction. |
| `vehicles` | Owned vehicles. |
| `tickets` | Tickets that wait or are open. |
| `reports` | Reports. |
| `bans` | Active bans. |
| `warns` | Active warnings. |

Your own numbers come from the hook `Open.DashboardTiles`, see [Customization](./customization.md#your-own-numbers-and-values).

## Player page

`Config.PlayerInfo` lists the values of a player's page in their order, two in a row: `name`, `id`, `bank`, `cash`, `vehicles`, `ping`, `faction`, `rank` (the rank in the faction), `gang` (Qbox), `teamRank`, `character` (the character's identifier), `account` (the FiveM name) and `lastLogin`. Your own values come from the hook `Open.PlayerInfo`.

## Factions

`Config.Factions` decides which jobs count as factions. The faction page lists them, and a faction block keeps a player out of them.

| Setting | Default | Meaning |
|---------|---------|---------|
| `jobs` | `'all'` | `'all'`, or a list of job names: `{ 'police', 'ambulance', 'mechanic' }`. |
| `ignore` | `{ 'unemployed' }` | Job names that are never a faction. |
| `gangs` | `true` | The gangs of Qbox count as factions too. |
| `state` | `{ 'police', 'sheriff', 'ambulance' }` | The jobs counted as "State members" on the dashboard. |
| `fallback` | `{ job = 'unemployed', grade = 0 }` | The job of a player who is taken out of a faction. |
| `gangFallback` | `{ gang = 'none', grade = 0 }` | The same for a gang. |

## Storages

The trunk of a vehicle needs no setting. For the storage of a faction, a house or a warehouse, `Config.Storages` holds the inventory id of di_inventory or ox_inventory. `%s` is replaced with the faction name (`police`) or the id of the house or warehouse. `false` (the default for all three) hides the menu entry.

```lua
Config.Storages = {
    faction = 'stash_%s',   -- the stash of the police is then 'stash_police'
    house = false,
    warehouse = false,
}
```

Another inventory: see the storage hooks in [Customization](./customization.md#trunks-and-storages).

## Bans, warnings and faction blocks

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Punish.units` | `{ 'min', 'hour', 'day' }` | The time units a ban or a block offers. |
| `Config.Punish.identifiers` | license, license2, discord, fivem, steam, xbl, live | The identifiers a ban is tied to. A player who comes back with any of them is refused. |
| `Config.Punish.tokens` | `true` | Also ties a ban to the hardware tokens of the player's computer. |
| `Config.Punish.warnDays` | `30` | A warning stays active this many days. `0`: for ever. |
| `Config.Punish.commands` | `unban`, `unwarn`, `unblock` | The commands that lift a ban, a warning and a block. `false` for none. |
| `Config.Punish.templates` | three for a ban, two for a warning, one for a kick | What the ban, warn and kick dialogs offer to fill themselves with. An empty list: that dialog has no template field. |

A template is a name and a reason. A ban template also names its time, or `permanent = true`:

```lua
templates = {
    ban = {
        { label = 'Cheating', reason = 'Cheating or use of forbidden programs', permanent = true },
        { label = 'Random deathmatch', reason = 'Killing without a roleplay reason (RDM)', amount = 3, unit = 'day' },
    },
    warn = {
        { label = 'Fail RP', reason = 'Behaviour that breaks the roleplay' },
    },
    kick = {},   -- no template field in the kick dialog
},
```

The templates that ship are a small example. Replace them with the rules of your server.

The log names the id of every ban, warning and block (`#12`). `/unban 12` lifts ban 12. The commands work in the server console too.

## Tickets and reports

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Tickets.command` | `'ticket'` | The command of the players. `false`: no tickets. |
| `Config.Tickets.cooldown` | `60` | Seconds a player waits before the next ticket. |
| `Config.Tickets.maxLength` | `500` | Letters of a message. |
| `Config.Tickets.maxLines` | `200` | How many lines a player can write into one ticket. A full ticket is closed and a new one opened. |
| `Config.Tickets.keepDays` | `30` | Closed tickets older than this are deleted. `0`: never. |
| `Config.Reports.command` | `'report'` | The command of the players. `false`: no reports. |
| `Config.Reports.cooldown` | `60` | Seconds a player waits before the next report. |
| `Config.Reports.maxLength` | `300` | Letters of a report. |
| `Config.Reports.keepDays` | `14` | Reports older than this are deleted. `0`: never. |
| `Config.Reports.radius` | `50.0` | How near a player must stand to be listed in a report. |

## Logs

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Logs.types` | disconnect, connect, kill, death, command, ban, kick, warn, admin, item, jail | The kinds of entries, in the order of the filter. A kind you take out is neither written nor shown. |
| `Config.Logs.keepDays` | `30` | Entries older than this are deleted. `0`: never. |
| `Config.Logs.perPage` | `30` | Rows the page loads at a time. |

The menu writes `connect`, `disconnect`, `kill`, `death`, `ban`, `kick`, `warn`, `admin`, `item` and `jail` (its own admin jail) itself. `command` (and kinds of your own) are written by other scripts through the [export](./customization.md#exports). A police script can write its `jail` entries the same way.

## Restart

**Restart server** on the dashboard warns every player, counts down, runs the hook `Open.Restart`, kicks the players and runs a console command.

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Restart.seconds` | `60` | The countdown. |
| `Config.Restart.command` | `'quit'` | The console command. `quit` stops the server; txAdmin or the panel of your host starts it again. `false`: nothing is run. |
| `Config.Restart.schedule` | `{}` | Restarts at fixed times of the day, in the time of the server: `{ '06:00', '18:00' }`. Empty: none. |
| `Config.Restart.scheduleWarn` | `600` | How many seconds before such a time the countdown starts. |

A scheduled restart runs like one from the dashboard: the players are warned (at the start, every five minutes, every minute in the last five, then at 30, 10 and 5 seconds), and a team member can cancel it on the dashboard. Do not plan the same restart in txAdmin as well.

The resource needs the right to run the command:

```bash
add_ace resource.di_admin command.quit allow
```

## Recurring announcements

Texts every player reads again and again, one after the other.

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Announcements.every` | `30` | Minutes between two of them. |
| `Config.Announcements.messages` | `{}` | The texts. Empty: none. |

```lua
Config.Announcements = {
    every = 30,
    messages = {
        'Read the rules on our Discord.',
        'Found a bug? Write /report.',
    },
}
```

## Server management

The other server buttons of the dashboard need no setup. One setting belongs to them:

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Server.kickAllKeepsTeam` | `true` | **Kick all players** leaves the team on the server. `false`: everyone but the member who pressed the button is kicked. |

The lock of the server is kept in the resource's own storage, so a locked server is still locked after a restart. A player with a team rank from `ServerConfig.Staff`, the menu or an ace always gets in. The text a locked-out player reads is `lock_message` in the locale files.

## Tools

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Tools.noclipKey` | `''` | The default key of noclip. Empty: none. Every team member can set their own key in the key settings of the game (FiveM). |
| `Config.Tools.noclipInvisible` | `true` | A team member in noclip is not seen by other players. |
| `Config.Tools.noclipSpeeds` | `5, 15, 40, 90, 180` | The speeds the mouse wheel steps through, in metres per second. |
| `Config.Tools.namesDistance` | `60.0` | How near a player must be for their name to show, in metres. |
| `Config.Tools.places` | seven places of the map | The places the teleport dialog offers: `{ label = 'Legion Square', coords = vec4(195.2, -933.8, 30.7, 144.0) }`. |
| `Config.Tools.cleanupMaxRadius` | `300` | **Cleanup** deletes at most this far around the team member, in metres. |

A spawned vehicle gets its keys through the hook `Open.GiveKeys`, see [Customization](./customization.md#the-menu-itself).

## Admin duty

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Duty.enabled` | `true` | `false`: there is no duty, and the tools always work. |
| `Config.Duty.command` | `'aduty'` | The chat command that switches duty. `false` for none. |
| `Config.Duty.needsDuty` | `true` | The tools page (noclip, teleport, vehicle tools, cleanup ...) only works on duty. `false`: duty only shows the tag and writes the log. |
| `Config.Duty.tag` | `true` | Other players see a tag over the head of a member on duty. |
| `Config.Duty.tagFormat` | `'[%s]'` | What the tag reads. `%s` is the rank. |
| `Config.Duty.tagDistance` | `25.0` | How near a player must be to see the tag, in metres. |

Going off duty switches off noclip, godmode and the other tools. Duty ends when the team member leaves the server. The actions on a player's page, the tickets and the other pages work off duty too. For a duty outfit or a message in your Discord there are the hooks `Open.Duty` and `OpenClient.Duty`, see [Customization](./customization.md#the-menu-itself).

## Fun

The fun row of a player's page.

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Fun.enabled` | `true` | `false`: the row is gone for everyone. |
| `Config.Fun.peds` | sixteen models | The models the ped dialog offers. Any other model name can be typed. |
| `Config.Fun.drunkSeconds` | `60` | How long a player stays drunk. |
| `Config.Fun.fireSeconds` | `6` | How long a player burns. |
| `Config.Fun.cageSeconds` | `60` | How long the cage stays. |
| `Config.Fun.cageModel` | `'prop_gold_cont_01'` | The prop that is the cage. |
| `Config.Fun.explosionType` | `0` | The kind of the explosion, a number of the game (`0` grenade, `2` sticky bomb). Pick one your anticheat does not punish. |

Each tile has its own right, so a rank can get the ped change without the explosion. The explosion hurts nobody, but the game still reports it as an explosion: an anticheat that punishes explosions needs an exception for it, or set the right `explode` to `false`. **Own character again** brings the look back through your clothing script, see the hook `OpenClient.ResetPed` in [Customization](./customization.md#client-hooks).

## Admin jail

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Jail.enabled` | `true` | `false`: no jail. The tile and the tab of the sanctions page are gone. |
| `Config.Jail.coords` | the yard of the Bolingbroke prison | Where a jailed player is brought (a `vec4`). |
| `Config.Jail.radius` | `40.0` | A jailed player who gets farther away than this is brought back, in metres. |
| `Config.Jail.release` | in front of the prison | Where the player is brought when the time is over (a `vec4`). |
| `Config.Jail.maxMinutes` | `1440` | The longest time a team member can give. |

The jailed player sees the time that is left. It only runs while they are on the server, and it survives a relog: whoever leaves comes back into the jail. A player who is offline starts their time when they join. If your map has its own prison or an interior at that place, set your own coordinates.

## Screenshots

**Screenshot** on a player's page needs the resource screencapture or screenshot-basic on your server. Without one the tile answers that no screenshot resource runs.

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Screenshots.maxWidth`, `maxHeight` | `1280`, `720` | The size of the picture (screencapture only). |

To post every screenshot to Discord as well, put a webhook address into `ServerConfig.Webhooks.screenshots` in `config_server.lua` (needs screencapture), see [Discord webhooks](#discord-webhooks). Another screenshot resource: the hook `Open.Screenshot`.

## Giving a vehicle

**Give car** on a player's page writes a vehicle into the vehicle table your server uses: the table of di_garage, of Qbox (qbx_vehicles) or of ESX (`owned_vehicles`).

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Vehicles.garage` | `false` | The garage the vehicle is parked in (the id your garage script uses). `false`: with di_garage it waits at the impound at no charge, on Qbox at the depot, and on ESX it is marked as stored. |

Another garage script: the hook `Open.GiveVehicle`, see [Customization](./customization.md#vehicles).

## Weather and time

The **Weather** and **Time** buttons of the dashboard. `Config.World.weathers` lists the weather types the dialog offers.

- With **Renewed-Weathersync** the menu hands the change to it.
- With another weather script, fill the hooks `Open.SetWeather` and `Open.SetTime`, see [Customization](./customization.md#weather-and-time).
- Without a hook that takes the change, the menu keeps weather and time in step for every player itself, from the moment a team member sets one. The dialog then offers **Automatic**, which gives it back. With esx_weather the menu tells it to stand back in the meantime.

## Resources

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.Resources.protected` | `di_core`, `ox_lib`, `oxmysql` | Resources the page never stops or restarts. The admin menu itself is always protected. |

## Team chat and notes

| Setting | Default | Meaning |
|---------|---------|---------|
| `Config.TeamChat.command` | `'tc'` | The chat command that writes into the team chat (`/tc hello`). `false`: none. |
| `Config.TeamChat.notify` | `true` | A team member whose menu is closed gets a notification for a new line. |
| `Config.TeamChat.maxLength` | `300` | Letters of a line. |
| `Config.TeamChat.keepDays` | `30` | Lines older than this are deleted. `0`: never. |
| `Config.Notes.maxLength` | `300` | Letters of a note on a player. |

## Discord webhooks

Every entry of the log page can also go to Discord. The addresses are set in `config_server.lua`, a file only the server reads. Never put a webhook address into `config.lua`: that file is sent to the game of every player.

```lua
ServerConfig.Webhooks = {
    all = 'https://discord.com/api/webhooks/...',   -- every entry
    types = {
        ban = 'https://discord.com/api/webhooks/...',   -- an own channel for bans
        connect = false,                                -- never sent
    },
    name = 'Admin Log',
    avatar = '',
    colors = { ban = 0xD23B1A, kick = 0xD78D1F },
}
```

| Setting | Meaning |
|---------|---------|
| `all` | The webhook that gets every entry. Empty: none. |
| `screenshots` | The webhook that gets every screenshot a team member takes, see [Screenshots](#screenshots). Empty: none. |
| `types` | An own webhook for a kind of entry (`ban`, `kick`, `warn`, `admin`, `item` ...). It replaces `all` for that kind. `false`: that kind is never sent. |
| `name`, `avatar` | The name and the picture the messages are posted under. |
| `colors` | The colour of the bar at the side of a message, by kind. |

You get the address in Discord: channel settings, Integrations, Webhooks, New Webhook, Copy URL. Entries are collected and sent together, at most ten in one message every two seconds, so a busy server stays inside the limits of Discord. A name or text of a player can never ping anybody.

## Limits

`Config.Security` limits how many requests a player may send: `perSecond` (8) and `burst` (30), and how many malformed requests (`invalidLimit`, 20) within `invalidWindow` seconds (60) before a player is ignored for that long.
