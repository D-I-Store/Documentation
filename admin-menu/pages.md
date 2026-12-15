---
order: 3
---

# The pages

What each page of the menu does, and what the players use. Which rank sees a page and may use an action is set in [Configuration](./configuration.md#pages).

## Dashboard

The numbers of `Config.Dashboard`, three in a row, count up when the page opens. Under them stands the server management. A team member only sees the buttons their rank may use, see [Permissions](./configuration.md#permissions).

| Button | What it does |
|--------|--------------|
| Restart server | Asks for a reason (optional), then warns every player, counts down and stops the server, see [Restart](./configuration.md#restart). While the countdown runs the button reads **Cancel restart**: it stops the countdown and tells every player. |
| Announcement | Asks for a text and shows it to every player as a notification. |
| Lock server | Asks first. Only the team can join until **Unlock server** is pressed, also after a restart of the server. Players who are on the server stay. |
| Weather | Pick a weather type for every player, see [Weather and time](./configuration.md#weather-and-time). |
| Time | Type a time of day (`14:30`) for every player. |
| Revive all | Asks first. Revives every player on the server. |
| Clear chat | Empties the chat of every player. |
| Delete vehicles | Asks first. Deletes every vehicle on the map that no player sits in. |
| Kick all players | Asks for a reason. Every player leaves the server; the team stays, see [Server management](./configuration.md#server-management). |

What the menu has to tell a team member (an action worked, a refusal) comes as a normal notification of your server, the same one every other D.I-Store script uses.

The server can also restart by itself at fixed times of the day and repeat announcements every few minutes. Both are set in the config, see [Restart](./configuration.md#restart) and [Recurring announcements](./configuration.md#recurring-announcements).

## Player list

Every player on the server with their id, character name, FiveM name, team rank and faction. The search finds an id or a part of a name. A row opens the player's page.

**Offline players** (beside the search) shows everybody who was on the server before and is not on it now: character name, FiveM name, when they were last seen, their team rank and whether they are banned. The search finds a part of a name or a license. A row opens the same page as for a player who is online, with the actions that work without them: ban, warn, set rank, faction block, jail and release.

### A player's page

The values of `Config.PlayerInfo`, the active warnings of the account, the notes of the team, and the actions:

| Action | What it does |
|--------|--------------|
| Ban | Asks for a time (or "permanent") and a reason. The player leaves the server at once and is refused until the time is over. |
| Kick | Asks for a reason. The player leaves the server and may join again. |
| Warn | Asks for a reason. The player reads it, and it shows on their page while it is active. |
| Freeze | The player cannot move, shoot or leave their vehicle. The same action unfreezes them. |
| Spectate | You watch the player; your character is hidden and cannot be hurt. With [di_tracer](../tracer/README.md) you see the player's tracers. `Backspace` ends it and brings you back. |
| Goto | Brings you to the player, into their dimension. |
| Get | Brings the player to you, into your dimension. |
| Revive | Revives the player through your medical script, or heals them when there is none. |
| Set Rank | Gives the player a team rank or takes it away. |
| Message | The player reads your text as a notification. |
| Dimension | Puts the player into another routing bucket. `0` is the normal world. |
| Factionblock | Asks for a time (or "permanent") and a reason. The player loses their faction and cannot join one until the time is over. |
| Money | Give money, take it away or set the balance, for every account of the player (cash, bank ...). |
| Items | Give an item or take it out of the inventory. The field offers the items of your inventory script while you type. |
| Set Job | Sets the job and its rank, on Qbox also the gang. This is also how you put a player into a faction from their page. A player with a faction block cannot get a faction job. |

The ban, warn and kick dialogs offer **templates**: pick one, and the reason (for a ban also the time) is filled in. They are set in `Config.Punish.templates`, see [Bans, warnings and faction blocks](./configuration.md#bans-warnings-and-faction-blocks).

Under the values stand two more rows of tiles. **More actions**:

| Tile | What it does |
|------|--------------|
| Inventory | Shows what the player carries. Pick items and take them away (taking needs the right `removeItems`). |
| Screenshot | Shows what the player sees right now, see [Screenshots](./configuration.md#screenshots). |
| Health | Sets health and armour in percent. A health of 0 kills the player. |
| Needs | Fills hunger and thirst. |
| Mute | The player cannot talk in the voice chat or write in the chat. The tile stays lit, and the same tile unmutes them. A mute holds when the player leaves and comes back. It ends when a team member lifts it or the server restarts. |
| Jail | Asks for a time and a reason and puts the player into the admin jail, see [Admin jail](./configuration.md#admin-jail). It works on a player who is offline too: their time starts when they join. While a player is jailed the tile reads **Release**. |
| Give car | Asks for a model name and a number plate (empty: any). The vehicle belongs to the player for good, see [Giving a vehicle](./configuration.md#giving-a-vehicle). |

**Fun**:

| Tile | What it does |
|------|--------------|
| Ped | Turns the player into another model: pick one of `Config.Fun.peds` or type any model name. **Own character again** gives them their look back. |
| Ragdoll | The player falls over for a few seconds. |
| Launch | Throws the player (or the vehicle they sit in) into the air. The fall does not hurt them. |
| Fire | Sets the player on fire for a few seconds. |
| Explode | An explosion at the player that hurts nobody. |
| Drunk | The player staggers and sees blurred for a while. |
| Cage | Puts a cage around the player for a while. |
| Tyres | Bursts the tyres of the vehicle the player sits in. |
| Eject | Throws the player out of their vehicle. |

Every tile of both rows has its own right and is written to the log. The fun row can be switched off as a whole, see [Fun](./configuration.md#fun).

Bans, warnings and faction blocks belong to the account (the license), not to one character. Each has an id that the log names (`#12`). The [Sanctions](#sanctions) page lifts one by a click; the commands `/unban`, `/unwarn` and `/unblock` do it by the id, also in the server console. A warning also has a small button on the player's page that takes it away.

**Notes** are what the team writes down about a player: type a text and press **Add Note**. Every team member with the right reads them, on the page of a player who is online or not. The writer of a note can take it away again, a higher rank every note (`noteRemove`).

**History** lists everything the account ever got: bans, warnings, kicks, faction blocks and jail times, also the ones that are over, each with the reason, who gave it and whether it is still active. **Linked accounts** lists the other accounts that share an identifier (Discord, Steam ...) or a hardware token with this one, with what they share and whether they are banned or online. A row opens that account. The menu collects identifiers and kicks from the day this version runs; it never stores the internet address (IP) of a player. Both sections need the right `history`.

A team member cannot use an action on themselves that makes no sense there (ban, kick, warn, freeze, spectate, go to, bring, rank, faction block, mute, jail and release), and with `Config.ProtectStaff` not on a member of the same or a higher rank.

## Tools

The tools of a team member, as tiles in four groups. A tile that is switched on stays lit.

With admin duty (on by default), the button at the top right puts you on and off duty, and so does `/aduty`. The tools of this page only work on duty, other players see a tag with your rank over your head, and going on and off is written to the log. See [Admin duty](./configuration.md#admin-duty).

| Tile | What it does |
|------|--------------|
| Noclip | You fly through the world: `W A S D`, up and down with `Space` and `Ctrl`, faster with `Shift`, the mouse wheel sets the speed. You cannot be hurt and, by default, other players do not see you. The menu closes when you switch it on. Every team member can give noclip a key in the key settings of the game (FiveM). |
| Invisible | Other players do not see you. |
| Godmode | You cannot be hurt. |
| Names | Shows the server id and the character name over the head of every player near you. The name of a player who talks is coloured. |
| Player Blips | A switch: while it is on, every player is a blip on your map and minimap, with their id and name, the direction they look in, and a car symbol while they sit in a vehicle. The positions come from the server every two seconds, so players far away show too. Only you see the blips. |
| Heal | Heals and revives you. |

The teleport tiles:

| Tile | What it does |
|------|--------------|
| Waypoint | Brings you to the marker on your map. |
| Coords | Asks for coordinates: `x, y, z`. Without `z` you land on the ground. A copied `vec3(...)` or `vec4(...)` works too. |
| Places | Brings you to one of the places of `Config.Tools.places`. |
| Back | Brings you back to where you stood before the menu last moved you. |
| Copy pos | Copies your position as `vec4(x, y, z, heading)` to the clipboard. |

The vehicle tiles:

| Tile | What it does |
|------|--------------|
| Spawn | Asks for a model name (`sultan`). The vehicle appears where you stand, you sit in it and get its keys. |
| Repair | Repairs the vehicle you sit in, else the nearest one. |
| Flip | Sets that vehicle back on its wheels. |
| Tune | Fits the best engine, brakes, gearbox, suspension and armour and a turbo. |
| Plate | Asks for a new number plate. For an owned vehicle the plate changes in the database too. |
| Delete | Deletes that vehicle. |

The world tile:

| Tile | What it does |
|------|--------------|
| Cleanup | Asks what to delete (vehicles nobody sits in, peds, objects or everything) and in which radius around you. |

Every tool has its own right, see [Permissions](./configuration.md#permissions), and every use is written to the log.

## Vehicle list

Every owned vehicle with its id, model, plate, garage and owner. The search finds a plate, an id and (on Qbox) a model name. The menu of a row:

| Entry | What it does |
|-------|--------------|
| Inventory | Shows what lies in the trunk. Pick items and take them out. |
| GoTo | Brings you to the vehicle while it is out on the map. |
| GetHere | Brings the vehicle in front of you while it is out on the map. |
| Park In | Takes the vehicle off the map and parks it. With di_garage it goes to the impound at no charge; without it, it is marked as parked in its garage. |

## Houses and warehouses

Both pages are off until you switch them on in `Config.Pages` and fill the hooks for your housing script, see [Customization](./customization.md#houses-and-warehouses). Their menu: look into the storage, go to the place, remove the entry.

## Factions

Every job that counts as a faction (and on Qbox every gang), with its name, leader, number of members and bank. The menu of a row:

| Entry | What it does |
|-------|--------------|
| Storage Items | Shows what lies in the storage of the faction, when `Config.Storages.faction` names it. |
| Member list | Every member, online or not, with rank and salary. A member who is online shows their server id. **Kick Player** takes a member out of the faction. The line above the list puts a player into it: pick a player who is on the server (or type their id), pick the rank and press **Add Player**. A player with a faction block is refused. |

## Team list

The members of your team with their rank: everyone who is online, and everyone the menu gave a rank to. A member who is online shows their server id.

The second tab is the **team chat**. Every team member with the right reads and writes it, and the lines are kept for `Config.TeamChat.keepDays` days. A member whose menu is closed gets a notification for a new line, and `/tc <text>` writes into the chat without opening the menu, see [Team chat and notes](./configuration.md#team-chat-and-notes).

## Tickets

Three tabs: tickets that wait, open tickets and closed ones. A waiting ticket is taken by the team member who opens it; it moves to the open tickets and the player is told. The second button of a row brings you to the player.

The ticket itself shows the player, the support agent, the times, the chat and these actions: close the ticket, go to the player, delete the ticket, spectate, ban, kick, warn, freeze, bring and revive. An action taken from inside the ticket writes a line into the chat ("Administrator Diego Belvedere revived Jordan Miles"), so everyone who reads the ticket later knows what happened.

### What the player does

| Command | What it does |
|---------|--------------|
| `/ticket <text>` | Creates a ticket and opens the ticket window. |
| `/ticket` | Opens the window of the ticket again. |

The window shows the chat with the team. **Minimize Window** hides it (the ticket stays open, and a new answer shows as a notification); **Close Ticket** closes the ticket. A player has one ticket at a time.

## Reports

A player writes `/report <text>`. The team is told, and the report shows with the players who stood within `Config.Reports.radius` when it was written. A name opens that player's page. The menu of a row: spectate the player who reported, go to them, or remove the report.

## Sanctions

The active bans, warnings, faction blocks and jail times in four tabs, each with the player, the reason, who gave it and until when it holds. A jail entry shows the time that is left. The search finds a name, a reason or an id. **Lift** asks once and then lifts the entry: a banned player can join again at once. The button only shows for a rank that may lift that kind (`unban`, `unwarn`, `unblock`, `unjail`).

## Logs

The log of your server, the newest entries first. More entries load while you scroll. The filter on the right:

- a search over names, texts and `#id`
- the kinds of entries (connect, kill, ban ...)
- a time range: type the start and the end as `DD.MM HH:MM` and press `Enter` or the calendar button
- **Clear Filters** shows everything again

The menu writes these entries itself: connect, disconnect, kill, death, ban, kick, warn, jail, given and removed items, and every other action of the team as "admin" (money, jobs, tools, duty, weather, resources, notes). Other scripts add entries through the [export](./customization.md#exports). Every entry can also go to Discord, see [Discord webhooks](./configuration.md#discord-webhooks).

## Resources

Every resource of the server with its state. The menu of a row starts, stops or restarts it. The resources of `Config.Resources.protected` and the admin menu itself cannot be stopped from here.
