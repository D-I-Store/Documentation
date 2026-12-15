---
order: 4
---

# Customization

Change the texts, add a language, hook your own code into Character Creator, open it from your own scripts and change the page itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and in the creator, and the names of hair styles, beards, eyebrows and eye colours. |
| `server/open.lua` | Server hooks: an extra rule before the creator opens, the dead check, where a look and the data page are stored, what follows a finished character. |
| `client/open.lua` | Client hooks: open and close callbacks, handing a look to your appearance script, the model change. |
| `data/decorations.json` | The hair fades and tattoos the creator offers. |
| `html/`, `web/` | The page and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The creator gets its texts from the same file. At the end of the file are the lists of names (`names_hair_male`, `names_beards`, `names_eye_colors` and so on). They follow the game's order, so keep the number of entries. A hair style past the end of the lists, for example from a hair pack, is shown as "Style 80" (`style_n`).

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanOpen(src, mode)` | Before the creator opens, after every built-in check. `mode` is `'new'` or `'edit'`. Return `false` and a message to refuse. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No creator for an existing character then. Add your death script's check here if it uses its own. |
| `Open.LoadLook(src, system)` | Reads the stored look of the player's character. Returns three values: the look in the creator's format, the record as it is stored, and whether the character has a look at all. The third is `true` also for a look the creator cannot edit (a ped model): such a character never gets the creator of a new character on its own. `system` is `'illenium'`, `'esx_skin'` or `'own'`. |
| `Open.SaveLook(src, look, system, previous)` | Stores a finished look that has passed every check. `previous` is the record `Open.LoadLook` returned. Returns `true` and the record as it is stored now, or `false` and a reason for the console. |
| `Open.SaveIdentity(src, identity)` | Stores the data page: `{ firstName, lastName, birthdate = 'YYYY-MM-DD', gender = 'male' or 'female' }`. Without the data page only `gender` is set, and only when the player changed it. Return `false` and a reason to stop the save. |
| `Open.LoadIdentity(src)` | What the standalone storage holds for the player, for `exports.di_charcreator:GetIdentity`. |
| `Open.OnSaved(src, look, mode, identity)` | A look was saved. With `mode == 'new'` the character is finished: the place for a spawn, starter items or a tutorial. |
| `Open.OnClosed(src, mode, saved)` | The creator closed. `saved` is `false` when the player left without saving (Escape, a disconnect, a character switch). |

An error in a hook is printed to the server console and never leaves a player stuck in the creator.

Example: no creator while handcuffed.

```lua
function Open.CanOpen(src, mode)
    if Player(src).state.isCuffed then
        return false, 'Not while you are cuffed.'
    end
    return true
end
```

Example: starter items and a tutorial for a new character.

```lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'new' then
        DI.AddItem(src, 'phone', 1)
        TriggerClientEvent('my_tutorial:start', src)
    end
end
```

To store looks in a system of your own, set `Config.Appearance = 'own'` and change `Open.LoadLook` and `Open.SaveLook`: read and write the look where you want it. The `'own'` branch of each function is two lines.

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.OnOpen(mode)` | The creator opened on this player's screen. By default the minimap goes away (`Config.Scene.hideRadar`). Hide your HUD here. |
| `OpenClient.OnClose(mode, saved)` | The creator closed. |
| `OpenClient.Sync(system, stored, look)` | Hands a stored look to your appearance script, after a save and after the player left without saving. By default illenium-appearance and skinchanger put the record on themselves. |
| `OpenClient.OnModelChanged(ped)` | A gender switch gave the player another model. Tell your inventory here if it needs to know about the new ped. |
| `OpenClient.OnSaved(mode, look)` | A look was saved and is on the player. Starter items belong into the server hook. |

## Exports

```lua
-- Server: open the creator for a character that has a look (a plastic surgeon, a menu).
-- Save stores the changes, Escape puts everything back.
-- Returns true, or false and the reason: 'no_look' for a character without a look the
-- creator can edit (none at all, or a ped model). Use OpenNew for that one.
exports.di_charcreator:Open(source)

-- Server: the same with your own choices. Every option is optional,
-- the defaults are in Config.Edit.
exports.di_charcreator:Open(source, { lockGender = false, tattoos = true, cancel = true })

-- Server: the creator of a new character. It starts from nothing, also for a character
-- that has a look. Options: lockGender, tattoos, cancel, identity (the data page).
exports.di_charcreator:OpenNew(source, { identity = false })

-- Server: close the creator of a player without saving and put their look back.
exports.di_charcreator:Close(source)

-- Server: whether the player is in the creator.
exports.di_charcreator:IsOpen(source)

-- Server: the stored look of the player's character in the creator's format, or nil.
local look = exports.di_charcreator:GetLook(source)

-- Server: store a changed look, e.g. from a clothing shop or a tattoo parlor. It passes the
-- same checks as a look from the creator; the gender stays. Returns true, the stored record
-- and the storage in use ('illenium', 'esx_skin' or 'own'), or false and a reason.
local ok, stored, system = exports.di_charcreator:SaveLook(source, look)

-- Server: what the data page stored on a server without a framework, or nil.
local identity = exports.di_charcreator:GetIdentity(source)

-- Client: whether the creator is on this player's screen.
exports.di_charcreator:IsOpen()

-- Client: ask for the creator of a new character. The function is optional.
exports.di_charcreator:NewCharacter(function(saved) end)

-- Client: put back what the script puts on itself (the whole look with Config.Appearance
-- 'own', tattoos and the hair fade next to an ESX skin), for example after another script
-- cleared the player's tattoos.
exports.di_charcreator:ApplyLook()
```

