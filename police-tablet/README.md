---
order: 24
icon: i-lucide-tablet
---

# Police Tablet

Police Tablet (`di_tablet`) is a tablet for the service jobs of your server. The police look up people and vehicles, keep one open file per person with charges from your own penal code, set people and vehicles wanted, take licenses away, write remarks and take mugshots. Every department works on the emergency calls of the [Phone](../phone/README.md) and sees its own employees. The page in the game only says what the officer wants: the server checks every request and decides everything else.

## Departments

Every job in `Config.Departments` is a department: it gets its own name, its own emblem and its own apps. Players of other jobs cannot open the tablet. These departments are set up out of the box:

| Department | Job | Apps |
|------------|-----|------|
| Los Santos Police Department | `police` | all six |
| Federal Investigation Bureau | `fib` | all six |
| San Andreas Army | `army` | all six |
| Los Santos Medical Center | `ambulance` | Dispatch, Employees |
| Los Santos Customs | `mechanic` | Dispatch, Employees |
| Department of Motor Vehicles | `dmv` | Dispatch, Employees |

The three police departments share one penal code. Rename the departments, change their apps or add any job you like (a sheriff, the fire department, a court), see [Configuration](./configuration.md#departments).

## The apps

| App | What it does |
|-----|--------------|
| Persons | Search people by name or `#ID`. A person's profile holds the licenses, the open file with its charges, the wanted status, a remark, a mugshot and the history. |
| Vehicles | Search vehicles by plate, model or `#ID`. A vehicle's profile holds the owner, the colour, the wanted status and its history. |
| Wanted | Every person and every vehicle that is set wanted right now. |
| Laws | The penal code: every law with its fine and jail time, by category. |
| Dispatch | The emergency calls of di_phone's Dispatch app: accept a call, set a route to it, close it. |
| Employees | Every member of the department, online and offline, with rank and duty. |

See [The apps](./apps.md) for what each app does and which rank may do what.

## Features

- One open file per person. Charges come from your penal code and keep the label, fine and jail time the law had when they were filed.
- Wanted status for people and vehicles, with a title, a reason and a history of every change.
- Takes licenses away: the licences of Qbox and QBCore, ESX's `user_licenses` (esx_license), or a table of its own on standalone.
- Remarks and mugshots on every person. The server uploads the mugshot, so the key of the upload service never reaches a player's game.
- A minimum rank for every action, per department if you want.
- Two officers working on the same person at once never get in each other's way.
- The tablet fines and jails nobody itself. Hooks hand the charges to your billing and jail scripts.
- Exports for speed cameras, plate readers and other scripts.
- English and German included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql). The tablet keeps its data in tables of its own, created on the first start.

Optional:

| Resource | What it adds |
|----------|--------------|
| [di_phone](../phone/README.md) | The Dispatch app, and the phone numbers on the person profiles. Without it the Dispatch app does not show, and a profile shows the framework's number (`charinfo.phone` on Qbox and QBCore, ESX's `phone_number` column when your `users` table has one). |
| [screenshot-basic](https://github.com/citizenfx/screenshot-basic) | Needed for mugshots, together with an upload service, see [Mugshots](./configuration.md#mugshots). Without it there is no camera button. |
| [di_garage](../garage/README.md) | The vehicles on a standalone server. On Qbox, QBCore and ESX the tablet reads the framework's vehicle table. |

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_tablet`.
2. Start it after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`, and after di_phone and screenshot-basic when you use them:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure screenshot-basic
ensure di_phone
ensure di_tablet
```

3. Add the item `tablet` to your inventory. Qbox and ESX do not ship it. QBCore ships it, but not usable: see [Items](./items.md#qbcore). On ox_inventory, in `ox_inventory/data/items.lua`:

```lua
['tablet'] = { label = 'Tablet', weight = 500, stack = false, close = true },
```

   On ESX without ox_inventory, a row in the `items` table:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES ('tablet', 'Tablet', 1, 0, 1);
```

   qs-inventory and standalone: see [Items](./items.md). You can also put the name of an item you already have into `Config.Open.item`, or set it to `false`: the tablet then opens without an item, with the command or the key only.
4. Check the job names in `Config.Departments` against the jobs of your server, see [Configuration](./configuration.md#departments).
5. For mugshots, set the key of your upload service in `server.cfg`, see [Mugshots](./configuration.md#mugshots).
6. Restart your server. The tables are created on the first start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Opening the tablet

A member of a department opens the tablet with the item, the command or a key. `Escape` puts it away again.

| Way | Default | Set in |
|-----|---------|--------|
| Item | `tablet` | `Config.Open.item` |
| Command | `/tablet` | `Config.Open.command` |
| Key | none | `Config.Open.key` |

Every player can bind their own key under **Settings > Key Bindings > FiveM** ("Police tablet: open or close"), also when `Config.Open.key` is `false`.

The character holds a tablet in the hands while it is open. The tablet does not open while the player is dead or downed, and an open tablet is put away then. A change of job, rank or duty also puts it away: the next opening asks the server again.

## Duty

With `Config.RequireDuty = true` (the default), a member must be on duty to open the tablet and for every request. Going off duty with the tablet open puts it away. The duty comes from your framework through di_core. On standalone, di_core's `custom/server.lua` decides the job and the duty, see [Standalone](../di_core/standalone.md).

## Pages

- [Items](./items.md): the tablet item for ox_inventory, qs-inventory, QBCore and the ESX inventory.
- [Configuration](./configuration.md): departments and their apps, ranks, the penal code, licenses, mugshots and limits.
- [The apps](./apps.md): what each app does for the officers, and which rank may do what.
- [Customization](./customization.md): languages, hooks for fines, jail and logs, exports, events and the tables.
