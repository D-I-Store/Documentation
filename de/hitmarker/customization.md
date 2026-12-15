---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Resource verschlüsselt ist. Sie enthalten die Hooks unten; passe sie an deinen Server an.

## Client-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `OpenClient.CanShow(hit)` | `true` | Ob ein Treffer sich zeigt: sein Sound und seine Zahl. Gib `false` zurück, um ihn zu verbergen, z. B. in einer Safezone, bei einem Teamkollegen oder solange dein HUD ausgeblendet ist. |
| `OpenClient.OnHit(hit)` | nichts | Wird für jeden gezeigten Treffer einmal aufgerufen, sobald sein Schaden feststeht. Z. B. für deine eigene Statistik. |
| `OpenClient.Notify(message, kind)` | die Benachrichtigung von di_core | Meldungen des Skripts (das Zurücksetzen im Menü). |

`hit` enthält:

| Feld | Was es enthält |
| --- | --- |
| `victim` | Den Ped, als Entity-Handle auf diesem Client. |
| `player` | `true`, wenn der Getroffene der Ped eines anderen Spielers ist. |
| `damage` | Den Schaden, den die Zahl zeigt, ganz. |
| `headshot` | `true` bei einem Treffer auf den Kopf. |
| `killed` | `true`, wenn der Treffer den Getroffenen getötet hat. |
| `armour` | `true`, wenn der Getroffene nach dem Treffer noch Rüstung trägt. |
| `confirmed` | `true`, wenn der Server den Schaden genannt hat (ein Ped, das ein anderer Client besitzt). |

Bei einem Treffer auf ein Ped, das ein anderer Client besitzt, wird `CanShow` gefragt, wenn das Spiel den Treffer meldet (vor dem Sound). Kommt die Antwort des Servers zuerst, wird es für die Zahl noch einmal gefragt. `OnHit` bekommt den endgültigen Schaden: den des Servers, wenn er den Treffer bestätigt hat.

### Treffer auf Teamkollegen verbergen

```lua
function OpenClient.CanShow(hit)
    if hit.player and LocalPlayer.state.team then
        local index = NetworkGetPlayerIndexFromPed(hit.victim)
        local serverId = index ~= -1 and GetPlayerServerId(index)
        if serverId and Player(serverId).state.team == LocalPlayer.state.team then
            return false
        end
    end
    return true
end
```

## Server-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `Open.CanConfirm(src, hit)` | `true` | Ob der Server dem Schützen (`src`) sagt, was ein Treffer auf ein Ped, das ein anderer Client besitzt, angerichtet hat. Gib `false` zurück, um ihn stumm zu halten, z. B. in einer Safezone. |

`hit` enthält `victim` (den Ped auf dem Server), `player`, `damage` (ganz, `0`, wenn das Spiel des Schützen keinen genannt hat), `headshot`, `killed` und `weapon` (den Hash der Waffe). Es geht nur um die Zahl des Schützen: sein Sound spielt trotzdem, und mit einem `Config.Confirm.timeout` über `0` zeigt ein Treffer ohne Antwort nach Ablauf trotzdem die eigene Lesart des Schützen.

Ein Treffer, den eine andere Resource abgebrochen hat, bevor di_hitmarker ihn sah, wird nie bestätigt. Starte di_hitmarker nach deinem Anticheat.

## Das Einstellungsmenü

`/hitmarker` (umbenennen in `Config.Command`) öffnet das Menü. Jeder Spieler stellt sein eigenes ein:

| Zeile | Was sie macht |
| --- | --- |
| Schadenszahlen | An oder aus. |
| Treffer-Sound | An oder aus. Schaltet auch den Rüstungsbruch-Sound. |
| Treffer-Sound-Effekt | Wählt einen aus `Config.Sounds`. Er spielt einmal als Vorschau. |
| Kopftreffer-Sound | An oder aus. Aus: ein Kopftreffer spielt den Treffer-Sound. |
| Kopftreffer-Sound-Effekt | Wählt einen aus `Config.Sounds`, mit Vorschau. |
| Schriftart | Wählt eine aus `Config.Fonts`. |
| Farbe: Leben, Rüstung, Kopftreffer | Wählt eine aus `Config.Colors`. |
| Test anzeigen | Drei Zahlen vor dem Spieler, jede mit ihrem Sound: ein Treffer aufs Leben, einer, der die Rüstung bricht, und ein Kopftreffer. |
| Auf Standard zurücksetzen | Holt `Config.Defaults` zurück. |
| Schließen | Schließt das Menü. |

