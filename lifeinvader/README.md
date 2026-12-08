---
order: 16
icon: i-lucide-megaphone
---

# Lifeinvader

Lifeinvader (`di_lifeinvader`) brings paid ads to your server. At the ad office a player writes a request or an offer and pays per character. Every player gets the ad as a notification and finds it in the list of running ads.

## Features

- The screen: a switch between request and offer, the contact of the ad, the text with a counter, the price that grows with every character, and Send.
- The list of running ads: kind, text, contact and age, with a filter for requests and offers.
- Every player is told about a new ad. A notification by default; a hook turns it into a chat or phone message.
- Price per character with a minimum price, paid in cash or from the bank.
- A cooldown per player, a running time per ad, a cap on the list and an optional word filter.
- Ad offices with a blip and an employee. Players open the screen with a key prompt or ox_target / qb-target.
- A command shows the list from anywhere. If you want, it places ads from anywhere too.
- A staff command lists the ads with their authors and removes them.
- Your own name, logo and colours. Exports for your phone app or other scripts.
- The screen only sends the kind and the text of an ad. The server sets the price, the contact and the running time, checks every ad, takes the money first and gives it back if the ad cannot go online.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- OneSync, as on every current server: the server measures how far the player stands from the office.

> [!NOTE]
> Standalone has no money on its own. Connect your money system in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md)), or make ads free with `pricePerChar = 0` and `minPrice = 0`.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_lifeinvader`.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_lifeinvader
```

3. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The pictures in `images/` and the screen (`html/`, its source in `web/`) are never escrowed.

## Quick start

1. Go to the ad office: the red office blip in Rockford Hills, in the lobby of the Lifeinvader building. Press E next to the employee.
2. Pick **Request** or **Offer**, write at least 10 characters and press **Send**. The price is taken from your cash, or from your bank account when the cash is not enough.
3. Every other player gets the ad as a notification. The screen switches to the list of running ads.
4. Type `/ads` anywhere to read the running ads.
5. As an admin, type `/adsadmin` to see who placed each ad and to remove ads.
6. Type `/adsmute` to turn the announcements of new ads off for yourself, and again to turn them back on.

> [!NOTE]
> The lobby of the building is a map part that must be loaded. [bob74_ipl](https://github.com/Bob74/bob74_ipl) loads it, and the official server templates of Qbox, QBCore and ESX ship it. Without it, move the office in front of the building, see [The ad offices](./configuration.md#the-ad-offices).

## What each framework fills in

| | Qbox | QBCore | ESX | Standalone |
|---|------|--------|-----|------------|
| Contact of an ad | The character's phone number | The character's phone number | The character's name, until the hook reads your phone script's number | The FiveM name |
| Money | Cash and bank | Cash and bank | Cash and bank | Your own system through di_core |
| Staff | The ace or di_core's admin ace (`Config.AdminAce`) | The ace or di_core's admin ace (`Config.AdminAce`) | The ace, di_core's admin ace or di_core's admin groups (`Config.AdminGroups`) | The ace or di_core's admin ace (`Config.AdminAce`) |

For the phone number of your phone script, change one hook. See [The contact of an ad](./configuration.md#the-contact-of-an-ad).

## Pages

- [Configuration](./configuration.md): the screen, prices, cooldowns, the contact, the word filter, offices, commands and staff.
- [Customization](./customization.md): languages, your own name and logo, hooks, exports and the screen itself.
