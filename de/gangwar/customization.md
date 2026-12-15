---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Resource verschlüsselt ist. Sie enthalten die Hooks unten; passe sie an deinen Server an.

## Server-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `Open.GangOf(src)` | nichts | Die Gang aus deinem eigenen Gangsystem: gib die Gang-ID aus `Config.Gangs` und den Rang zurück. Gib nichts zurück, um `gang`, `job` und `ace` aus `Config.Gangs` zu nutzen. |
| `Open.CanAttack(src, territory)` | `true` | Eine zusätzliche Regel nach allen Prüfungen des Scripts. `territory = { id, label, owner }`. Gib `false` und einen Text zurück, um abzulehnen. |
| `Open.CanFight(src, territory)` | `true` | Ob ein Mitglied in der Zone mitkämpft, z. B. nicht in Handschellen. |
| `Open.IsDead(src)` | die State Bags `isDead` und `dead` | Ob der Spieler als tot oder am Boden gilt. |
| `Open.PlayerName(src)` | der Charaktername | Der Name in Kill-Meldungen und im Log. |
| `Open.VehicleSpawned(src, vehicle, territory, side)` | nichts | Ein Kriegsfahrzeug steht an seinem Platz und der Spieler sitzt darin, z. B. um die Schlüssel deines Schlüssel-Scripts zu geben. |
| `Open.WarStarted(war)` | nichts | Ein Angriff wurde angekündigt. `war = { territory, label, attacker, defender }`. |
| `Open.WarEnded(territory, winner, loser, points, fighters)` | nichts | Ein Krieg ist vorbei, z. B. um die Sieger zu bezahlen. Wird nicht aufgerufen, wenn ein Admin einen Krieg beendet. |
| `Open.Log(src, action, data)` | nichts | `'attack'`, `'fight'`, `'enlist'`, `'kill'`, `'death'`, `'vehicle'`, `'end'`, `'stop'`, `'owner'` und `'cooldown'`, für deine Logs. `src` ist `0` für den Server. |

### Eine Belohnung für die Sieger

```lua
function Open.WarEnded(territory, winner, loser, points, fighters)
    if not winner then return end
    for _, fighter in ipairs(fighters) do
        if fighter.source and fighter.gang == winner then
            DI.AddMoney(fighter.source, 'cash', 1000 + fighter.kills * 250)
        end
    end
end
```

| Wert | Was er enthält |
| --- | --- |
| `territory` | `{ id, label }` |
| `winner` | Die Gang-ID, die das Gebiet jetzt hält, oder `nil`, wenn ein freies Gebiet frei bleibt. |
| `loser` | Die andere Gang-ID, oder `nil`, wenn es keine gab. |
| `points` | `{ attacker, defender, attackerGang, defenderGang }` |
| `fighters` | Alle, die gekämpft haben, als `{ identifier, name, gang, side, kills, deaths, source }`. `source` ist `nil` für einen Kämpfer, der am Ende offline ist. |

Die Kills und Tode jedes Kämpfers stehen außerdem in der Serverkonsole, wenn ein Krieg endet.

### Schlüssel für Kriegsfahrzeuge

```lua
function Open.VehicleSpawned(src, vehicle, territory, side)
    if GetResourceState('qbx_vehiclekeys') == 'started' then
        exports.qbx_vehiclekeys:GiveKeys(src, vehicle)
    end
end
```

