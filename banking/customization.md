---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Banking and change the bank screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and in the bank screen. |
| `server/open.lua` | Server hooks: extra rules before the bank opens or money moves, a callback per transaction, the death check. |
| `client/open.lua` | Client hooks: extra rule before the bank opens, the death check, the opening progress bar, the prompt, open and close callbacks. |
| `html/`, `web/` | The bank screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script. A fixed code sets the language for the bank only.

### Add a language

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts on the right.
3. Set `Config.Locale = 'fr'` in `config.lua`, or in di_core's `config.lua` for all scripts.
4. Restart `di_banking`.

Keep every `%s`: it is replaced with an amount, a bank ID or a name. A text you leave out shows in English. The bank screen takes its texts from the same file, so there is nothing to translate in `html/`.

The server writes the history lines when the screen opens, in the language set in `Config.Locale`. Every player sees them in that language, and changing it also changes the old lines.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanUseBank(src, point)` | Before the bank opens, after every built-in check. `point` is `{ kind = 'atm', position }` or `{ kind = 'branch', id }`. Return `false` and a message to refuse. |
| `Open.CanMoveMoney(src, action, amount, target)` | Before a deposit, withdrawal or transfer. `action` is `'deposit'`, `'withdraw'` or `'transfer'`. `target` is the recipient's server id for a transfer. Return `false` and a message to refuse. |
| `Open.OnTransaction(src, data)` | After money moved, for your logs or a Discord webhook. `data` holds `action`, `amount`, `bankId` and, for a transfer, `targetSrc` and `targetBankId`. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. By default it checks the ped's health, the death metadata of Qbox and QBCore (`isdead`, `inlaststand`) and the `isDead` / `dead` state bags. If your death script uses another check, add it here and in `OpenClient.IsDead`. |

Example: no bank at night.

```lua
function Open.CanUseBank(src, point)
    local hour = os.date('*t').hour
    if hour < 6 then return false, 'The bank is closed until 6 am.' end
    return true
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpenBank(kind)` | Before the bank opens. Return `false` to block it, for example while handcuffed. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. Then the bank does not open, before any animation plays, and an open screen closes. The same checks as `Open.IsDead` on the server: change both together. |
| `OpenClient.Progress(options)` | The short bar before the screen ([Opening animation](./configuration.md#opening-animation)). Uses di_core's progress bar by default. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | The `[E] Use the ATM` prompt in key mode. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. `OnClose` also runs when `di_banking` stops while the screen is open. |

## Server exports

```lua
-- The player's bank ID as "XXX XXXX" (made on first use).
local bankId = exports.di_banking:GetBankId(source)

-- A line in the player's history, e.g. after your shop charged the card.
-- Negative = paid. It moves no money: charge with di_core first.
if DI.RemoveMoney(source, 'bank', 250, 'clothing store') then
    exports.di_banking:AddHistory(source, -250, 'Clothing store')
end

-- Whether the player has the bank screen open.
exports.di_banking:IsBankOpen(source)

-- Deletes a character's bank ID and history, e.g. when your character script deletes the
-- character. Takes the character's identifier (DI.GetIdentifier: Qbox and QBCore citizen ID,
-- ESX char1:license). The next use makes a new bank ID. Returns true when it worked.
exports.di_banking:ResetAccount(identifier)
```

On ESX and Qbox you do not need `ResetAccount` for deleted characters. On QBCore it removes the rows of a deleted character. See [Deleted characters](./configuration.md#deleted-characters).

## Client exports

```lua
exports.di_banking:IsBankOpen()  -- whether the screen is open
exports.di_banking:CloseBank()   -- closes it
```

## The bank screen

The screen is a small Vue app. `html/` holds the built files the game loads, `web/` the source. The name, the accent colour, the currency and the quick amounts come from `config.lua`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

The build writes `html/` again. `pnpm dev` opens the screen in a normal browser with sample data, so you can work on its look without the game.
