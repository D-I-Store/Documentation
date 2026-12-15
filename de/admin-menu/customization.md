---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, binde deine Skripte für Häuser, Garagen, Medizin und Inventar an, schreibe aus anderen Skripten ins Log und ändere den Bildschirm. Alles hier bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `config_server.lua` | Einstellungen, die nur der Server liest: die Discord-Webhooks, auch der für Screenshots. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks des Menüs selbst: wer es öffnen darf, Beleben, die Ankündigung, der Neustart, Fahrzeugschlüssel, Hunger und Durst, Stummschalten, Screenshots, Dienst, eigene Zahlen und was nach einem Log-Eintrag oder einer Aktion passiert. |
| `server/open/lists.lua` | Server-Hooks, die deinen Server lesen: Fahrzeuge (auch eines geben und ein Kennzeichen ändern), Fraktionsmitglieder und ihre Kasse, Häuser und Lagerhallen. |
| `server/open/storage.lua` | Server-Hooks für Kofferräume, Lager und das Inventar eines Spielers. |
| `server/open/world.lua` | Server-Hooks für Wetter und Uhrzeit. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel vor dem Öffnen, Benachrichtigungen, Fahrzeugnamen, das Ersatz-Beleben, der Hinweis eines Werkzeugs, das Aussehen eines Spielers nach einem Ped-Wechsel, Dienst und das Wetter-Skript im Spiel. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch werden mitgeliefert. `Config.Locale = 'auto'` folgt di_core, sodass eine Einstellung dort für jedes D.I-Store Skript gilt.

Eine Sprache hinzufügen:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Ein Text, den du auslässt, erscheint auf Englisch. Der Bildschirm nimmt seine Texte aus derselben Datei, in `html/` gibt es also nichts zu übersetzen. In den Texten des Logs (`logtext_...`) zeigt `**` um einen Teil ihn in Weiß.

## Server-Hooks

### Das Menü selbst

