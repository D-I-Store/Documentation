---
order: 1
---

# Replacing your bank

Banking replaces the bank your framework ships with. Both use the same ATMs, so the player side of the old bank has to be turned off. Otherwise players get two prompts at every machine.

## Qbox: Renewed-Banking

> [!IMPORTANT]
> Do not stop Renewed-Banking. Qbox keeps the money of jobs and gangs (society accounts) in it: `qbx_core` pays salaries from them, and `qbx_police`, `qbx_ambulancejob` and `qbx_vehicleshop` book fines, bills and sales into them.

Keep it running and turn off only its ATMs and tellers. At the end of `Renewed-Banking/config.lua`, add:

```lua
-- di_banking is the bank for players now. Renewed-Banking keeps running for the
-- society accounts.
Config.atms = {}
Config.peds = {}
```

Restart Renewed-Banking and Banking. Renewed-Banking keeps the society accounts and its exports; players only see Banking.

> [!NOTE]
> Bosses who manage their society account through Renewed-Banking's own screen lose that screen with its tellers. Manage the society money through your boss menu (`qbx_management`) instead.

## ESX: esx_banking

Nothing else depends on `esx_banking`, so it can go. Stop it in your `server.cfg`, or remove its folder from `resources`:

```bash
# ensure esx_banking
```

If `esx_banking` sits in a folder that is started as a whole (such as `[esx_addons]`), move `esx_banking` out of that folder.

The money of jobs (`esx_society`) is not affected.

## Other bank scripts

Any other bank (okokBanking, qb-banking, a paid one) is turned off the same way: stop it, or remove its ATM and counter interactions if other resources need its exports.

## What carries over

- **Balances:** yes. Banking does not keep balances of its own: it reads and moves the framework's `cash` and `bank` accounts, so every player keeps their money.
- **Places:** yes. The banks keep their counters, tellers and blips, taken from esx_banking on ESX and from Renewed-Banking on Qbox ([Counters](./configuration.md#counters)). Every ATM of the map works, as before.
- **History:** no. Banking starts its own history; old transactions stay in the old bank's tables.
- **Account numbers:** no. Every character gets a new 7-digit bank ID on first use.

## Money from other scripts

Salaries, shops and fines keep working: they change the framework's bank account, which Banking shows. They do not appear in Banking's history unless the script adds a line with the export `AddHistory` (see [Customization](./customization.md#server-exports)).
