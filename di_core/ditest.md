---
order: 6
---

# Built-in tests

Every D.I-Store script brings its own checks. `/ditest` runs them on the server and in your game, one script after the other, and prints one result. Run it after you install or update scripts, after you change the framework or inventory, and before you report a problem.

## Running the tests

Join the server and type in the chat:

| Command | What runs |
|---------|-----------|
| `/ditest` | The checks of every running script that brings checks. They only read, nothing changes. |
| `/ditest di_banking` | The checks of one script. |
| `/ditest full` | Also the checks that change something and put it back. See [Full runs](#full-runs). |
| `/ditest verbose` | Also prints every passed check, not only failures and skips. |

You can combine the words: `/ditest di_garage full verbose`.

In the server console, type it without the slash and add the player id for the checks in the game: `ditest all 1`. Without a player id, only the server checks run.

The command needs the ace `command.ditest`:

```bash
add_ace group.admin command.ditest allow
```

## How a run works

- The scripts run one after the other. For each script, its server checks run first, then its checks in your game. A check that moves your character or counts your money never runs at the same time as another.
- A script has up to 90 seconds per side. A side that does not answer in time shows `FAIL server: no answer within 90 s` (or `client`).
- Every script also gets these checks:
  - its dependencies are started;
  - the fxmanifest names a version;
  - `locales/de.lua` has every English text, no extra text, and keeps the `%s` and `%d` of English;
  - no text uses the long dash;
  - the screen file (`ui_page`) exists, when the script has a screen.

## Full runs

> [!CAUTION]
> Run `full` only on a test server, never on a live server with players. A full run changes things for a moment and puts them back:
>
> - money and items of your character;
> - rows in the script's own database tables;
> - vehicles, props and doors it spawns;
> - your character's position: some checks walk you to a keypad, a garage or a shop.
>
> If a run is cut off (the game crashes or you disconnect), something may stay changed.

Checks in your game may call helpers on the server, for example to give a test item and take it back. These helpers only answer during a full run, only for the player of that run, and only with the secret of that run. Outside a run, nobody can reach them.

## Reading the result

The result is printed to the **server console**:

```bash
[ditest] run 12 | di_storage | player 1 (YourName) | full
  di_storage             250 passed    0 failed    1 skipped
    SKIP client built-in: screen file | no ui_page
[ditest] 250 passed, 0 failed, 1 skipped
```

- One line per script with its counts. Below it, every `FAIL` and `SKIP` with the side (`server` or `client`), the test, the check and the detail after `|`.
- `SKIP` means the check did not run, and the detail says why: the feature is not on your server, the script ships without content for it, or the check only runs with `full`.
- `without checks:` lists running D.I-Store scripts that bring no checks.
- The last line counts all checks. It is green when nothing failed.

In the game you get a notification with the counts, and the F8 console shows the failures (up to 60). The whole report, every check included, is saved to `resources/di_core/ditest-report.json`.

## Writing checks for your own script

The kit is `di_core/selftest.lua`. Load it in your `fxmanifest.lua` right after `@di_core/import.lua`:

```lua
shared_scripts { '@ox_lib/init.lua', '@di_core/import.lua', '@di_core/selftest.lua', 'config.lua' }
server_scripts { 'server/main.lua', 'selftest/server.lua' }
client_scripts { 'client/main.lua', 'selftest/client.lua' }
```

Then add tests in `selftest/server.lua` or `selftest/client.lua`:

```lua
Selftest.Add('prices', function(t)
    t.eq(Shop.Price(2, 10), 20, 'two items at 10')
end)

-- full: only in a full run; player: needs a player
Selftest.Add('buy an item', function(t)
    local ok, count = t.server('give', 'water', 1)
    t.ok(ok and count == 1, 'the server gave the item')
end, { full = true, player = true })
```

On the server, name the helpers your client tests may call:

```lua
Selftest.Helper('give', function(src, item, amount)
    DI.AddItem(src, item, amount)
    return DI.GetItemCount(src, item)
end)
```

| Function | Passes when |
|----------|-------------|
| `t.ok(cond, label, detail)` | `cond` is true. |
| `t.eq(actual, expected, label)` | Both are equal. Tables are compared by content. |
| `t.near(actual, expected, tolerance, label)` | The number is within the tolerance. |
| `t.type(value, kind, label)` | `type(value)` is `kind`, for example `'vector3'`. |
| `t.coords(value, label, withHeading)` | The value is a `vector3` (or `vector4`) on the map. |
| `t.wait(fn, ms, label)` | `fn()` turns true within `ms`. |
| `t.pass(label)`, `t.fail(label, detail)`, `t.skip(label, reason)` | Always pass, fail or skip. |
| `t.table(name, columns)` | Server: the database table has these columns. |
| `t.item(name)` | Server: the inventory knows the item. |
| `t.model(model)`, `t.screen()` | Client: the game can load the model; the screen file exists. |
| `t.server(name, ...)` | Client: calls a helper. Returns `ok` and the helper's values. |

`t.full` is true in a full run, and on the server `t.player` is the player of the run (or `nil`). A test runs in a thread, so it may wait. Put back everything it changes, also when it fails: wrap the steps in `pcall` and clean up after it.

A script that runs without `di_core` loads the kit only when `di_core` is installed:

```lua
if GetResourceState('di_core') == 'missing' then return end
local kit = LoadResourceFile('di_core', 'selftest.lua')
local loadKit = kit and load(kit, '@di_core/selftest.lua')
if not loadKit then return end
loadKit()
```

The older `/dicore_selftest` still checks the functions of `di_core` itself. See [Selftest](./selftest.md).
