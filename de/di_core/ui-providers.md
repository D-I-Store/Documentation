---
order: 2
---

# UI-Provider

Jedes D.I-Store Script zeigt seine Benachrichtigungen, Fortschrittsbalken und Hinweise über `di_core` an. Du wählst das System einmal in `Config.UI`, und alle Scripts folgen.

## Config.UI

```lua
Config.UI = {
    notify = 'auto',         -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'qbox' | 'event' | 'custom'
    progress = 'auto',       -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'custom' (braucht ein Ergebnis, daher kein 'event')
    progressStyle = 'bar',   -- nur ox_lib: 'bar' | 'circle'
    textUI = 'auto',         -- 'auto' | 'di_interact' | 'ox_lib' | 'esx' | 'event' | 'custom'
    events = { ... },        -- für 'event', siehe unten
}
```

| Schlüssel | Was er steuert |
|-----------|----------------|
| `notify` | Benachrichtigungen (`Notify` auf Client und Server). |
| `progress` | Fortschrittsbalken (`Progress`, `CancelProgress`, `IsProgressActive`, `ShowProgress`, `HideProgress`). |
| `progressStyle` | `'bar'` oder `'circle'`, nur für den Fortschrittsbalken von ox_lib. |
| `textUI` | Hinweise wie `[E] Open` (`ShowTextUI`, `HideTextUI`). |
| `events` | Event-Namen und Argumente für den Provider `'event'`. |

Was ein Provider nicht bietet, übernimmt ox_lib. Bei einem Provider-Namen, den `di_core` nicht kennt, steht `Config.UI.<key> = "<name>" is unknown, using ox_lib` in der Client-Konsole (F8), und ox_lib wird genutzt.

## Provider

| Provider | Benachrichtigung | Fortschrittsbalken | Hinweis |
|----------|------------------|--------------------|---------|
| `auto` (Standard) | di_interact, solange es läuft, sonst ox_lib | di_interact, solange es läuft, sonst ox_lib | di_interact, solange es läuft, sonst ox_lib |
| `di_interact` | seine Benachrichtigungen | seine Progressbar | sein Tasten-Hinweis |
| `ox_lib` | `lib.notify` | `lib.progressBar` oder `lib.progressCircle` | `lib.showTextUI` |
| `esx` | `esx_notify` | `esx_progressbar` | `esx_textui` |
| `qbox` | Notify von `qbx_core` | ox_lib | ox_lib |
| `event` | dein Client- oder Server-Event | ox_lib | dein Event |
| `custom` | deine Funktion | deine Funktion | deine Funktion |

### auto und di_interact

`'auto'` ist der Standard für `notify`, `progress` und `textUI`. Es nutzt [Progress & Prompt](../interact/README.md) (`di_interact`), solange diese Resource gestartet ist, und sonst ox_lib. Du installierst also di_interact und änderst hier nichts. `'di_interact'` verlangt es beim Namen und nutzt trotzdem ox_lib, solange die Resource gestoppt ist. Mit `'ox_lib'` bleibt es bei ox_lib, auch wenn di_interact läuft.

Stammt deine `config.lua` von einem di_core vor 0.7.0, steht dort noch `'ox_lib'`. Stelle `notify`, `progress` und `textUI` auf `'auto'`, um di_interact zu nutzen.

### ox_lib

Der Standard für Benachrichtigungen. Fortschrittsbalken nutzen `lib.progressBar`, oder `lib.progressCircle` bei `progressStyle = 'circle'`. Alle Optionen des ox_lib-Fortschrittsbalkens funktionieren.

### esx

Nutzt die eigenen Ressourcen von ESX: `ESX.ShowNotification`, `ESX.Progressbar` und `ESX.TextUI`. Braucht `es_extended`.

- Benachrichtigungstypen: `success` und `error` bleiben, wie sie sind, `inform` und `warning` erscheinen als `info`.
- Fortschrittsbalken: Nur der Text, die Dauer, die Animation (`anim.dict`/`anim.clip` oder `anim.scenario`) und das Einfrieren des Spielers (`disable.move`) werden weitergegeben. esx_progressbar ignoriert `canCancel`, `useWhileDead`, `disable.car`, `disable.combat` und `prop`. Nutze `ox_lib` oder `custom`, wenn du sie brauchst.
- Hinweis: Er erscheint mit dem Typ `info`. Weitere Optionen werden ignoriert.

### qbox

Benachrichtigungen laufen über `Notify` von `qbx_core`. Übergibt ein Script einen Titel, ist der Titel die erste Zeile und die Nachricht die Unterzeile. Qbox selbst nutzt ox_lib für Fortschrittsbalken und Hinweise, also macht `di_core` es genauso.

### event

Für Benachrichtigungs- und Hinweis-Ressourcen, die auf ein Event hören. Du brauchst keinen Code, nur den Event-Namen und die Reihenfolge seiner Argumente in `Config.UI.events`.

### custom

Deine eigenen Funktionen in `custom/client.lua`. Nutze es für jede Ressource, die einen Export hat, und für jeden Fortschrittsbalken, der nicht von ox_lib oder ESX kommt.

## Eigene Events

Setze `notify` und/oder `textUI` auf `'event'` und beschreibe die Events in `Config.UI.events`:

```lua
Config.UI = {
    notify = 'event',
    textUI = 'event',
    -- ...
    events = {
        notify = {
            name = 'okokNotify:Alert',
            args = { '$title', '$message', '$duration', '$type' },
            types = { inform = 'info', success = 'success', error = 'error', warning = 'warning' },
        },
        -- Beispiel mit einem Tabellen-Argument:
        -- notify = { name = 'mythic_notify:client:SendAlert', args = { { type = '$type', text = '$message', length = '$duration' } } },
        showTextUI = { name = 'cd_drawtextui:ShowUI', args = { 'show', '$text' } },
        hideTextUI = { name = 'cd_drawtextui:HideUI', args = {} },
    },
}
```

