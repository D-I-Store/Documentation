---
order: 3
---

# Customization

Change the texts, add a language, use your own name and logo, hook your own code into Lifeinvader and change the screen itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks: extra rules before the screen opens and before an ad is taken, the phone number, charging and refunding, callbacks per placed and removed ad, the dead check. |
| `client/open.lua` | Client hooks: an extra rule before the screen opens, how a new ad is announced, the dead check, the prompt, open and close callbacks. |
| `images/` | Your own logo. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The screen gets its texts from the same file. To change the line under the name, change `tagline`:

```lua
tagline = 'Your ad, seen by the whole city.',
```

## Your own name and logo

The name in the head of the screen has a bold and a light part:

```lua
Config.Look = {
    name = 'City',
    nameSuffix = 'ads',
}
```

Both parts together ("Cityads") are the title of the notifications, the name of the blip and the reason on the bank statement. Leave `nameSuffix` empty (`''`) for a name in one weight.

For your own logo:

1. Put a square picture into the `images` folder, for example `images/my_logo.png`. PNG with a transparent background works best, at least 80 x 80 pixels.
2. Set `Config.Look.logo = 'images/my_logo.png'`.
3. Restart the resource.

`Config.Look.logo = false` shows no logo. An address that starts with `https://` or `http://` works too. The default logo is a megaphone in the accent colour.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanOpen(src, office)` | Before the screen opens, after every built-in check. `office` is the office's place in `Config.Offices`, or `nil` when the command opened the screen away from an office. Return `false` and a message to refuse. |
| `Open.CanPost(src, kind, text)` | Before an ad is taken and paid, after every built-in check. `kind` is `'request'` or `'offer'`, `text` is the ad as it will be shown. Return `false` and a message to refuse. |
| `Open.GetPhoneNumber(src, player)` | Returns the phone number an ad of this player shows, or `nil`. `player` is di_core's player. Change it for your phone script. |
| `Open.Charge(src, account, amount, reason)` | Takes the price of an ad. `account` is an entry of `Config.Payment`. Return `true` when paid, `false` to try the next account. |
| `Open.Refund(src, account, amount, reason)` | Gives the price back when the ad could not be stored after it was paid. Return `true` when given. |
| `Open.OnAd(src, ad)` | An ad went online, for your logs or a Discord webhook. |
| `Open.OnRemove(ad, by)` | An ad was taken off the list before its time ran out. `by` is the server id of the author who removed it, `'left'` when the author left the server (`Config.Ads.removeOnLeave`), `'cap'` when a newer ad pushed it out (`Config.Ads.maxActive`), `nil` for another script. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No screen and no ad then. Add your death script's check here if it uses its own, and the same in `OpenClient.IsDead`. |

What an error in a hook does:

- `Open.CanOpen`, `Open.CanPost`: the request is refused, before money moves.
- `Open.IsDead`: the player counts as dead, so the request is refused.
- `Open.GetPhoneNumber`: the ad shows the name instead (or no contact with `mode = 'phone'`).
- `Open.Charge`: the ad is refused and no other account is tried. The script cannot know whether your code took the money before it failed, so it prints a line that starts with `PAYMENT STATE UNKNOWN` and names the player, the account and the amount. Check that player by hand.
- `Open.OnAd`, `Open.OnRemove`: printed to the server console, nothing about the ad changes.

### The ad table

`Open.OnAd`, `Open.OnRemove` and the server exports give an ad as a table:

| Field | Content |
|-------|---------|
| `ad.id` | The number of the ad, counted up from 1 since the resource started. |
| `ad.kind` | `'request'` or `'offer'`: what the player chose with the switch at the top of the screen, or what `PostAd` was given. |
| `ad.text` | The cleaned text. |
| `ad.name` | The name the ad shows, or `nil` (`Config.Contact.showName`). |
| `ad.contact` | What the ad shows as contact, or `nil`. |
| `ad.contactKind` | `'phone'` or `'name'`. |
| `ad.at`, `ad.expires` | `os.time()` of the start and of the end. |
| `ad.author` | The character's identifier. |
| `ad.authorName`, `ad.authorSrc` | The character's name and the server id at the time the ad was placed. |
| `ad.price` | What was paid. `0` for a free ad. |
| `ad.account` | The account that paid, or `nil` for a free ad. |

Players only ever receive `id`, `kind`, `text`, `name`, `contact` and `contactKind`, in the list also the age, the time left and whether they may remove the ad. The identifier and the server id behind an ad never leave the server. With `showName = false` the name stays there too.

Example: only players with a job may place offers.

```lua
function Open.CanPost(src, kind, text)
    if kind == 'offer' and DI.HasJob(src, 'unemployed') then
        return false, 'You need a job to place an offer.'
    end
    return true
