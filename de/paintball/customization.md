---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Resource verschlüsselt ist. Sie enthalten die Hooks unten; passe sie an deinen Server an.

## Server-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `Open.CanPlay(src)` | `true` | Eine zusätzliche Regel, bevor ein Spieler die Liste öffnen oder beitreten darf, z. B. nicht in Handschellen. Gib `false` und einen Text zurück, um abzulehnen. |
| `Open.CanCreate(src, data)` | `true` | Eine zusätzliche Regel, bevor ein Spieler eine Lobby erstellen darf. `data = { name, max, map, weapons }`. |
| `Open.IsDead(src)` | die State Bags `isDead` und `dead` | Ob der Spieler als tot oder am Boden gilt. |
| `Open.PlayerName(src)` | der Charaktername | Der Name, den andere Spieler bei einem Treffer sehen. |
| `Open.RoundEnded(lobby, winner, players)` | nichts | Eine Runde ist zu Ende, z. B. um die Sieger zu bezahlen. |
| `Open.Log(src, action, data)` | nichts | `'create'`, `'join'`, `'leave'`, `'out'` und `'round'`, für deine Logs. |

### Eine Belohnung für die Sieger

```lua
function Open.RoundEnded(lobby, winner, players)
    if not winner then return end
    for _, player in ipairs(players) do
        if player.team == winner then
            DI.AddMoney(player.source, 'cash', 250)
        end
    end
end
```

`lobby` ist `{ id, name, map, score = { Team 1, Team 2 } }`, `winner` ist `1`, `2` oder `nil` bei einem Unentschieden, `players` sind alle, die am Ende in der Lobby sind, als `{ source, team }`.

## Client-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `OpenClient.CanOpen(point)` | `true` | Eine zusätzliche Regel, bevor die Liste aufgeht. |
| `OpenClient.IsDead()` | die Prüfung des Spiels und die State Bags | Ob der Spieler als tot oder am Boden gilt. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | die Text-UI von di_core | Der Hinweis "[E] Paintball". `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | die Benachrichtigung von di_core | Jede Meldung des Scripts. |
| `OpenClient.GiveWeapons(weapons, ammo)` | Spielwaffen | Die Waffen der Lobby, wenn der Spieler in die Arena kommt. |
| `OpenClient.TakeWeapons(weapons)` | Spielwaffen | Nimmt sie wieder weg, wenn der Spieler geht. |
| `OpenClient.Revive(spawn)` | die Wiederbelebung des Spiels | Ein Spieler ist in der Arena durch etwas anderes als einen Treffer gestorben (ein Sturz aus großer Höhe). |
| `OpenClient.OnEnter(lobby)`, `OpenClient.OnLeave()` | nichts | Der Spieler ist in die Arena gekommen oder hat sie verlassen. |

### Waffen und dein Inventar

Die Waffen einer Lobby sind Spielwaffen. Mit ox_inventory schaltet `GiveWeapons` dessen Waffenrad ein, solange der Spieler in der Arena ist. So lässt das Inventar diese Waffen in Ruhe, und die eigenen Waffen des Spielers bleiben im Inventar. Auf ESX ohne ox_inventory gibt `TakeWeapons` danach das ESX-Loadout zurück. Ändere beide Hooks, wenn dein Inventar Waffen anders behandelt.

### Dein Death-Script

`noDamage` heilt jeden Schaden in der Arena sofort, ein Tod dort ist also selten. Passiert er doch, holt `Revive` den Spieler mit der Wiederbelebung des Spiels zurück (und der von esx_ambulancejob, wenn es läuft), und das Script setzt ihn an einen Spawn. Trag dort das Revive-Event deines Death-Scripts ein, wenn es einen eigenen Todesbildschirm hat.

## Exports

### Server

```lua
exports.di_paintball:IsInArena(source)  -- true, solange der Spieler Paintball spielt
exports.di_paintball:GetLobby(source)   -- { id, name, map, team } oder nil
exports.di_paintball:Leave(source)      -- holt den Spieler aus der Arena
```

### Client

```lua
exports.di_paintball:IsInArena()  -- true, solange der Spieler Paintball spielt
exports.di_paintball:Leave()      -- verlässt die Arena
```

> [!TIP]
> Nutze `IsInArena` in anderen Scripts, um Dinge in der Arena zu sperren, z. B. einen Anruf oder ein Garagenmenü.

## Die Punktetafel

Wenn [HUD](../hud/README.md) läuft, stehen der Spielstand der beiden Teams und die Restzeit auf seiner Punktetafel oben in der Mitte, in den Farben von `Config.Teams`. Ohne HUD läuft die Runde trotzdem; die Spieler bekommen dann nur die Meldungen.
