---
order: 1
---

# Configuration

All settings of Airdrops live in `config.lua`. This page covers the general options, the crate defaults and how each crate type overrides them, plus the security and visual settings.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts. `'auto'` uses di_core's `Config.Locale`. A fixed code (`'en'`, `'de'` or your own file) sets it for the airdrop only. See [Customization](./customization.md#languages). |
| `Config.Debug` | `false` | Prints extra details to the server console, for example why an automatic drop was skipped. |
| `Config.MaxActive` | `3` | How many drops may exist at the same time. Drops that still wait for their delay count too. A spawn above the limit is refused. |

## Crate types

Every drop uses one crate type from `Config.Crates`. The key of an entry is the name you use everywhere else: in `/airdrop <type>`, in `Config.AutoSpawn.crates`, in a call item's `crate` and in `exports.di_airdrop:Spawn`. Add as many types as you like.

The script ships with two types:

- `default`: the label `Airdrop` and a mixed loot table.
- `military`: a higher and longer fall, a longer lifetime, 30 seconds of looting and more money.

```lua
Config.Crates = {
    default = {
        label = 'Airdrop',
        rewards = {
            { type = 'money', account = 'cash', min = 500, max = 1500, chance = 1.0 },
            { type = 'item', name = 'water', min = 2, max = 4, chance = 1.0 },
        },
    },

    military = {
        label = 'Military Drop',
        fall = { height = 250.0, duration = 45 },
        lifetime = 15 * 60,
        collect = { duration = 30 },
        rewards = {
            { type = 'money', account = 'cash', min = 2500, max = 5000, chance = 1.0 },
        },
    },
}
```

> [!NOTE]
> Commands and automatic drops fall back to the type `default` when no type is given. Keep a crate called `default` in your config.

## Defaults and overrides

`Config.CrateDefaults` holds the settings every crate type starts from. A crate in `Config.Crates` only lists what differs. Everything you leave out comes from the defaults.

The merge follows these rules:

- **A value you set wins.** `lifetime = 15 * 60` replaces the default lifetime.
- **A value you leave out uses the default.**
- **`false` switches a feature off** for that crate, for example `access = false` (everyone may loot) or `models = { parachute = false }` (no parachute).
- **Tables merge key by key.** `fall = { duration = 45 }` keeps the default `fall.height`. `collect = { duration = 30 }` keeps the default animation, cancel and disable settings.
- **Lists replace the default list.** A crate's `rewards` list replaces the default rewards instead of adding to them.
- **Some blocks always replace the default as a whole:** `access` and `animation` (and `requireJobsOnline` for call items). They are never mixed with the default, because mixed rules can contradict each other. For example, a crate with `access = { jobs = { 'police' } }` does not inherit the default `blacklistJobs = { 'police', 'ambulance' }`.

> [!IMPORTANT]
> `models`, `fall` and `collect` always need values. Do not set them to `false`. To drop a crate without a fall, use `fall = { duration = 0 }`.

Example: a crate that differs from the defaults in three places.

```lua
Config.Crates = {
    rare = {
        label = 'Rare Drop',
        lifetime = false,                         -- stays until looted or cleared
        multipleLootboxes = { enabled = true },   -- count and radius from the defaults
        access = false,                           -- everyone may loot, even police and ambulance
        rewards = {
            { type = 'money', account = 'black', min = 10000, max = 20000, chance = 1.0 },
        },
    },
}
```

## Crate options

Every option below can be set in `Config.CrateDefaults` (for all crates) or in a single crate.

### label

| Option | Default | Meaning |
|--------|---------|---------|
| `label` | `nil` | Name shown in the announcement, the blip, the progress bar and notifications. `nil` uses the crate's key. |

### models

| Option | Default | Meaning |
|--------|---------|---------|
| `models.falling` | `'xm3_prop_xm3_box_wood03a'` | Prop while the crate falls. |
| `models.landed` | `'xm3_prop_xm3_box_wood03a'` | Prop on the ground. |
| `models.parachute` | `'p_cargo_chute_s'` | Parachute attached to the falling crate. `false` = no parachute. |
| `models.parachuteOffset` | `vec3(0.0, 0.0, 0.1)` | Position of the parachute relative to the crate. Raise the last value if the parachute sits inside the crate. |

The defaults are GTA props. Any streamed model works.

> [!IMPORTANT]
> The wooden crate is a DLC prop and needs a recent game build (`sv_enforceGameBuild` in your `server.cfg`). On an older build, set `models.falling` and `models.landed` to `'prop_drop_armscrate_01b'`. If a model cannot be loaded, the client prints a warning: without a falling model the crate skips the fall, without a landed model the box can still be looted at its spot.

### fall

| Option | Default | Meaning |
|--------|---------|---------|
| `fall.height` | `200.0` | Metres above the target where the crate starts. |
| `fall.duration` | `30` | Seconds the fall takes. `0` = the crate lands at once. |

The crate cannot be looted before the fall time is over. The server checks this.

### lifetime

| Option | Default | Meaning |
|--------|---------|---------|
| `lifetime` | `10 * 60` | Seconds after landing until a crate nobody looted disappears. `false` = it stays until it is looted or cleared. |

