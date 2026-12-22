---
order: 3
---

# Decorating

In player mode, players decorate zones: a flat, a shop, a club, a garden. They pick props from the categories (or search every prop of the game, where you allow it), pay for them, move them and remove them again. This page covers the zones, what a player sees and pays, and how a housing script drives the zones through exports.

## Zones

A zone is a place with an origin (a position and a heading) and a shape around that origin. Its props are kept relative to the origin: when the origin moves, every prop of the zone moves with it.

| Field | Meaning |
|-------|---------|
| `key` | The zone's name: letters, digits, `_` and `-`, at most 48 characters. A zone made without one gets a generated key. |
| `label` | The name players see, at most 64 characters. |
| `origin` | `{ x, y, z, h }`: position and heading. |
| `shape` | A box, a sphere or a polygon around the origin, see below. |
| `bucket` | The routing bucket. Default `0`. The zone and its props exist only in this bucket. |
| `build` | Who may decorate, a [filter](./configuration.md#filters). |
| `doors` | Who may use the doors placed in the zone, a filter. |
| `owner` | An identifier, set by a housing script. The owner always passes both filters and manages every prop of the zone. |
| `limits` | `props`: props in the zone (0–5000, default 50). `perCategory`: a limit per category, for example `{ lights = 20 }`. `0` is no limit, for `props` and for each category. A searched or named prop counts only to `props`. |
| `categories` | The ids of the categories allowed here. Left out: every category the player may see. In a change (`UpdateZone`, the staff menu), `false` goes back to every category. |
| `search` | Whether players may search every prop of the game here, and type names. Left out: yes without a list of `categories`, no with one. `true` or `false` decides. The player still needs `Config.Props.search` (or `Config.Props.custom` for names), see [Props](./configuration.md#props). |
| `prices` | A factor on the prices (0–100, default `1.0`), or `'free'`. |
| `refund` | The share of the price a player gets back when a prop is removed (0–1). Left out: `Config.Player.refund`. |
| `persistent` | Only for zones made by exports. Default `true`. `false` keeps the zone out of the database, for a script that makes it again at every start. |

Shapes:

```lua
shape = { type = 'box', size = { x = 10.0, y = 8.0, z = 4.0 } }   -- centred on the origin, 0.5 to 500 m per side
shape = { type = 'sphere', radius = 6.0 }                           -- 0.5 to 500 m
shape = { type = 'poly', points = { { x = -4, y = -4 }, { x = 4, y = -4 }, { x = 0, y = 5 } }, minZ = -1.0, maxZ = 3.0 }
```

A polygon has 3–64 corners relative to the origin (within 500 m), and a height from `minZ` to `maxZ` relative to the origin.

> [!NOTE]
> A zone without a `limits` table gets 50 props. Set `limits.props = 0` for a zone without a limit. `Config.Limits.props` still counts for all props together.

### Where zones come from

| Source | Made by | Changed by |
|--------|---------|------------|
| `config` | `Config.Zones` in `config.lua`, see [Zones](./configuration.md#zones). | Only `config.lua`. The staff menu cannot change or remove these zones. The `RemoveZone` export removes them for good. |
| `game` | The staff menu, **Zones** (right `zones`). | The staff menu and the exports. |
| `script` | The `CreateZone` export. | The exports and the staff menu. |

Every zone is kept in the database, except a script zone made with `persistent = false`.

### Zones in the staff menu

**Zones > New zone**: a name, then the shape: a box (default 10 x 10 x 5 m), a sphere (radius 10 m) or a polygon. For a polygon, click the corners, `Enter` finishes, `Backspace` stops. Its height is 1–100 m (default 4). **Create here** makes the zone at your ped. A box stands on the floor below the ped.

A new zone starts with: who may decorate `{ admin = true }`, who may use its doors `{ admin = true }`, 50 props, prices `x1`, the refund of `Config.Player.refund`, bucket `0`.

**Show zones** draws the zones around you. **All zones** lists every zone, nearest first. Each zone has:

| Row | What it does |
|-----|--------------|
| **Name** | The label. |
| **Move it here** | The origin moves to your ped. The props move with it. |
| Shape rows | The size (one row each for x, y and z), the radius or the height of the shape. |
| **Routing bucket** | The bucket of the zone. |
| **Who may decorate** | The `build` filter. |
| **Who may use its doors** | The `doors` filter. |
| **Props at most** | 0–5000 in steps of 5. `0` shows as **Off** and is no limit. |
| **Categories** | Every category, or a selection. |
| **Search** | Whether players may search every prop of the game here. On by default without a selection of categories, off with one. Players still need `Config.Props.search`. |
| **Prices** | Free, x0.5, x1, x1.5, x2, x3. |
| **Refund on removal** | 0, 25, 50, 75 or 100 %. |
| **Save** | Saves the changes. |
| **Remove, keep the props** | The zone goes. Its props become a staff project named `<label> (zone)` (`<label> (zone 2)` and so on when the name is taken) in world positions, in the zone's bucket. Its doors keep the zone's `doors` filter as their access, or `{ admin = true }` when that filter was empty. |
| **Remove with its props** | The zone goes with its props. `Config.Player.zoneRemoved` decides about refunds. |

The filter menu takes jobs and gangs as text such as `police:2, ambulance` (a job without a grade means grade 0), items and identifiers as comma lists, an ace, and the toggles **Admins** and **Everyone**. Press **Done**.

## What a player sees

1. The player walks into a zone and types `/decorate` (or presses the key bound to it). The server takes the zones in the player's routing bucket that hold the ped, and opens the first one (by key) the player may decorate. Outside every zone: `You are not in a place you can decorate.` Inside a zone the player may not decorate: `You may not do that here.`
2. The info panel shows the zone and how many props it holds of its limit.
3. **Place** lists the categories the zone allows, with the price of each prop: `$ 1,250`, `1x <item>` or `Free`. When the zone allows the search and the player passes `Config.Props.search`, the player can also search every prop of the game, at `Config.Props.searchPrice`. A name that is not in the game list works only with `Config.Props.custom`.
4. The player places the prop as staff do (see [Placing](./mapping.md#placing)). The ghost is red when the prop would stick out of the zone or is more than `Config.Player.reach` metres (10) from the ped.
5. The server checks again: where the prop comes from (a category, the search or a name), the zone's shape, the reach, the limits, then `Open.CanPlace`. Then it takes the price and saves the prop.

Players can select, move, turn, copy and delete props. They move and remove their own props. The zone owner manages every prop of the zone. Players have no groups, no project and no hidden map objects.

Players only move and turn props. Collision, frozen, invisible, the view distance, lights, rooms and groups are staff options. The server refuses them from a player with `Only the team can change that option.` A player's prop always has collision, is frozen and has the default view distance. A light comes only from its category entry.

With `Config.Player.freecam = true`, players may use the freecam inside their zone. The camera may leave the zone by `Config.Freecam.playerMargin` metres (5).

The editor closes when the player dies, leaves the zone's bucket through `SetZoneBucket`, may no longer decorate (a job change, a new owner), or when the zone is removed (`This place was removed.`).

### Doors in a zone

A player can make an own prop a lockable door when its category entry has `door = true`. A searched or named prop never becomes a player's door. Select the prop, open **Door**, press **Make it a lockable door**. The player sets the name, the state, the auto-lock, the use distance and the pair. The row **Who may use the door** shows `Set by the place`: who may use the zone's doors is the zone owner plus the zone's `doors` filter, never a filter of the door. A new owner or a changed `doors` filter counts at once, for built-in doors and for ox_doorlock doors.

## Prices and payment

The price of a prop in a zone:

1. A zone with `prices = 'free'`: everything is free.
2. A category entry with `item`: one of that item.
3. Otherwise `floor(price x zone.prices)` dollars. `price` is the entry's own price, else its category's, else `Config.Props.searchPrice`. A searched or named prop that is in no category costs `Config.Props.searchPrice` too. A result of 0 or less is free.

Staff never pay. Players pay from `Config.Player.account` (`bank`) through the hook `Open.TakePayment`. A row, grid or paste is paid as a whole before anything is saved. If one payment fails, what was taken is given back and nothing is placed. The player sees `You do not have enough money.`, `You do not have the item for that.` or `The payment did not go through.`

Each prop remembers what was paid for it.

## Refunds

When a prop of a zone is removed, its owner gets a share back:

- An item comes back whole.
- Money: `floor(paid x refund)`, where `refund` is the zone's share or `Config.Player.refund` (0.5). It goes back to the account it was paid from. A share of 0 gives nothing back.

The refund goes to the prop's owner, also when the zone owner removed it. The owner sees `You got $ 300 back.` or `You got your <item> back.`

### Owners who are offline

A refund for a player who is not online, or whose pockets have no room for the item, is stored in `di_propplacer_payouts`. It is paid at the player's next login, with `You got $ 300 back for decorations of a place that was removed.` If a payment at login fails, it waits for the login after that. If a refund cannot be stored, a `lost` line goes to `Open.Log`, which always prints in the console.

### A new owner

When `SetZoneOwner` gives a zone with an owner a new owner, `Config.Player.ownerChange` decides:

| Value | What happens |
|-------|--------------|
| `'transfer'` (default) | The props stay and belong to the new owner. |
| `'refund'` | The props are removed. Each owner gets the refund share. |
| `'delete'` | The props are removed. No refund. |

A zone without an owner that gets one keeps its props as they are. When the owner becomes `nil` (the house goes back to nobody), the old owner's props are always removed with the refund share, whatever `ownerChange` says.

### A removed zone

`RemoveZone(key, false)` and **Remove with its props** follow `Config.Player.zoneRemoved`: `'refund'` (default, each owner gets the refund share) or `'delete'`. `RemoveZone(key, true)` and **Remove, keep the props** turn the props into a staff project instead, without refunds.

## Housing scripts

A housing script drives zones through the [server exports](./customization.md#server-exports):

| Export | Use |
|--------|-----|
| `CreateZone(data)` | Makes a zone for a house, or replaces the one with the same key. Returns the key. |
| `UpdateZone(key, data)` | Changes some fields of a zone, for example its categories or the search. |
| `SetZoneOwner(key, identifier)` | The buyer or the tenant. `nil` when the house is free again. |
| `SetZoneAccess(key, 'doors', filter)` | Key holders who may use the doors. |
| `SetZoneOrigin(key, coords, heading)` | The house moved: the zone and its props follow. |
| `SetZoneBucket(key, bucket)` | The house is in its own routing bucket. |
| `RemoveZone(key, keepProps)` | The house is deleted. |
| `OpenDecorate(src, key)` | Opens the editor from your own menu button. |

`OpenDecorate` checks that the zone exists and that the player may decorate it. It does not check where the player stands. `/decorate` works too, as long as the player stands inside the zone and in its bucket.

### Example: qbx_properties

> [!NOTE]
> This is an example for you to adapt, not a part of Prop Placer. Prop Placer ships no bridge for a named housing script. Test it on your server and change the numbers to your shells.

qbx_properties spawns a shell interior 50 m below the house (`shellUndergroundOffset` in its `config/shared.lua`) and keeps its points as offsets from that spot. The shells are not turned. So a zone per property has its origin at the house's coordinates minus 50 m in z, with heading 0. Because Prop Placer keeps zone props relative to the origin, they stay in place as long as the zone's origin follows the property.

qbx_properties sends no event when a property is bought, rented or given up. The example therefore reads its `properties` table once a minute:

- A new property with a shell gets a zone.
- The owner (`owner`, the citizenid) becomes the zone owner. `nil` when the property is free: the old owner's props are then removed with refunds.
- The key holders (`keyholders`) may use the doors.
- A property whose coordinates changed moves its zone.
- A property that no longer exists removes its zone, with refunds.

Make a resource, for example `my_property_zones`, and start it after `qbx_properties` and `di_propplacer`.

`fxmanifest.lua`:

```lua
fx_version 'cerulean'
game 'gta5'
lua54 'yes'

dependencies { 'oxmysql', 'qbx_properties', 'di_propplacer' }

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server.lua',
}
```

`server.lua`:

```lua
-- Example: a Prop Placer zone for every qbx_properties shell. Adapt it to your server.
local PP = exports.di_propplacer
local OFFSET = 50.0                                -- shellUndergroundOffset of qbx_properties
local SIZE = { x = 30.0, y = 30.0, z = 12.0 }      -- large enough for your largest shell
local CATEGORIES = { 'furniture', 'kitchen', 'bathroom', 'lights', 'decoration', 'plants', 'doors' }

local function keyOf(id) return ('qbx_property_%d'):format(id) end

-- Where qbx_properties spawns the shell of this property.
local function originOf(row)
    local c = json.decode(row.coords)
    return { x = c.x + 0.0, y = c.y + 0.0, z = c.z - OFFSET, h = 0.0 }
end

-- The key holders may use the doors of the zone. The owner always may.
local function doorsOf(row)
    local holders = json.decode(row.keyholders or '[]') or {}
    if #holders == 0 then return {} end
    return { identifiers = holders }
end

local function moved(a, b)
    return math.abs(a.x - b.x) > 0.01 or math.abs(a.y - b.y) > 0.01 or math.abs(a.z - b.z) > 0.01
end

local function sync()
    local rows = MySQL.query.await('SELECT id, property_name, coords, owner, interior, keyholders FROM properties') or {}
    local known = json.decode(GetResourceKvpString('zones') or '{}') or {}
    local seen = {}

    for _, row in ipairs(rows) do
        if tonumber(row.interior) then -- shells only: an IPL interior has no offset
            local key = keyOf(row.id)
            local origin, doors = originOf(row), doorsOf(row)
            local zone = PP:GetZone(key)

            if not zone then
                PP:CreateZone({
                    key = key,
                    label = row.property_name,
                    origin = origin,
                    shape = { type = 'box', size = SIZE },
                    build = {},            -- nobody by filter: the owner always may decorate
                    doors = doors,
                    limits = { props = 100 },
                    categories = CATEGORIES,
                })
            else
                if moved(zone.origin, origin) then PP:SetZoneOrigin(key, origin) end
                if json.encode(zone.doors) ~= json.encode(doors) then PP:SetZoneAccess(key, 'doors', doors) end
            end

            if (zone and zone.owner or nil) ~= row.owner then PP:SetZoneOwner(key, row.owner) end
            seen[key] = true
        end
    end

    -- Properties that are gone: their zones go, and each owner gets the refund share.
    for key in pairs(known) do
        if not seen[key] then PP:RemoveZone(key, false) end
    end
    SetResourceKvp('zones', json.encode(seen))
end

CreateThread(function()
    while GetResourceState('di_propplacer') ~= 'started' do Wait(1000) end
    while true do
        sync()
        Wait(60000)
    end
end)

-- /decorhouse inside a property opens the editor for its zone.
RegisterCommand('decorhouse', function(src)
    local player = exports.qbx_core:GetPlayer(src)
    local id = player and player.PlayerData.metadata.currentPropertyId
    if id then PP:OpenDecorate(src, keyOf(id)) end
end, false)
```

Notes on the example:

- `CreateZone` and `SetZoneOrigin` take a `vector4`, a `vector3` (heading 0) or a plain table as `origin`.
- The zone box is centred on the shell's spawn point. Check it once in staff mode with **Zones > Show zones** and change `SIZE` until it covers your shells.
- `SetZoneAccess` is only called when the key holders changed, because every change of a doors filter makes every game ask for its doors again.
- On Qbox, di_core's identifier is the citizenid, the same value qbx_properties stores in `owner` and `keyholders`.
- The decorations of qbx_properties' own furniture mode are not touched. Both can be used side by side.
- Until Prop Placer is ready, the exports answer `nil` and `false`. The loop simply tries again a minute later.

If your housing script puts every house into its own routing bucket instead of under the map, give the zone that bucket. Players whose session runs in another bucket are sent out of the editor:

```lua
exports.di_propplacer:SetZoneBucket(key, bucket)
```
