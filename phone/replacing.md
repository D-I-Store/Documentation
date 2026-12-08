---
order: 1
---

# Replacing your phone

Phone replaces the phone your server has now. Two phones on one server use the same item, key and command, and both answer. Turn the old one off before you start `di_phone`.

## Qbox: npwd

The official Qbox server template ships npwd with its Qbox bridge and two npwd apps. Stop all of them in your `server.cfg`:

```bash
# ensure [npwd-apps]
# ensure qbx_npwd
# ensure npwd
```

If they sit in a folder that is started as a whole, move them out of that folder. The `set npwd:...`, `SCREENSHOT_BASIC_TOKEN` and `NPWD_AUDIO_TOKEN` lines of the template are only read by npwd and can stay or go.

What else uses npwd:

- **ox_inventory:** the `phone` item opens npwd, see [The phone item](#the-phone-item). Change it, or the item does nothing.
- **qbx_vehicleshop:** asks the buyer to confirm a vehicle trade through an npwd notification. Without npwd it asks in a dialog instead. Nothing to change.
- **qbx_core:** `characterDataTables` in `qbx_core/config/server.lua` lists npwd's tables, so they are cleared when a character is deleted. The lines do no harm without npwd.

> [!TIP]
> Qbox gives every character a phone number of its own (`charinfo.phone`), and npwd shows that number. Set `Config.Number.fromFramework = true` before the first start, and every character keeps the number they had. See [Numbers](#numbers).

## QBCore: qb-phone

The official QBCore server recipe ships qb-phone in the `[qb]` folder, and its `server.cfg` starts that whole folder (`ensure [qb]`). Move `qb-phone` into a folder that is not started, for example `resources/[disabled]`, and restart the server.

What else uses qb-phone:

- **qb-inventory:** QBCore's `phone` item is not usable in the inventory screen, see [The phone item](#the-phone-item).
- **qb-policejob and qb-ambulancejob:** qb-policejob sends police alerts and mails to qb-phone, qb-ambulancejob sends mails. A fine of `/bill` that the player cannot pay at once becomes a qb-phone invoice. Without qb-phone none of these arrive.
- **qb-radialmenu:** its **Give Contact Details** item asks qb-phone and does nothing without it.
- **qb-weapons:** sends a mail through qb-phone when a weapon repair is done. Without qb-phone the server console shows an error at that moment. The repair itself works.
- **qb-core:** deletes qb-phone's tables with a character. That does no harm without qb-phone.

> [!TIP]
> QBCore gives every character a phone number of its own (`charinfo.phone`), and qb-phone shows that number. Set `Config.Number.fromFramework = true` before the first start, and every character keeps the number they had. See [Numbers](#numbers).

## ESX

The official ESX Legacy template ships no phone. If you added one (gcphone, esx_phone, qs-smartphone, lb-phone, ...), stop it in your `server.cfg` or remove its folder from `resources`. Check its documentation for resources that need its exports, and turn their phone parts off as well.

ESX also has no `phone` item by default, see [The phone item](#the-phone-item).

## Other phone scripts

Turn off any other phone the same way: stop it, remove its item and its key, and check which resources call its exports.

## The phone item

By default a player needs an item called `phone` (`Config.Open.item`). Using it takes the phone out and puts it away. `Config.Open.item = false` gives every player a phone without an item.

### ox_inventory

The `phone` item of ox_inventory (in `ox_inventory/data/items.lua`) is made for npwd: `consume = 0` makes ox_inventory run its own client action, which toggles npwd, and the item never reaches the phone. Replace the item with:

```lua
['phone'] = {
    label = 'Phone',
    weight = 190,
    stack = false,
    close = true,
},
```

Restart ox_inventory and the phone afterwards. The key and the command work without this change.

### qb-inventory (QBCore)

QBCore already has a `phone` item, but it is marked `useable = false`: qb-inventory's screen does not use it, only the hotbar keys do. In `qb-core/shared/items.lua` set `useable = true` on the `phone` line (and `shouldClose = true`, so the inventory closes when the phone comes out):

```lua
phone = { name = 'phone', label = 'Phone', weight = 700, type = 'item', image = 'phone.png', unique = true, useable = true, shouldClose = true, description = 'Neat phone ya got there' },
```

Restart the server afterwards. The key and the command work without this change.

### ESX default inventory

In your database:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('phone', 'Phone', 1, 0, 1);
```

Restart the server afterwards: ESX reads its items at the start.

### qs-inventory and others

Add an item `phone` the way your inventory documents it, or put the name of your phone item into `Config.Open.item`. The phone registers the item as usable with your framework through di_core.

### Phones as items with metadata

Some servers give every phone its own number on the item. The phone keeps one number per character, not per item. To check for your own item or its metadata, change `Open.HasPhone` (see [Customization](./customization.md#server-hooks)).

## Numbers

Every character gets a number the first time the phone loads them, and keeps it. Where it comes from, in this order:

1. `Open.NewNumber` in `server/open.lua`, when you fill it in.
2. With `Config.Number.fromFramework = true`: the number Qbox or QBCore gave the character (`charinfo.phone`).
3. A random free number from `Config.Number.prefix` and `digits`.

A number is never given twice: when another character has it already, the character gets a random free number instead. The numbers of Qbox and QBCore have ten digits, so also set the look to ten digits, for example:

```lua
Config.Number.fromFramework = true
Config.Number.format = '###-###-####'
```

A number that does not fit the format is shown as its digits.

> [!IMPORTANT]
> A character who already has a number in the phone keeps it. `fromFramework` and `Open.NewNumber` only decide the number of a character the phone has not seen yet. Set them before the first start.

### Other scripts that show a number

Scripts that read the framework's number (for example the contact of a [Lifeinvader](../lifeinvader/README.md) ad on Qbox or QBCore) show the same number as the phone only with `fromFramework = true`. Otherwise point them at the phone's number with the export:

```lua
local number = exports.di_phone:GetPhoneNumber(source)  -- "555-0142", or nil
```

For di_lifeinvader, that is its `Open.GetPhoneNumber` hook:

```lua
function Open.GetPhoneNumber(src, player)
    return exports.di_phone:GetPhoneNumber(src)
end
```

## What carries over

- **Numbers:** on Qbox and QBCore, yes with `Config.Number.fromFramework = true` (see above). Other phones keep their numbers in their own tables: fill `Open.NewNumber` to read them there.
- **Contacts, messages, calls, notes, photos, posts:** no. The phone starts with empty tables of its own. The old phone's data stays in its tables.
- **Bank money:** yes. The Bank app shows the framework's bank account, so every player keeps their money.
- **Vehicles, houses and jobs:** yes. The Overview and Faction apps read them from your framework and your scripts.

## Deleted characters

When a character is deleted, its phone data should go with it: otherwise a new character can end up with the old contacts, notes or photos.

**Qbox:** qbx_core clears the tables listed in `characterDataTables` (`qbx_core/config/server.lua`). Add the phone's tables to that list:

```lua
characterDataTables = {
    -- ... the lines that are already there
    {'di_phone_phones', 'identifier'},
    {'di_phone_contacts', 'owner'},
    {'di_phone_calls', 'owner'},
    {'di_phone_notes', 'owner'},
    {'di_phone_gallery', 'owner'},
    {'di_phone_bank', 'owner'},
    {'di_phone_faction', 'owner'},
    {'di_phone_radio', 'owner'},
    {'di_phone_picta_profiles', 'owner'},
    {'di_phone_squawk_profiles', 'owner'},
    {'di_phone_amora_profiles', 'owner'},
    {'di_phone_amora_reports', 'target'},
    {'di_phone_amora_reports', 'reporter'},
    {'di_phone_amora_blocks', 'a'},
    {'di_phone_amora_blocks', 'b'},
    {'di_phone_shade_members', 'owner'},
    {'di_phone_shade_messages', 'owner'},
},
```

**QBCore:** qb-core deletes a character from a fixed list of tables, and only by their `citizenid` column (`playertables` in `qb-core/server/player.lua`). The phone's tables use other columns, so they cannot be added there. Every new character gets a new citizenid, so it never inherits phone data. The rows of a deleted character stay in the tables without harm.

**ESX:** esx_multicharacter clears every table with an `identifier` or `owner` column on its own. It looks for those tables when it starts, so restart the server once after the phone has made its tables. Amora's reports and blocks use other columns and stay: a new character in the same slot keeps them until staff dismiss the reports.
