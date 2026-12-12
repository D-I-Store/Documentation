---
order: 28
icon: i-lucide-car
---

# Vehicle Shop

Vehicle Shop (`di_vehicleshop`) is a dealer screen for the vehicles of your server: a list with prices at the side of the screen, the picked vehicle in the world next to it, a row of colours and a **Buy** button. It sells the vehicle list your framework already has and registers a bought vehicle where your garage script finds it.

## Features

- The dealer screen: a narrow panel on the left or the right side of the screen with the dealer's name, the list of vehicles with their prices, the colour row and the button. The game stays visible next to it.
- A live preview: the picked vehicle stands in the world in the chosen colour, seen through a camera that moves back for large models. Dragging the mouse turns it. Only the player who looks at it sees it.
- Smooth motion: the panel glides in when the screen opens, the marker glides through the list to the picked vehicle, and the vehicle fades in. One setting turns it off.
- Keeps your vehicle list: the vehicles and prices of qbx_core (Qbox), qb-core (QBCore) or the ESX table `vehicles`. Without a framework it uses its own `vehicles.lua`.
- Writes where your server keeps its vehicles: `player_vehicles` on Qbox and QBCore, `owned_vehicles` on ESX, the own table of [Garage](../garage/README.md), or your own table through a hook.
- Any number of dealers, each with its own vehicles (by category, model or price), its own place, salesperson, blip, delivery spots and, if you want, its own jobs or gangs that may buy there.
- A bought vehicle stands on a free delivery spot with its plate, its colour, a full tank and the keys, and the buyer sits in it. When no spot is free, it waits in a garage.
- Blips, a salesperson, a key prompt or ox_target / qb-target.
- Hooks for your key script, your fuel script, the price per player, the payment and your own rules. Exports give other scripts the dealers, the offers and a way to hand out a vehicle.
- The server checks every purchase: the distance, the access, that the dealer sells this vehicle, and the price. The screen only sends which vehicle and which colour. The money is taken first and given back if the vehicle cannot be registered.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Stop your framework's own vehicle shop: remove `ensure qbx_vehicleshop`, `ensure qb-vehicleshop` or `ensure esx_vehicleshop` from your `server.cfg` (or the resource from its folder). Your vehicle list, your prices and the vehicles your players own stay where they are.
2. Put the resource into your `resources` folder. Keep the folder name `di_vehicleshop`.
3. Start it after `oxmysql`, `ox_lib`, `di_core` and your framework in your `server.cfg`:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_vehicleshop
```

4. Restart your server. The console shows where the vehicles come from:

```bash
[di_vehicleshop] 312 vehicles from qbx_core
```

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `shops.lua`, `vehicles.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The dealer screen (`html/`, its source in `web/`) is never escrowed.

> [!IMPORTANT]
> Without a framework the vehicle list ships empty: put your vehicles and prices into `vehicles.lua`, see [The own vehicle list](./configuration.md#the-own-vehicle-list).

## Quick start

1. Walk to the showroom at Power Street (the dealer blip on the map) and press `E` at the salesperson.
2. The screen opens with the cheapest vehicle picked. It stands in the showroom, and the view moves to it.
3. Click another vehicle, or use the arrow keys. Pick a colour. Drag the mouse over the free part of the screen to turn the vehicle.
4. Press **Buy**. The price is taken from your bank account (or your cash), and the vehicle stands in front of the building with your keys. `Esc` closes the screen without buying.

## Pages

- [Configuration](./configuration.md): the vehicle list, the dealers, the screen, the preview, payment, delivery and plates.
- [Customization](./customization.md): languages, hooks, exports and the dealer screen.
