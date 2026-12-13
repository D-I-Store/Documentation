---
order: 25
icon: i-lucide-shield
---

# Admin Menu

Admin Menu (`di_admin`) is the menu your team runs the server with. A dashboard shows the numbers of your server; the player list opens a page per player with every action next to it; tickets give a player a chat with the team; reports, the vehicle list, the factions and a log of what happens on the server sit one click away. Team ranks decide who sees which page and who may do what. The page in the game only says what the team member wants: the server checks every request and decides everything else.

## The pages

| Page | What it does |
|------|--------------|
| Dashboard | The numbers of your server (players, money, team, tickets, bans ...) and the server management: announcement, counted-down restart, server lock, weather, time, revive all, clear chat, delete vehicles, kick all. |
| Player list | Every player on the server, and the players who are offline. A row opens the player's page: values, active warnings, notes, the actions, the history of the account and its linked accounts. |
| Tools | Admin duty, noclip, invisibility, godmode, names over the heads, players on the map, heal, teleports (map marker, coordinates, saved places, back), vehicle tools (spawn, repair, flip, tune, plate, delete) and a cleanup around you. |
| Vehicle list | Every owned vehicle with model, plate, garage and owner. Look into the trunk, go to it, bring it, park it. |
| Houses, Warehouses | Off by default. They show what two hooks return for your housing script. |
| Factions | Every job (and on Qbox every gang) that counts as a faction, with leader, members and bank. Open the member list, add or remove a member, look into the storage. |
| Team list | The members of your team with their rank, online or not, and the team chat. |
| Tickets | The tickets of the players: waiting, open and closed. A ticket opens a chat with the player and the actions on them. |
| Reports | What players reported, with the players who stood near. |
| Sanctions | The active bans, warnings, faction blocks and jail times, each lifted by a click. |
| Logs | Who came, went, died, killed, was banned, kicked or warned, and what the team did, with filters. Also in Discord. |
| Resources | The resources of the server: start, stop and restart. |

See [The pages](./pages.md) for each page in detail and for what the players use.

## Features

- Fifteen actions on a player: ban, kick, warn, freeze, spectate, go to, bring, revive, team rank, message, dimension, faction block, money, items and job.
- Offline players: search everybody who was on the server and ban, warn, block or rank them without waiting for them to join.
- Seven more actions under them: the inventory of a player (with taking items away), a screenshot of their screen, health and armour, hunger and thirst, mute, admin jail and giving a vehicle for good.
- A fun row with a right per tile: change the ped (and give the own character back), ragdoll, launch, fire, a harmless explosion, drunk, a cage, burst tyres and eject. One switch turns the whole row off.
- The history of an account (every ban, warning, kick, faction block and jail time, also past ones) and its linked accounts through shared identifiers and hardware tokens.
- An admin jail whose time only runs while the player is on the server and that survives a relog.
- Templates for bans, warnings and kicks that fill in the reason and the time.
- Admin duty: tools only on duty, a tag with the rank over the head, a log entry, `/aduty`.
- Staff tools: noclip with its own key, invisibility, godmode, names over the heads, players as blips on the map, heal, and vehicle spawn, repair, flip, full tune, plate change and delete.
- Teleports: map marker, typed or pasted coordinates, saved places, back to where you were, and copying your position.
- A cleanup that deletes vehicles, peds or objects in a radius around you.
- Restarts at fixed times of the day and announcements that repeat.
- A sanctions page that lifts bans, warnings, faction blocks and jail times by a click, a team chat, and notes on players.
- Weather and time for every player, with Renewed-Weathersync, your own weather script, or the menu's own sync.
- The resources of the server: start, stop and restart from the menu.
- Every log entry in Discord through webhooks, one for all or one per kind. The addresses stay on the server.
- Bans for a time or for ever, tied to the license, every other identifier and the hardware tokens of the player.
- Warnings that stay active for a number of days, and faction blocks that keep a player out of every faction.
- Tickets with a live chat: `/ticket` for the player, a ticket window on their screen, and a line in the chat for every action a team member takes from inside the ticket.
- Reports with `/report` and the players who stood near.
- Server management on the dashboard: announcement, a restart with a countdown that can be cancelled, a lock that lets only the team join, weather, time, revive all, clear chat, delete empty vehicles and kick all players.
- Soft motion everywhere: pages, lists, dialogs and menus fade and rise in instead of jumping.
- Your own team ranks. Every page and every action has the lowest rank it takes.
- A team member cannot ban, kick or warn another member of the same or a higher rank.
- A log of its own with an export, so other scripts write to the same page.
- Hooks for your housing, garage, medical, inventory, weather and key scripts, and for your own numbers on the dashboard.
- English and German included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). The menu keeps its data in tables of its own, created on the first start.
- OneSync, which every current server runs.

Optional:

| Resource | What it adds |
|----------|--------------|
| [di_inventory](../inventory/README.md) or ox_inventory | Looking into trunks and storages and taking items out. Without one of them these menu entries answer that the storage cannot be opened. |
| [di_garage](../garage/README.md) | The vehicle list on a standalone server, and parking through its impound. On Qbox and ESX the menu reads the framework's vehicle table. |
| screencapture or screenshot-basic | The screenshot of a player's screen. Posting it to Discord needs screencapture. |
| qbx_medical, esx_death, esx_ambulancejob | Revive through your medical script. Without one the menu heals the player itself. |
| Renewed-Banking, esx_addonaccount | The bank of a faction. Without one the column shows `-`. |

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_admin`.
2. Start it after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_admin

# "Restart server" on the dashboard stops the server with this command
add_ace resource.di_admin command.quit allow
```

3. Your team is there without any setup: the menu reads the groups of ESX (`superadmin`, `admin`, `mod`) and the aces of Qbox (`admin`, `mod`, `support`) and gives each a rank. Change the ranks or add people by hand under [Team ranks](./configuration.md#team-ranks).
4. Restart your server. The tables are created on the first start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `config_server.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Opening the menu

| Way | Default | Set in |
|-----|---------|--------|
| Command | `/admin` | `Config.Open.command` |
| Key | `F9` | `Config.Open.key` |

Every player can bind their own key under **Settings > Key Bindings > FiveM** ("Open the admin menu"). A player without a team rank gets no menu: the command answers that they are not part of the team, the key does nothing.

`Escape` steps back: it closes a dialog first, then an opened player or ticket, then the menu.

## Pages

- [Configuration](./configuration.md): team ranks, pages, permissions, the dashboard, factions, storages, bans, tickets, reports, logs, the restart, weather and time, tools, admin duty, the fun row, the admin jail, screenshots, resources, the team chat and the Discord webhooks.
- [The pages](./pages.md): what each page does, and what the players use.
- [Customization](./customization.md): languages, hooks, exports and the tables.
