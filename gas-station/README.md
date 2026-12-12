---
order: 13
icon: i-lucide-fuel
---

# Gas Station

Gas Station (`di_fuel`) gives your pumps a screen: choose the fuel, set the amount, pay by cash or bank card. Your fuel system keeps the fuel level and the consumption. A server without one gets Gas Station's own consumption.

## Features

- The gas station screen: four fuels with their prices, quick buttons (25, 50, 100 %), a slider, the running pump with litres and price, stop, pay.
- Finds your fuel system on its own: ox_fuel, qb-fuel, LegacyFuel, cdn-fuel, ps-fuel, lj-fuel or qs-fuelstations. Without one it uses the game's own fuel level and its own consumption: per minute, by revs, with a factor per vehicle class or model.
- Works at every pump of the map's 27 gas stations and at stations you add yourself (an MLO, an airfield, a marina). Your fuel system's blips stay.
- Petrol, diesel, electricity and kerosene: planes and helicopters take kerosene, trucks diesel, electric cars electricity. Only the fuel the vehicle takes can be chosen, the others are greyed out, and the server refuses a wrong one.
- The server prices every fill and checks the pump, the vehicle's distance, the engine and the driver's seat before it takes the money. Fuel that did not go in is refunded, and every refund is logged.
- Prices, payment methods, pump speed, tank sizes and each vehicle's fuel are set in `config.lua`.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- Optional: your fuel system (see [Your fuel system](./fuel-systems.md)).

## Installation

1. Turn off your fuel system's pump interaction, as described in [Your fuel system](./fuel-systems.md). The fuel system itself keeps running.
2. Put the resource into your `resources` folder. Keep the folder name `di_fuel`.
3. Start it after `ox_lib`, `di_core` and your fuel system in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure ox_fuel        # or your fuel system
ensure di_fuel
```

4. Restart your server. The console shows which fuel system the fills go into:

```bash
[di_fuel] fills go into: ox_fuel
```

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The pump screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Park next to a pump, turn the engine off and get out.
2. Walk up to the pump and press `E`.
3. The fuel your vehicle takes is already picked (the other tiles are dimmed). Press **100%** and **Refuel**.
4. When the pump stops, choose **Bank card** or **Cash** in the list next to the button and press **Pay**. The tank is full and the screen closes.

`Esc` closes the screen at any time. A refused fill (too far away, not enough money) is shown as a notification.

## Pages

- [Your fuel system](./fuel-systems.md): what to turn off in ox_fuel, qb-fuel, LegacyFuel and the others.
- [Configuration](./configuration.md): prices, payment, vehicles, tanks, pumps, rules and blips.
- [Customization](./customization.md): languages, hooks, exports and the pump screen.
