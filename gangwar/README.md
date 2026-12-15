---
order: 38
icon: i-lucide-swords
---

# Gang War

Gang War (`di_gangwar`) lets the gangs of your server fight over territories. A gang attacks a territory at its NPC, the whole server hears about it, and after a short preparation both gangs fight in the zone for a set time. Kills and held flags give points; the side with more points holds the territory afterwards, and its blip shows the gang's colour for everybody.

## Features

- **Territories:** each with a zone (a circle or any shape), up to three flags, a spawn for each side, an NPC outside the zone, its own weapons and war cars. A blip in the holder gang's colour, grey while nobody holds it.
- **Fair attacks:** an attack starts only when the member has the rank for it, the territory is not on cooldown or under attack already, neither gang fights elsewhere, enough holders are online and enough attackers stand at the NPC. Each refusal says why.
- **Announcements:** the attack, the start of the fight and the result reach everybody as an announcement of [Interact](../interact/README.md) when it runs, a notification otherwise.
- **The fight:** members of both gangs who come into the zone join the fight with full health and armour and the war's weapons. Their own weapons wait until the war ends.
- **Points:** a kill by the other side inside the zone and every flag tick for the side with more fighters on the flag. The server judges every kill itself: a client only says that its player died.
- **Respawns:** a fallen fighter is back at the own side's spawn after a set time, longer when they fell inside the zone. A countdown shows meanwhile.
- **Scoreboard:** both gangs in their colours, the points and the time left on the scoreboard of [HUD](../hud/README.md), for fighters and for everybody inside the zone.
- **Flags:** blips and rings on the ground in the colour of the side that holds them.
- **War cars:** members pick a car at the NPC, confirm it, and it stands at their side's spot. A cap per side; every car goes when the war ends.
- **Unowned territories:** any gang may take one; it needs a set number of points to win.
- **Saved:** the holder and the cooldown of each territory stay in the database across restarts.
- **Admin commands:** start a war, stop one without a winner, set the holder, clear the cooldown.
- Qbox gangs, ESX jobs or an ace on standalone. English and German included.

## Requirements

- [di_core](../di_core/README.md), ox_lib and oxmysql
- Qbox, ESX or standalone, with OneSync
- Optional: [HUD](../hud/README.md) for the scoreboard, [Interact](../interact/README.md) for the announcements and the respawn countdown

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_gangwar`.
2. Start it after ox_lib, oxmysql and di_core in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_gangwar
```

3. Add your gangs to `Config.Gangs` and your territories to `Config.Territories` (see [Configuration](./configuration.md#territories)).
4. Restart your server. The table `di_gangwar_territories` is created by itself; `install.sql` holds it for a database user that may not create tables.

> [!NOTE]
> The script ships without gangs and territories. Until you add some, nobody can start a war, and the server console says so once at the start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Add two gangs to `Config.Gangs` and one territory to `Config.Territories`.
2. Give the territory a holder with `/gwowner <territory> <gang>`.
3. Walk to the territory's NPC with members of the other gang and press **E**.
4. Pick **Attack**. After the preparation time the fight starts: go into the zone.
5. Try it alone first with `/gwstart <territory> <gang>`, which skips the player checks.

## Pages

- [Configuration](./configuration.md): gangs, the attack rules, the war, points, respawns, weapons and how to build a territory.
- [Customization](./customization.md): the open hooks, rewards for a war, admin commands and the exports.