### multipleLootboxes

| Option | Default | Meaning |
|--------|---------|---------|
| `multipleLootboxes.enabled` | `false` | Several boxes per drop. |
| `multipleLootboxes.count` | `3` | Boxes per drop. |
| `multipleLootboxes.radius` | `5.0` | Metres around the target the boxes land in. |

See [Rewards](./rewards.md#several-boxes-per-drop) for how loot works with several boxes.

### collect

| Option | Default | Meaning |
|--------|---------|---------|
| `collect.duration` | `20` | Seconds of looting, per box. |
| `collect.animation` | `{ dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 }` | Animation during the progress bar. `{ dict, clip, flag }` or `{ scenario = 'WORLD_HUMAN_...' }`. `false` = none. |
| `collect.canCancel` | `true` | The player can cancel with the interaction key or the progress bar's cancel key. |
| `collect.disable` | `{ move = true, car = true, combat = true }` | Controls blocked while looting. |

See [Access and interaction](./access-and-interaction.md#looting) for the full loot flow.

### access

| Option | Default | Meaning |
|--------|---------|---------|
| `access` | see below | Who may loot. `false` = everyone. |
| `access.jobs` | `nil` | Allowed jobs. `nil` = no job rule. |
| `access.onDutyOnly` | `false` | With `jobs`: only players on duty. |
| `access.blacklistJobs` | `{ 'police', 'ambulance' }` | Jobs that can never loot. |
| `access.gangs` | `nil` | Allowed gangs (Qbox only). |
| `access.requiredItem` | `nil` | An item the player must carry, for example `{ name = 'lockpick', remove = false }`. |

The formats and examples are on [Access and interaction](./access-and-interaction.md#who-may-loot).

### rewards

| Option | Default | Meaning |
|--------|---------|---------|
| `rewards` | `{}` | The loot table. See [Rewards](./rewards.md). |

## Interaction

`Config.Interaction` sets how players start looting. Details are on [Access and interaction](./access-and-interaction.md#key-or-target).

| Option | Default | Meaning |
|--------|---------|---------|
| `method` | `'key'` | `'key'` (press a key near the crate) or `'target'` (ox_target or qb-target through di_core). |
| `key` | `38` | Control id of the key, `38` is `E`. See the [FiveM controls list](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | `'E'` | Key name shown in the prompt and the progress bar. |
| `cancelWithKey` | `true` | Pressing the key again cancels the loot (where the crate's `collect.canCancel` allows it). |
| `radius` | `2.5` | Metres around the crate where the prompt or target option appears. |
| `targetIcon` | `'fa-solid fa-parachute-box'` | Icon of the target option. |

## Security

`Config.Security` holds the server checks against cheaters. Only change them if you know why.

| Option | Default | Meaning |
|--------|---------|---------|
| `rangeXY` | `8.0` | Horizontal metres from the box where a loot is accepted. |
| `heightSlack` | `10.0` | Metres below the box, and above the fall height, that are still accepted. |
| `channelSlack` | `1000` | Milliseconds a loot may be shorter than its duration (network latency). |
| `channelLate` | `10000` | Milliseconds a loot may be longer than its duration (animation load, lag). |
| `blockInVehicle` | `true` | No looting from a vehicle. |
| `blockWhenDead` | `true` | No looting while dead or in last stand. |
| `checkInterval` | `1000` | Milliseconds between the server's checks that a looter stays at the box. |

## Blip

`Config.Blip` sets the map marker. Each drop gets one blip at its target position.

| Option | Default | Meaning |
|--------|---------|---------|
| `enabled` | `true` | Show a blip. |
| `sprite` | `94` | Blip sprite. |
| `color` | `1` | Blip colour. |
| `scale` | `0.9` | Blip size. |
| `shortRange` | `false` | `true` shows the blip only when the player is close. |
| `radius` | `75.0` | Metres of the area circle around the drop. `0` = no circle. |
| `radiusColor` | `1` | Colour of the area circle. |
| `radiusAlpha` | `90` | Opacity of the area circle. |

## Smoke

`Config.Flare` sets the red smoke on every landed box. Call items use the same effect for their signal.

| Option | Default | Meaning |
|--------|---------|---------|
| `enabled` | `true` | Show the smoke. `false` also turns off the signal smoke of call items. |
| `asset` | `'core'` | Particle asset. |
| `effect` | `'exp_grd_flare'` | Particle effect. |
| `scale` | `1.0` | Size of the effect. |

## Announcement

`Config.Announce` sends a message to every player when a crate starts to fall.

| Option | Default | Meaning |
|--------|---------|---------|
| `enabled` | `true` | Send the announcement. |
| `showStreet` | `true` | Add the street name of the landing spot. |
| `type` | `'inform'` | Notification type. |
| `duration` | `10000` | Milliseconds the notification stays. |

With a delay (from the command, an automatic drop or a call item), the announcement comes when the fall starts, not when the drop is requested.

## Other sections

- `Config.AutoSpawn` and `Config.Commands`: see [Commands](./commands.md).
- `Config.CallItemDefaults` and `Config.CallItems`: see [Call items](./call-items.md).
