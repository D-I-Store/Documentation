---
order: 54
icon: i-lucide-blocks
---

# Building Kit

Building Kit (`di_build_kit`) is a modular building kit in one resource: the wood, stone and metal tiers with 18 pieces each, and the base furniture, 62 models in all. The resource streams the models and has no code of its own. With the Building script (`di_building`) players build all of it from the radial menu.

## The grid

- The three tiers share one 3 m grid, so they mix in one base.
- A foundation is 1 m high, walls stand on its top, a floor sits on top of a 3 m wall, and the pieces line up when you set them 3 m apart.
- The furniture stands on the foundations and floors.
- Each tier and the furniture have a texture dictionary of their own (`di_wood_txd`, `di_stone_txd`, `di_metal_txd`, `di_build_base_txd`), so a game only loads the textures of the pieces near it.

## Models

### Wood

The wood tier of a modular building kit: 18 survival-style pieces for bases, camps and arenas. Everything follows a 3 m grid. A foundation is 1 m high, walls stand on its top, a floor sits on top of a 3 m wall, and the pieces line up when you set them 3 m apart. Walls face forward (-Y) with the planks, the frame shows on the back.

| Model | Size | What it is |
| --- | --- | --- |
| `di_wood_foundation` | 3.00 x 3.00 x 1.00 m | stacked logs with a plank deck, origin on the ground |
| `di_wood_foundation_triangle` | side 3.00 m, 1.00 m high | the same as an equilateral triangle |
| `di_wood_floor` | 3.00 x 3.00 x 0.20 m | planks on joists, origin at the deck top |
| `di_wood_floor_triangle` | side 3.00 m | the triangle floor |
| `di_wood_floor_hatch` | 3.00 x 3.00 m | a floor with a 1.20 x 1.20 m opening |
| `di_wood_hatch` | 1.20 x 1.20 m | the lid for that opening, origin at the hinge |
| `di_wood_wall` | 3.00 x 0.16 x 3.00 m | the full-height wall |
| `di_wood_wall_half` | 3.00 x 0.16 x 1.50 m | half height, also a railing |
| `di_wood_wall_window` | 3.00 x 0.16 x 3.00 m | with a 1.20 x 1.00 m window opening |
| `di_wood_wall_embrasure` | 3.00 x 0.16 x 3.00 m | with a 1.10 x 0.18 m firing slit at shoulder height |
| `di_wood_wall_door` | 3.00 x 0.16 x 3.00 m | with a 1.20 x 2.30 m doorway |
| `di_wood_door` | 1.16 x 2.27 m | a plank door for the doorway, origin at the hinge |
| `di_wood_shutter` | 1.18 x 0.98 m | a shutter for the window, origin at the hinge |
| `di_wood_stairs` | 3.00 x 3.00 x 3.00 m | a U-shaped stair with a landing, up one storey |
| `di_wood_roof` | 3.00 x 3.00 m, 1.50 m rise | a lean-to roof on rafters |
| `di_wood_wall_gable` | 3.00 x 0.16 x 1.50 m | the sloped side wall under the roof |
| `di_wood_barricade` | 1.80 x 0.72 x 1.04 m | planks nailed to two leaning posts, quick cover |
| `di_wood_palisade` | 3.00 x 0.53 x 4.00 m | sharpened logs bound to two cross logs |

Every plank is its own board, a little crooked and nailed to the frame, so the pieces look hand built. Collision is a set of boxes and convex shapes per model: the window, the firing slit, the doorway and the hatch stay free to shoot, walk and climb through, and the stairs and the roof have ramps. Levels of detail up to 50, 120 and 250 m. All pieces share one texture dictionary, `di_wood_txd`. All models are our own work.

### Stone

The stone tier of a modular building kit: 18 pieces for bases, forts and arenas. It uses the same 3 m grid as the wood tier so the two mix: a foundation is 1 m high, walls stand on its top, and a floor sits on top of a 3 m wall. Stone walls are 0.30 m thick and centred on the grid line, so a wall sits on the edge between two foundations. Walls face forward (-Y); the firing slit widens toward +Y, the inside.