`Open` and `OpenNew` return `true`, or `false` and the reason: `'already_open'`, `'not_loaded'`, `'dead'`, `'cannot_now'`, `'internal'` or the message of your `Open.CanOpen`. `Open.CanOpen` and the dead check apply to the exports and to the staff command too.

The client event `di_charcreator:client:newCharacter` does the same as the export `NewCharacter`, see [Replacing your creator](./replacing-your-creator.md#another-creator-or-your-own-script).

Example: a plastic surgeon that charges for the visit. The money is taken when the look was saved.

```lua
-- Your script, server side: the player used the surgeon.
exports.di_charcreator:Open(source, { tattoos = false })
```

```lua
-- server/open.lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'edit' then
        -- take the price with your framework's money functions
    end
end
```

## The look

`Open.SaveLook`, `Open.OnSaved`, `GetLook` and `SaveLook` use the creator's own format. `shared/formats.lua` converts it to and from the other formats.

| Field | Content |
|-------|---------|
| `gender` | `0` male, `1` female. |
| `parents` | `{ father, mother, faceSimilarity, skinSimilarity }`. The parents are numbers from 0 to 45, the similarities from 0 to 1. |
| `eyeColor` | 0 to 31. |
| `faceFeatures` | 20 numbers from -1 to 1, in the game's order. |
| `overlays` | `{ id = {...}, opacity = {...}, color = {...} }`, 12 entries each, in the game's order (blemishes, beard, eyebrows, ageing, makeup, blush, complexion, sun damage, lipstick, freckles, chest hair, body blemishes). `id` -1 is none. |
| `hair` | `{ style, color, highlight, fade }`. `fade` is `{ collection, overlay }` or missing. |
| `tattoos` | A list of `{ collection, overlay, zone }`. `zone` is `head`, `torso`, `leftArm`, `rightArm`, `leftLeg` or `rightLeg`. |
| `clothing` | `{ components = {...}, props = {...} }`, each a list of `{ slot, id, texture }`. `id` is the piece's number as the game counts it. The creator has no clothing page and does not change it: it is what the stored look held, or the starting outfit of a new character. |

## Fades and tattoos

`data/decorations.json` lists every hair fade and tattoo the creator offers. The server takes a fade or a tattoo from a client only when it is on this list, so the file is also the place to add or remove some.

```json
{
  "collections": ["mpbeach_overlays", "mpbiker_overlays"],
  "fades": {
    "male": [[0, "FM_Hair_Fuzz"]],
    "female": [[0, "FM_Hair_Fuzz"]]
  },
  "tattoos": {
    "male": { "head": [[1, "MP_MP_Biker_Tat_009_M"]], "torso": [], "leftArm": [], "rightArm": [], "leftLeg": [], "rightLeg": [] },
    "female": { "head": [], "torso": [], "leftArm": [], "rightArm": [], "leftLeg": [], "rightLeg": [] }
  }
}
```

Each entry is `[collection, name]`: the place of the collection in `collections`, counted from 0, and the name of the overlay in the game files. To add the tattoos of an addon pack, put its collection at the end of `collections` and its tattoos under the body parts. Names may contain letters, digits and `_`. Restart the resource after a change.

A character keeps a tattoo that was removed from the list until it is taken off in the creator.

## The page

The page is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The accent colour, the pages and the texts come from `config.lua` and `locales/`, so most changes need no rebuild.

To change the page itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the page in a normal browser with sample data and the texts of your locale files. Add `?page=hair` to the address to open a page (`identity`, `heritage`, `hair`, `nose`, `lips`, `face`, `skin`, `tattoos`), `&lang=de` for a language and `&mode=edit` for the creator of an existing character.

The font is Barlow (SIL Open Font License), the icons are Font Awesome Free. Both are bundled with the page.
