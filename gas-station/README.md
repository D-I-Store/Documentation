---
order: 13
icon: i-lucide-fuel
---

# Gas Station

Gas Station (`di_fuel`) gives your pumps a real screen: choose the fuel, set the amount, watch the pump run, then pay by cash or bank card. It sits on top of the fuel system you already run, which keeps the fuel level and how fast vehicles burn it.

## Features

- The gas station screen: four fuels with their prices, quick buttons (25, 50, 100 %) and a slider, the pump running with litres and price, stop, pay.
- Works with your fuel system: ox_fuel, LegacyFuel, cdn-fuel, ps-fuel, lj-fuel and qs-fuelstations, found on its own. Without one it uses the game's own fuel level.
- Every pump at the 27 gas stations of the map, and at stations you add yourself (an MLO, an airfield, a marina). Your fuel system's blips stay as they are.
- Petrol, diesel, electricity and kerosene: planes and helicopters take kerosene, trucks diesel, electric cars electricity. A wrong fuel is refused.
- The server prices every fill itself and checks the pump, the vehicle's distance, the engine and the driver's seat before it takes the money. Fuel that did not go in is refunded, and every refund is logged.
- Prices, payment methods, pump speed, tank sizes and which vehicle takes what are set in `config.lua`.
- English and German texts included, and you can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- Optional: your fuel system (see [Your fuel system](./fuel-systems.md)).

## Installation

1. Turn off the pump interaction of your fuel system, as described in [Your fuel system](./fuel-systems.md). The fuel system itself keeps running.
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
3. Pick the fuel your vehicle takes (the line above the tiles tells you which), press **100%** and **Refuel**.
4. When the pump stops, pick **Bank card** or **Cash** and press **Pay**. The tank is full, the screen closes.

## Pages

- [Your fuel system](./fuel-systems.md): what to turn off in ox_fuel, LegacyFuel and the others.
- [Configuration](./configuration.md): prices, payment, vehicles, tanks, pumps, rules and blips.
- [Customization](./customization.md): languages, hooks, exports and the pump screen.
