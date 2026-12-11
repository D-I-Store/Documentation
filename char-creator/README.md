---
order: 18
icon: i-lucide-user-round-pen
---

# Character Creator

Character Creator (`di_charcreator`) is the screen a player builds their character on: parents, face, hair, makeup and tattoos. Every change shows on the character at once. It opens for new characters in place of your framework's creator, and for existing ones through an export or a staff command.

## Features

- Seven pages: heritage (parents, similarity, skin and eye colour), hair with colour, highlight and fade, nose, lips and makeup, face shape, skin details and tattoos.
- Every change is on the character at once. The camera frames the part being edited, and a slider turns the character.
- Saves in the format your server already uses: illenium-appearance on Qbox, qb-clothing on QBCore, esx_skin on ESX, its own storage on standalone. Clothing shops and barbers keep working.
- No clothing page: a new character starts in the starting outfit of your config, and clothes stay the job of your clothing shops. The creator never changes what an existing character wears.
- Tattoos per body part with a limit and a list of the worn ones, and a starting outfit per gender.
- One character per player if you want it: it loads by itself on join, without a selection screen, on Qbox, QBCore and ESX. A new player gets the data page, the creator and your starter items.
- A data page for first name, last name, origin and date of birth, with rules for length, characters, blocked words and age. The origin is a list of countries with flags and a search. It is shown where your framework does not ask already.
- Opens for existing characters too (a plastic surgeon, a staff menu): Save stores the changes, Escape puts everything back.
- A gender switch keeps the player's health, armour and weapons.
- The server checks every value of a look before it is stored. A client can only save its own look, and only while the server has the creator open for it.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- oxmysql on Qbox, QBCore and ESX, where it runs already. Standalone needs no database.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_charcreator`.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_charcreator
```

3. Give your staff the command:

```bash
add_ace group.admin di_charcreator.staff allow
```

4. Turn your framework's own creator off: [Replacing your creator](./replacing-your-creator.md).
5. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The list of fades and tattoos (`data/decorations.json`) and the page (`html/`, its source in `web/`) are never escrowed.

## Quick start

1. Type `/charcreator`. The creator opens on your own character with a Save and a Cancel button.
2. Change something on every page, then press Escape. Your character looks as before.
3. Open it again, change something and save. The look is stored where your server keeps looks.
4. `/charcreator 12` opens the creator for the player with the server id 12.
5. Make a new character to see the creator open on its own, see [Replacing your creator](./replacing-your-creator.md).

## What each framework gets

| | Qbox | QBCore | ESX | Standalone |
|---|------|--------|-----|------------|
| Where the look is stored | illenium-appearance (`playerskins`) | qb-clothing (`playerskins`), or illenium-appearance when it runs | esx_skin (`users.skin`), or illenium-appearance when it runs | The script's own storage |
| Who puts the look on at join | illenium-appearance | qb-clothing | esx_skin and skinchanger | The script |
| The data page | Off: qbx_core asks for name, date of birth and gender. On with one character per player | Off: qb-multicharacter asks for name, date of birth and gender. On with one character per player | Off with esx_identity, on without it | On |
| A new character opens the creator | When qbx_core says the character is new, and when a character joins without any look | When qb-multicharacter (or qb-apartments in the first apartment) says the character is new, and when a character joins without any look | When esx_skin (or esx_multicharacter) asks for its creator. Without esx_identity: when a character joins without a skin | When a character loads without a look |

Every row can be changed: see [Configuration](./configuration.md).

### What an ESX skin cannot hold

An ESX skin stores whole numbers and has no tattoos and no hair fade. With esx_skin the creator therefore:

- moves its sliders in tenths, so what you see is what is stored,
- offers the colours of lipstick, blush and makeup from the hair palette, because skinchanger puts them on from that palette,
- keeps tattoos and the hair fade in its own storage and puts them back on whenever skinchanger has dressed the player.

### What a qb-clothing skin cannot hold

A qb-clothing skin also stores whole numbers. It has no tattoos, no hair fade, no strength for an overlay, no second hair tone and no place for five overlays (blemishes, complexion, sun damage, chest hair, body blemishes). Its loader also skips freckles of style 0. With qb-clothing the creator therefore:

- moves its sliders in tenths and offers the makeup colours from the hair palette, as with esx_skin,
- keeps what qb-clothing cannot hold in its own storage and puts it back on whenever qb-clothing has dressed the player.

Some parts are lost in qb-clothing's format: it has no third parent, and a prop with the number 0 is not stored. qb-multicharacter's preview shows only the part of the look qb-clothing holds.

## Pages

- [Replacing your creator](./replacing-your-creator.md): what to turn off on Qbox, QBCore, ESX and standalone, and how to open the creator from your own script.
- [Configuration](./configuration.md): storage, new characters, the data page, the pages, the starting outfit, the scene and the camera.
- [Customization](./customization.md): languages, hooks, exports, tattoos and the page itself.
