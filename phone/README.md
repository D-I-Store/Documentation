---
order: 23
icon: i-lucide-smartphone
---

# Phone

Phone (`di_phone`) is a complete phone for your server: calls with voice, messages, contacts, notes, the bank, emergency calls to the services, the own faction, a radio, an overview of what a player owns, a camera with a gallery and four social apps. The player takes it out with the phone item, a key or a command. The page in the game only says what the player wants: the server checks every request and decides everything else.

## The apps

| App | What it does |
|-----|--------------|
| Phone | Keypad, recent calls (all or missed) and contacts. Calls between players, with voice through pma-voice. |
| Contacts | The same app, opened on its contacts tab. From a contact a player calls, writes, sends their position or sends money. |
| Messages | Chats between two numbers: texts, a shared position the receiver sets as a waypoint, and photos of the gallery. |
| Notes | Notes with a title and a text, kept per character, with a search. |
| Settings | Flight mode, banners, Face ID for the Bank app, ringtone, notification sound and volume, wallpapers of the lock and home screen, and the personal page with name, number, job and faction. |
| Bank | The character's bank balance, a transfer to a first and last name (also to characters who are offline) and the list of transactions. |
| LifeInvader | The running ads of di_lifeinvader, with a filter for offers and requests and buttons to call or write the advertiser. |
| Dispatch | Emergency calls to the services of your server (police, medics, ...). Members of a service accept and close the calls and set a waypoint. |
| Faction | The player's job (or gang on Qbox and QBCore) with every member. A boss changes ranks, paydays and rights, or dismisses a member. |
| Radio | Joins a frequency through pma-voice. Frequencies can be kept for jobs, with favourites and push to talk. |
| Overview | The vehicles, houses and warehouses a player owns, a waypoint to each, and who holds a key. |
| Export | What export buyers pay for goods right now, from the config or your export script. |
| Camera | Takes a photo of the game view with the back or the front camera. The server uploads it. |
| Gallery | The photos of a character: look at them, send them in a chat, delete them. |
| Picta | A photo feed: profiles, posts with a caption, likes, comments, followers and activity. |
| Squawk | Short posts every player reads: replies, likes, reposts, @mentions, #tags, a search and notifications. |
| Amora | A dating app: a profile with photos, profiles to like or pass, matches and a chat per match. |
| Shade | Anonymous chat rooms. A room has a code, every member writes under an alias, messages disappear after a while. |

Every app can be taken off the home screen, and you can add your own. See [The apps](./apps.md) for what each app does in detail.

## Features

- Every character gets a phone number of their own when they first join with the phone running. Its digits and its look are set in `config.lua`.
- The phone sits in the bottom right corner and takes a bit more than half of the screen height (size and place are settings), with a lock screen, a flashlight and a camera button. The player keeps walking and driving while it is out.
- The character holds a phone in the hand, and at the ear during a call.
- Banners with the app's icon, red numbers on the icons and four built-in ringtones and notification sounds (no sound files needed).
- Staff remove posts, comments and profile pictures in Picta and Squawk, and look at reported Amora profiles.
- Hooks for every rule that depends on your server: who holds a phone, who is a member of a service, where the vehicles and houses come from, where the photos are uploaded.
- Exports for other scripts: send a message, a banner or a dispatch call, work on dispatch calls from another screen, put a photo into the gallery, read a payday.
- English and German included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql). The phone keeps its data in tables of its own, created on the first start.

Optional:

| Resource | What it adds |
|----------|--------------|
| [pma-voice](https://github.com/AvarianKnight/pma-voice) | The voice of calls and of the radio. Without it, calls connect but carry no voice. Another voice script works through a hook, see [Customization](./customization.md#client-hooks). |
| [screenshot-basic](https://github.com/citizenfx/screenshot-basic) | Needed by the Camera app. Without it the camera tells the player that it needs screenshot-basic. The camera also needs an upload service, see [Photos](./photos.md). |
| [di_banking](../banking/README.md) | The Bank app also lists the deposits, withdrawals and transfers made in di_banking. |
| [di_lifeinvader](../lifeinvader/README.md) | The ads the LifeInvader app shows. Without it the app stays empty. |
| [di_garage](../garage/README.md) | The vehicles of the Overview app. Without it, the Overview reads the vehicle table of Qbox, QBCore or ESX. |

## Installation

1. Stop the phone your server has now, see [Replacing your phone](./replacing.md). Two phones fight over the same item, key and command.
2. Put the resource into your `resources` folder. Keep the folder name `di_phone`.
3. Start it after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`, and after pma-voice and screenshot-basic when you use them:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure pma-voice
ensure screenshot-basic
ensure di_phone
```

4. Make sure your inventory has an item called `phone`, or set `Config.Open.item` to the name of yours (or to `false` for no item), see [Replacing your phone](./replacing.md#the-phone-item).
5. For the Camera app, set the key of your upload service in `server.cfg`, see [Photos](./photos.md).
6. Restart your server. The tables are created on the first start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua`, `server/open/*.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Press `F1` (or use the phone item, or type `/phone`). The phone opens on the lock screen. Click it to get to the home screen.
2. Open **Settings** and tap the card at the top: it shows your name and your phone number.
3. Give your number to another player. In **Phone**, they type it on the keypad and call you. You answer on your phone.
4. Open **Messages** and write to a number, or share your position from a contact.
5. `Escape`, `F1` or `/phone` put the phone away.

| Way | Default | Set in |
|-----|---------|--------|
| Item | `phone` | `Config.Open.item` |
| Key | `F1` | `Config.Open.key` |
| Command | `/phone` | `Config.Open.command` |

Every player can set their own key under **Settings > Key Bindings > FiveM**.

## Staff

A player is staff in the social apps when they have the ace `di_phone.staff`, or when they are one of di_core's admins (`Config.AdminAce` and `Config.AdminGroups` of di_core). To give a group the right in your `server.cfg`:

```bash
add_ace group.moderator di_phone.staff allow
```

What staff can do is listed per app in [The apps](./apps.md#staff). To decide it another way, change `Open.IsStaff` (see [Customization](./customization.md#server-hooks)).

## Pages

- [Replacing your phone](./replacing.md): what to turn off on Qbox, QBCore and ESX, the phone item, the numbers and what carries over.
- [Configuration](./configuration.md): opening the phone, numbers, the apps on the home screen, sounds and the settings of every app.
- [The apps](./apps.md): what each app does for players, the limits and what staff can do.
- [Photos](./photos.md): the camera, the upload service and which picture addresses are shown.
- [Customization](./customization.md): languages, hooks, exports, events, your own apps and the screen.
