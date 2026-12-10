---
order: 5
---

# Selftest

The selftest checks every `di_core` function and event against your running server. Run it after you install `di_core`, after you change the framework, inventory or target, and before you report a problem.

## Running the test

Join the server and type in the chat:

```bash
/dicore_selftest
```

In the F8 console, type it without the slash: `dicore_selftest`.

- Run it in-game. The test needs a player with a loaded character. From the server console it only prints `Run /dicore_selftest in-game, it needs a player.`
- The command needs the ace `command.dicore_selftest`. Admins usually have it, because the default Qbox, QBCore and ESX `server.cfg` files grant `command` to `group.admin`. To allow it explicitly:

```bash
add_ace group.admin command.dicore_selftest allow
```

The test item comes from `Config.SelfTest.item` (default `'water'`). It must exist in your inventory. When it does not and `water_bottle` exists (the name in QBCore's default items), the test uses `water_bottle`. See [Configuration](./configuration.md#selftest).

> [!CAUTION]
> The test changes your character for a moment and sets everything back afterwards: it adds and removes `1` cash and `1` bank, sets cash to `+5` and back, adds and removes `1` black money when black money is an inventory item (one bag of marked bills worth `1` on QBCore), toggles your duty and back, writes and clears the metadata key `di_core_selftest`, adds and removes one test item, and creates and removes a target zone where you stand. Run it on a test character, not on a player's character.

## What it checks

| Area | Checks |
|------|--------|
| Detection | A framework and an inventory were detected. |
| Player | `GetPlayer`, `GetRawPlayer`, `GetIdentifier`, `GetName`, `GetCharInfo`, `GetPlayerByIdentifier`, `GetOfflinePlayer` (online path), the player is in `GetPlayers`, `IsLoaded`. |
| Jobs | `GetJob`, `HasJob` in all three filter forms, `HasJob` rejects a job you do not have, `GetJobs` and `DoesJobExist` contain your job and grade, `GetPlayersByJob` finds you. |
| Duty | `SetDuty` toggles your duty and back, and `dutyChanged` fired. Skipped when your job is `unemployed`. |
| Gangs | On Qbox and QBCore: `GetGang`, `HasGang`, `GetGangs` is not empty. On ESX and standalone: `GetGang` returns `nil` and `SetGang` refuses. |
| Money | `AddMoney` and `RemoveMoney` round trips for `cash` and `bank`, `SetMoney` round trip for `cash`, `RemoveMoney` refuses an overdraft, `AddMoney` refuses a negative amount, an `AddMoney`/`RemoveMoney` round trip for `black` when it is an inventory item that exists, `GetAccounts`, and `moneyChanged` fired. |
| Metadata | `GetMetadata` returns a table, `SetMetadata`/`GetMetadata` round trip, and `metadataChanged` fired. |
| Items | `GetItemLabel`, `GetItems` contains the test item, `AddItem`/`RemoveItem` round trip, `GetInventory` shows the item, `HasItem`, `RemoveItem` refuses a missing amount, `CanCarryItem`. `FindItemSlot` and `ToolUsable` find the test item, `RegisterItems` leaves the known test item unchanged (skipped when the test item is unknown, so the selftest never creates an item), `GetItemImage` gives a path (none on the ESX default inventory), `Trunk` of no vehicle is `nil`. Skipped without an inventory. |
| Permissions | `IsAdmin` and `HasPermission` return a boolean. |
| Client | The client sees the same framework, inventory, identifier, job, duty, cash, black money (when it is an item) and item count as the server. `GetCharInfo`, `GetMetadata`, `GetRawPlayerData`, `HasJob` work on the client, and the client received `moneyChanged` events. |
| Target | A box zone can be added and removed. Skipped when no target resource runs. |

On standalone, the job checks are skipped when no `getJob` hook returns a job, and the money checks are skipped when your money hooks do not work. See [Standalone](./standalone.md).

## Reading the result

The result is printed to the **server console**, one line per check:

```bash
[di_core] selftest for player 1 (YourName)
  PASS framework detected | qbox
  PASS inventory detected | ox_inventory
  PASS GetPlayer | ABC12345 | John Doe
  PASS money cash +1/-1 | 500 -> 501 -> 500
  FAIL item water +1/-1 | 0 -> 0 -> 0
  ...
[di_core] 41/42 checks passed
```

- `PASS` (green) means the function works on your server. `FAIL` (red) means it does not.
- The text after `|` is the detail: the detected name, the value that was read, or the values of a round trip (`before -> during -> after`).
- The last line counts the passed checks. It is green when all checks passed and red otherwise.
- You also get an in-game notification with the same count, titled `di_core selftest`.

A check named `... (skipped)` always passes. It means the feature does not exist on your server, for example `client target: none running (optional, skipped)`.

If the test itself breaks, you see `FAIL selftest crashed` with the error as detail.

## Common failures

| Failure | What to check |
|---------|---------------|
| `framework detected` or `inventory detected` | Start order in `server.cfg`: the framework and the inventory must start before `di_core`. See [Getting started](../getting-started/README.md#start-order-in-servercfg). |
| `GetItems contains test item`, `item ... +1/-1` | `Config.SelfTest.item` must be an item that exists in your inventory, and your character must be able to carry one more. |
| `client answered` | The client did not answer the test. Check the F8 console for errors. |
| `client target zone add/remove` | The target resource raised an error. The detail shows it. |

> [!NOTE]
> On a standalone server, some checks currently report `FAIL` although `di_core` works as described on [Standalone](./standalone.md): `inventory detected` when no inventory resource runs, and `metadataChanged event`, because standalone fires no change events. With money or job hooks connected, `moneyChanged event` and `dutyChanged event` fail for the same reason.
