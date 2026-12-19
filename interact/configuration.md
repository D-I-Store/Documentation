---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_interact`).

## Language

```lua
Config.Locale = 'auto'
```

The resource has two texts of its own: the prompt that came without a text ("Interact") and the cancel line of a bar ("[X] Cancel"). `'auto'` uses di_core's `Config.Locale` where di_core runs and English otherwise. Set a code such as `'de'` to fix it. For your own language, copy `locales/en.lua`, name it after your code and change `Locales.en` to that code.

## The progress bar

```lua
Config.Progress = {
    style = 'cloudrp',
    accent = '#09A4FC',
    label = 'auto',
    icon = 'auto',
    bottom = 'auto',
    scale = 1.0,

    cancelKey = 73,
    cancelLabel = 'X',
    cancelHint = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `style` | `'cloudrp'` | The look, see below. |
| `accent` | `'#09A4FC'` | The colour of the hexagon and the filled squares, as a hex colour. |
| `label` | `'auto'` | The text of the bar ("Chopping"). `'auto'` shows it in the two cloudrp looks and leaves it out in `'cloudpvp'`, as in the original. `true` or `false` forces it for every look. |
| `icon` | `'auto'` | The icon in the hexagon when a script names none. `'auto'` is the lamp in `'cloudrp'` and the stopwatch in `'cloudpvp'`. Or `'info'`, `'stopwatch'`, or your own picture, see [Your own icon](#your-own-icon). |
| `bottom` | `'auto'` | Distance from the bottom of the screen in pixels of a 1080p screen. `'auto'` is 48 in the cloudrp looks and 16 in `'cloudpvp'`. |
| `scale` | `1.0` | The size of the bar. `1.2` is a fifth larger. |
| `cancelKey` | `73` | The [control id](https://docs.fivem.net/docs/game-references/controls/) of the key that cancels a bar that may be cancelled. 73 is X. |
| `cancelLabel` | `'X'` | The name of that key in the cancel line. |
| `cancelHint` | `true` | Shows the small "[X] Cancel" line under a bar that may be cancelled. |

### Looks

| `style` | What it shows |
|---------|---------------|
| `'cloudrp'` | The hexagon with an icon, the label under it and ten squares. A square fills at once when its tenth is done. |
| `'cloudrp-plain'` | The same without the hexagon: the label and the squares only. |
| `'cloudpvp'` | The hexagon with the stopwatch, ten small squares that fill smoothly and the percent beside them. |

## The key prompt

```lua
Config.Prompt = {
    style = 'cloudpvp',
    accent = '#09A4FC',
    icon = 'info',
    bottom = 'auto',
    scale = 1.0,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `style` | `'cloudpvp'` | `'cloudpvp'`: the outlined hexagon with the key in it and the text under it. `'cloudrp'`: the filled hexagon of the cloudrp progress bar with the key in it. |
| `accent` | `'#09A4FC'` | The colour of the hexagon, as a hex colour. |
| `icon` | `'info'` | The icon of a prompt without a key, such as "You need this here: Axe": `'info'`, `'stopwatch'` or your own picture. |
| `bottom` | `'auto'` | Distance from the bottom of the screen in pixels of a 1080p screen. `'auto'` is 16. While a bar runs, the prompt sits above it. |
| `scale` | `1.0` | The size of the prompt. |

A key of up to two characters (`E`, `F1`) is drawn large. A longer one (`ALT`, `F10`) is drawn smaller so it fits into the hexagon.

## The outline

While a key prompt shows, the thing it belongs to gets a coloured outline, so the player sees what the key will use: the cash machine, the pump, the plant, the door or the car a part goes on.

```lua
Config.Outline = {
    enabled = true,
    color = '#09A4FC',
    style = 'soft',
    vehicles = true,
    objects = true,
    technique = 'unlit',
    models = {
        ['prop_plant_fern_01b'] = 'default',
    },
    testCommand = false,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `enabled` | `true` | `false` turns the outline off everywhere. |
| `color` | `'#09A4FC'` | The colour of the outline: a hex colour or `{ 9, 164, 252 }`. |
| `style` | `'soft'` | `'soft'`: a glowing edge that fades out. `'solid'`: a sharp line, 2 pixels wide. |
| `vehicles` | `true` | Vehicles get it, for example the car you mount a part on or a lab van. |
| `objects` | `true` | Props get it, for example an ATM, a pump, a crate, a plant or a door. |
| `technique` | `'unlit'` | How the game draws the shape the outline follows. `'unlit'` is the game's default and fits normal props and vehicles. |
| `models` | the fern `prop_plant_fern_01b` | Models that need another technique: `['model name'] = 'technique'`. See [A model without an outline](#a-model-without-an-outline). |
| `testCommand` | `false` | The name of a command that tries techniques in the game, for example `'outlinetest'`. `false`: no command. |

Every D.I-Store script names that thing with its prompt. A prompt at a plain spot, with nothing standing there, outlines nothing. The outline belongs to the key prompt: with a target (`ox_target`) there is none. While di_interact is installed, every script set to `'auto'` uses the key prompt, see [`Config.Interaction` of di_core](../di_core/configuration.md#interaction).

> [!NOTE]
> People never get an outline: FiveM's outline does not support them and the game can crash, so a shopkeeper or a buyer stays without.

### A model without an outline

The game finds the edge by drawing the thing a second time in a plain way: the technique. GTA's own plants, bushes and trees use shaders (`trees`, `trees_normal_spec`) that draw nothing with `'unlit'`, so they show no outline. Name such a model in `models` with a technique that works. `'default'` works for the fern `prop_plant_fern_01b`, which is in the list. Try it first for other plants.

To find the technique of a model in the game:

1. Set `testCommand = 'outlinetest'` and restart `di_interact`.
2. Stand at the thing until its key prompt shows.
3. Type `outlinetest default` into the F8 console. When no outline shows, type `outlinetest`: it tries 27 techniques one after another, each for 2.5 seconds, and shows the name of each as a notification.
4. Enter the model with the technique in `models`, set `testCommand` back to `false` and restart `di_interact`.

| Command | What it does |
|---------|--------------|
| `outlinetest` | Tries the techniques one after another on the thing you stand at. |
| `outlinetest <name>` | Keeps one technique, also for the next things you walk up to. |
| `outlinetest off` | Back to the config. |

Techniques need a game client from April 2025 or newer. On an older one every model keeps `'unlit'`. A model that mixes shaders, such as a palm with a trunk and leaves, may show the outline on one part only.

> [!TIP]
> GTA has one outline colour for the whole game. If another resource of yours draws outlines too, both use the colour that was set last.

## Notifications

```lua
Config.Notify = {
    bottom = 220,
    max = 5,
    duration = 5000,
    scale = 1.0,
    kindTitle = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `bottom` | `220` | Distance from the bottom of the screen to the lowest card, in pixels of a 1080p screen. 220 keeps the cards above the minimap. New cards come in at the bottom and push the older ones up. |
| `max` | `5` | How many cards show at once. The oldest goes when one more comes. |
| `duration` | `5000` | How long a card shows, in milliseconds, when a script names no time. |
| `scale` | `1.0` | The size of the cards. |
| `kindTitle` | `true` | A card that comes without a heading takes the name of its kind as its heading (Info, Success, Warning, Error; the texts `notify_inform`, `notify_success`, `notify_warning` and `notify_error` in `locales/`). `false`: the message alone, in the heading line. |

Every card has a short heading and the message under it. The D-I Store scripts send their own name as the heading, for example "Garage" or "Gas station": the text `notify_title` in the `locales/` of each script, which you can change there.

The kind of a notification sets the colour of its hexagon and of its ring: blue for info, green for success, yellow for a warning and red for an error.

## The announcement

```lua
Config.Announce = {
    top = 131,
    duration = 10000,
    scale = 1.0,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `top` | `131` | Distance from the top of the screen, in pixels of a 1080p screen. |
| `duration` | `10000` | How long it shows, in milliseconds, when no time is named. |
| `scale` | `1.0` | The size of the card. |

One announcement shows at a time. A new one replaces the one on screen.

## Your own icon

`icon` takes a picture in place of the two icons that ship. Use an address the game can load:

```lua
Config.Progress.icon = 'nui://my_resource/images/axe.svg'
```

The picture is drawn at 16 pixels inside the hexagon. A white picture with a clear background works best. The file has to be listed under `files` in the `fxmanifest.lua` of the resource it comes from.

A script can also name an icon for one bar or one prompt, see [Exports](./exports.md).