| Model | Size | What it is |
| --- | --- | --- |
| `di_stone_foundation` | 3.00 x 3.00 x 1.00 m | rubble stone under a flagstone top; the sides reach 1 m into the ground for slopes |
| `di_stone_foundation_triangle` | side 3.00 m, 1.00 m high | the same as an equilateral triangle |
| `di_stone_floor` | 3.00 x 3.00 x 0.20 m | a flagstone slab, origin at its top |
| `di_stone_floor_triangle` | side 3.00 m | the triangle slab |
| `di_stone_floor_hatch` | 3.00 x 3.00 m | a slab with a 1.20 x 1.20 m opening |
| `di_stone_hatch` | 1.20 x 1.20 m | an iron-bound lid for that opening, origin at the hinge |
| `di_stone_wall` | 3.00 x 0.30 x 3.00 m | block masonry on a rubble plinth with a coping course |
| `di_stone_wall_half` | 3.00 x 0.30 x 1.50 m | half height, also a parapet |
| `di_stone_wall_window` | 3.00 x 0.30 x 3.00 m | with a 1.20 x 1.00 m window, a sill and a lintel |
| `di_stone_wall_embrasure` | 3.00 x 0.30 x 3.00 m | with a 1.10 x 0.18 m firing slit that widens to the inside |
| `di_stone_wall_door` | 3.00 x 0.30 x 3.00 m | with a 1.20 x 2.30 m doorway and a lintel |
| `di_stone_wall_gable` | 3.00 x 0.30 x 1.50 m | the sloped side wall under the roof |
| `di_stone_door` | 1.18 x 2.28 m | iron-bound planks with a ring handle, origin at the hinge |
| `di_stone_shutter` | 1.18 x 0.98 m | an iron-bound shutter for the window, origin at the hinge |
| `di_stone_stairs` | 3.00 x 3.00 x 3.00 m | a solid U-shaped stair with a landing, up one storey |
| `di_stone_roof` | 3.00 x 3.00 m, 1.50 m rise | a slate roof on a slab, overhanging all round |
| `di_stone_battlement` | 3.00 x 0.30 x 1.50 m | a parapet with merlons, for tower tops |
| `di_stone_cover` | 1.80 x 0.50 x 1.10 m | a low rubble wall to crouch behind |

Every stone surface is mapped by its position, so the masonry runs on across the parts of one wall. Collision is a set of boxes and convex shapes per model: the window, the firing slit, the doorway and the hatch stay free to shoot, walk and climb through, and the stairs and the roof have sloped collision. Levels of detail up to 60, 150 and 300 m. All pieces share one texture dictionary, `di_stone_txd`. All models are our own work.

### Metal

The metal tier of a modular building kit: 18 steel pieces for bases, bunkers and arenas. It uses the same 3 m grid as the wood and stone tiers, so all three mix: a foundation is 1 m high, walls stand on its top, and a floor sits on top of a 3 m wall. Metal walls are 0.20 m deep and centred on the grid line, like the stone walls. Walls face forward (-Y); the hood of the firing slit sits on that side.

