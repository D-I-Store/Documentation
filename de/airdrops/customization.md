---
order: 6
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu und hänge eigenen Code in Airdrops ein. Alles auf dieser Seite bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

Diese Dateien sind vom Escrow ausgenommen:

| Datei | Inhalt |
|-------|--------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache. |
| `server/open.lua` | Server-Hooks: zusätzliche Plünder-Regeln, Callbacks für Spawn und Plündern, Todesprüfung. |
| `client/open.lua` | Client-Hooks: Benachrichtigungen, Ankündigung, Fortschrittsbalken, Hinweis, Callback bei der Landung. |

Alles andere ist per Escrow geschützt.

## Sprachen

Englisch und Deutsch sind im Script enthalten. `Config.Locale` in der `config.lua` wählt die Sprache:

```lua
Config.Locale = 'auto'  -- die in di_core eingestellte Sprache (dort Config.Locale)
Config.Locale = 'de'    -- Deutsch nur für den Airdrop
```

`'auto'` folgt di_core, eine Einstellung dort gilt also für jedes D.I-Store Script. Ein fester Code gilt nur für den Airdrop. Gibt es für den Code keine Datei, nutzt das Script Englisch und gibt eine Warnung in der Konsole aus.

### Sprache hinzufügen

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte auf der rechten Seite.
3. Setze `Config.Locale = 'fr'` in der `config.lua`, oder in der `config.lua` von di_core für alle Scripts.
4. Starte `di_airdrop` neu.

```lua
Locales = Locales or {}

Locales.fr = {
    prompt = 'Piller le largage',
    progress = 'Pillage de %s ...',
    -- ...
}
```

Behalte jedes `%s`: Es wird durch einen Namen, eine Menge, eine Anzahl Sekunden oder eine Straße ersetzt. Die neue Datei wird automatisch geladen.

Ein Text, den du weglässt, erscheint auf Englisch. Die Konsole nennt jeden fehlenden Text einmal.

### Texte

| Schlüssel | Englischer Text |
|-----------|-----------------|
| `prompt` | `Loot airdrop` |
| `progress` | `Looting %s ...` |
| `progress_cancel` | `Looting %s ... [%s] cancel` |
| `dropping` | `%s is coming down. Get to it before the others do!` |
| `dropping_street` | `%s is coming down at %s. Get to it before the others do!` |
| `collected` | `You looted %s.` |
| `collected_by_other` | `%s has been looted.` |
| `denied` | `Looting failed: stay at the crate and try again.` |
| `inventory_full` | `Inventory full: make room and loot again.` |
| `partial` | `Inventory full: the rest stays in the crate.` |
| `in_vehicle` | `You can't loot from a vehicle.` |
| `no_access` | `You are not allowed to loot this crate.` |
| `missing_item` | `You need: %s` |
| `not_landed` | `The crate has not landed yet.` |
| `reward_money` | `$%s (%s)` |
| `reward_item` | `%sx %s` |
| `max_active` | `Too many airdrops are active already.` |
| `unknown_crate` | `Unknown crate type: %s` |
| `spawned` | `Airdrop "%s" started.` |
| `cleared` | `Removed %s airdrop(s).` |
| `no_permission` | `You are not allowed to do that.` |
| `call_cooldown` | `You can call another airdrop in %s seconds.` |
| `call_success` | `Airdrop requested. It arrives in %s seconds.` |
| `call_global_cooldown` | `Someone just called an airdrop. Try again in %s seconds.` |
| `call_no_access` | `You are not allowed to call an airdrop.` |
| `call_need_jobs` | `Not enough officers on duty to call an airdrop.` |
| `call_too_close` | `Too close to another airdrop.` |
| `call_in_vehicle` | `You can't call an airdrop from a vehicle.` |
| `call_indoors` | `You need open sky to call an airdrop.` |
| `call_progress` | `Placing the signal ...` |
| `account_cash` | `cash` |
| `account_bank` | `bank` |
| `account_black` | `dirty money` |

> [!TIP]
> `call_need_jobs` spricht von Polizisten („officers“). Verlangen deine Ruf-Items andere Jobs online, passe den Text an.

