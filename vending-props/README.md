---
order: 48
icon: i-lucide-cup-soda
---

# Vending Machines

Vending Machines (`di_vending_props`) are vending machine props in three kinds: snacks and drinks, electronics, and crypto. Every kind comes stocked and sold out. The resource streams the models and has no code of its own.

## Models

| Model | What it is |
| --- | --- |
| `di_vending_snacks` | MUNCHBOX: chips, chocolate bars, cans and bottles behind spiral coils |
| `di_vending_snacks_empty` | the same machine, sold out: empty coils and shelves, the screen says SOLD OUT |
| `di_vending_electronics` | ZAP!: boxed phones, power banks, earbuds, chargers, USB sticks and prepaid cards |
| `di_vending_electronics_empty` | the same machine, sold out |
| `di_vending_crypto` | HASHBOX: hardware wallets, USB miners, steel backups, security keys and coin vouchers |
| `di_vending_crypto_empty` | the same machine, sold out |

- All six measure 1.02 x 0.83 x 1.90 m. Each has a glass front, a lit touch screen, a lit brand sign, a card reader, coin and bill slots, a delivery flap, collision and three levels of detail (up to 25, 60 and 120 m).
- Each kind has one texture dictionary (`di_vending_snacks_txd`, `di_vending_electronics_txd`, `di_vending_crypto_txd`) that the stocked and the sold out machine share, so swapping one for the other loads no new textures.
- MUNCHBOX, ZAP!, HASHBOX and every product on the shelves are made up: no real brand names or logos are on the props.
- The origin of every model is on the floor in the middle. The front faces the heading minus 180 degrees: a player standing in front of a machine looks along its heading.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_vending_props`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_vending_props
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_vending_snacks`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local machine = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(machine, heading)
FreezeEntityPosition(machine, true)
SetModelAsNoLongerNeeded(model)
```

To show a machine as sold out, delete it and spawn the `_empty` model at the same place and heading.

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
