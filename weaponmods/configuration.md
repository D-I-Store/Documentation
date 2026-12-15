---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_weaponmods`).

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |
| `Config.Debug` | `false` | Prints what the script does to the server console. Leave it off on a live server. |
| `Config.Command.enabled` | `true` | A command that opens the editor wherever the player stands, with the weapon in hand. `Config.Access` still decides who may use it. |
| `Config.Command.name` | `'weaponmods'` | The name of the command. |
| `Config.ApplyOnDraw` | `true` | The weapon wears its parts wherever the player draws it: the script puts them on every time the weapon comes into the player's hand. `false`: only the editor and the exports put parts on. |
| `Config.Security.cooldown` | `750` | Milliseconds between two changes of one player. |

## Access

Who may use the editor at all, at every location and with the command. `nil` everywhere: everyone.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Access.jobs` | `nil` | A job filter: `'police'`, `{ 'police', 'ambulance' }` or `{ police = 2 }` (name = lowest grade). |
| `Config.Access.gangs` | `nil` | A gang filter in the same forms (Qbox). With jobs and gangs, either one will do. |
| `Config.Access.ace` | `nil` | An ace permission, for example `'weaponmods.use'`. With jobs or gangs, the ace is needed too. |

```lua
Config.Access = {
    jobs = { 'ammunation' },
    gangs = nil,
    ace = nil,
}
```

## Locations

The places where the editor opens, for example a gunsmith or a workbench. There are none by default, and the command opens the editor. Stand at the place in the game and take the coordinates of your character there.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Interaction` | `'auto'` | `'auto'`: as [`Config.Interaction` of di_core](../di_core/configuration.md#interaction) says. By default the key prompt while di_interact is installed, else the target of di_core (ox_target) when one runs. `'target'`: the target only (the key prompt when no target runs). `'key'`: always the key prompt. |
| `Config.Key` | `{ control = 38, label = 'E' }` | The key of the prompt and the letter shown in it. |
| `Config.TargetIcon` | `'fa-solid fa-gun'` | The icon of the target option (Font Awesome). |
| `Config.Distance.interact` | `2.0` | How close the key prompt and the target appear, in metres. |
| `Config.Distance.use` | `5.0` | How far from the location the editor stays open. The server checks it on every change. |
| `Config.Distance.spawn` | `60.0` | The ped or prop of a location is placed while the player is this close. |

Each entry of `Config.Locations`:

| Field | What it does |
| --- | --- |
| `id` | A name of its own (letters, digits, `_` and `-`). |
| `label` | The name in the prompt and on the blip. |
| `coords` | `vec4(x, y, z, heading)` of the place. |
| `ped` | `{ model = 's_m_y_ammucity_01' }`: a person who stands there (only while a player is near, frozen and unharmed). `false`: none. |
| `prop` | `{ model = 'gr_prop_gr_bench_04b' }`: an object instead of a person. `false`: none. |
| `blip` | `{ sprite = 110, color = 1, scale = 0.7, label = nil }`: a map marker (`label` `nil`: the location's label). `false`: none. |
| `jobs`, `gangs`, `ace` | Optional, the same filters as `Config.Access`, for this place only. Players who do not pass them do not see the place. |

```lua
Config.Locations = {
    {
        id = 'pillbox',
        label = 'Gunsmith',
        coords = vec4(16.05, -1112.13, 29.80, 340.0),
        ped = { model = 's_m_y_ammucity_01' },
        prop = false,
        blip = { sprite = 110, color = 1, scale = 0.7 },
    },
}
```

To open the editor only at locations, set `Config.Command.enabled = false`.

## Prices

What a change costs. Only what a player adds pays: taking a part off is free, and so is a part the weapon already wears. With every price at `0` the editor is free.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Prices.account` | `'bank'` | The account of di_core the money comes from: `'cash'`, `'bank'` or `'black'`. |
| `Config.Prices.currency` | `'$'` | The symbol in the messages (`'$'`, `'€'`, ...; `''` for none). |
| `Config.Prices.attachment` | `500` | Each attachment put on: a suppressor, a scope, a special round and so on. |
| `Config.Prices.variant` | `2500` | A variant of the game: a camo or a luxury finish. |
| `Config.Prices.skin` | `5000` | A skin of `Config.Skins`. |
| `Config.Prices.tint` | `250` | A new tint. Going back to the first tint is free. |
| `Config.Prices.components` | `{}` | Prices of single parts by their game name, instead of the ones above. |

```lua
Config.Prices.components = {
    COMPONENT_AT_AR_SUPP = 2500,
    COMPONENT_AT_SCOPE_LARGE = 4000,
}
```

