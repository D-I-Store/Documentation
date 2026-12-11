---
order: 3
---

# The apps

What each app does for players, the limits that apply and what staff can do. The limits are set in `config.lua`, see [Configuration](./configuration.md). Every app checks its requests on the server: the page only says what the player wants.

## The phone itself

- **Lock screen:** the date, the clock and the newest banner. A click opens the home screen. Two buttons turn the flashlight on and off and open the Camera app. `Config.Look.lockScreen = false` skips it.
- **Home screen:** the apps of `Config.Apps`, four in a row, and the four apps of `Config.Dock` at the bottom. Red numbers on the icons count what is new: unread messages, new matches, new activity in Picta and Squawk, and unread messages in Shade.
- **Banners:** a message, a missed call, money received or a new dispatch call shows as a banner with the app's icon. A tap opens the app. Banners play the notification sound.
- **Calls:** a call that rings or runs shows over every app and skips the lock screen. While a call runs, the character holds the phone at the ear.

A player in flight mode gets no calls, messages or banners and cannot call or write. Messages sent to them meanwhile are waiting when they turn it off.

## Phone and Contacts

One app with three tabs: **Recents**, **Contacts** and **Keypad**. The Phone icon opens the keypad, the Contacts icon the contact list.

- **Keypad:** type a number and call it.
- **Recents:** every call, in and out, with a filter for missed calls. Lines can be deleted one by one or all at once. A character keeps `Config.Calls.history` calls.
- **Contacts:** first and last name, number, email and faction, with a search and the player's own card at the top. A saved name shows everywhere the number does: in calls, recents, chats and banners. A character keeps `Config.Contacts.max` contacts.
- From a contact or a number a player calls, opens the chat, sends their position as a message, or opens the Bank app with the contact's name filled in.

A call reaches a player who is online, holds a phone, has flight mode off and is not in another call. Otherwise the caller hears that the number cannot be reached, and the call shows as missed on the other side. A call rings `Config.Calls.ringSeconds` seconds. The voice goes through pma-voice: both players join a voice channel of their own for the call. With pma-voice, muting takes the player out of the call's voice channel until they unmute, so they hear nothing meanwhile either.

## Messages

Chats between two numbers, newest first, with a search.

- **Text:** up to `Config.Messages.maxLength` characters, with a short wait between two messages (`cooldown`).
- **Location:** the server reads where the player stands. A tap on the message sets the waypoint.
- **Photo:** a photo of the gallery. See [Photos](./photos.md).

A chat belongs to the two numbers. Deleting a chat hides it on one side only: the other side keeps it. Messages older than `keepDays` are deleted. A message to a number nobody has shows as sent, but nobody gets it (or it is refused with `refuseUnknown = true`).

