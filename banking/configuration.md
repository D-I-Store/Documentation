---
order: 2
---

# Configuration

All settings of Banking are in `config.lua`: the screen, what the bank offers, the limits, the ATMs and counters, and security.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and in the bank screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 and server console. |

## The screen

```lua
Config.Look = {
    bankName = 'FLEECA',
    bankSuffix = 'Bank',
    accent = '#dcf140',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Meaning |
|--------|---------|
| `bankName`, `bankSuffix` | The title: `bankName` bold in the accent colour, `bankSuffix` next to it in white. For example `'MAZE'` and `'Bank'`. |
| `accent` | The colour of the balance card, the active tab, the buttons and the highlights. |
| `currency` | Shown before every amount. |
| `numberLocale` | How thousands are separated: `'en-US'` shows `1,000`, `'de-DE'` shows `1.000`. |

## What the bank offers

```lua
Config.Features = {
    deposit = true,
    withdraw = true,
    transfer = true,
    history = true,
}
```

`false` hides that tab or page everywhere. With `deposit` and `withdraw` both off, the **Account Management** page disappears.

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.CloseAfter` | `{ deposit = true, withdraw = true, transfer = false }` | The screen closes after a successful deposit, withdrawal or transfer. The notification still shows what happened. `false` keeps it open with the new balance. |
| `Config.QuickAmounts` | `{ 1000, 5000, 10000, 50000, 100000 }` | The quick buttons on the deposit and withdraw tab. A **Total** button follows them: all cash to deposit, the whole balance to withdraw. |
| `Config.MaxAmount` | `10000000` | The most one deposit, withdrawal or transfer moves. |
| `Config.HistoryShown` | `50` | Transactions shown in the history. |
| `Config.HistoryKept` | `100` | Transactions kept per character in the database. Older ones are deleted. |

## Transfers

```lua
Config.Transfer = {
    notifyRecipient = true,
    senderName = 'character',
}
```

