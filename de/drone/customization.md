---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Resource verschlüsselt ist. Sie enthalten die Hooks unten; passe sie an deinen Server an.

## Client-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `OpenClient.Notify(message, kind)` | die Meldung von di_core | Meldungen des Clients, zum Beispiel "Stell dich auf festen Boden, um die Drohne zu starten.". |
| `OpenClient.CanLaunch()` | `true` | Eine zusätzliche Regel vor dem Start. Gib `false` und eine Meldung (oder einen Locale-Schlüssel) zurück, um abzulehnen. |
| `OpenClient.IsDead()` | Lebenspunkte, Qbox' `isdead` / `inlaststand`, die State Bags `isDead` / `dead` | Ob der Spieler als tot oder am Boden gilt: dann kein Start, und eine fliegende Drohne landet. Wird im Flug zweimal pro Sekunde gefragt. |
| `OpenClient.OnTakeOff()` | sperrt ox_inventory (`invBusy`) | Die Drohne ist in der Luft. |
| `OpenClient.OnLanded()` | gibt ox_inventory wieder frei | Der Flug ist vorbei. Mach rückgängig, was `OnTakeOff` getan hat. |

### Kein Start in Handschellen

```lua
function OpenClient.CanLaunch()
    if LocalPlayer.state.isCuffed then
        return false, 'In Handschellen kannst du keine Drohne fliegen.'
    end
    return true
end
```

### Dein eigenes Todessystem

```lua
function OpenClient.IsDead()
    return exports.my_ambulance:IsDown()
end
```

Ändere `Open.IsDead` in `server/open.lua` genauso, damit der Server dasselbe sagt.

## Server-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `Open.Notify(src, message, kind)` | die Meldung von di_core | Meldungen des Servers, zum Beispiel "Deine Drohne wurde abgeschossen.". |
| `Open.CanFly(src, allowed)` | `allowed` | Ob ein Spieler fliegen darf. Nur mit `Config.Access.enabled = true` gefragt. `allowed` ist die Antwort von `Config.Access`; gib `true` oder `false` zurück, um selbst zu entscheiden. |
| `Open.CanLaunch(src)` | `true` | Eine zusätzliche Regel vor jedem Start, zum Beispiel keine Drohnen in einer Safezone oder während eines Events. Gib `false` und eine Meldung (oder einen Locale-Schlüssel) zurück, um abzulehnen. |
| `Open.IsDead(src)` | Lebenspunkte, Qbox' `isdead` / `inlaststand`, die State Bags `isDead` / `dead` | Ob der Spieler als tot oder am Boden gilt: dann kein Start, und eine fliegende Drohne wird zurückgeholt. |
| `Open.OnTakeOff(src, netId)` | nichts | Die Drohne ist in der Luft. `netId` ist die Netzwerk-ID der Drohne. |
| `Open.OnLanded(src, reason)` | nichts | Der Flug ist vorbei. `reason`: `'landed'`, `'battery'`, `'shot_down'`, `'recalled'`, `'failed'` oder `'dropped'`. |

### Keine Drohnen am Gefängnis

```lua
local PRISON = vector3(1690.0, 2600.0, 45.0)

function Open.CanLaunch(src)
    local coords = GetEntityCoords(GetPlayerPed(src))
    if #(coords - PRISON) < 250.0 then
        return false, 'Am Gefängnis sind Drohnen verboten.'
    end
    return true
end
```

### Ein Log jedes Flugs

```lua
function Open.OnTakeOff(src, netId)
    print(('%s hat eine Drohne gestartet'):format(GetPlayerName(src)))
end

function Open.OnLanded(src, reason)
    print(('%s hat einen Flug beendet: %s'):format(GetPlayerName(src), reason))
end
```

## Exports

### Client

| Export | Gibt zurück | Was er tut |
| --- | --- | --- |
| `exports.di_drone:IsFlying()` | `boolean` | Ob der Spieler gerade eine Drohne fliegt. |
| `exports.di_drone:GetDrone()` | Entity oder `nil` | Die Drohne, solange sie fliegt. |
| `exports.di_drone:Land()` | nichts | Landet die Drohne des Spielers. |

### Server

| Export | Gibt zurück | Was er tut |
| --- | --- | --- |
| `exports.di_drone:Launch(src)` | `true` oder `false, reason` | Startet für einen Spieler ohne Item. `Config.Access` und `Open.CanLaunch` gelten trotzdem. |
| `exports.di_drone:Recall(src)` | `boolean` | Holt die Drohne eines Spielers runter. `false`, wenn er keine fliegt. |
| `exports.di_drone:IsFlying(src)` | `boolean` | Ob ein Spieler eine Drohne in der Luft hat oder gerade startet. |
| `exports.di_drone:GetDrone(src)` | Netzwerk-ID oder `nil` | Die Netzwerk-ID der Drohne eines Spielers, solange sie fliegt. |

Beispiel: ein Polizeicomputer, der die Drohne für den Beamten startet, der auf den Knopf klickt.

```lua
RegisterNetEvent('my_mdt:server:drone', function()
    local ok, reason = exports.di_drone:Launch(source)
    if not ok then print(('kein Start: %s'):format(reason)) end
end)
```

### Server-Events

Für andere Ressourcen auf dem Server. Beide sind lokale Server-Events (`AddEventHandler`): Clients können sie nicht senden.

| Event | Argumente | Wann |
| --- | --- | --- |
| `di_drone:tookOff` | `src, netId` | Eine Drohne ist in der Luft. |
| `di_drone:landed` | `src, reason` | Ein Flug ist vorbei, mit den Gründen von `Open.OnLanded`. |

## Texte

Alle Texte stehen in `locales/en.lua` und `locales/de.lua`, auch Name und Beschreibung des Items (genutzt, wenn `Config.Item.label` und `description` `nil` sind) und die Tastenzeile der Anzeige (`hud_controls`).
