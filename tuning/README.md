---
order: 34
icon: i-lucide-wrench
---

# Tuning

Tuning (`di_tuning`) gives your tuning shops their own screen. A driver stops in the bay, picks parts on five tabs and sees every one on the vehicle before paying. With the work by hand turned on, the paid parts are then mounted at the vehicle: at the wheels, under the hood, at the rear.

## Features

- The screen: a panel with five tabs (body, performance, wheels, colours and the mounted parts), a cart with the total and a box with the picked part and its price.
- Live preview: every pick shows on the vehicle at once. The view turns to the part (the hood opens for the engine, the trunk for the tank), and you turn and zoom it with the mouse.
- Only what the vehicle has: a model without spoilers has no "Spoilers" row, and every row lists the styles of that model.
- 50 rows out of the box: the body and interior parts, engine, brakes, transmission, suspension, armor and turbo, nine wheel families, paints, pearl, livery, wheel colour, tyre smoke, plate and window tint. You set what is sold and what it costs in one list.
- The fifth tab lists what is mounted, with an X to take a part off.
- Mounting by hand: after paying, the mechanic gets out and mounts each part at its spot behind a progress bar. Parts that were paid and never mounted are paid back.
- The tuning is written to the vehicle table of your server (Qbox, ESX or Garage), so it is still there after the vehicle was parked.
- Any number of shops, each with its own title, logo, job or gang, and accounts.
- The server sets every price, checks the shop, the seat, the vehicle and each value before it takes the money, and confirms every step of the work.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib) and [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Turn off your old tuning script, so two scripts do not open in the same bay.
2. Put the resource into your `resources` folder. Keep the folder name `di_tuning`.
3. Start it after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_tuning
```

4. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `shops.lua`, `parts.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Drive into a Los Santos Customs and stop. The prompt shows.
2. Press `E`. The view moves to the vehicle and the screen opens.
3. Click a row and change it with the arrows. The vehicle shows the part, the box at the bottom its price.
4. Press **Add to cart**, pick more parts and press **Buy**.
5. The screen closes. Get out, walk to a mark at the vehicle and press `E` to mount the part. When the last one is on, the work is done.

With `Config.Realistic.enabled = false` the parts are on the vehicle the moment they are paid, and step 5 is left out.

### Keys on the screen

| Key | What it does |
|-----|--------------|
| Arrow up, arrow down | The row above or below. |
| Arrow left, arrow right | The previous or next style of the row. |
| Enter | Adds the picked part to the cart. On the fifth tab it takes the part off. |
| Delete, Backspace | On the fifth tab: takes the part off. |
| Mouse drag over the game | Turns the view. |
| Mouse wheel over the game | Moves the view closer or away. |
| Escape | Closes the screen. The vehicle is as it was, apart from what was paid. |

## Pages

- [Configuration](./configuration.md): the screen, the shops, the vehicles, payment, the view and where the tuning is stored.
- [Parts and prices](./parts.md): the rows of the screen, their prices, the paints and the tyre smoke.
- [Mounting by hand](./mounting.md): the work at the vehicle after a purchase.
- [Customization](./customization.md): languages, hooks, exports and the screen.
