---
order: 2
---

# Exports

Alle Exports sind Client-Exports. D.I-Store Scripts rufen sie nicht direkt auf: Sie gehen über di_core, siehe [Mit di_core](#mit-di_core).

## Der Hinweis

| Export | Rückgabe |
|--------|----------|
| `ShowPrompt(text, options?)` | Nichts. Zeigt den Hinweis oder ändert ihn, wenn schon einer zu sehen ist. |
| `HidePrompt()` | Nichts. Blendet den Hinweis aus. Ruf es auf, wenn der Spieler weggeht. |
| `IsPromptVisible()` | `true`, solange ein Hinweis zu sehen ist. |

`text` ist ein String oder eine Tabelle:

```lua
exports.di_interact:ShowPrompt('[E] Tür öffnen')                      -- die Taste E und der Text
exports.di_interact:ShowPrompt({ key = 'E', label = 'Tür öffnen' })   -- dasselbe
exports.di_interact:ShowPrompt('Das brauchst du hier: Axt')           -- keine Taste: ein Icon im Hexagon
```

Ein String, der mit einer Taste in eckigen Klammern beginnt, wird in Taste und Text geteilt. `options` kann `key` und `icon` enthalten und geht dem vor, was im Text steht. `icon` ist `'info'`, `'stopwatch'` oder die Adresse eines Bildes (siehe [Eigenes Icon](./configuration.md#eigenes-icon)).

`options.entity` ist das Prop, die Person oder das Fahrzeug, wozu der Hinweis gehört. Ein Prop oder ein Fahrzeug bekommt die Umrandung, solange der Hinweis zu sehen ist (eine Person nie), und verliert sie mit `HidePrompt` (siehe [Die Umrandung](./configuration.md#die-umrandung)):

```lua
exports.di_interact:ShowPrompt('[E] Kofferraum öffnen', { entity = vehicle })
```

Es ist immer nur ein Hinweis zu sehen. Ein zweiter Aufruf ersetzt den ersten.

## Die Umrandung ohne Hinweis

| Export | Rückgabe |
|--------|----------|
| `Outline(entity)` | Nichts. Umrandet diese Entity, zum Beispiel für dein eigenes Target. `Outline(nil)` nimmt sie wieder weg. |
| `ClearOutline()` | Nichts. Nimmt die Umrandung von `Outline` weg. |

Es hat immer nur eine Entity die Umrandung. Ein Hinweis mit `entity` übernimmt sie, und `HidePrompt` lässt eine Umrandung von `Outline` stehen. `Config.Outline` entscheidet wie überall, ob sie gezeichnet wird und in welcher Farbe.

## Eine Progressbar, die wartet

| Export | Rückgabe |
|--------|----------|
| `Progress(options, after?)` | `true`, wenn die Leiste bis zum Ende lief, `false`, wenn sie abgebrochen wurde oder nicht starten konnte. |
| `CancelProgress()` | Nichts. Bricht die laufende Leiste ab. |
| `IsProgressActive()` | `true`, solange eine Leiste läuft oder zu sehen ist. |

`options` haben das Format von ox_libs `progressBar`:

```lua
local done = exports.di_interact:Progress({
    duration = 5000,          -- Millisekunden
    label = 'Repariere',
    canCancel = true,         -- die Abbrechen-Taste der config.lua beendet sie
    useWhileDead = false,
    disable = { move = true, car = true, combat = true, mouse = false, sprint = true },
    anim = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 49 },   -- oder { scenario = 'PROP_HUMAN_BUM_BIN' }
    prop = { model = 'prop_tool_wrench', bone = 60309, pos = vec3(0.0, 0.0, 0.0), rot = vec3(0.0, 0.0, 0.0) },
    icon = 'stopwatch',       -- optional, nur für diese Leiste
})
if done then
    -- der Spieler hat bis zum Ende gewartet
end
```

Der Aufruf wartet, bis die Leiste endet. Er gibt sofort `false` zurück, wenn schon eine andere Leiste läuft oder wenn der Spieler tot ist und `useWhileDead` nicht gesetzt ist. Stirbt der Spieler, endet eine laufende Leiste genauso. `prop` ist ein Prop oder eine Liste von Props. Sie existieren nur im Spiel des Spielers selbst.

Mit einer Funktion als zweitem Argument kehrt der Aufruf sofort zurück, und die Funktion bekommt das Ergebnis:

```lua
exports.di_interact:Progress({ duration = 5000, label = 'Repariere' }, function(done)
    print(done)
end)
```

## Eine Progressbar, die nur anzeigt

Für ein Script, das die Zeit selbst führt, zum Beispiel auf dem Server:

| Export | Rückgabe |
|--------|----------|
| `ShowProgress(info)` | `true`, wenn die Leiste zu sehen ist, `false`, solange eine wartende Leiste läuft. |
| `HideProgress()` | Nichts. Blendet sie aus. |

```lua
exports.di_interact:ShowProgress({
    label = 'Hacke',
    hint = '[X] Stopp',       -- klein, unter den Kästchen
    duration = 8000,          -- die Leiste füllt sich über diese Zeit
    icon = 'stopwatch',       -- optional
})
-- später, wenn dein Script sagt, dass die Arbeit fertig ist:
exports.di_interact:HideProgress()
```

Diese Leiste spielt keine Animation und sperrt keine Steuerung. Sie füllt sich über `duration` und bleibt voll, bis du sie ausblendest.

## Benachrichtigungen

| Export | Rückgabe |
|--------|----------|
| `Notify(message, kind?, duration?, title?)` | Nichts. Zeigt eine Karte am linken Rand. |

```lua
exports.di_interact:Notify('Das Tor ist offen.', 'success', 5000, 'Garage')
exports.di_interact:Notify({ title = 'Garage', description = 'Das Tor ist offen.', type = 'success' })   -- das Format von ox_lib geht auch
```

`kind` ist `'inform'` (oder `'info'`), `'success'`, `'warning'` oder `'error'`; alles andere wird `'inform'`. `duration` ist in Millisekunden, Standard ist `Config.Notify.duration`. Ohne Titel bekommt die Karte den Namen ihrer Art als Überschrift (Info, Erfolg, Warnung, Fehler) und der Text steht darunter; mit `Config.Notify.kindTitle = false` steht der Text in der Zeile der Überschrift.

Aus einem Server-Script:

```lua
TriggerClientEvent('di_interact:client:notify', source, 'Das Tor ist offen.', 'success', 5000, 'Garage')
```

## Die Ansage

| Export | Rückgabe |
|--------|----------|
| `Announce(title, message, duration?)` | Nichts. Zeigt die Karte oben in der Mitte. |

Eine Ansage ist für alle gedacht, sie kommt also meist vom Server:

```lua
TriggerClientEvent('di_interact:client:announce', -1, 'Server', 'Neustart in 10 Minuten.', 15000)
```

`duration` ist in Millisekunden, Standard ist `Config.Announce.duration`. Das [Admin-Menü](../admin-menu/README.md) schickt seine Ankündigungen so, solange di_interact läuft.

## Mit di_core

di_core ab 0.7.0 kennt di_interact als UI-Provider. In der `config.lua` von di_core:

```lua
Config.UI = {
    notify = 'auto',     -- di_interact, solange es läuft, sonst ox_lib
    progress = 'auto',
    textUI = 'auto',
}
```

`'auto'` ist der Standard. `'di_interact'` verlangt es beim Namen und fällt trotzdem auf ox_lib zurück, solange die Resource gestoppt ist. `'ox_lib'` bleibt bei ox_lib, auch wenn di_interact läuft.

In einem Script, das di_core nutzt, rufst du die Bridge auf und nicht die Exports, damit die Wahl des Serverbetreibers zählt:

| di_core | di_interact |
|---------|-------------|
| `DI.Notify(message, kind, duration, title)` (Client), `DI.Notify(src, message, kind, duration, title)` (Server) | `Notify` |
| `DI.ShowTextUI(text, options)` | `ShowPrompt`. `options.entity` bekommt die Umrandung, auch wenn ein anderes System den Hinweis selbst zeichnet. |
| `DI.HideTextUI()` | `HidePrompt` |
| `DI.Progress(options)` | `Progress` |
| `DI.CancelProgress()` | `CancelProgress` |
| `DI.IsProgressActive()` | `IsProgressActive` |
| `DI.ShowProgress(info)` | `ShowProgress` |
| `DI.HideProgress()` | `HideProgress` |

`DI.ShowProgress` gibt `false` zurück, wenn der gewählte Provider keine Leiste hat, die nur anzeigt (ox_lib hat keine). Ein Script zeichnet dann seine eigene Leiste: So behält Farming seine eigene Leiste auf einem Server ohne di_interact.
