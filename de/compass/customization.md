---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu und hänge deinen eigenen Code in Compass & Ping ein. Alles hier bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

Diese Dateien sind vom Escrow ausgenommen:

| Datei | Inhalt |
|-------|--------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache. |
| `server/open.lua` | Server-Hooks: zusätzliche Ping-Regeln, wer einen Ping noch sieht, ein Callback pro Ping, die Todesprüfung. |
| `client/open.lua` | Client-Hooks: Benachrichtigungen, zusätzliche Ping- und Kompass-Regeln, die Todesprüfung, ein Callback pro Ping. |
| `client/textures.lua`, `client/atlas.lua` | Das Kompassbild und wo jeder Teil davon liegt. Siehe [Das Kompassbild](#das-kompassbild). |

Alles andere ist per Escrow geschützt.

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale` in `config.lua` wählt die Sprache:

```lua
Config.Locale = 'auto'  -- die in di_core gesetzte Sprache (dort Config.Locale)
Config.Locale = 'de'    -- Deutsch nur für den Kompass
```

`'auto'` folgt di_core. So gilt eine Einstellung dort für jedes Script von D.I-Store. Gibt es für den Code keine Datei, nutzt das Script Englisch und gibt eine Warnung in der Konsole aus.

### Sprache hinzufügen

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/nl.lua`.
2. Ändere in der Kopie `Locales.en` in `Locales.nl` und übersetze die Texte auf der rechten Seite.
3. Setze `Config.Locale = 'nl'` in `config.lua`, oder in der `config.lua` von di_core für alle Scripts.
4. Starte `di_compass` neu.

Behalte jedes `%s`: Es wird durch eine Zahl ersetzt. Ein Text, den du weglässt, erscheint auf Englisch, und die Konsole nennt ihn einmal.

> [!NOTE]
> Der Kompass zeichnet die Entfernung aus seinem eigenen Bild. Es enthält die Ziffern, ein Leerzeichen und die Buchstaben `m` und `м`. Andere Buchstaben in deinem Text `distance` erscheinen unter der Raute in der Welt, aber nicht auf dem Kompass.

### Texte

| Schlüssel | Englischer Text |
|-----------|-----------------|
| `keybind` | `Ping (mark a spot)` |
| `blip_location` | `Ping` |
| `blip_enemy` | `Enemy ping` |
| `distance` | `%s m` |
| `compass_shown` | `Compass shown.` |
| `compass_hidden` | `Compass hidden. Type the command again to show it.` |
| `compass_command` | `Show or hide the compass` |
| `ping_rate_limited` | `Too many pings. Wait a moment.` |

`keybind` ist der Name der Taste unter **Einstellungen > Tastenbelegung > FiveM**. `ping_rate_limited` ist der Hinweis für einen Spieler über `Config.Ping.rateLimit`.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanPing(src, kind, position)` | Bevor ein Ping gesetzt wird, nach jeder eingebauten Prüfung. Gib `false` zurück, um abzulehnen, zum Beispiel während der Spieler Handschellen trägt. |
| `Open.GetAudience(src)` | Wenn ein Ping gesetzt wird. Gibt zusätzliche Server-IDs zurück, die ihn sehen. Siehe [Wer einen Ping sieht](./sharing.md#dein-eigenes-party-script-oder-squad-script). |
| `Open.OnPing(src, mark, recipients)` | Nachdem ein Ping gesetzt wurde. `mark` enthält `id`, `ownerId`, `ownerName`, `kind`, `position`, `durationMs` und `onMate`. `ownerId` gibt es nur auf dem Server: Kein Spieler bekommt diese ID. `recipients` enthält die Server-IDs, die ihn bekommen haben. Fremde darunter haben die Markierung ohne den Namen bekommen (siehe [Teammitglieder und Fremde](./sharing.md#teammitglieder-und-fremde)). `onMate` ist `true` bei einem Gegner-Ping, der ein Teammitglied markiert hat und zum Orts-Ping wurde. |
| `Open.IsDead(src)` | Ob der Spieler als tot gilt. Standardmäßig prüft der Hook die Gesundheit des Peds, die Todes-Metadaten von Qbox und die State Bags `isDead` / `dead`. Nutzt dein Death-Script eine andere Prüfung, ergänze sie hier. |

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.Notify(message, kind)` | Meldungen an den Spieler, zum Beispiel von `/compass` oder über dem Ping-Limit. Nutzt standardmäßig die Benachrichtigung von di_core. |
| `OpenClient.CanPing()` | Bevor die Ping-Taste etwas tut. Gib `false` zurück, um sie zu sperren. |
| `OpenClient.CanShowCompass()` | Zweimal pro Sekunde. Gib `false` zurück, um den Kompass auszublenden, zum Beispiel wenn die Kompass-Einstellung deines HUDs aus ist. |
| `OpenClient.IsDead()` | Ob dieser Spieler tot oder am Boden ist. Standardmäßig prüft der Hook die Gesundheit des Peds, die State Bags `isDead` / `dead` und die Todes-Metadaten von Qbox (`isdead`, `inlaststand`), wie `Open.IsDead` auf dem Server. |
| `OpenClient.OnPing(mark)` | Ein Ping hat diesen Spieler erreicht, auch sein eigener. `mark` ist dasselbe wie in `Open.OnPing`, aber ohne `ownerId`: Beim eigenen Ping des Spielers steht stattdessen `mine = true` darin. `ownerName` ist leer, wenn dieser Spieler für den Absender ein Fremder ist. |

## Exports und Events

### Client

```lua
-- Blende den Kompass aus, solange deine Vollbild-UI offen ist, und danach wieder ein.
TriggerEvent('di_compass:setVisible', false)
TriggerEvent('di_compass:setVisible', true)

exports.di_compass:SetCompassVisible(false)  -- dasselbe als Export
exports.di_compass:IsCompassVisible()        -- ob er gerade auf dem Bildschirm ist
exports.di_compass:GetPings()                -- die Pings, die dieser Spieler sieht
```

`GetPings` gibt eine Liste aus `{ id, mine, ownerName, kind, position, expiresIn }` zurück, mit `expiresIn` in Millisekunden. `mine` ist `true` bei den eigenen Pings des Spielers; andere Spieler bekommen nie die Server-ID des Absenders. `ownerName` ist leer bei Pings von Spielern, für die dieser Spieler ein Fremder ist.

### Server

```lua
-- Setzt einen Ping für einen Spieler, mit den Server-Prüfungen eines Tastendrucks.
local id, reason = exports.di_compass:Ping(source, 'location', vec3(x, y, z))

exports.di_compass:RemovePings(source)  -- entfernt alle Pings des Spielers, gibt die Anzahl zurück
exports.di_compass:GetPings(source)     -- Liste aus { id, kind, position, expiresIn }
```

`Ping` gibt die Ping-ID zurück, oder `nil` und den Grund der Ablehnung. Es laufen die Server-Prüfungen eines Tastendrucks: Pings eingeschaltet (`Config.Ping.enabled`), die Art, die Abklingzeit und das Limit, ein geladener Charakter, am Leben, die Fahrzeugregel, die Reichweite und `Open.CanPing`. Übersprungen werden das Anfragebudget, das nur Tastendrücke bremst, und die Prüfungen des Clients (`OpenClient.CanPing`, das Pausenmenü).

## Das Kompassbild

Der Kompass ist ein einziges Bild, `textures/compass.png`, Pixel für Pixel gezeichnet. `client/atlas.lua` legt fest, wo jeder Teil liegt: das Band, die Nadel und die Ziffern. Ein Bild mit anderem Aufbau braucht einen neuen Atlas.

Die Bilder sind in `client/textures.lua` eingebettet, weil der FiveM-Client für GTA V Enhanced keine Ressourcen-Datei als Textur laden kann. Hast du ein Bild in `textures/` geändert, bette es neu ein:

```bash
powershell -ExecutionPolicy Bypass -File textures\embed.ps1
```

Die Farben der Pings kommen aus `Config.Kinds`, nicht aus dem Bild.
