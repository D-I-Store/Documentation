---
order: 3
---

# Configuration

All Radial Menu settings are in `config.lua`. The list of items has its own page: [Menu items](./menu-items.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 console. |

## The menu

```lua
Config.Menu = {
    key = 'F1',
    hold = true,
    tapTime = 250,
    maxSlots = 8,
    keys = true,
    command = false,
}
```

| Option | Meaning |
|--------|---------|
| `key` | The default key. Every player can set their own under **Settings > Key Bindings > FiveM**. [Key names](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/). `''` sets no default key. |
| `hold` | `true`: hold the key, point at an item and let go to run it. A short tap leaves the menu open for a click. `false`: the key opens and closes the menu, an item needs a click. |
| `tapTime` | Milliseconds. The key let go sooner than this, with the mouse on no item, was a tap: the menu stays open. Let go later on no item, the menu closes. |
| `maxSlots` | The most pieces one ring has, from 3 to 12. With more items, the last piece is **More**. |
| `keys` | `true`: the arrow keys move the highlight and Enter runs the item. The game and your other scripts get these keys as well while the menu is open, so set `false` if one of them acts on them. |
| `command` | A chat command that opens and closes the menu as well, for example `'radial'`. `false` for none. |

> [!WARNING]
> Do not put the menu on Escape, Backspace, Enter or an arrow key. The menu uses these keys itself, so such a key would go back or run an item instead of closing the menu.

> [!NOTE]
> A key a player has already set stays as it is when you change `key`. FiveM stores the binding per player. The new default only reaches players who have not started the script before.

## The look

```lua
Config.Look = {
    accent = '#09A4FC',
    scale = 1.0,
    dim = true,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | The colour of the piece the mouse points at. Any CSS colour. |
| `scale` | The size of the menu, from `0.5` to `2.0`. `1.0` is 664 x 664 pixels on a 1080p screen. The menu scales with the screen on its own. |
| `dim` | `true` darkens the game behind the menu. |

## The player and the vehicle in view

Items with `target` show only while the player looks at a player or a vehicle close by.

```lua
Config.Target = {
    player = { range = 3.0, angle = 14.0 },
    vehicle = { range = 6.0, angle = 22.0 },
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres between the player and the target. For a vehicle, its middle, its front or its rear has to be this close. |
| `angle` | Degrees between the line of sight and the target. The crosshair does not have to sit exactly on it: a higher value is more forgiving. |

"In view" means the target is visible and no wall or object stands between the two. With several targets in view, the one closest to the line of sight counts. A vehicle does not block the view, so items on a player work from inside a car as well.

## While the menu is open

- The player keeps walking and driving. The mouse moves the cursor and not the camera.
- Firing, aiming, punching and the weapon wheel are off, because the menu uses the mouse itself. Escape closes the menu and does not open the pause menu.
- The menu takes only a few keys: Escape, Backspace and, with `keys`, the arrow keys and Enter. Every other key works as always, for example the hotbar of your inventory.
- The menu does not open while the player is dead, downed or handcuffed, while another screen has the cursor (the chat, an inventory) or while the pause menu is open. It closes when one of these happens while it is open. The check for downed and handcuffed players is [`OpenClient.CanOpen`](./customization.md#client-hooks): add your own death or cuff script there if it is not covered.
