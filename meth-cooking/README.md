---
order: 21
icon: i-lucide-flask-conical
---

# Meth Cooking

Meth Cooking (`di_methlab`) puts a lab into the back of a Journey or a Camper. A lab kit is set up once in a vehicle. After that a cook is a process your players have to steer: a temperature gauge and a pressure gauge, a burner, steps with their ingredients, and events that need the right control within seconds. How well the gauges were kept in their ranges is the purity of the batch. A cook that gets out of hand smokes, and at the end it burns or blows up. After the cook there are packing and buyers.

The script ships without content: no recipe, no packing, no buyers. You write them in `config.lua`, which holds one complete commented example of each (a recipe of five steps with its items, its packing and a buyer). The ingredients and the product are made-up items of a game. A recipe is a list of steps with two number ranges each, nothing more.

## Features

- A lab in a vehicle: the models are a list in the config (Journey and Camper are set up). The lab kit is an item, set up once and stored by plate, so a lab survives a restart and the garage. One cook per vehicle, on foot at its back, so it works for every model without seats to walk to.
- Fixed labs as well: places from the config that work as a lab without a vehicle and without a kit, for example a room in an interior.
- Cooking as a process: two gauges from 0 to 100, a burner with levels, "Vent" and "Stir". Each step of a recipe has a green range for both gauges, a time and optionally an ingredient that goes in when it begins.
- Events at random times: a pressure spike, foam, a burner that goes out, a hot spot, clumps. Each needs the right control within a few seconds. A missed event costs purity and raises the danger.
- Purity from 0 to 100 %: every second in the green raises it, every second outside lowers it. It is written on the tray and the bags as item metadata on di_inventory and ox_inventory, where players cannot merge two purities. On the ESX default inventory and on qs-inventory it becomes one of three grades with an item each.
- Danger: time outside the ranges and missed events raise it. A lab in high danger smokes, at 100 it burns or blows up, and the kit can be lost with it.
- A helper: a second player at the lab vents and stirs as well, and the purity rises faster. The cook can send a helper away.
- Smoke everybody nearby sees, fumes that hurt without a gas mask, and a hook for your dispatch script with a chance per cause.
- Leaving the lab, driving off, dying or disconnecting ends the cook. You choose whether the batch is lost or saved at low purity.
- After the cook: the tray waits in the lab, so full pockets never lose it. It is packed into bags, and the buyers you place pay by purity. Both can be turned off, with hooks for your own selling script.
- Recipes are config entries: ingredients, steps, ranges, times, events and the output. Cooldowns per player and per lab, and a limit per restart.
- The items come from `Config.Items`: di_core registers them in your inventory at the start, and the cook screen shows the ingredients with your inventory's pictures.
- The server runs the whole cook: the gauges, the events, the purity and the danger. A game only sends which control was pressed. Hooks, exports, events, staff commands, English and German texts included.

## Requirements

- [di_core](../di_core/README.md) 0.5.0 or newer, the free D.I-Store bridge, on Qbox, ESX or standalone. With an older di_core the console says so at the start: the items of `Config.Items` are then not registered, and the purity goes on the items only with ox_inventory and di_inventory.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql).
- An inventory di_core supports: di_inventory, ox_inventory, qs-inventory or the ESX default inventory. A standalone server needs one of them too.
- OneSync, which current servers run by default: the server reads positions, plates and the engine state itself.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_methlab`.
2. Start it after `oxmysql`, `ox_lib`, `di_core` and your framework in your `server.cfg`:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_methlab
```

3. Restart your server. The table `di_methlab` is created on the first start, and the console shows how many labs were loaded. If the database is not there yet, the script tries again every 10 seconds (one console line a minute at most), and the labs answer "still loading" until then. As long as there is no recipe, one hint follows:

```bash
[di_methlab] 0 labs loaded
[di_methlab] no recipe to cook yet: the labs can be set up and opened, but nothing is cooked until Config.Recipes in config.lua has a recipe. config.lua holds a complete example, the documentation explains it.
```

4. di_core registers the items of `Config.Items` in your inventory and prints what it added and what you still have to add by hand, see [Items](./items.md).
5. Write your recipes, the packing and the buyers in `config.lua`, or remove the `-- ` in front of the example in `Config.Recipes`, `Config.Packing.recipes`, `Config.Buyers.goods`, `Config.Buyers.places` and of its items in `Config.Items`. See [Configuration](./configuration.md).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The cook screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

This runs the example of `config.lua`: remove the `-- ` in front of it first (step 5 above) and restart.

1. Give yourself a lab kit and what one batch needs: 1 `lab_kit`, 2 `lab_base`, 1 `lab_solvent`, 1 `lab_reagent`, 1 `lab_salt` and 1 `lab_gas`.
2. Park a Journey or a Camper and turn the engine off. Stand behind it and use the lab kit from your inventory. After 8 seconds the vehicle is a lab.
3. Press `E` at the back of the vehicle (or use your target on it). The screen shows the recipe and what you carry. Press **Start the cook**.
4. The first step waits for its ingredient. Turn the burner up with `W` until the temperature needle moves towards the green range, then press `E` to add the ingredient.
5. Keep both needles in the green: `W` and `S` for the burner, `V` lets pressure out, `F` stirs and pulls the temperature towards the middle of the range. When an event comes up, press the control it names within 5 seconds.
6. After the last step the screen shows the purity. Press **Take the tray**.
7. Use the tray from your inventory with 10 plastic bags: it becomes 10 bags. Sell them to the buyer of the example.

With the example recipe one batch takes four and a half minutes. For testing, shorten the `time` of the steps in `config.lua` and set both values of `Config.Cooldown` to `0`.

## How a lab works

| Topic | How it is handled |
|-------|-------------------|
| Where the cook stands | On foot at the back of the vehicle. The engine has to be off and the vehicle parked. |
| Whose lab it is | The kit belongs to the player who set it up. Anyone at the lab may cook in it. Only the owner takes the kit out again (or anyone, see `Config.Lab.remove`). |
| One cook per lab | A second player at a lab with a running cook joins as the helper, and the cook can send them away. A third finds it in use. |
| Esc | Leaves the screen. The cook runs on for 20 seconds and can be picked up again at the lab. |
| Leaving | Walking away, getting into a vehicle, starting the engine, dying or disconnecting ends the cook. With the danger at 60 % or more the batch burns as if it had reached 100 (`Config.Danger.abandonAt`). |
| The tray | Waits in the lab for the cook for 10 minutes and is taken through the screen. No new cook starts in the lab meanwhile, and the lab cannot be removed. |
| A restart | Labs are stored. A running cook is not: a restart ends it. Stopping only this resource gives the ingredients of running cooks back and hands a finished tray that still waits to its cook. A tray that cannot be handed over (its cook is not on the server, or has no room) is named in the server console. The cooldowns start anew. |

## Pages

- [Items](./items.md): `Config.Items`, how each inventory gets the items, the purity on the items, and where the ingredients can come from.
- [Configuration](./configuration.md): the lab, recipes, how the gauges work, purity and danger, events, smoke and fumes, packing and buyers.
- [Customization](./customization.md): languages, hooks, exports, events, the cook screen, and what a modified game could still do.
