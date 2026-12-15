---
order: 2
---

# Anpassung

`client/open.lua` und `server/open.lua` bleiben bearbeitbar, wenn die Ressource verschlüsselt ist. Sie enthalten die Hooks unten; ändere sie passend zu deinem Server. Jeder Hook läuft geschützt: Ein Fehler in einem Hook wird in der Konsole genannt, und das Script läuft weiter (eine fehlgeschlagene Prüfung zählt als "nein").

## Client-Hooks

| Hook | Standard | Wofür er da ist |
| --- | --- | --- |
| `OpenClient.CanOpen(locationId)` | `true` | Eine zusätzliche Regel, bevor sich der Editor öffnet, z. B. nicht in Handschellen. `locationId` ist eine ID aus `Config.Locations`, oder `'command'`. Den Abstand und die Zugriffsregeln prüft der Server selbst. |
| `OpenClient.IsDead()` | Ped-Gesundheit, `isdead` / `inlaststand` von Qbox, die State Bags `isDead` / `dead` | Ob der Spieler als tot oder am Boden zählt: Der Editor öffnet sich dann nicht, und ein offener Editor schließt sich. |
| `OpenClient.OnOpen(locationId, weapon)` | nichts | Der Editor hat sich geöffnet, z. B. um dein HUD solange auszublenden. Das HUD und Radar des Spiels blendet das Script selbst aus. |
| `OpenClient.OnClose()` | nichts | Der Editor hat sich geschlossen. |
| `OpenClient.Notify(message, kind)` | die Benachrichtigung von di_core | Die Meldungen des Editors: eine Ablehnung, "Änderungen für $ 500 übernommen.". `kind` ist `'inform'`, `'success'` oder `'error'`. |
| `OpenClient.ShowPrompt(text, entity)` / `OpenClient.HidePrompt()` | die Text-UI von di_core | Der Hinweis "[E] Waffe anpassen" im Tasten-Modus. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |

### Nicht in Handschellen

```lua
function OpenClient.CanOpen(locationId)
    return not LocalPlayer.state.isCuffed
end
```

## Server-Hooks

`location` ist ein Ort aus `Config.Locations`, wie das Script ihn hält (`{ id, label, coords, jobs, gangs, ace }`), oder `{ id = 'command' }`, wenn der Befehl den Editor geöffnet hat. Ein `set` ist, was eine Waffe trägt: `{ components = { 'COMPONENT_...', ... }, tint = 0..31 }`.

| Hook | Standard | Wofür er da ist |
| --- | --- | --- |
| `Open.CanUse(src, location)` | `true` | Eine zusätzliche Regel, bevor ein Spieler den Editor nutzen darf, nach den eingebauten Prüfungen (Abstand, `Config.Access` und die Filter des Orts). Sie läuft beim Öffnen und bei jeder Änderung. Gib `false` zurück, um abzulehnen; ein zweiter Wert kann einen Locale-Schlüssel nennen. |
| `Open.IsDead(src)` | Ped-Gesundheit, `isdead` / `inlaststand` von Qbox, die State Bags `isDead` / `dead` | Ob der Spieler als tot oder am Boden zählt (dann kein Bearbeiten). Ein Fehler hier drin zählt als tot. Ändere `OpenClient.IsDead` genauso. |
| `Open.Price(src, weapon, old, new, price)` | `price` | Was eine Änderung kostet. `old` und `new` sind die Sets vorher und nachher, `price` die Summe aus `Config.Prices`. Gib eine andere Zahl zurück, um ihn zu ändern (`0`: kostenlos). |
| `Open.OnApplied(src, weapon, set, paid)` | nichts | Die Waffe eines Spielers hat neue Teile bekommen, bezahlt und gespeichert. |
| `Open.Log(src, action, data)` | eine Konsolenzeile, solange `Config.Debug` an ist | Für deine Logs oder einen Discord-Webhook. `action` ist `'apply'`, `data` ist `{ weapon, set, paid }`. |

### Nur mit Werkzeugkasten

```lua
function Open.CanUse(src, location)
    if not DI.HasItem(src, 'weapon_toolkit', 1) then return false, 'not_now' end
    return true
end
```

### Kostenlos für die Polizei

```lua
function Open.Price(src, weapon, old, new, price)
    if DI.HasJob(src, 'police') then return 0 end
    return price
end
```

## Exports

### Client

| Export | Was er macht |
| --- | --- |
| `exports.di_weaponmods:Open(locationId)` | Öffnet den Editor für die Waffe in der Hand. Ohne `locationId` öffnet er sich wie mit dem Befehl (braucht `Config.Command.enabled`); mit einer ID aus `Config.Locations` öffnet er sich dort, mit den Prüfungen dieses Orts. |
| `exports.di_weaponmods:Close()` | Schließt den Editor. |
| `exports.di_weaponmods:IsOpen()` | Ob der Editor offen ist. |

```lua
-- Eine eigene Werkbank öffnet den Editor ihres Orts.
exports.di_weaponmods:Open('pillbox')
```

### Server

| Export | Was er macht |
| --- | --- |
| `exports.di_weaponmods:GetMods(src, weapon)` | Was die Waffe eines Spielers trägt: `{ components, tint }`, oder `nil` für eine Waffe im Standard. |
| `exports.di_weaponmods:GetAllMods(src)` | Jede Waffe eines Spielers, die etwas trägt: `weapon -> { components, tint }`. |
| `exports.di_weaponmods:SetMods(src, weapon, components, tint)` | Setzt Teile an die Waffe eines Spielers, ohne Preis und ohne Prüfung des Orts, z. B. für eine Belohnung oder einen eigenen Shop. Teile, die die Waffe nicht nimmt, fallen weg. Gibt zurück, ob es geklappt hat. |
| `exports.di_weaponmods:ClearMods(src, weapon)` | Nimmt alle Teile von der Waffe eines Spielers. Gibt zurück, ob es geklappt hat. |

```lua
-- Eine Kiste gibt ein Karabinergewehr mit Schalldämpfer und Visier.
exports.di_weaponmods:SetMods(source, 'WEAPON_CARBINERIFLE', { 'COMPONENT_AT_AR_SUPP', 'COMPONENT_AT_SCOPE_MEDIUM' }, 0)
```

Die Sets gehören zum Charakter des Spielers: Mit Qbox oder ESX startet ein neuer Charakter mit Waffen im Standard. `SetMods` und `ClearMods` erreichen das Spiel des Spielers sofort, und die Waffe in der Hand ändert sich gleich.

## Datenbank

Das Script legt beim ersten Start eine Tabelle an:

| Spalte | Was sie enthält |
| --- | --- |
| `owner` | Der Identifier des Charakters von di_core. |
| `weapon` | Der Spielname der Waffe, z. B. `WEAPON_CARBINERIFLE`. |
| `components` | Die Teile als JSON-Liste. |
| `tint` | Die Farbe, `0` bis `31`. |
| `updated_at` | Der Zeitpunkt der letzten Änderung (Unix-Sekunden). |

Eine Waffe im Standard hat keine Zeile.