| Hook | Wann er läuft | Was du zurückgibst |
|------|---------------|--------------------|
| `Open.CanOpen(src, staff)` | Bevor das Menü öffnet. | `false` zum Ablehnen (und optional einen Textschlüssel, der mit `msg_` beginnt). |
| `Open.Revive(src)` | Ein Teammitglied belebt einen Spieler. Standard: qbx_medical, esx_death oder esx_ambulancejob. | `true`, wenn der Spieler belebt wurde. `false`: Das Menü heilt den Spieler in seinem eigenen Spiel. |
| `Open.Announce(text, staff)` | Eine Ankündigung wird gesendet. Standard: die Ansage-Karte von [Progress & Prompt](../interact/README.md), solange es läuft, sonst eine Benachrichtigung von di_core für alle. | Nichts. |
| `Open.Restart(reason)` | Direkt bevor die Spieler gekickt werden und der Server stoppt. | Nichts. Speichere hier, was gespeichert werden muss. |
| `Open.GiveKeys(src, entity, netId, plate)` | Ein Teammitglied hat mit der Werkzeugseite ein Fahrzeug gespawnt. Standard: qbx_vehiclekeys, auf ESX das Event `esx_garage:giveKeys`. | Nichts. Ruf hier dein Schlüssel-Skript auf. |
| `Open.Log(entry)` | Nach jedem Log-Eintrag. `entry` = `{ type, at, name, ref, license, text }`. | Nichts. Sende ihn hier an dein eigenes Logging. Discord braucht keinen Hook, siehe [Discord-Webhooks](./configuration.md#discord-webhooks). |
| `Open.FillNeeds(src)` | Ein Teammitglied füllt Hunger und Durst eines Spielers auf. Standard: die Metadaten von Qbox, esx_status auf ESX. | `true`, wenn es erledigt ist. |
| `Open.Mute(src, on)` | Nachdem ein Spieler stummgeschaltet oder wieder freigegeben wurde. Das Menü hat ihn im Voice-Chat des Spiels (den pma-voice nutzt) schon stummgeschaltet und hält seine Chat-Nachrichten auf. | Nichts. Ein Voice-Skript mit eigener Liste gehört hierher. |
| `Open.Screenshot(src, options, done)` | Ein Teammitglied fordert ein Bild vom Bildschirm eines Spielers an. `options` = `{ maxWidth, maxHeight }`. Standard: screencapture, sonst screenshot-basic. | Ruf `done(image)` mit dem Bild als Daten-Adresse auf (`data:image/webp;base64,...`) oder `done(nil)`. Gib `false` zurück, wenn keine Screenshot-Ressource läuft. |
| `Open.ScreenshotUpload(src, address, file, text)` | Ein Screenshot geht an den Webhook aus `ServerConfig.Webhooks.screenshots`. Standard: screencapture nimmt ihn auf und lädt ihn hoch. | Nichts. |
| `Open.Duty(src, staff, on)` | Ein Teammitglied hat den Dienst begonnen oder beendet. Schild, Log-Eintrag und Werkzeuge sind schon erledigt. | Nichts. Ein Dienst-Outfit oder eine Nachricht in deinem Discord gehört hierher. |
| `Open.OnAction(action, staff, target, details)` | Nachdem ein Teammitglied etwas mit einem Spieler getan hat. `details` enthält `reason`, `until`, `rank`, `dimension`, `text`, bei Geld, Gegenständen und Jobs `mode`, `account`, `item`, `amount`, `kind`, `job` und `grade` und bei den neueren Aktionen `health`, `armor`, `seconds` (Jail), `model`, `plate` (Fahrzeug geben) und `detail` (die Fun-Zeile). | Nichts. |

`staff` ist `{ src, license, name, rank = { id, label, level }, level }`. `target` ist `{ src, name, account, license, identifier }`. Ein Ziel, das nicht auf dem Server ist, hat kein `src` und `offline = true`.

### Wetter und Uhrzeit

`server/open/world.lua` enthält die zwei Hooks, die das Dashboard zuerst fragt:

| Hook | Wann er läuft | Was du zurückgibst |
|------|---------------|--------------------|
| `Open.SetWeather(weather, staff)` | Ein Teammitglied hat eine Wetterart gewählt (`'RAIN'`). Standard: Renewed-Weathersync. | `true`, wenn dein Wetter-Skript sie übernommen hat. `false`: Das Menü hält das Wetter selbst gleich. |
| `Open.SetTime(hour, minute, staff)` | Ein Teammitglied hat die Uhrzeit gesetzt. Standard: Renewed-Weathersync. | `true`, wenn dein Wetter-Skript sie übernommen hat. `false`: Das Menü hält die Uhrzeit selbst gleich. |

```lua
function Open.SetWeather(weather, staff)
    if GetResourceState('my_weather') == 'started' then
        exports.my_weather:SetWeather(weather)
        return true
    end
    return false
end
```

Solange das Menü Wetter oder Uhrzeit selbst gleich hält, muss ein Wetter-Skript im Spiel pausieren. `OpenClient.WorldSync(kind, own)` in `client/open.lua` sagt es ihm: `kind` ist `'weather'` oder `'time'`, `own` ist `true`, wenn das Menü übernimmt, und `false`, wenn es wieder abgibt. Der Standard pausiert esx_weather.

### Eigene Zahlen und Werte

`Open.DashboardTiles(staff)` ergänzt Zahlen im Dashboard, `Open.PlayerInfo(src, staff)` ergänzt Werte auf der Seite eines Spielers. Beide geben eine Liste zurück:

```lua
function Open.DashboardTiles(staff)
    return {
        { label = 'Houses', value = MySQL.scalar.await('SELECT COUNT(*) FROM houses') },
        { label = 'Company money', value = 250000, kind = 'money' },
    }
end
```

`kind` ist `'number'` (der Standard), `'money'`, `'text'` oder `'date'` (der Wert ist eine Unix-Zeit).

### Fahrzeuge

`server/open/lists.lua` liest die Fahrzeuge der Spieler: `player_vehicles` auf Qbox, `owned_vehicles` auf ESX und die eigene Tabelle von di_garage, solange di_garage die Fahrzeuge dort hält.

| Hook | Was er zurückgibt |
|------|-------------------|
| `Open.Vehicles(search, limit)` | Eine Liste von Fahrzeugen: `{ key, id, plate, model, hash, garage, out, owner }`. `key` identifiziert das Fahrzeug für die anderen Hooks, `id` ist, was die Liste zeigt. |
| `Open.GetVehicle(key)` | Ein Fahrzeug oder `nil`. |
| `Open.CountVehicles()`, `Open.CountVehiclesOf(identifier)` | Die Zahlen des Dashboards und der Seite eines Spielers. |
| `Open.CountCharacters()`, `Open.MoneyInCirculation()` | Die Dashboard-Zahlen "Registrierte Spieler" und "Geld im Umlauf". Bei `nil` zählt das Menü die Accounts, die es gesehen hat, oder das Geld der Spieler, die online sind. |
| `Open.ParkVehicle(vehicle)` | `true`, wenn das Fahrzeug eingeparkt ist. Das Menü nimmt es danach von der Karte, ein Fahrzeug, das nicht eingeparkt werden konnte, bleibt also stehen. |
| `Open.CharNames(identifiers)` | Die Charakternamen hinter einer Liste von Identifiern: `{ [identifier] = 'Vorname Nachname' }`. |
| `Open.GiveVehicle(target, model, plate, kind)` | Gibt einem Spieler dauerhaft ein Fahrzeug. `target` = `{ src, name, license, identifier }`, `plate` ist `nil` für ein beliebiges, `kind` das, was das Spiel zum Modell sagt (`'automobile'`, `'bike'`, `'boat'` ...). Gibt das Kennzeichen zurück oder `false` und einen Textschlüssel, der mit `msg_` beginnt. |
| `Open.ChangePlate(old, new, entity)` | Ein Teammitglied ändert das Kennzeichen eines Fahrzeugs. Schreib das neue Kennzeichen dorthin, wo dein Server es speichert. Gib `false` zurück (und optional einen Textschlüssel, der mit `msg_` beginnt), um abzulehnen, zum Beispiel wenn das Kennzeichen vergeben ist. Ein Fahrzeug ohne Besitzer braucht nichts. Im Standard folgen Kofferraum und Handschuhfach von ox_inventory oder di_inventory dem Kennzeichen. |

Ein Fahrzeug ohne `model`-Text benennt das Spiel des Teammitglieds über seinen `hash` (`OpenClient.VehicleName` in `client/open.lua`).

### Fraktionen

| Hook | Was er zurückgibt |
|------|-------------------|
| `Open.FactionMembers(name, kind, limit)` | Die Mitglieder in der Datenbank, auch die, die offline sind: `{ identifier, name, grade, license }`. `license` ist optional: Damit ist ein Teammitglied, das nicht da ist, davor geschützt, von einem niedrigeren Rang entfernt zu werden. Die Spieler, die online sind, ergänzt das Menü selbst. |
| `Open.FactionCounts(kind)` | `{ [name] = mitglieder }` oder `nil`, um die Spieler zu zählen, die online sind. |
| `Open.FactionLeaders(kind, bosses)` | `{ [name] = 'Vorname Nachname' }`. `bosses` nennt die Boss-Ränge jeder Fraktion. |
| `Open.FactionBank(name, kind)` | Das Geld der Fraktion oder `nil` für `-`. Standard: Renewed-Banking oder das Society-Konto von esx_addonaccount. |
| `Open.FactionKick(name, kind, identifier, src, fallback)` | `true`, wenn der Charakter die Fraktion verlassen hat. `src` ist `nil`, solange der Charakter offline ist. |

`kind` ist `'job'` oder `'gang'`.

### Häuser und Lagerhallen

Jedes Haus-Skript hält seine Häuser anders, deshalb haben diese zwei Seiten keinen Standard. Schalte sie in `Config.Pages` ein und fülle die zwei Hooks in `server/open/lists.lua`:

```lua
function Open.Properties(kind, search, limit)
    -- kind ist 'house' oder 'warehouse'
    local rows = MySQL.query.await('SELECT id, label, owner FROM houses WHERE label LIKE ? LIMIT ?',
        { '%' .. search .. '%', limit })
    local out = {}
    for _, row in ipairs(rows) do
        out[#out + 1] = { id = tostring(row.id), name = row.label, owner = row.owner or '-', tenants = '-', keys = '-' }
    end
    return out
end

function Open.PropertyAction(kind, id, action, staff)
    if action == 'goto' then
        local row = MySQL.single.await('SELECT x, y, z FROM houses WHERE id = ?', { id })
        return row and vector3(row.x, row.y, row.z) or nil
    end
    if action == 'remove' then
        return MySQL.update.await('DELETE FROM houses WHERE id = ?', { id }) > 0
    end
end
```

Das Lager eines Hauses oder einer Lagerhalle öffnet, wenn `Config.Storages.house` oder `Config.Storages.warehouse` seine Inventar-ID benennt.

### Kofferräume und Lager

`server/open/storage.lua` liest di_inventory oder ox_inventory, je nachdem, was läuft. Für ein anderes Inventar änderst du seine drei Funktionen:

| Hook | Was er zurückgibt |
|------|-------------------|
| `Open.StorageId(kind, target, netId)` | Die Inventar-ID eines Lagers oder `nil`. `kind` ist `'vehicle'`, `'faction'`, `'house'`, `'warehouse'` oder `'player'`; `target` das Kennzeichen, der Fraktionsname, die ID oder die Server-ID des Spielers. Ohne di_inventory und ox_inventory wird das Inventar eines Spielers über di_core gelesen. |
| `Open.GetStorage(id)` | `{ weight, maxWeight, size, slots = { { slot, name, label, count, image }, ... } }` (Gewichte in Gramm) oder `nil`. |
| `Open.RemoveFromStorage(id, slot)` | `true`, wenn alles in diesem Slot weg ist. |

## Client-Hooks

| Hook | Was er tut |
|------|------------|
| `OpenClient.CanOpen()` | Gib `false` zurück, um das Menü geschlossen zu halten (eine Cutscene, ein anderes Menü von dir). |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Laufen, wenn das Menü geöffnet und geschlossen wurde. Blende hier dein HUD aus. |
| `OpenClient.Notify(message, kind)` | Jede Nachricht des Menüs für den Spieler: die Antwort auf eine Aktion, eine Ablehnung, ein Ticket-Hinweis. Standard: die Benachrichtigung von di_core. |
| `OpenClient.VehicleName(hash)` | Der Name eines Fahrzeugmodells, das der Server nicht benennen konnte. |
| `OpenClient.Revive()` | Bringt den Spieler wieder auf die Beine, wenn kein Medizin-Skript es getan hat. |
| `OpenClient.ToolHint(text)` | Die Tasten von Noclip, solange es an ist, `nil`, wenn es ausging. Standard: die Textbox von ox_lib. |
| `OpenClient.VehicleSpawned(vehicle)` | Läuft, nachdem ein Teammitglied ein Fahrzeug gespawnt hat. Füll hier den Tank deines Tank-Skripts. |
| `OpenClient.WorldSync(kind, own)` | Das Menü beginnt oder beendet, Wetter oder Uhrzeit selbst gleich zu halten, siehe [Wetter und Uhrzeit](#wetter-und-uhrzeit). |
| `OpenClient.ResetPed(model)` | Gibt dem Spieler seinen eigenen Charakter zurück, nachdem ein Teammitglied sein Ped geändert hat. `model` ist das Modell, das er vorher hatte. Standard: illenium-appearance (Qbox), esx_skin mit skinchanger (ESX) und das Aussehen, das di_charcreator speichert. Ruf hier dein Kleidungs-Skript auf. |
| `OpenClient.Duty(on)` | Läuft, wenn dieses Teammitglied den Dienst begonnen oder beendet hat. Ein Dienst-Outfit oder ein Ton gehört hierher. |
| `OpenClient.Spectate(target)` | Läuft, wenn dieses Teammitglied beginnt, einen Spieler zu beobachten, erneut für jeden nächsten Spieler und mit `target = nil`, wenn das Beobachten endet. Standard: Mit gestartetem [di_tracer](../tracer/README.md) sieht das Teammitglied die Tracer des beobachteten Spielers. |

## Exports

Server:

| Export | Was er tut |
|--------|------------|
| `exports.di_admin:Log(kind, source, text)` | Schreibt einen Eintrag auf die Log-Seite. `kind` ist eine Art aus `Config.Logs.types`. `source` ist eine Server-ID oder `{ name, ref, license }` für jemanden, der gegangen ist. `**` um einen Teil des Textes zeigt ihn in Weiß. |
| `exports.di_admin:IsStaff(source)` | `true`, wenn der Spieler einen Teamrang hat. |
| `exports.di_admin:GetRank(source)` | `{ id, label, level }` oder `nil`. |
| `exports.di_admin:HasPermission(source, name)` | `true`, wenn der Rang des Spielers eine Aktion aus `Config.Permissions` ausführen darf. |
| `exports.di_admin:Ban(source, reason, seconds)` | Bannt einen verbundenen Spieler und gibt die ID des Banns zurück. Ohne `seconds` gilt der Bann für immer. |

```lua
-- ein Jail-Skript schreibt auf die Log-Seite
exports.di_admin:Log('jail', source, ('was jailed by **%s**\n**For %s minutes**'):format(officerName, minutes))

-- ein eigener Befehl, den nur das Team benutzen darf
if exports.di_admin:HasPermission(source, 'kick') then ... end
```

Client: `exports.di_admin:Open()`, `exports.di_admin:Close()` und `exports.di_admin:IsOpen()`.

## Tabellen

Das Menü legt seine Tabellen beim ersten Start an: `di_admin_staff` (im Menü gesetzte Ränge), `di_admin_accounts` (jeder Account, der auf dem Server war, mit dem letzten Login), `di_admin_bans`, `di_admin_warns`, `di_admin_blocks`, `di_admin_tickets`, `di_admin_ticket_lines`, `di_admin_reports`, `di_admin_notes`, `di_admin_teamchat`, `di_admin_logs`, `di_admin_kicks` (für die Historie eines Accounts), `di_admin_identifiers` (die Identifier und Hardware-Tokens, mit denen ein Account kam, für die verknüpften Accounts) und `di_admin_jail`. Ein Update ergänzt die Spalten, die einer Tabelle einer älteren Version fehlen, von selbst.

## Der Bildschirm

Der Bildschirm ist mit Vue gebaut. Sein Quellcode liegt in `web/`:

```bash
cd web
pnpm install
pnpm dev     # der Bildschirm in deinem Browser, mit Beispieldaten
pnpm build   # schreibt html/
```