| Model | Size | What it is |
| --- | --- | --- |
| `di_metal_foundation` | 3.00 x 3.00 x 1.00 m | cast concrete under a steel tread plate; the sides reach 1 m into the ground for slopes |
| `di_metal_foundation_triangle` | side 3.00 m, 1.00 m high | the same as an equilateral triangle |
| `di_metal_floor` | 3.00 x 3.00 x 0.20 m | tread plate on steel beams, origin at its top |
| `di_metal_floor_triangle` | side 3.00 m | the triangle floor |
| `di_metal_floor_hatch` | 3.00 x 3.00 m | a floor with a 1.20 x 1.20 m opening, marked yellow |
| `di_metal_hatch` | 1.20 x 1.20 m | a steel lid for that opening, origin at the hinge |
| `di_metal_wall` | 3.00 x 0.20 x 3.00 m | riveted steel panels in a steel frame with ribs |
| `di_metal_wall_half` | 3.00 x 0.20 x 1.50 m | half height |
| `di_metal_wall_window` | 3.00 x 0.20 x 3.00 m | with a 1.20 x 1.00 m window behind steel bars |
| `di_metal_wall_embrasure` | 3.00 x 0.20 x 3.00 m | with a 1.10 x 0.18 m firing slit under a steel hood |
| `di_metal_wall_door` | 3.00 x 0.20 x 3.00 m | with a 1.20 x 2.30 m doorway |
| `di_metal_wall_gable` | 3.00 x 0.20 x 1.50 m | the sloped side wall under the roof |
| `di_metal_door` | 1.18 x 2.28 m | a steel door with a viewing slot and a lever, origin at the hinge |
| `di_metal_shutter` | 1.18 x 0.98 m | a steel shutter with a firing slit, origin at the hinge |
| `di_metal_stairs` | 3.00 x 3.00 x 3.00 m | an open steel U-stair with a landing and hand rails, up one storey |
| `di_metal_roof` | 3.00 x 3.00 m, 1.50 m rise | corrugated sheet on purlins, overhanging all round |
| `di_metal_railing` | 3.00 x 0.10 x 1.05 m | a guard rail for floor edges and landings |
| `di_metal_shield` | 1.60 x 0.70 x 1.25 m | a leaning steel blast shield with a viewing slit |

The panels, floors, roof and concrete are mapped by their position, so the surface runs on across the parts of a wall. Collision is a set of boxes and convex shapes per model: the window, the firing slit, the doorway and the hatch stay free to shoot, walk and climb through, and the stairs and the roof have sloped collision. Levels of detail up to 60, 150 and 300 m. All pieces share one texture dictionary, `di_metal_txd`. All models are our own work.

### Base furniture

Eight survival-style props to fit out a base, made to stand on the foundations and floors of the wood, stone and metal tiers. Every model has its origin on the floor at its middle and faces forward (-Y). With the Building script (`di_building`) they work: boxes and the safe store items, the sleeping bag and the bed are places to respawn, the radio cabinet claims the land around it and the keypad locks a door with a code.

| Model | Size | What it is |
| --- | --- | --- |
| `di_base_box_small` | 0.80 x 0.50 x 0.50 m | plank box with iron corners and end grips |
| `di_base_box_large` | 1.30 x 0.70 x 0.70 m | plank chest with iron bands over the lid and a hasp |
| `di_base_box_metal` | 1.10 x 0.60 x 0.65 m | painted steel trunk with corner guards and folding handles |
| `di_base_safe` | 0.75 x 0.65 x 1.45 m | graphite gun safe with a dial and a spoke handle, on a plinth |
| `di_base_sleeping_bag` | 0.80 x 2.00 x 0.10 m | quilted sleeping bag lying flat, head end at the back |
| `di_base_bed` | 0.95 x 2.05 x 0.85 m | wooden bed with a mattress, a wool blanket, a pillow and a headboard |
| `di_base_claim` | 0.94 x 0.59 x 2.60 m | field radio cabinet with gauges and a map screen, an amber beacon and a whip antenna |
| `di_base_codelock` | 0.10 x 0.035 x 0.15 m | door keypad; its origin is the middle of its back, which lies on the door |

Collision is one box per model (the antenna stays out of it). Levels of detail up to 25, 60 and 120 m. All models share one texture dictionary, `di_build_base_txd`. All models are our own work.

## Requirements

None. The resource has no code, so it needs neither di_core nor a framework.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_build_kit`.
2. Start it in your `server.cfg`, before the scripts that use the models:

```bash
ensure di_build_kit
```

## Using the models

Spawn them like any other prop, by their names:

```lua
local model = `di_wood_foundation`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local piece = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(piece, heading)
FreezeEntityPosition(piece, true)
SetModelAsNoLongerNeeded(model)
```

- To open a door, a shutter or a hatch, rotate it around its origin (the hinge), for example with `SetEntityRotation`.
- To put the keypad on a door, attach it to the door with `AttachEntityToEntity` at the door's front face, near its free edge at about 1.1 m.

Map editors such as CodeWalker or the [Prop Placer](../prop-placer/README.md) find the models by their names once the resource runs.