end
```

Example: every ad in a Discord channel.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.OnAd(src, ad)
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('**%s** by %s (%s): %s'):format(ad.kind, ad.authorName, ad.author, ad.text),
        -- Without this line an ad that says "@everyone" would ping your whole Discord.
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(office)` | Before the player asks for the screen. `office` is the office's place in `Config.Offices`, or `nil` away from one. Return `false` to block it. An error in a client hook is printed to the client console (F8): a failing `CanOpen` blocks, every other one is skipped. |
| `OpenClient.Announce(ad)` | A new ad went online: how this player is told about it. `ad` holds `id`, `kind`, `text`, `name`, `contact` and `contactKind`. A notification by default. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. The screen does not open then, and an open one closes. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The prompt at an office in key mode. di_core's text UI by default. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. |
| `OpenClient.CanReachByPhone()`, `OpenClient.CallNumber(number)`, `OpenClient.MessageNumber(number)` | The call and message buttons next to a phone number in the list. They show when `CanReachByPhone` returns `true`, by default when di_phone runs. A button closes the screen and opens the keypad with the number, or the chat with it. For another phone script, return `true` and open its call and chat there. |

Example: new ads as a chat message instead of a notification.

```lua
function OpenClient.Announce(ad)
    local title = Lifeinvader.Brand()
    local message = ad.contact and L('ad_with_contact', ad.text, ad.contact) or ad.text
    TriggerEvent('chat:addMessage', { color = { 244, 39, 40 }, args = { title, message } })
end
```

The text of an ad is plain: the server removed line breaks and everything a notification or a chat could read as markup.

## Exports

```lua
-- Client: like the command, for a radial menu or a phone app.
exports.di_lifeinvader:OpenAds()
exports.di_lifeinvader:CloseAds()
exports.di_lifeinvader:IsOpen()

-- Server: place an ad for a player, for example from your phone app.
local ok, ad = exports.di_lifeinvader:PostAd(source, 'offer', 'Fresh fish every morning at the pier.')

-- Server: the running ads, the oldest first.
local ads = exports.di_lifeinvader:GetAds()

-- Server: take an ad off the list. Returns true when it ran.
exports.di_lifeinvader:RemoveAd(ad.id)

-- Server: whether a player has the screen open.
exports.di_lifeinvader:IsOpen(source)
```

`PostAd` applies every rule of the screen: the text is cleaned and filtered, the price is the server's and is taken from the player, both cooldowns count and `Open.CanPost` runs. Only the office is skipped. The kind is `'request'` or `'offer'`.

It returns `true` and the ad (see [The ad table](#the-ad-table)). When the ad is refused, it returns `false`, the reason and the message in the server's language:

```lua
local ok, reason, message = exports.di_lifeinvader:PostAd(source, 'offer', text)
if not ok then
    -- reason: 'cooldown', 'board_busy', 'cant_pay', 'text_too_short', 'text_too_long',
    -- 'blocked_word', 'invalid_input', 'cannot_now', 'slow_down', 'internal',
    -- or the text your Open.CanPost hook returned ('not_available' when it gave none)
    print(message)
end
```

### Event

Whenever the running ads change (an ad is placed, removed or runs out), the server fires a local event without data. Other resources on the server can read `GetAds` again then; di_phone does this to show new ads at once:

```lua
AddEventHandler('di_lifeinvader:server:changed', function()
    local ads = exports.di_lifeinvader:GetAds()
end)
```

## The screen

The screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The name, the logo, the colours and the size come from `config.lua` and the texts from `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the screen in a normal browser with sample data. The top of `web/src/dev.ts` lists the addresses for each state, for example `?view=list&lang=de`. The font is Barlow (SIL Open Font License), bundled with the screen.
