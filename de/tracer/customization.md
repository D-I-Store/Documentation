---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Resource verschlüsselt ist. Sie enthalten die Hooks unten; passe sie an deinen Server an.

## Client-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `OpenClient.Notify(message, kind)` | die Benachrichtigung von di_core | Meldungen des Clients, z. B. "Du kannst keine Tracer nutzen.". |
| `OpenClient.CanOpenMenu()` | `true` | Eine zusätzliche Regel, bevor das Einstellungsmenü öffnet, z. B. nicht, solange der Spieler tot oder gefesselt ist. Gib `false` zurück, damit es zu bleibt. |
| `OpenClient.CanTrace(weapon, followed)` | `true` | Wird für jede Kugel gefragt, die eine Linie zeichnen würde. Gib `false` zurück, um keine zu zeichnen. `weapon` ist der Waffen-Hash, `followed` die Server-ID, die der Export `Follow` gesetzt hat, `nil` für die eigenen Kugeln. Halte ihn schlank: er läuft für jede Kugel. |
| `OpenClient.OnSettingsChanged(settings)` | nichts | Der Spieler hat eine Einstellung geändert, im Menü oder über einen Export. `settings = { enabled, color }`, die Farbe als Hex. |

### Keine Tracer in einer Safezone

```lua
function OpenClient.CanTrace(weapon, followed)
    return LocalPlayer.state.inSafeZone ~= true
end
```

### Kein Menü, solange der Spieler tot ist

```lua
function OpenClient.CanOpenMenu()
    return not IsEntityDead(cache.ped)
end
```

## Server-Hooks

| Hook | Standard | Wofür |
| --- | --- | --- |
| `Open.CanUse(src, allowed)` | `allowed` | Ob ein Spieler Tracer nutzen darf. Wird nur mit `Config.Access.enabled = true` gefragt. `allowed` ist die Antwort von `Config.Access`; gib `true` oder `false` zurück, um selbst zu entscheiden, z. B. aus einem eigenen VIP-System. |

### Tracer für VIPs aus deinem eigenen System

```lua
function Open.CanUse(src, allowed)
    if allowed then return true end
    return exports.my_vip:IsVip(src) == true
end
```

Der Server fragt diesen Hook, wenn der Spieler lädt, wenn sich sein Job oder seine Gang ändert und jedes Mal, wenn er das Menü öffnet.

## Befehle

| Befehl | Was er macht |
| --- | --- |
| `/tracer` | Öffnet das Einstellungsmenü: Tracer an oder aus und die Farbe. Umbenennen in `Config.Command`. |

Mit `Config.Key` hat das Menü auch eine Taste, die jeder Spieler in den Tastenbelegungen des Spiels ändern kann.

## Exports

Alle Exports gibt es auf dem Client.

```lua
exports.di_tracer:Follow(serverId)    -- die Tracer dieses Spielers statt der eigenen zeichnen
exports.di_tracer:Follow(nil)         -- zurück zu den eigenen Tracern
exports.di_tracer:GetFollowed()       -- die Server-ID, die Follow gesetzt hat, oder nil
exports.di_tracer:OpenMenu()          -- öffnet das Einstellungsmenü wie /tracer
exports.di_tracer:IsEnabled()         -- true, wenn die eigenen Tracer zeichnen (Einstellung an und Zugriff)
exports.di_tracer:SetEnabled(enabled) -- schaltet die eigenen Tracer an oder aus und speichert das
exports.di_tracer:GetColor()          -- die Farbe des Spielers als Hex, z. B. '#ffe14d'
exports.di_tracer:SetColor(hex)       -- setzt eine Farbe aus Config.Colors und speichert sie; false für jede andere
```

`SetEnabled` und `SetColor` speichern die Einstellung wie das Menü und rufen `OpenClient.OnSettingsChanged` auf. Damit kannst du die Tracer-Einstellungen in ein eigenes Einstellungsmenü holen; setze `Config.Command = false`, wenn Spieler nur deins nutzen sollen.

## Zuschauen

Ein Spieler sieht nur seine eigenen Tracer. Ein Spectate-Tool für Admins kann sie auf die Schüsse des beobachteten Spielers umschalten, damit der Admin sieht, wohin dieser schießt. Das [Admin-Menü](../admin-menu/README.md) (`di_admin`) macht das von selbst. Für ein eigenes Spectate-Tool:

```lua
-- Im Client-Teil deines Spectate-Tools:
local function startSpectate(targetServerId)
    -- ... dein Spectate-Code ...
    exports.di_tracer:Follow(targetServerId)
end

local function stopSpectate()
    -- ... dein Spectate-Code ...
    exports.di_tracer:Follow(nil)
end
```

Solange es einem Spieler folgt:

- Die Linien zeigen die Kugeln dieses Spielers, von seiner Mündung zu seinen Einschlägen, in der eigenen Farbe des Admins.
- Sie erscheinen unabhängig davon, ob die eigenen Tracer des Admins an oder aus sind, und unabhängig von `Config.Access`.
- Die eigenen Kugeln des Admins zeichnen nichts.
- Bei jedem Wechsel werden die Linien auf dem Bildschirm gelöscht, damit keine Linie des vorigen Spielers stehen bleibt.
- Solange der beobachtete Spieler zu weit weg ist, als dass das Spiel ihn kennt, wird nichts gezeichnet; seine Linien kommen zurück, sobald er wieder in Reichweite ist.

`Follow` mit der eigenen Server-ID des Admins geht auch und zeichnet die eigenen Tracer, selbst wenn sie ausgeschaltet sind.

> [!NOTE]
> Den Endpunkt einer Kugel ohne Einschlag (in den Himmel) liefert die Kamera auf dem Bildschirm des Admins. Ein Spectate-Tool, das die Sicht des beobachteten Spielers zeigt, bekommt dessen Zielrichtung; eines mit freier Kamera kann eine solche Linie in eine andere Richtung enden lassen. Kugeln, die etwas treffen, enden immer am Treffer.

## Locales

`locales/en.lua` und `locales/de.lua` enthalten jeden Text. `Config.Locale = 'auto'` übernimmt die Sprache von di_core. Um der Palette eine Farbe mit einem Namen in beiden Sprachen hinzuzufügen, trag `color_<id>` in beide Dateien ein.