Jeder Eintrag hat diese Felder:

| Feld | Bedeutung |
|------|-----------|
| `name` | Der Event-Name. |
| `args` | Die Argumente in der Reihenfolge, in der das Event sie erwartet. |
| `types` | Nur `notify`: ordnet die Typen von `di_core` (`inform`, `success`, `error`, `warning`) den Typnamen deiner Ressource zu. Ein Typ ohne Zuordnung wird unverändert gesendet. |
| `server` | `true` sendet ein Server-Event statt eines Client-Events. |

In `args` werden diese Platzhalter ersetzt. Alles andere wird so gesendet, wie es dasteht. Tabellen werden genauso gefüllt, ein einzelnes Tabellen-Argument funktioniert also auch.

| Platzhalter | Wert |
|-------------|------|
| `$message` | Der Text der Benachrichtigung. |
| `$title` | Der Titel der Benachrichtigung oder ein leerer String. |
| `$type` | Der Typ der Benachrichtigung, nach `types`. |
| `$duration` | Die Dauer in Millisekunden, `5000`, wenn das Script keine übergibt. |
| `$text` | Der Text des Hinweises (`showTextUI`). |

Fehlt ein Eintrag oder hat er keinen `name`, übernimmt ox_lib diesen Aufruf.

> [!NOTE]
> Für Fortschrittsbalken gibt es kein `'event'`. Ein Script wartet auf den Balken und muss wissen, ob der Spieler ihn abgeschlossen oder abgebrochen hat, und das kann ein Event nicht melden. Nutze stattdessen `'custom'`.

## Eigene Funktionen

Setze einen beliebigen Eintrag in `Config.UI` auf `'custom'` und bearbeite `custom/client.lua`. Die Datei bleibt bearbeitbar, wenn `di_core` im Escrow liegt. Jede Funktion, die du weglässt, übernimmt ox_lib.

Die Datei definiert `DI.UI.custom` mit diesen Funktionen:

| Funktion | Aufgerufen für |
|----------|----------------|
| `notify(message, kind, duration, title)` | Benachrichtigungen. `kind` ist `'inform'`, `'success'`, `'error'` oder `'warning'`, `duration` ist in Millisekunden, `title` ist optional. |
| `progress(options)` | Fortschrittsbalken. Muss warten, bis der Balken endet, und `true` (abgeschlossen) oder `false` (abgebrochen) zurückgeben. |
| `cancelProgress()` | Bricht den laufenden Fortschrittsbalken ab. |
| `isProgressActive()` | Muss `true` zurückgeben, solange ein Fortschrittsbalken läuft. |
| `showTextUI(text, options)` | Zeigt einen Hinweis wie `[E] Loot airdrop`. |
| `hideTextUI()` | Blendet den Hinweis aus. |

Die `options` von `progress` nutzen das progressBar-Format von ox_lib:

```lua
{
    duration = 5000,          -- ms
    label = 'Opening crate',
    canCancel = true,
    useWhileDead = false,
    disable = { move = true, car = true, combat = true, mouse = false, sprint = true },
    anim = { dict = ..., clip = ..., flag = ... },   -- oder { scenario = ... }
    prop = { model = ..., bone = ..., pos = ..., rot = ... },
}
```

### Beispiel für Benachrichtigungen

Die mitgelieferte Datei ruft ox_lib auf und enthält in Kommentaren Beispiele für andere Ressourcen. Für okokNotify entfernst du die Kommentarzeichen vor seiner Zeile und löschst den ox_lib-Aufruf:

```lua
notify = function(message, kind, duration, title)
    exports['okokNotify']:Alert(title or 'Info', message, duration or 5000, kind == 'inform' and 'info' or kind)
end,
```

Für `mythic_notify` und `brutal_notify` enthält die Datei die gleiche Art Beispiel:

```lua
-- mythic_notify:
-- exports['mythic_notify']:DoHudText(kind == 'error' and 'error' or 'inform', message)

-- brutal_notify:
-- exports['brutal_notify']:SendAlert(title or 'Info', message, duration or 5000, kind == 'inform' and 'info' or kind)
```

### Beispiel für Fortschrittsbalken

Eine Progress-Funktion muss blockieren, bis der Balken endet. Bei einer Ressource mit Callback wartest du auf ein Promise:

```lua
progress = function(options)
    local p = promise.new()
    exports['progressbar']:Progress({
        name = 'di_progress', duration = options.duration, label = options.label,
        useWhileDead = options.useWhileDead, canCancel = options.canCancel,
        controlDisables = { disableMovement = options.disable and options.disable.move,
                            disableCarMovement = options.disable and options.disable.car,
                            disableCombat = options.disable and options.disable.combat },
        animation = options.anim and { animDict = options.anim.dict, anim = options.anim.clip } or nil,
    }, function(cancelled) p:resolve(not cancelled) end)
    return Citizen.Await(p)
end,
```

Wenn du `progress` ersetzt, ersetze auch `cancelProgress` und `isProgressActive`, damit sie mit derselben Ressource arbeiten.

### Beispiel für Hinweise

Für cd_drawtextui:

```lua
showTextUI = function(text, options)
    TriggerEvent('cd_drawtextui:ShowUI', 'show', text)
end,

hideTextUI = function()
    TriggerEvent('cd_drawtextui:HideUI')
end,
```

> [!TIP]
> Schau in der Dokumentation deiner Ressource nach dem genauen Export oder Event. Die Beispiele folgen den gängigen Versionen dieser Ressourcen.
