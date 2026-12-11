---
order: 2
---

# Replacing your creator

Your framework opens a creator of its own when a character is new. This page says what to turn off so that Character Creator opens in its place. Existing characters need nothing: for them the creator opens through the [staff command](./configuration.md#existing-characters-and-the-staff-command) or an [export](./customization.md#exports).

## How a new character gets the creator

The creator of a new character opens in one of three ways:

| Way | Who uses it |
|-----|-------------|
| A client event from `Config.NewCharacter.events` fires | Qbox and QBCore: `qb-clothes:client:CreateFirstCharacter` is on the list already. |
| The client event `di_charcreator:client:newCharacter` is triggered, or `exports.di_charcreator:NewCharacter()` is called | ESX after the edits below, and your own scripts. |
| A character loads without any stored look (`Config.NewCharacter.openOnLoad`) | Qbox, QBCore, ESX without esx_identity, and standalone. It also catches the player who lost the connection in their first creator. |

The server opens the creator of a new character only when that character has no stored look. A character that has a look is left alone, whoever asks. That includes a look the creator cannot edit, such as a ped model picked in illenium-appearance.

While the creator of a new character is open, the player stands in a routing bucket of their own (`Config.NewCharacter.privateBucket`), cannot leave with Escape (`Config.NewCharacter.cancel`) and wears the [starting outfit](./configuration.md#the-starting-outfit).

## Qbox

On Qbox the looks belong to illenium-appearance, and illenium-appearance also opens its creator when qbx_core says a character is new. Take that one handler out:

1. Open `illenium-appearance/client/framework/qb/main.lua`.
2. Find this block and delete it, or put `--` in front of each of its lines:

```lua
RegisterNetEvent("qb-clothes:client:CreateFirstCharacter", function()
    QBCore.Functions.GetPlayerData(function(pd)
        PlayerData = pd
        setClientParams()
        InitializeCharacter(Framework.GetGender(true))
    end)
end)
```

3. Restart your server.

Nothing else changes. illenium-appearance keeps its clothing shops, barbers and tattoo shops, and it still puts the look on when a character joins. Character Creator writes the look into the `playerskins` table in illenium-appearance's format.

qbx_core says only once that a character is new. A player who leaves the server in the middle of their first creator therefore gets it again when they join: the creator also opens for a character that loads without any look (`Config.NewCharacter.openOnLoad`).

A look made in illenium-appearance can hold what the creator's pages do not offer: a skin tone from other parents than the face, a third parent, the variant of a haircut, a tattoo put on darker. The creator shows these and keeps them, as long as the player does not change the part they belong to.

qbx_core asks for the name, the date of birth and the gender when the character is made, so the data page stays off. The creator starts on the gender qbx_core stored. When the player picks the other one in the creator, the character's gender is updated with the save. Set `Config.NewCharacter.lockGender = true` to keep the gender of the character.

> [!NOTE]
> If you leave the handler in, both creators open at the same time.

## QBCore

On QBCore the looks belong to qb-clothing, and qb-clothing opens its creator when a character is new. Without qb-apartments, qb-multicharacter asks for it with the client event `qb-clothes:client:CreateFirstCharacter`. With qb-apartments, qb-spawn puts the new character into the first apartment, and qb-interior fires the same event in there. Take qb-clothing's handler out:

1. Open `qb-clothing/client.lua`.
2. Find this handler (around line 1016) and delete the whole block up to its closing `end)`, or put `--` in front of each of its lines:

```lua
RegisterNetEvent('qb-clothes:client:CreateFirstCharacter', function()
    QBCore.Functions.GetPlayerData(function(pData)
        ...
    end)
end)
```

3. Restart your server.

Nothing else changes. qb-clothing keeps its clothing shops, barbers and outfits, and it still puts the look on when a character joins. Character Creator writes the look into the `playerskins` table in qb-clothing's format. What a qb-clothing skin cannot hold (tattoos, the hair fade, the strength of an overlay, the second hair tone, five overlays, freckles of style 0) is kept in the script's own storage and put back on after qb-clothing, see [What a qb-clothing skin cannot hold](./README.md#what-a-qb-clothing-skin-cannot-hold).

The creator opens where the new character spawned, and the player stays there when it closes. With qb-apartments that is inside the apartment. If the camera clips into a wall there, set `Config.Scene.location.new` to a fixed place, see [The scene and the camera](./configuration.md#the-scene-and-the-camera).

qb-multicharacter says only once that a character is new. As on Qbox, the creator also opens for a character that loads without any look (`Config.NewCharacter.openOnLoad`).

qb-multicharacter asks for the name, the date of birth and the gender when the character is made, so the data page stays off. The creator starts on that gender. When the player picks the other one in the creator, `charinfo.gender` of the character is updated at once, so qb-clothing loads the right model. Set `Config.NewCharacter.lockGender = true` to keep the gender of the character.

> [!NOTE]
> If you leave the handler in, both creators open at the same time.

### QBCore with illenium-appearance

When illenium-appearance runs on QBCore, it is the storage (`Config.Appearance = 'auto'` picks it before qb-clothing). Take out the same handler as on Qbox, in `illenium-appearance/client/framework/qb/main.lua`, see [Qbox](#qbox). If qb-clothing still runs next to it, take its handler out as well.

## ESX with esx_skin

On ESX the looks belong to esx_skin, and esx_skin opens its menu for a character without a skin. Two small edits replace it.

### esx_skin

1. Open `esx_skin/client/main.lua` and find the handler of `esx_skin:playerRegistered`.
2. Replace these two lines:

```lua
exports['skinchanger']:LoadSkin({ sex = 0 })
Menu:Saveable(nil, nil, nil, true)
```

with this one:

```lua
TriggerEvent('di_charcreator:client:newCharacter')
```

### esx_multicharacter

Only if you use esx_multicharacter:

1. Open `esx_multicharacter/client/modules/multicharacter.lua` and find `Multicharacter:LoadSkinCreator`.
2. Replace this block:

```lua
TriggerEvent("esx_skin:openSaveableMenu", function()
    Multicharacter.finishedCreation = true
end, function()
    Multicharacter.finishedCreation = true
end)
```

with this one:

```lua
TriggerEvent('di_charcreator:client:newCharacter', function()
    Multicharacter.finishedCreation = true
end)
```

The function you pass is called when the creator has closed, so esx_multicharacter spawns the character with the new look.

### What ESX stores

The look is saved through esx_skin's own export, so esx_skin checks it and keeps its cache in step. esx_skin's clothing shops and every script that reads `users.skin` keep working. Tattoos and the hair fade are not part of an ESX skin: Character Creator keeps them in its own storage and puts them back on after skinchanger has dressed the player.

esx_identity asks for the name, the date of birth and the sex before the look, so the data page stays off. Without esx_identity the data page is shown and writes `firstname`, `lastname`, `dateofbirth` and `sex` the way esx_identity does. Nothing announces a new character then, so the creator opens when a character loads without a skin (`Config.NewCharacter.openOnLoad`), and the edit of esx_skin above is not needed.

ESX keeps the first and the last name in columns of 16 letters. On ESX a name of the data page is therefore never longer than that (`Config.Identity.name.esxMax`).

## ESX with illenium-appearance

When illenium-appearance runs on ESX, it answers esx_skin's events. Both edits are in `illenium-appearance/client/framework/esx/compatibility.lua`:

1. In the handler of `esx_skin:playerRegistered`, replace

```lua
InitializeCharacter(Framework.GetGender(true))
```

with

```lua
TriggerEvent('di_charcreator:client:newCharacter')
```

2. In the handler of `esx_skin:openSaveableMenu`, replace

```lua
InitializeCharacter(Framework.GetGender(true), onSubmit, onCancel)
```

with

```lua
TriggerEvent('di_charcreator:client:newCharacter', onSubmit)
```

The look is then written to `users.skin` in illenium-appearance's format.

## One character per player

Instead of a selection screen, every player can have one character that loads by itself on join ([`Config.Characters`](./configuration.md#one-character-per-player)). With `enabled = 'auto'` it turns on as soon as your framework's own selection is off:

| Framework | Turn off | Also |
|-----------|----------|------|
| Qbox | In qbx_core's `config/client.lua` set `characters.useExternalCharacters = true`. | Take illenium-appearance's handler out as described under [Qbox](#qbox). With `characters.startingApartment = true` qbx_properties puts a new character into the hotel after the creator and then asks for a creator again: without that handler only Character Creator answers, and it leaves a finished character alone. |
| QBCore | Remove `ensure qb-multicharacter` from your `server.cfg`, or move the folder out of `resources`. | Take qb-clothing's handler out as described under [QBCore](#qbcore). qb-spawn and qb-apartments open only through qb-multicharacter and stay quiet. |
| ESX | Stop esx_multicharacter and esx_identity: remove their `ensure` lines, or move them into a folder your `server.cfg` does not start, such as `[disabled]`. | Keep the esx_multicharacter folder in `resources`. es_extended then keeps the `char1:license` ids, so existing characters stay where they are. |

The data page then comes before the creator on every framework: first name, last name, origin and date of birth. The gender is picked in the creator. Existing characters load as they are and never see the data page.

## Standalone

Nothing to turn off. `Config.Appearance = 'auto'` finds no appearance script, so the script stores the looks itself, and `Config.NewCharacter.openOnLoad = 'auto'` opens the creator when a character loads without a look. The data page comes first. The script puts the stored look on the player on every join and after every respawn.

## Another creator or your own script

Any creator can be replaced the same way: find the place where it opens for a new character and trigger the event there.

```lua
-- Client: ask for the creator of a new character.
TriggerEvent('di_charcreator:client:newCharacter')

-- Client: the same, and go on when the creator has closed.
exports.di_charcreator:NewCharacter(function(saved)
    -- saved is true when a look was stored, false when the server did not open the
    -- creator (the character has a look already) or the player left without saving
end)
```

If your framework fires a client event of its own for a new character, you can also add its name to `Config.NewCharacter.events` and change no code at all. A function passed as the event's first argument is called when the creator has closed.

To open the creator of a new character from the server, also for a character that has a look:

```lua
exports.di_charcreator:OpenNew(source)
```

## After the character is finished

`Open.OnSaved` in `server/open.lua` runs when a look was saved. It is the place for what follows a new character: a spawn, starter items, a tutorial.

```lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'new' then
        DI.AddItem(src, 'phone', 1)
        TriggerClientEvent('my_tutorial:start', src)
    end
end
```

See [Customization](./customization.md#server-hooks) for every hook.

## Check it

1. Make a new character. Only Character Creator opens, on the starting outfit.
2. Build a look and press **Create Character**.
3. Leave the server and join again with that character. It looks as you built it, and the creator does not open again.
4. Visit a clothing shop or a barber of your appearance script. It shows the look the creator saved.