Other scripts write to players with the `SendMessage` export, for example a mechanic who says the car is ready. See [Exports](./customization.md#server-exports).

## Notes

A list of notes with a title and a text, newest first, with a search. Going back saves the note. Every character keeps their own notes, up to `Config.Notes.maxNotes`.

## Settings

| Setting | What it does |
|---------|--------------|
| Personal information | Name, date of birth, gender, job, phone number and faction of the character, with a picture (`Open.GetAvatar`, the default face otherwise). |
| Airplane mode | No calls, messages or banners. |
| Notifications | `Off`: no banners and no notification sound. |
| Face ID | The Bank app opens with a short Face ID scan. |
| Sounds | The ringtone, the notification sound and the volume. |
| Wallpaper & lock screen | The pictures of the lock screen and the home screen. |

The settings are kept per character on the server.

## Bank

The character's bank balance, the name on the card and the list of transactions, with a search and a filter (withdrawal, deposit, incoming, outgoing).

**Transfer money:** the player types the receiver's first and last name and the amount. The server looks for the character with that name, online or not (`Config.Bank.offline`). A name that two characters share is refused with a hint to check the exact spelling. The amount must lie between `minTransfer` and `maxTransfer`, and a player may try `transfers` times within `window` seconds. The receiver gets a banner when online.

The list shows the phone's own transfers, the lines other scripts add with the `AddBankTransaction` export, and, while di_banking runs, the deposits, withdrawals and transfers made there.

## LifeInvader

The ads that run right now, newest first, with a filter for offers and requests. Each ad shows its text, its age and its contact. A button calls or writes to the number of the ad.

The ads come from di_lifeinvader. Placing an ad happens at its office or command, not on the phone. Without di_lifeinvader the app stays empty. For another ad script, see [Customization](./customization.md#lifeinvader).

## Dispatch

Emergency calls to the services of `Config.Dispatch.services`.

- **Every player:** picks a service, writes what happened and sends the call. The server adds the name, the number and the position. "Your calls" shows their own calls with their status: open, accepted (by whom) or done. A player waits `cooldown` seconds between two calls and has at most `maxOpen` open calls.
- **Members of a service:** switch to the work view of their service. It lists open, accepted and done calls. A member accepts a call, closes it when done, and sets a waypoint to it. Two members cannot accept one call. Members get a banner for every new call (`notifyMembers`).

Who is a member: the jobs of the service line, on duty when `duty = true` (`Open.IsDispatchMember`). Calls stay `keepMinutes` minutes and are kept in the server's memory only.

Other scripts send calls with the `SendDispatch` export, for example a robbery alarm. The [Police Tablet](../police-tablet/apps.md#dispatch) shows the same calls: a call accepted or closed on a tablet changes on every phone at once, and the other way round.

## Faction

The player's job, or on Qbox and QBCore their gang with `Config.Faction.source = 'gang'`: its name, picture and members, online members first. A tap on a member calls or writes to them.

**Manage:** a boss grade, or a member with the manage right, manages the members below their own rank:

- **Rank:** up to their own rank. The member gets a banner.
- **Payday:** an amount up to `maxPayday`, or empty for the pay of the rank. The phone stores it, your salary script pays it (`GetFactionPayday`).
- **Rights:** storage, bank and manage. The phone stores the storage and bank rights for your storage and bank scripts (`HasFactionRight`). The manage right opens the management page.
- **Dismiss:** moves the member to `dismissJob` (or `dismissGang`). The member gets a banner.

Online members change through the framework at once. Offline members change in the database on Qbox, QBCore and ESX (`Open.FactionSetGrade`, `Open.FactionDismiss`). On QBCore and ESX the change is written only while the member still has that job or gang. On standalone offline members cannot be changed.

## Radio

A frequency field with **Connect** and **Leave**, favourites and the way of talking.

- Frequencies lie between `Config.Radio.min` and `max`. Reserved ranges are open to their jobs or gangs only.
- **Push to talk:** the player holds pma-voice's radio key (left Alt by default). Voice activation is refused unless `voiceActivation = true`.
- The player is taken off the frequency when they die or are downed (`leaveOnDeath`), no longer hold a phone (`leaveWithoutPhone`), lose the job of a reserved range, or lose the radio item (`Config.Radio.item`). The server checks this every `checkSeconds`.

## Overview

Three lists: vehicles, houses and warehouses the player owns. Each entry has a waypoint button and a page with the people who hold a key.

| List | Where it comes from by default |
|------|-------------------------------|
| Vehicles | di_garage when it runs, else the `player_vehicles` table of Qbox and QBCore or ESX's `owned_vehicles`. The waypoint leads to the vehicle when it is out, to its garage when it is parked. An impounded vehicle gets no waypoint. On QBCore without di_garage, a vehicle with a depot price (`depotprice` above 0) or seized by the police (`state = 2`) counts as impounded. Without di_garage, a vehicle parked in a garage of qb-garages gets no waypoint ("The place is not known"): qb-garages tells other scripts nothing about its garages. |
| Houses | qbx_properties, qb-houses or esx_property, with the tenants and the vehicles in the house garage. |
| Warehouses | Nothing. There is no common warehouse script: fill `Open.OverviewWarehouses` with yours. |

**Keys:** on Qbox, the key holders of a house come from qbx_properties and those of a vehicle out in the world from qbx_vehiclekeys. On QBCore, the key holders of a house come from qb-houses, and those of a vehicle from qb-vehiclekeys (only players who are online). The owner takes a key back with **Remove**. Keys of esx_property and qb-houses are taken back at the house itself.

Every list can be read from your own scripts, see [Customization](./customization.md#overview).

## Export

What export buyers pay for goods right now: one row per good with its picture, name, an optional second line (for example where to sell it) and the price. The phone only shows the prices: buying and selling belong to an export script. By default the list comes from `Config.Export.items`, see [Configuration](./configuration.md#export). An export script hands its own prices through `Open.GetExportPrices`, see [Customization](./customization.md#export).

## Camera and Gallery

The Camera takes a photo of the game view with the back or the front camera, and the server uploads it. The Gallery shows the photos of the character, newest first. A photo can be viewed, sent to a contact or a number, or deleted. Photos already sent stay in their chats.

How the camera works and how to set up the upload: [Photos](./photos.md).

## Picta

A photo feed. A player first sets up a profile: a name, a handle (3 to 20 letters, digits, `_` or dots), a bio and a picture.

- **Feed:** posts of the people they follow, or of everyone (Discover). Posts load in pages while the player scrolls.
- **Post:** a photo of the gallery with a caption. Likes and comments.
- **Search:** people by name or @handle.
- **Activity:** likes, comments and new followers, with a banner.
- **Profile:** posts, followers and following.

The author deletes their own posts and comments. The owner of a post also deletes the comments under it.

## Squawk

Short posts every player reads. A profile has a display name, a handle (3 to 15 small letters, digits or `_`), a bio and a picture.

- **Home:** "For you" shows every post, "Following" the posts of the people a player follows.
- **Posts:** text up to `textMax` characters and one photo of the gallery. Replies, likes and reposts. `@handle` tells that profile, `#tag` makes a topic.
- **Search:** posts, #tags and people.
- **Activity:** replies, likes, reposts, mentions and new followers. The kinds of `Config.Squawk.banners` also show a banner.

The author deletes their own posts. Posts older than `keepDays` are deleted.

## Amora

A dating app. A player sets up a profile: photos from the gallery, name, age, who they are, whom they want to see and a few words about themselves.

- **Discover:** a stack of profiles, the most recently active first. Like or Nope. A passed profile comes back after `passDays`.
- **Matches:** two players who liked each other get a match and a chat. Only matches can write, and the phone number stays private.
- **Unmatch:** deletes the chat for both. They do not meet again.
- **Report:** fake profile, offensive content, spam or something else. The reporter never sees that profile again. With `reportsToHide` reports by different players, the profile is hidden until staff look at it.
- **Hide my profile:** nobody new sees it. Matches and chats stay.
- **Delete profile:** photos, matches and chats are deleted for good.

## Shade

Anonymous chat rooms.

- **New room:** a room with an optional name and a random six-character code. Whoever knows the code can join.
- **Alias:** every member writes under an alias the server makes ("Raven 47"), the same one every time they are in that room. Nobody sees a name or a number.
- Messages disappear after `Config.Shade.hours`. Banners for new messages never show the text.
- When the last member leaves, the room and its messages are deleted.
- Too many wrong codes within ten minutes (`joinAttempts`) and joining has to wait.

With `Config.Shade.item`, Shade needs an item, for example a burner SIM. Who wrote what still reaches `Open.Log` on the server, for staff.

## Staff

Staff are players with the ace `di_phone.staff` or di_core's admins (`Open.IsStaff`).

| App | What staff can do |
|-----|-------------------|
| Picta | Remove any post, any comment and any profile picture. |
| Squawk | Remove any post and any profile picture. Take a handle of `Config.Squawk.reserved`. |
| Amora | A **Reports** page on their profile: the reported profiles with their count and reasons. Dismiss the reports (a hidden profile shows again), remove a single photo, or remove the whole profile with its matches and chats. The owner gets a banner. |
| Shade | No tools in the app. Every room, alias and message reaches `Open.Log`. |

Every removal by staff reaches `Open.Log` with the staff member, for your logs.
