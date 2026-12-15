---
order: 35
icon: i-lucide-shirt
---

# Clothing & Tattoos

Clothing & Tattoos (`di_clothing`) gives your clothing stores and tattoo parlors their own screen. A player walks in, tries on hats, jackets and shoes or picks tattoos for every part of the body, sees each one on the character, and pays for the whole cart at once.

## Features

- Two kinds of shop in one resource: the clothing store and the tattoo parlor, each with its own colour and logo.
- The clothing store: a rail with 14 categories (hats, glasses, masks, earrings, jackets, shirts, vests, bags, neckties and chains, bracelets, arms and gloves, watches, pants, shoes). Every category lists the clothing lines the game has for the character's model: the base game, every DLC and every clothing pack your server streams. Arrows below the list pick the style and the colour.
- The tattoo parlor: six parts of the body, the tattoos of the game, a search, and a second tab with the tattoos the character has, each with an X to take it off.
- Live preview: whatever is picked shows on the character at once. The view moves to the head, the body or the feet, and a slider turns the character around.
- In the parlor the character takes off the top, the pants and the shoes while the screen is open, so the skin shows.
- A cart with the total. Trying a piece on puts it in the cart, one piece per category.
- The bought look is stored where your server keeps looks: through [Char Creator](../char-creator/README.md), in illenium-appearance's record, in the ESX skin, or in the script's own storage.
- Any number of shops, each with its own title, logo, job or gang, and accounts. 14 clothing stores and 6 tattoo parlors are set up.
- Prices per category, per clothing line and per part of the body. Lines you do not want to sell (your police uniforms) are hidden.
- The server sets every price, checks the shop, the model, every piece and every tattoo before it takes the money, and gives the money back when a look cannot be stored.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib) and [oxmysql](https://github.com/overextended/oxmysql).
- A freemode character (`mp_m_freemode_01` or `mp_f_freemode_01`). A ped model cannot shop.
- Optional: [Char Creator](../char-creator/README.md) 1.1.0 or newer, illenium-appearance or esx_skin. Without any of them the script stores looks itself.

## Installation

1. Turn off the clothing stores and tattoo parlors of your old scripts, so two screens do not open at the same spot.
2. Put the resource into your `resources` folder. Keep the folder name `di_clothing`.
3. Start it after `ox_lib`, `oxmysql`, `di_core` and your appearance script in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_clothing
```

4. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `shops.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Walk into a clothing store. The prompt shows.
2. Press `E`. The view moves in front of your character and the screen opens.
3. Pick a category on the rail and a line in the list. Your character wears its first style at once, and it is in the cart.
4. Change the style and the colour with the arrows of the box at the bottom.
5. Press **Pay**. The pieces are yours and stay on after the next login.

In a tattoo parlor you pick a part of the body on the rail and click a tattoo to put it in the cart. The tab **Your Tattoos** lists what your character has: the X puts its removal in the cart.

### Keys on the screen

| Key | What it does |
|-----|--------------|
| Arrow up, arrow down | The row above or below. |
| Arrow left, arrow right | In the clothing store: the previous or next style. |
| Enter | In the tattoo parlor: puts the picked tattoo in the cart or takes it out. |
| Mouse drag over the game | Turns the character. |
| Escape | Closes the screen. Your character wears what it wore before, apart from what was paid. |

## Pages

- [Configuration](./configuration.md): the screen, the shops, prices, tattoos, payment and where a look is stored.
- [Customization](./customization.md): languages, hooks, exports and the screen.
