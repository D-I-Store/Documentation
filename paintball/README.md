---
order: 37
icon: i-lucide-crosshair
---

# Paintball

Paintball (`di_paintball`) brings team paintball to your server in the Cloud Roleplay look. Players walk up to the paintball host, open the lobby list and join a game or create their own. Every lobby plays in a world of its own, so a match never gets in the way of the rest of the server.

## Features

- **Lobby list:** every open lobby with its map picture, the players and the limit, a lock when it has a password, and a card to create your own.
- **Own lobbies:** a player picks a name, an optional password, the most players, the map and the weapons by category. The lobby closes by itself when the last player leaves.
- **Join with a password:** a locked lobby asks for its password in a small window.
- **Two teams:** players are put into the smaller team. Each team has its own spawns on the map.
- **Real paintball:** one hit and you are out (or as many hits as you set). Hits never hurt: the server counts them, so nobody dies and no death screen opens. A hit on your own team does nothing.
- **Out and back in:** a player who is out cannot shoot, the screen dims, and after a few seconds they are back at a spawn of their team, safe from hits for a moment.
- **Rounds:** a round starts once both teams have players, runs for a set time and ends with the winning team for everybody in the lobby. The next round follows after a short pause.
- **Scoreboard:** the score and the time left show on the scoreboard of [HUD](../hud/README.md) when it runs, the round messages as an announcement of [Interact](../interact/README.md) when it runs.
- **The field's border:** a player who runs out of the map's circle is put back at a spawn of their team.
- **Weapons on loan:** the lobby's weapons come with the arena and go with it. With ox_inventory the inventory weapons stay untouched meanwhile.
- **Back where you were:** leaving with `/leavepaintball` puts the player back where they stood, in their world. A player who leaves the server in the arena is put back there on their next login.
- English and German included.

## Requirements

- [di_core](../di_core/README.md) and ox_lib
- Qbox, ESX or standalone, with OneSync (routing buckets)
- Optional: [HUD](../hud/README.md) for the scoreboard, [Interact](../interact/README.md) for the round announcements, ox_inventory for weapon pictures

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_paintball`.
2. Start it after ox_lib and di_core in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_paintball
```

3. Add your maps to `Config.Maps` (see [Configuration](./configuration.md#maps)).
4. Restart your server.

> [!NOTE]
> The script ships without maps. Until you add one, players can open the lobby list, but nobody can create a lobby, and the server console says so once at the start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Add a map with spawns for both teams to `Config.Maps`.
2. Walk to the paintball host (the blip on the map) and press **E**.
3. Click **Create Lobby**, give the arena a name, pick the map and the weapons and click **Create**.
4. A second player joins the lobby: the round starts.
5. Type `/leavepaintball` to go back.

## Pages

- [Configuration](./configuration.md): points, lobbies, rounds, teams, weapons and how to build a map.
- [Customization](./customization.md): the open hooks, rewards for a round, the exports.