## Server-Hooks

`server/open.lua` enthält Funktionen, die das Script auf dem Server aufruft. Ändere ihren Inhalt, behalte ihre Namen.

Der `drop`, den die Hooks bekommen, enthält `id`, `crate` (den Namen des Typs), `label`, `position` (das Ziel), `heading` (die Himmelsrichtung, aus der der Helikopter kommt) und `boxes`, eine Liste mit einem Eintrag pro Box (`position`, `rewards`, `looted`).

### Open.CanCollect

```lua
function Open.CanCollect(src, drop)
    return true
end
```

Eine zusätzliche Regel, bevor ein Spieler plündern darf. Sie läuft nach jeder eingebauten Prüfung, beim Start und am Ende des Plünderns. Gib `false` und eine Meldung zurück, um abzulehnen. Die Meldung kann ein Schlüssel aus der Sprachdatei oder ein fertiger Text sein.

Beispiel: Jeder Spieler darf pro Drop nur eine Box plündern.

```lua
local looters = {} -- Drop-ID -> { [src] = true }

function Open.CanCollect(src, drop)
    if looters[drop.id] and looters[drop.id][src] then
        return false, 'You already looted a box of this drop.'
    end
    return true
end

function Open.OnCollected(src, drop, paid)
    looters[drop.id] = looters[drop.id] or {}
    looters[drop.id][src] = true
end
```

### Open.OnSpawned

```lua
function Open.OnSpawned(drop)
end
```

Wird aufgerufen, wenn ein Drop unterwegs ist, nach einer möglichen Verzögerung: wenn sein Helikopter startet, ohne Helikopter, wenn die Kiste zu fallen beginnt.

Beispiel: jeden Drop in der Serverkonsole protokollieren.

```lua
function Open.OnSpawned(drop)
    print(('Airdrop %s (%s) with %d box(es) at %.1f %.1f %.1f'):format(
        drop.id, drop.crate, #drop.boxes, drop.position.x, drop.position.y, drop.position.z))
end
```

### Open.OnCollected

```lua
function Open.OnCollected(src, drop, paid)
end
```

Wird aufgerufen, wenn eine Box vollständig geplündert wurde, bei mehreren Boxen einmal pro Box. `paid` ist die Liste dessen, was der Spieler bekommen hat, jeder Eintrag mit `type` (`'money'` oder `'item'`), `amount` sowie `account` (Geld) oder `name` (Item).

Beispiel: protokollieren, wer was geplündert hat.

```lua
function Open.OnCollected(src, drop, paid)
    for _, reward in ipairs(paid) do
        print(('%s looted %sx %s from %s'):format(GetPlayerName(src), reward.amount,
            reward.name or reward.account, drop.label))
    end
end
```

### Open.IsDead

```lua
function Open.IsDead(src)
    -- Ped-Gesundheit, Todes-Metadaten von Qbox (isdead / inlaststand), State Bags isDead / dead
end
```

Entscheidet, ob ein Spieler als tot oder am Boden gilt. Tote Spieler können nicht plündern, wenn `Config.Security.blockWhenDead` auf `true` steht. Der Standard prüft die Ped-Gesundheit, die Metadaten `isdead` und `inlaststand` von Qbox und die State Bags `isDead` und `dead`, die viele Death-Scripts setzen.

Beispiel: Dein Death-Script setzt die State Bag `isKnockedOut`. Füge sie vor dem letzten `return false` ein:

```lua
    if Player(src).state.isKnockedOut == true then return true end
    return false
end
```

## Client-Hooks

