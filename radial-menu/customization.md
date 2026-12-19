---
order: 4
---

# Customization

Change the texts, add a language, use your own icons, hook your own code into Radial Menu and change the menu itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting and the list of items. |
| `locales/*.lua` | The texts, one file per language. |
| `client/open.lua` | Client hooks. |
| `client/actions.lua` | The actions the items name: vehicle, clothing, treatments. |
| `images/` | Your own icons. |
| `html/`, `web/` | The menu and its source. |

The script has no server part: the menu offers actions, and each action is checked by the script it belongs to.

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales['en']` to `Locales['fr']` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The `label` of an item can name a text of these files. That is how the items that ship with the script are translated:

```lua
-- locales/en.lua
item_engine = 'Engine on / off',

-- config.lua
{ id = 'engine', label = 'item_engine', icon = 'power-off', vehicle = 'driver', action = 'engine' },
```

A label that names no text is shown as it is.

## Your own icons

Every free, solid [Font Awesome](https://fontawesome.com/search?ic=free&s=solid) icon works by its name: `icon = 'car'`. A free brand icon works with `fab` in front: `icon = 'fab fa-discord'`. A Pro icon or a misspelt name does not load: the piece shows its label instead.

For a picture of your own:

1. Put it into the `images` folder, for example `images/garage.png`. Square, at least 80 x 80 pixels, PNG or SVG with a transparent background. It is shown at 40 x 40 pixels.
2. Name it in the item: `icon = 'images/garage.png'`.
3. Restart the resource.

White pictures fit best: an icon is white on the dark ring and on the lit piece. An address that starts with `https://` works too. A picture that does not load shows the label instead.

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen()` | Before the menu opens, a few times a second while it is open and when an item is chosen. Return `false` to keep it closed or to close it. The default refuses downed and handcuffed players, and stays shut while a progress bar of ox_lib or di_interact runs. An error in it closes the menu. |
| `OpenClient.HasKeys(vehicle)` | Before the menu starts an engine. Return `false` to refuse. The default asks qbx_vehiclekeys when it runs. |
| `OpenClient.CanLock(vehicle)` | Whether **Lock / unlock** shows and works for this vehicle. The default asks qbx_vehiclekeys when it runs; without a key script, only the vehicle the player sits in or drove last. |
| `OpenClient.SetLocked(vehicle, locked)` | Locks (`true`) or unlocks (`false`) the vehicle. The default goes through qbx_vehiclekeys when it runs, otherwise it sets the game's own lock. Call your key script's export or event here. |
| `OpenClient.TargetLabel(kind, id, entity)` | Returns what the centre calls a target: alone while nothing is in focus, and as the second line of an item on that target. `kind` is `'player'` (`id` is the server id, `entity` the ped) or `'vehicle'` (`entity` is the vehicle). Return `nil` for no text. |
| `OpenClient.OnSelect(item, ctx)` | Before an item does its work. Return `false` to stop it. An error in it stops the item as well. |
| `OpenClient.OnOpen()` | The menu appeared, for example to hide your HUD. |
| `OpenClient.OnClose()` | The menu went away. |

An error in a hook or in a function of an item is printed to the F8 console once, not every time it runs.

The default `CanOpen` reads the state bags `isDead`, `dead`, `isCuffed`, `isHandcuffed` and `handcuffed`, then the metadata (`isdead`, `inlaststand`, `ishandcuffed`) on Qbox or the dead flag on ESX. Add a line for a script that uses something else:

```lua
function OpenClient.CanOpen()
    if exports.my_ambulance:IsDown() then return false end
    -- ... the checks that ship with the script
    return true
end
```

The same for your key script:

```lua
function OpenClient.HasKeys(vehicle)
    return exports.my_keys:HasKey(GetVehicleNumberPlateText(vehicle))
end

function OpenClient.CanLock(vehicle)
    return OpenClient.HasKeys(vehicle)
end

function OpenClient.SetLocked(vehicle, locked)
    TriggerServerEvent('my_keys:server:setLocked', NetworkGetNetworkIdFromEntity(vehicle), locked)