## Client-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `OpenClient.CanOpen(territory)` | `true` | Eine zusätzliche Regel, bevor das Menü des NPC aufgeht. |
| `OpenClient.IsDead()` | die Prüfung des Spiels und die State Bags | Ob der Spieler als tot oder am Boden gilt. Wird es für einen Kämpfer wahr, sagt der Client es dem Server. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | das Text-UI von di_core | Der Hinweis "[E] Gangkrieg". `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | die Benachrichtigung von di_core | Meldungen des Clients. |
| `OpenClient.GiveWeapons(weapons, ammo)` | Spielwaffen | Die Waffen des Krieges, wenn der Spieler mitkämpft und nach jedem Respawn. |
| `OpenClient.TakeWeapons(weapons)` | Spielwaffen | Nimmt sie zurück, wenn der Krieg endet. |
| `OpenClient.Heal(armour)` | volle Gesundheit und die Rüstung | Beim Eintritt in den Kampf und nach jedem Respawn. |
| `OpenClient.Revive(place)` | die Wiederbelebung des Spiels | Holt einen gefallenen Kämpfer zurück: nach der Respawn-Zeit am eigenen Spawn, oder dort, wo er liegt, wenn der Krieg endet. |
| `OpenClient.OnEnlist(war)`, `OpenClient.OnRelease()` | nichts | Der Spieler kämpft jetzt mit, oder der Kampf ist für ihn vorbei. |

### Waffen und dein Inventar

Die Waffen des Krieges sind Spielwaffen. Mit ox_inventory schaltet `GiveWeapons` dessen Waffenrad ein, solange der Spieler kämpft, das Inventar lässt diese Waffen also in Ruhe, und die eigenen Waffen bleiben im Inventar. Bei ESX ohne ox_inventory gibt `TakeWeapons` danach das ESX-Loadout zurück. Passe beide Hooks an, wenn dein Inventar Waffen anders behandelt.

### Dein Death-Script

Ein Kämpfer, der fällt, liegt wie immer am Boden. Nach der Respawn-Zeit ruft das Script `Revive` auf und setzt ihn an den Spawn seiner Seite. Wenn dein Death-Script einen eigenen Todesbildschirm hat, trag sein Revive-Event in `Revive` ein und sorge dafür, dass `IsDead` (Client und Server) seinen Zustand kennt, z. B. über ein State Bag, das es setzt.

## Admin-Befehle

| Befehl | Was er macht |
| --- | --- |
| `/gwstart <Gebiet> <Gang>` | Kündigt einen Angriff dieser Gang an. Er überspringt den Rang, die Abklingzeit und die Spielerzahlen, nicht aber die Regeln, die zwei Kriege auseinanderhalten. |
| `/gwstop <Gebiet>` | Beendet den Krieg ohne Sieger. Halter und Abklingzeit bleiben, wie sie waren. |
| `/gwowner <Gebiet> <Gang oder none>` | Setzt den Halter, nicht während dort ein Krieg läuft. |
| `/gwcooldown <Gebiet>` | Das Gebiet darf sofort wieder angegriffen werden. |

Ohne gültiges Gebiet oder gültige Gang listet ein Befehl die IDs, die er kennt. Benenne die Befehle in `Config.Commands` um.

## Exports

### Server

```lua
exports.di_gangwar:IsInWar(source)       -- true, solange der Spieler in einem Krieg kämpft
exports.di_gangwar:GetWar(territoryId)   -- { territory, label, attacker, defender, phase, remaining, points, fighters } oder nil
exports.di_gangwar:GetOwner(territoryId) -- die Gang-ID, die das Gebiet hält, oder nil
```

`phase` ist `'prepare'` oder `'fight'`, `remaining` die Sekunden, bis der Kampf beginnt oder endet, `points` und `fighters` sind `{ attacker, defender }`.

### Client

```lua
exports.di_gangwar:IsInWar()             -- true, solange der Spieler in einem Krieg kämpft
exports.di_gangwar:GetOwner(territoryId) -- die Gang-ID, die das Gebiet hält, oder nil
```

> [!TIP]
> Nutze `IsInWar` in anderen Scripts, um während eines Kampfes etwas zu sperren, z. B. ein Garagenmenü oder einen Anruf.

## Die Punktetafel

Wenn [HUD](../hud/README.md) läuft, zeigt seine Punktetafel die beiden Gangs in ihren Farben, die Punkte und die Restzeit, für Kämpfer und für alle in der Zone eines laufenden Kampfes. Ohne HUD läuft der Krieg trotzdem; die Spieler bekommen dann nur die Meldungen.