Die Pfeiltasten hoch und runter wählen eine Zeile, links und rechts ändern ihren Wert, Enter schaltet oder wählt sie, Esc oder Rücktaste schließen das Menü. Die Maus geht auch: klick auf eine Zeile oder auf die Pfeile neben einem Wert. Jede Änderung wird sofort auf dem PC des Spielers gespeichert. Ohne Sounds in `Config.Sounds` fallen die Sound-Zeilen weg.

## Exports

### Client

```lua
exports.di_hitmarker:OpenMenu()                      -- öffnet das Einstellungsmenü
exports.di_hitmarker:CloseMenu()                     -- schließt es
exports.di_hitmarker:IsEnabled()                     -- false, solange ein Skript den Hitmarker ausgeschaltet hat
exports.di_hitmarker:SetEnabled(state)               -- false: keine Sounds und keine Zahlen; true: wieder an
exports.di_hitmarker:GetSettings()                   -- eine Kopie der Einstellungen des Spielers
exports.di_hitmarker:SetSettings(patch)              -- ändert und speichert Felder, gibt die Einstellungen zurück
exports.di_hitmarker:ShowDamage(coords, damage, kind) -- eine eigene Zahl, gibt zurück, ob sie sich zeigt
```

- `SetEnabled` wird nicht gespeichert: jeder Start beginnt eingeschaltet, und die eigenen Einstellungen des Spielers bleiben, wie sie sind. Nutze es für ein Minispiel, eine Zwischensequenz oder ein eigenes Menü.
- `GetSettings` und `SetSettings` nutzen die Felder von `Config.Defaults`: `numbers`, `hitSound`, `hitSoundId`, `headshotSound`, `headshotSoundId`, `font` und `colors = { health, armor, headshot }`. Ein Feld, das in `patch` fehlt oder falsch ist, behält seinen Wert. Eine Farbe darf hier jedes `#rrggbb` sein, auch eines, das in der Palette fehlt.
- `ShowDamage` zeichnet eine Zahl, die von `coords` (ein `vector3`) aufsteigt, in der Schriftart des Spielers und der Farbe von `kind` (`'health'`, `'armor'` oder `'headshot'`, `'health'`, wenn weggelassen). Sie spielt keinen Sound und zeigt nichts, solange der Spieler die Zahlen aus hat oder der Hitmarker ausgeschaltet ist.

```lua
-- Eine Zahl über einem Ped für Schaden, den dein eigenes Skript angerichtet hat.
local coords = GetEntityCoords(ped) + vector3(0.0, 0.0, 1.0)
exports.di_hitmarker:ShowDamage(coords, 25, 'armor')
```

### Server

```lua
exports.di_hitmarker:SetEnabled(source, state) -- schaltet den Hitmarker eines Spielers aus (false) oder an (true)
```

Es gibt `false` zurück, wenn der Spieler nicht online ist. Wie der Client-Export wird es nicht gespeichert.

## Eigene Sounds

1. Lege die Datei in `html/sounds/`, z. B. `html/sounds/bell.ogg`. Nimm einen einfachen Dateinamen ohne Leerzeichen.
2. Trage sie in `Config.Sounds` ein:

```lua
{ id = 'bell', label = 'Glocke', file = 'bell.ogg' },
```

3. Starte die Resource neu. Der Sound steht im Menü für den Treffer und für den Kopftreffer. Kurze Sounds passen am besten: jeder Treffer spielt einen.

Um den Rüstungsbruch-Sound zu ersetzen, lege deine Datei in `html/sounds/` und trage sie in `Config.ArmourCrackSound` ein.

## Texte

Die Texte des Menüs und die Farbnamen stehen in `locales/en.lua` und `locales/de.lua`. Eine Farbe aus `Config.Colors` mit `label = 'color_pink'` nimmt ihren Namen aus einem Schlüssel `color_pink`, den du in beiden Dateien ergänzt.