end
```

> [!NOTE]
> The default `TargetLabel` names a player by their server id only. The name a player sets in FiveM can be anyone's, so do not show it as if it were the character's name.

## Your own actions

`OpenClient.Actions` in `client/actions.lua` holds the functions the items name with `action = '...'`. The script ships with these:

| Action | Values after `ctx` | What it does |
|--------|--------------------|--------------|
| `engine` | none | Starts or stops the engine, as the driver. |
| `door` | the door: `0` front left, `1` front right, `2` rear left, `3` rear right, `4` hood, `5` trunk | Opens or shuts it, as the driver. |
| `window` | the window: `0` front left, `1` front right, `2` rear left, `3` rear right | Rolls it down or up, as the driver. |
| `seat` | the seat: `-1` driver, `0` front passenger, `1` rear left, `2` rear right | Moves the player there. |
| `extra` | the extra, `1` to `14` | Turns it on or off, as the driver. |
| `clothing` | the piece: `'hat'`, `'glasses'`, `'ear'`, `'watch'`, `'bracelet'`, `'mask'`, `'neck'`, `'bag'`, `'vest'`, `'top'`, `'pants'`, `'shoes'` | Takes it off, or puts back on what the menu took off. |
| `dress` | none | Puts back on everything the menu took off. |
| `revive` | the server event, the item it needs | CPR on the player in view, then the server event with their server id. |
| `heal` | the server event, the kind, the item it needs | A medic's kneel next to the player in view, then the server event with their server id and the kind. |

`revive` and `heal` fit a medic script whose actions are server events, like esx_ambulancejob. For your own:

```lua
{ id = 'revive', label = 'item_revive', icon = 'heart-pulse', target = 'player', jobs = { 'ambulance' },
  onDuty = true, action = 'revive', args = { 'my_ems:server:revive', 'medikit' } },
```

Add your own actions to the same file:

```lua
function OpenClient.Actions.hazards(ctx)
    if not ctx.vehicle then return end
    local on = not Entity(ctx.vehicle).state.hazards
    Entity(ctx.vehicle).state:set('hazards', on, true)
    SetVehicleIndicatorLights(ctx.vehicle, 0, on)
    SetVehicleIndicatorLights(ctx.vehicle, 1, on)
end
```

```lua
-- config.lua
{ id = 'hazards', label = 'Hazard lights', icon = 'triangle-exclamation', vehicle = 'driver', action = 'hazards' },
```

An action gets the [context](./menu-items.md#the-context) first, then the values of the item's `args`:

```lua
-- { id = 'door0', label = 'item_door_front_left', action = 'door', args = { 0 } }
function OpenClient.Actions.door(ctx, door) ... end
```

## Exports

All exports are client exports.

| Export | Meaning |
|--------|---------|
| `exports.di_radialmenu:AddItem(item)` | Adds an item or a list of items. Returns `true` when one was added. See [Items from other scripts](./menu-items.md#items-from-other-scripts). |
| `exports.di_radialmenu:RemoveItem(id)` | Removes an item the calling resource added, by its `id`. Returns `true` when it was there. |
| `exports.di_radialmenu:Open()` | Opens the menu as the key does, for a click. Returns `false` when it stays closed. |
| `exports.di_radialmenu:Close()` | Closes the menu. |
| `exports.di_radialmenu:IsOpen()` | `true` while the menu is on screen. |
| `exports.di_radialmenu:SetDisabled(state)` | `true` closes the menu and keeps it closed, for example during a cutscene or a minigame. `false` allows it again. Every resource has its own switch: the menu is back when each resource that turned it off allowed it again, or stopped. |
| `exports.di_radialmenu:IsDisabled()` | `true` while a resource keeps the menu closed. |

## The menu itself

The menu is a small web page in `html/`. Its source is in `web/` (Vue 3, Tailwind CSS, Vite):

```bash
cd web
pnpm install
pnpm dev      # shows a sample menu in the browser
pnpm build    # writes the result to ../html
```

In the browser, the address tries the settings: `?count=8&active=2&level=0&lang=de&scale=1.2&accent=%23aa3344&dim=0&title=ID%2012`.
