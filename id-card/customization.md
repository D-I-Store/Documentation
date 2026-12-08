---
order: 3
---

# Customization

Change the texts, add a language, use your own seal, hook your own code into ID Card and change the card itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the card. |
| `server/open.lua` | Server hooks: an extra rule before a card is shown, the licenses, what the card prints, a callback per shown card, the dead check. |
| `client/open.lua` | Client hooks: an extra rule before the player asks for the card, your own photo, show and hide callbacks. |
| `images/` | Your own seal. |
| `html/`, `web/` | The card and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The card gets its texts from the same file. To name your own state on the card, change `government` and `title`:

```lua
government = 'State of San Andreas',
title = 'Identity card',
```

## Your own seal

1. Put a square picture into the `images` folder, for example `images/my_seal.png`. PNG with a transparent background works best, at least 166 x 166 pixels.
2. Set `Config.Look.seal = 'images/my_seal.png'`.
3. Restart the resource.

`Config.Look.seal = false` shows no seal. An address that starts with `https://` works too.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanShow(src, mode)` | Before a card is shown, after every built-in check. `mode` is `'show'` or `'view'`. Return `false` and a message to refuse. |
| `Open.GetLicenses(src)` | Returns the licenses the player holds as `{ name = true }`. Qbox and QBCore: the `licences` metadata. ESX: esx_license (or the `user_licenses` table). Change it for your own license system. |
| `Open.BuildCard(src, card, player)` | The card is ready and about to be shown. Change or add what it prints. `player` is di_core's player. |
| `Open.OnShow(src, viewers, card, mode)` | After a card was shown, for your logs. `viewers` holds the server ids of the other players who see it. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No card is shown then. Add your death script's check here if it uses its own. |

### The card table

`Open.BuildCard` gets the card as a table. Change a line, or set it to `nil` or `false` to hide it:

| Field | Content |
|-------|---------|
| `card.firstName`, `card.lastName` | Texts. |
| `card.nationality`, `card.birthdate`, `card.job` | Texts. |
| `card.gender` | `'male'`, `'female'` or any other text. |
| `card.extra` | The line in the top right: `{ key = 'id', value = '...' }`, or a line of your own with `{ label = '...', value = '...' }`. |
| `card.licenses` | The squares: `{ { icon = 'car', held = true }, ... }`. |

Example: a visa level from the player's metadata in the top right line.

```lua
function Open.BuildCard(src, card, player)
    card.extra = { label = 'Visa level', value = tostring(player.metadata.visa or 1) }
end
```

Example: no cards while handcuffed.

```lua
function Open.CanShow(src, mode)
    if Player(src).state.isCuffed then
        return false, 'Your hands are tied.'
    end
    return true
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanShow(mode)` | Before the player asks for their card. Return `false` to block it. |
| `OpenClient.GetPhoto(holder)` | Return the address of a picture (`https://...` or a `data:` URL) to use it as the photo instead of the game's portrait. `holder` is the server id of the card's owner. Return `nil` for the default. |
| `OpenClient.OnShow(card)`, `OpenClient.OnHide()` | A card appeared on this player's screen or went away, for example to hide your HUD meanwhile. |

## Exports

```lua
-- Client: like the commands, for a radial menu or a target option.
exports.di_idcard:ShowCard()
exports.di_idcard:ViewCard()
exports.di_idcard:HideCard()
exports.di_idcard:IsCardVisible()

-- Server: show the card of a player to the people next to them.
exports.di_idcard:ShowCard(source)

-- Server: show it to exactly these players, for example the officer who asked for it.
exports.di_idcard:ShowCard(source, { officerId })

-- Server: the player looks at their own card.
exports.di_idcard:ViewCard(source)

-- Server: what the card of a player prints, for a police tablet or your own menu.
local card = exports.di_idcard:GetCard(source)
```

The server exports `ShowCard` and `ViewCard` return `true` when the card was shown, or `false` and the reason. They skip the cooldown and `Config.Show.perViewer`. The dead check, the required item and `Open.CanShow` still apply. With a list of viewers, the script does not measure the distance: your script decides who sees the card.

## The card

The card is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The colour, the seal, the position and the size come from `config.lua`, so most changes need no rebuild.

To change the card itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the card in a normal browser with sample data. The fonts are Barlow and Allura (both SIL Open Font License), bundled with the card.
