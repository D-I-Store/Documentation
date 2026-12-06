---
order: 2
---

# Who sees a ping

Every player always sees their own pings. `Config.Audience` decides who else sees them. The server reads it when the ping is placed, so a player who changes job or gang afterwards keeps seeing the pings they already got until those run out.

The server keeps every player's job, duty and gang up to date from di_core's events, so a ping costs almost nothing even on a full server. On standalone, di_core has no job events: there the server reads the jobs from your own system (di_core's `custom/server.lua`) every 10 seconds, and the pinger's own job on every ping.

## The settings

```lua
Config.Audience = {
    sameBucket = true,
    job = true,
    jobs = nil,
    ignoreJobs = { 'unemployed' },
    onDutyOnly = false,
    gang = true,
    ignoreGangs = { 'none' },
    radius = 0,
    everyone = false,
}
```

| Option | Meaning |
|--------|---------|
| `sameBucket` | Only players in the pinger's routing bucket (dimension) see the ping. Leave it on unless you know why. |
| `job` | Players with the same job see each other's pings. |
| `jobs` | Only these jobs share pings, for example `{ 'police', 'ambulance' }`. `nil` = every job. |
| `ignoreJobs` | These jobs never share pings. `unemployed` is in the list because almost everyone has it. |
| `onDutyOnly` | With `job`: only while both players are on duty. |
| `gang` | Players in the same gang see each other's pings (Qbox; ESX has no gangs). |
| `ignoreGangs` | These gangs never share pings. `none` is Qbox's "no gang". |
| `radius` | Also everyone within this many metres of the pinger. `0` = off. These players are strangers, see [Teammates and strangers](#teammates-and-strangers). |
| `everyone` | Every player on the server sees every ping. Everyone who is no teammate is a stranger. |

Everything you switch on adds up. With everything off, a ping is a personal marker that only its owner sees.

Only players whose character is loaded get pings. Someone on the character selection screen sees nothing.

## Examples

Only police and EMS share pings, and only on duty:

```lua
Config.Audience = {
    sameBucket = true,
    job = true,
    jobs = { 'police', 'ambulance' },
    onDutyOnly = true,
    gang = false,
    radius = 0,
    everyone = false,
}
```

Gangs share pings, jobs do not:

```lua
Config.Audience = {
    sameBucket = true,
    job = false,
    gang = true,
    ignoreGangs = { 'none' },
    radius = 0,
    everyone = false,
}
```

A PvP or event server where everyone sees every ping. Nobody is a teammate here, so the pings show without names and an enemy ping can mark anyone:

```lua
Config.Audience = {
    sameBucket = true,
    everyone = true,
}
```

## Teammates and strangers

A player sees a ping either as a teammate or as a stranger:

- **Teammates** have the same job or gang as the pinger (`job`, `gang`), or come from your party script (`Open.GetAudience`).
- **Strangers** see the ping only through `radius` or `everyone`.

A player who is both, for example a teammate who stands within the radius, is a teammate.

The two differ in three ways:

- **The name.** Only teammates see the pinger's name under the ping (`Config.Ping.ownerName`). Strangers see the ping and its distance, but not who placed it.
- **Teammates are never enemies.** An enemy ping that lands within `Config.Ping.mateRadius` (2.5 metres) of a teammate who sees it marks that teammate. The server turns it into a location ping, so nobody gets marked red by their own team. Strangers do not count here: an enemy ping on a stranger stays an enemy ping.
- **The marked player does not find out.** An enemy ping is not sent to strangers who stand within `mateRadius` of its spot. So the player you mark, and anyone right next to them, never learns that they were marked.

## Your own party or squad script

If your server has a party, squad or crew script, connect it in `server/open.lua`. `Open.GetAudience` returns the server ids that should see the player's pings on top of `Config.Audience`:

```lua
function Open.GetAudience(src)
    return exports['my_party']:GetMembers(src) or {}
end
```

Players in another routing bucket are still left out while `sameBucket` is on, and players without a loaded character never get pings. Set `job` and `gang` to `false` if only the party should share pings. Party members are teammates: they see the pinger's name, and an enemy ping on one of them becomes a location ping.

## When pings come down

- When a ping runs out (`duration` of its kind).
- When its owner presses the key on it again: with its diamond under the crosshair (even through a wall or from far away, `Config.Ping.removeScreenRadius`), or close to its spot (`Config.Ping.removeRadius`).
- When its owner places one more than `Config.Ping.maxLive`: the oldest comes down.
- When its owner logs out of their character or leaves the server: all of their pings come down for everyone who saw them.