Prices by job, discounts or a price of your own: `Open.Price` (see [Customization](./customization.md#server-hooks)).

## Pictures

| Option | Default | What it does |
| --- | --- | --- |
| `Config.ImagePath` | `'auto'` | Where the editor finds the pictures of the parts. `'auto'`: the pictures of your inventory, as di_core finds them (di_inventory, ox_inventory, qs-inventory). Or a path of your own with `%s` for the picture's name, for example `'nui://my_inventory/html/images/%s.png'`. |
| `Config.Images` | the attachment items of the common inventories | The picture of each kind of part: an item name of your inventory, or `false` for none. A part without a picture shows the icon of its slot. |

The kinds in `Config.Images`: `suppressor`, `compensator`, `muzzle_flat`, `muzzle_tactical`, `muzzle_fat`, `muzzle_precision`, `muzzle_heavy`, `muzzle_slanted`, `muzzle_split`, `muzzle_squared`, `muzzle_bell`, `barrel`, `flashlight`, `grip`, `scope`, `scope_small`, `scope_medium`, `scope_large`, `scope_advanced`, `scope_holo`, `scope_nightvision`, `scope_thermal`, `scope_mounted`, `rail_cover`, `magazine`, `magazine_extended`, `magazine_drum`, `ammo` and the camos `camo_digital`, `camo_brushstroke`, `camo_woodland`, `camo_skull`, `camo_sessanta`, `camo_perseus`, `camo_leopard`, `camo_zebra`, `camo_geometric`, `camo_boom`, `camo_patriotic`.

## Weapons

| Option | Default | What it does |
| --- | --- | --- |
| `Config.WeaponNames` | `{}` | The name of a weapon in the editor's header. The script asks your inventory for the item's label first. A weapon it finds none for gets its game name in words (`WEAPON_COMBATPDW`: "Combatpdw"). Names here win. |
| `Config.Weapons` | `{}` | Weapons of your own (addon weapons) and their attachments, by the game's names, added to those of `shared/weapons.lua`. |

`shared/weapons.lua` holds the 47 weapons of the game that take attachments, each with its parts. It stays editable: remove a part there and nobody can put it on.

A slot in `Config.Weapons` is one of `'clip'` (a magazine, or a special round when the name ends in `_CLIP_TRACER`, `_CLIP_INCENDIARY`, `_CLIP_ARMORPIERCING`, `_CLIP_FMJ`, `_CLIP_HOLLOWPOINT` or `_CLIP_EXPLOSIVE`), `'suppressor'`, `'muzzle'`, `'barrel'`, `'flashlight'`, `'scope'` or `'grip'`.

```lua
Config.WeaponNames = {
    WEAPON_COMBATPDW = 'Combat PDW',
}

Config.Weapons = {
    WEAPON_MYRIFLE = {
        { 'COMPONENT_MYRIFLE_CLIP_02', 'clip' },
        { 'COMPONENT_AT_AR_SUPP', 'suppressor' },
        { 'COMPONENT_AT_SCOPE_MEDIUM', 'scope' },
    },
}
```

## Skins

Skins of your own: addon components of a weapon (a livery or a model of its own), shown under *Skin* in the *Customize* tab. Without any, the *Skin* card stays dimmed. A skin replaces a variant of the game, and a variant replaces a skin.

| Field | What it does |
| --- | --- |
| `component` | The component's game name. |
| `label` | The name in the editor. |
| `image` | An item name of your inventory for the picture, or `nil`. |
| `swatch` | Colours for the tile instead of a picture: `{ '#e7c66b', '#9b7a2b' }`. |
| `model` | `true` when the skin is a weapon model of its own (as the game's luxury finishes). Leave it out for a livery (as the game's camos). |
| `jobs`, `gangs`, `ace` | Optional, the same filters as `Config.Access`. Players who do not pass them see the skin locked. |

```lua
Config.Skins = {
    WEAPON_PISTOL = {
        { component = 'COMPONENT_PISTOL_MYSKIN', label = 'Dragon', swatch = { '#c0392b', '#1e1e1e' } },
        { component = 'COMPONENT_PISTOL_POLICE', label = 'Police', jobs = 'police' },
    },
}
```

The component has to come with a resource of your own (a weapon component meta and its files). The editor only shows and saves it.

## Texts

Every text is in `locales/en.lua` and `locales/de.lua`: the messages, the names of the parts, variants and tints, and the editor's screen (the keys that start with `ui_`). Keep every `%s` and the `{count}` and `{total}` of `ui_equipped_count`.
