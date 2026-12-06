---
order: 12
icon: i-lucide-landmark
---

# Banking

Banking (`di_banking`) is the FLEECA bank for your server: deposit, withdraw, send money to another player's bank ID and the transaction history, in one screen at every ATM and bank counter of the map. It replaces the bank your framework ships with.

## Features

- The FLEECA bank screen: balance card, bank ID card, account management, send money and the transaction history.
- Deposit cash and withdraw it again, with quick amounts from $1,000 to $100,000 and a "Total" button.
- Transfers to a 7-digit bank ID. Every character gets one on first use.
- The history shows deposits, withdrawals and transfers, newest first, in the language set in `Config.Locale`.
- Every ATM of the map, and the counters of the eight banks with a teller and a blip, at the places your players know: Banking takes them from the bank your framework ships with (esx_banking on ESX, Renewed-Banking on Qbox).
- A short animation before the screen opens, cancellable: the character uses the ATM, or talks to the teller at a counter.
- Interaction by key or target (ox_target or qb-target).
- The server checks every request: the player must stand at the ATM or counter, be alive and have the money. A transfer that cannot be credited is booked back.
- The bank's name, the accent colour, the currency and the quick amounts are set in `config.lua`.
- English and German texts included, and you can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Banking stores bank IDs and the history in two tables of its own, created on the first start.

The money itself stays where your framework keeps it: Banking moves the `cash` and `bank` accounts through di_core.

> [!IMPORTANT]
> Standalone has no money of its own. Connect your money system in `di_core/custom/server.lua` with `DI.Standalone.getMoney`, `addMoney` and `removeMoney`, as described in [di_core: Standalone](../di_core/standalone.md#connecting-your-own-systems). Without them every balance is `0` and every deposit, withdrawal and transfer is refused.

## Installation

1. Turn off the player side of your current bank, as described in [Replacing your bank](./replacing.md). On Qbox, Renewed-Banking keeps running.
2. Put the resource into your `resources` folder. Keep the folder name `di_banking`.
3. Start it after `ox_lib`, `oxmysql` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_banking
```

4. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The bank screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Walk up to any ATM and press `E`. The character uses the machine for a moment, then the bank opens.
2. On **Account Management**, pick **Withdraw**, click `$1,000` and press **Withdraw**. The balance drops, your cash rises.
3. Your bank ID is on the white card. Give it to another player: on **Send Money** they enter it and an amount.
4. **Transaction History** lists everything you did.
5. `Escape` or the cross closes the bank.

## Pages

- [Replacing your bank](./replacing.md): what to turn off on Qbox and ESX.
- [Configuration](./configuration.md): the screen, features, limits, ATMs, counters and security.
- [Customization](./customization.md): languages, hooks, exports and the bank screen.