| Option | Meaning |
|--------|---------|
| `notifyRecipient` | The recipient gets a notification with the sender and the amount. |
| `senderName` | Who the notification names: `'character'` (the sender's character name) or `'bankId'` (their bank ID). |

> [!NOTE]
> The recipient must be online with their character loaded, because the framework can only change the money of a loaded character. A transfer to someone offline answers "The recipient isn't online." and moves nothing.

## ATMs

```lua
Config.Atms = {
    enabled = true,
    models = { 'prop_atm_01', 'prop_atm_02', 'prop_atm_03', 'prop_fleeca_atm' },
    range = 1.5,
    allow = { deposit = true, withdraw = true, transfer = true, history = true },
}
```

Every machine of the map with one of these models opens the bank. `range` is how close the player must stand. `allow` limits what a machine offers, for example `deposit = false` for withdraw-only machines. The counters still offer everything in `Config.Features`.

## Counters

With `preset = 'auto'`, Banking takes the counters, tellers and blips of the bank your framework ships with:

| Framework | Preset | Counters |
|-----------|--------|----------|
| ESX | `esx` | the eight banks of esx_banking, with its bank employee as teller and its blip colour |
| QBCore | `qbcore` | the eight banks of qb-banking, with its blip. qb-banking has no tellers, so each counter gets one |
| Qbox, standalone | `qbox` | the eight banks of Renewed-Banking, with its tellers and blip colour |

```lua
Config.Branches = {
    enabled = true,
    preset = 'auto',
    range = 3.0,
    targetRadius = 1.0,
    blip = { enabled = true, sprite = nil, color = nil, scale = nil, shortRange = true },
    tellers = {
        enabled = true,
        scenario = 'PROP_HUMAN_STAND_IMPATIENT',
        spawnDistance = 60.0,
    },
}
```

| Option | Meaning |
|--------|---------|
| `preset` | `'auto'`, `'esx'`, `'qbox'`, `'qbcore'` or `'custom'` (your own list). |
| `range` | Metres from the teller where the bank opens. The player stands across the counter. |
| `targetRadius` | Target mode only: the size in metres of the spot around the teller that the player aims at. The option still shows only within `range` of the teller. |
| `blip` | The map blip of every counter. Values left at `nil` come from the preset. Set one to change it for every counter ([blips](https://docs.fivem.net/docs/game-references/blips/)). |
| `tellers` | The teller behind each counter: `enabled`, the idle `scenario`, and from how far away it appears. |

`Config.BranchPresets` holds the counters of each preset, one entry per counter: an `id`, a `name`, where the teller stands (`vec4` with the heading) and the teller's model. `teller = false` leaves that counter without one.

### Your own counters

Set `preset = 'custom'` and fill `Config.BranchPresets.custom`:

```lua
Config.Branches.preset = 'custom'

Config.BranchPresets.custom = {
    blip = { sprite = 108, color = 2, scale = 0.8 },
    list = {
        { id = 'maze_bank', name = 'Maze Bank Tower', coords = vec4(-75.0, -826.5, 243.4, 70.0), teller = 'u_m_m_bankman' },
    },
}
```

## Opening animation

```lua
Config.OpenAnimation = {
    enabled = false,
    atmScenario = 'PROP_HUMAN_ATM',
    branchScenario = 'WORLD_HUMAN_HANG_OUT_STREET',
    duration = { 3000, 5000 },
    canCancel = true,
}
```

By default the screen opens at once when the player presses the key. With `enabled = true` the player first uses the cash machine or talks to the teller for a random time between the two durations (milliseconds), with a progress bar from di_core's `Config.UI`. Cancelling it opens nothing. A scenario set to `false` plays no animation there, only the bar.

| Option | Meaning |
|--------|---------|
| `atmScenario` | The animation at a cash machine. |
| `branchScenario` | The animation at a counter, while the player talks to the teller. |

Both take a GTA scenario name, such as `WORLD_HUMAN_STAND_IMPATIENT`. `false` plays no animation at that kind of spot, only the bar.

A dead or downed player gets "You can't use the bank right now." before any animation starts (`OpenClient.IsDead`, see [Customization](./customization.md#client-hooks)).

## Interaction

Set in `Config.Interaction`:

| Option | Default | Meaning |
|--------|---------|---------|
| `method` | `'key'` | `'key'` (press a key at the machine or counter) or `'target'` (ox_target or qb-target through di_core). |
| `key` | `38` | Control id of the key, `38` is `E`. See the [FiveM controls list](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | `'E'` | Key name shown in the prompt. |
| `atmIcon`, `branchIcon` | `'fa-solid fa-credit-card'`, `'fa-solid fa-building-columns'` | Icons of the target options. |

In target mode the option shows within the same distance as the key prompt: `Config.Atms.range` from the machine, `Config.Branches.range` from the teller. ox_target and qb-target measure their own distance from the point the player aims at, so Banking checks the real distance itself.

## Security

```lua
Config.Security = {
    rangeTolerance = 1.5,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

The server checks every request on its own:

- The player stands at the ATM or counter the bank was opened at (its range plus `rangeTolerance`), is alive and has a character loaded. Walking further away closes the screen. The game and the server use the same distance.
- The amount is a whole number from 1 to `Config.MaxAmount`, and the player has it.
- A spot only does what it offers (`Config.Features`, `Config.Atms.allow`).
- One request at a time per player. `burst` requests at once, refilled by `perSecond`.
- A transfer goes to the character the bank ID belongs to. If the recipient switched character meanwhile, the transfer is refused with "The recipient isn't online." and moves nothing.
- A transfer takes the money first and credits it second. If the credit is refused, the money goes back.

A player who sends more than `invalidLimit` malformed requests within `invalidWindow` seconds is ignored for that long. Malformed means a request the bank screen never sends:

- opening the bank at a counter that is not in the config, at an ATM without a readable position, or at a kind of spot that is turned off,
- a deposit, withdrawal or transfer refused because its amount is not a finite number (text, nothing, infinity),
- a transfer whose bank ID is neither text nor a number, is longer than 32 characters or does not have 7 digits.

Refusals in normal use do not count: an amount below 1 or above `Config.MaxAmount`, not enough money, an unknown bank ID, a recipient who is offline.

When the bank refuses to open, the player always sees why (for example "You can't use the bank right now." while downed, or "Please wait a moment." after too many requests) and can try again at once.

An ATM's position comes from the player's game, because the server does not know the props of the map. The server holds the player to that position on every request.

## Database

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Database.accounts` | `'di_banking_accounts'` | One row per character: the bank ID. |
| `Config.Database.transactions` | `'di_banking_transactions'` | The history. |

Both tables are created on the first start. Change the names only before that.

### Deleted characters

A bank ID and its history belong to the character's identifier (Qbox and QBCore: the citizen ID, ESX: `char1:license` and so on).

- **ESX:** a character's identifier is its slot, so a new character in a freed slot gets the same identifier. When es_extended loads a brand-new character, Banking deletes the bank ID and history still stored under its identifier. The new character starts with a new bank ID and an empty history. `esx_multicharacter` also deletes both rows when a character is deleted: it clears every table with an `identifier` column that existed when it started, so Banking's tables count from the second server start on.
- **Qbox:** every new character gets a new random citizen ID, so it does not inherit a bank. The rows of a deleted character stay in the tables without harm. To delete them too, add `{'di_banking_accounts', 'identifier'}` and `{'di_banking_transactions', 'identifier'}` to `characterDataTables` in `qbx_core/config/server.lua` (with your names if you changed `Config.Database`).
- **QBCore:** every new character gets a new random citizen ID as well, so it does not inherit a bank. The rows of a deleted character stay in the tables without harm. qb-core's list of tables it clears on a delete is fixed in its code and only knows `citizenid` columns. To delete the rows too, call the export `ResetAccount` from your character script.
- **Other character scripts:** call the export `ResetAccount` when a character is deleted ([Customization](./customization.md#server-exports)).