`client/open.lua` enthält die Funktionen, die dem Spieler etwas anzeigen. Standardmäßig nutzen sie di_core, deshalb sehen Benachrichtigungen, Fortschrittsbalken und Hinweis aus wie in jedem anderen D.I-Store Script (`Config.UI` in di_core). Ändere sie nur, wenn der Airdrop anders aussehen soll.

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.Notify(message, kind)` | Jede Airdrop-Meldung an diesen Spieler: Ergebnisse des Plünderns und Ablehnungen. |
| `OpenClient.Announce(label, message, street, position)` | Ein Drop ist unterwegs (der Helikopter startet). `street` kann `nil` sein. |
| `OpenClient.Progress(options)` | Der Fortschrittsbalken für Plündern und Ruf-Items. Muss warten und `true` zurückgeben, wenn er durchgelaufen ist, `false` bei Abbruch. |
| `OpenClient.CancelProgress()` | Ein laufendes Plündern wird gestoppt. |
| `OpenClient.ShowPrompt(text, entity)` | Der Hinweis `[E] Airdrop plündern` im Tastenmodus. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.HidePrompt()` | Der Hinweis wird ausgeblendet. |
| `OpenClient.OnLanded(id, crateName, coords)` | Eine Box ist auf diesem Client gelandet. `coords` ist die Stelle, an der sie liegt. |

Beispiel: eine längere Ankündigung im Stil von ox_lib, egal was di_core nutzt:

```lua
function OpenClient.Announce(label, message, street, position)
    lib.notify({ title = label, description = message, type = 'inform', duration = 20000 })
end
```

Beispiel: ein Sound, wenn eine Box in der Nähe des Spielers landet.

```lua
function OpenClient.OnLanded(id, crateName, coords)
    if #(GetEntityCoords(cache.ped) - coords) < 150.0 then
        PlaySoundFrontend(-1, 'CHECKPOINT_PERFECT', 'HUD_MINI_GAME_SOUNDSET', true)
    end
end
```

## Exporte

Andere Server-Scripts können Drops über Exporte steuern.

```lua
local id, reason = exports.di_airdrop:Spawn({
    crate = 'military',          -- Kisten-Typ, Standard 'default'
    position = vec3(x, y, z),    -- Zielposition
    delay = 0,                   -- Sekunden, bevor der Helikopter startet
    heading = nil,               -- Himmelsrichtung, aus der der Helikopter kommt, standardmäßig zufällig
    rewards = nil,               -- optionale Belohnungstabelle, ersetzt die Belohnungen der Kiste
})

exports.di_airdrop:Remove(id)    -- true, wenn der Drop existierte
exports.di_airdrop:Clear()       -- entfernt jeden Drop, gibt die Anzahl zurück
exports.di_airdrop:GetDrops()    -- Liste der aktiven Drops
```

`Spawn` gibt die Drop-ID zurück, oder `nil` und einen Grund: `'unknown_crate'`, `'max_active'` oder `'denied'` (keine gültige Position). `rewards` nutzt das Format aus [Belohnungen](./rewards.md#die-belohnungstabelle).

`GetDrops` gibt einen Eintrag pro Drop zurück, der unterwegs ist, mit `id`, `crate`, `position`, `boxes` (`x`, `y`, `z`, `looted`), `heading`, `flightTotal` (Millisekunden des Anflugs), `flightMs` (Millisekunden, bis sich die Kiste löst), `elapsedMs` (Millisekunden seit dem Start des Helikopters) und `fallMs` (Millisekunden, bis sie gelandet ist, Flug und Fall zusammen).

## Events

Das Script löst diese Server-Events aus. Höre mit `AddEventHandler` in einem anderen Server-Script darauf.

| Event | Argumente | Wann |
|-------|-----------|------|
| `di_airdrop:server:spawned` | `id, data` | Ein Drop ist unterwegs (der Helikopter startet). `data` hat dieselben Felder wie ein Eintrag von `GetDrops`. |
| `di_airdrop:server:collected` | `id, src, paid, box` | Eine Box wurde vollständig geplündert. `box` ist ihre Nummer. |
| `di_airdrop:server:removed` | `id, looterName` | Ein Drop ist weg. `looterName` ist gesetzt, wenn die letzte Box geplündert wurde, und `nil`, wenn er abgelaufen ist oder entfernt wurde. |
| `di_airdrop:server:called` | `id, src, itemName` | Ein Spieler hat mit einem Ruf-Item einen Drop gerufen. |

```lua
AddEventHandler('di_airdrop:server:collected', function(id, src, paid, box)
    print(('%s emptied box %d of %s'):format(GetPlayerName(src), box, id))
end)
```
