---
order: 3
---

# Parts and prices

`parts.lua` is the list of what the shops sell. Every line is one row of the screen:

```lua
Parts = {
    { id = 'spoiler', tab = 'body',        mod = 0,  price = 1500, spot = 'rear' },
    { id = 'engine',  tab = 'performance', mod = 11, price = { 4500, 9000, 15000, 22500 }, names = 'stage', spot = 'engine' },
    { id = 'turbo',   tab = 'performance', mod = 18, kind = 'toggle', price = 15000, spot = 'engine' },
    { id = 'color1',  tab = 'colors',      kind = 'color1', price = 1200, spot = 'paint' },
}
```

A row only shows on a vehicle that has the part. Remove a line to stop selling a part, or move it to change the order of the rows.

| Field | Meaning |
|-------|---------|
| `id` | The row's own name. Its text is `part_<id>` in the language files. |
| `tab` | The tab it stands on: `'body'`, `'performance'`, `'wheels'` or `'colors'`. |
| `mod` | The game's mod slot, for a plain part. |
| `kind` | One of the built-in kinds for everything that is not a plain mod slot, see below. |
| `price` | What one option costs, see [Prices](#prices). |
| `names` | `'stage'` writes "Stage 2" instead of "Style 2". |
| `spot` | Where the part is mounted by hand, see [Mounting by hand](./mounting.md). |

A line with a mistake is left out, and the server console says why.

## Kinds

| Kind | The row |
|------|---------|
| `'toggle'` | With `mod`: on or off, like the turbo. |
| `'xenon'` | Xenon lights, plain or in one of 13 colours. |
| `'tint'` | The window tint. |
| `'wheels'` | The wheels: one row per family, see [Wheels](#wheels). |
| `'color1'`, `'color2'` | The primary and the secondary paint. |
| `'pearl'` | The pearl over the paint. |
| `'wheel_color'` | The colour of the wheels. |
| `'smoke'` | The tyre smoke. |
| `'plate_color'` | The look of the plate. |
| `'livery'` | The livery of the model. |

## Prices

- A number counts for every option of the row: `price = 1500`.
- A list is one price per level: `price = { 4500, 9000 }` is stage 1 and stage 2. The last one counts for every level after it.
- Taking a part off costs `Config.RemovePrice`.

The price a player sees is the price that is charged. To change it per player (a discount for mechanics, a surcharge per shop), use `Open.GetPrice` in `server/open.lua`, see [Customization](./customization.md).

## Wheels

The wheels are one part with a row per family:

```lua
{ id = 'wheels', tab = 'wheels', kind = 'wheels', price = 2000, spot = 'wheels', families = {
    { id = 'sport',   type = 0 },
    { id = 'offroad', type = 4, price = 2600 },
} },
```

`type` is the game's wheel type, `id` names the text `wheels_<id>` of the language files. A family can have its own `price`. A vehicle wears wheels of one family, so picking a style in one row takes the place of the other rows in the cart. A family only shows on a vehicle that has styles of it.

## Paints and tyre smoke

`Config.Colors` is the list of paints for the colour rows:

```lua
Config.Colors = {
    { index = 0,  hex = '#0D1116' },
    { index = 27, hex = '#C00E1A' },
}
```

`index` is the game's colour number the vehicle is painted with, `hex` the swatch on the screen. The name of a paint is the text `color_<index>` of the language files. A paint without a text shows as "Color" with its number.

`Config.Smoke` is the list of tyre smoke colours:

```lua
Config.Smoke = {
    { label = 'smoke_blue', rgb = { 0, 150, 255 }, hex = '#0096FF' },
}
```

`label` is a text of the language files or your own words, `rgb` the smoke and `hex` the swatch.

A vehicle with a colour mixed by hand (an RGB paint of another script) shows it as "Current" in its row. Picking a paint of the list takes its place.
