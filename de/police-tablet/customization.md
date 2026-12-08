---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, binde deine Rechnungs-, Gefängnis- und Log-Scripts an das Tablet an, lies deine eigenen Tabellen, ruf das Tablet aus anderen Scripts auf und ändere den Bildschirm. Alles hier bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks des Tablets selbst: wer ein Tablet hat, zusätzliche Regeln, die Tod-Prüfung und was nach Anklagepunkten, einer Statusänderung oder einer entzogenen Lizenz passiert (Strafen, Haft, Logs). |
| `server/open/*.lua` | Server-Hooks, die deinen Server lesen: `persons.lua` (Personen, Telefonnummern, Mitarbeiter), `vehicles.lua` (Fahrzeuge mit Besitzer), `licenses.lua` (Lizenzen), `photo.lua` (der Upload der Fahndungsfotos). |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel vor dem Öffnen, die Tod-Prüfung, Benachrichtigungen, Fahrzeugnamen. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch sind dabei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes D-I Store Script.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Ein Text, den du weglässt, erscheint auf Englisch. Der Bildschirm nimmt seine Texte aus derselben Datei, in `html/` gibt es also nichts zu übersetzen. Die Schlüssel, die mit `msg_` beginnen, sind die Meldungen des Spiels (Ablehnungen, Benachrichtigungen, die Tastenbelegung); die anderen sind die Beschriftungen des Bildschirms.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.HasTablet(src)` | Ob der Spieler ein Tablet hat. Bei jeder Anfrage gefragt. Standard: `Config.Open.item` im Inventar, oder immer, wenn es `false` ist. |
| `Open.CanUse(src, name)` | Vor jeder Anfrage, nach jeder eingebauten Prüfung (Abteilung, Dienst, Rang, Item). `name` ist die Anfrage (`'persons.search'`, `'persons.charges'`, `'vehicles.status'`, ...) oder `'open'`. Gib `false` zurück, um abzulehnen. Ein zweiter Wert darf einen Sprachschlüssel nennen, der mit `msg_` beginnt, sonst liest der Beamte "Du kannst das Tablet gerade nicht benutzen." |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann kein Tablet. Standard: die Gesundheit des Peds, die Tod-Metadaten von Qbox und QBCore (`isdead`, `inlaststand`) und die State Bags `isDead` / `dead`. Ändere `OpenClient.IsDead` genauso. |
| `Open.OnCharges(src, person, added, removed, file)` | Anklagepunkte wurden zur offenen Akte einer Person hinzugefügt oder daraus entfernt. Siehe [Strafen und Haft](#strafen-und-haft). |
| `Open.OnStatus(src, subject, wanted, title, reason)` | Eine Person oder ein Fahrzeug wurde zur Fahndung ausgeschrieben oder die Fahndung aufgehoben. |
| `Open.OnLicenseRemoved(src, person, keys)` | Einer Person wurden Lizenzen entzogen. |
| `Open.Log(src, action, data)` | Auf einem Tablet ist etwas passiert: für deine Logs oder einen Discord-Webhook. Siehe [Das Log](#das-log). |

Was ein Fehler in einem Hook bewirkt: Die Server-Konsole nennt ihn, und der Hook zählt als "nein". Ein Fehler in `Open.HasTablet` heißt kein Tablet, in `Open.IsDead` tot, in `Open.CanUse` abgelehnt. Ein Fehler in `Open.OnCharges`, `Open.OnStatus`, `Open.OnLicenseRemoved` oder `Open.Log` ändert nichts: Die Aktion ist schon gespeichert.

Für einen eigenen Ablehnungstext fügst du einen Schlüssel in `locales/en.lua` und `de.lua` hinzu (zum Beispiel `msg_jailed = 'Nicht aus der Zelle heraus.'`) und gibst ihn zurück:

```lua
function Open.CanUse(src, name)
    if Player(src).state.jailed then return false, 'msg_jailed' end
    return true
end
```

### Strafen und Haft

`Open.OnCharges` läuft, nachdem sich die offene Akte geändert hat. Das Tablet führt die Akte; selbst verhängt es keine Strafe und keine Haft.

| Argument | Inhalt |
|----------|--------|
| `src` | Der Beamte. |
| `person` | `{ id, identifier, source, name }`: die `#ID`, der Identifier des Charakters, die Server-ID, solange er online ist (sonst `nil`), und der Name. |
| `added` | Die neuen Anklagepunkte: eine Liste aus `{ law, label, category, fine, jail }` (jail in Minuten). |
| `removed` | Die zurückgezogenen Anklagepunkte, in derselben Form. |
| `file` | Die offene Akte jetzt: `{ id, count, fine, jail }`, die Summen aller ihrer Anklagepunkte. |

Was er zurückgibt, wird ignoriert. Er läuft, bevor das Tablet des Beamten seine Antwort bekommt, starte für alles Langsame also einen Thread. Die Beispiele unten stehen als Kommentare in der Datei; nimm eines davon, nicht beide.

Eine Rechnung über dein Rechnungs-Script:

```lua
function Open.OnCharges(src, person, added, removed, file)
    local fine = 0
    for _, charge in ipairs(added) do fine = fine + charge.fine end
    if fine > 0 and GetResourceState('my_billing') == 'started' then
        exports.my_billing:CreateBill(person.identifier, 'police', fine, ('File #%s'):format(file.id))
    end
end
```

Haftzeit über dein Gefängnis-Script, wenn die Person vor dem Beamten steht:

```lua
function Open.OnCharges(src, person, added, removed, file)
    local minutes = 0
    for _, charge in ipairs(added) do minutes = minutes + charge.jail end
    if minutes > 0 and person.source and GetResourceState('my_jail') == 'started' then
        exports.my_jail:Jail(person.source, minutes)
    end
end
```

`my_billing` und `my_jail` stehen für deine eigenen Ressourcen: Nimm den Export, den ihre Dokumentation nennt. `removed` enthält die Anklagepunkte, die ein Beamter zurückgezogen hat: Storniere dort die passende Rechnung, wenn dein Rechnungs-Script das kann.

### Status und Lizenzen

`Open.OnStatus(src, subject, wanted, title, reason)`:

| Argument | Inhalt |
|----------|--------|
| `src` | Der Beamte, oder `nil`, wenn ein anderes Script den Status gesetzt hat (Export `SetVehicleWanted`). |
| `subject` | Eine Person: `{ kind = 'person', id, identifier, name }`. Ein Fahrzeug: `{ kind = 'vehicle', id, plate, name }` (`name` ist `''`, wenn der Server den Namen des Modells nicht kennt). |
| `wanted` | `true` oder `false`. |
| `title`, `reason` | Die Texte des Status. `reason` darf `''` sein. |

Beispiel: eine Nachricht an jeden Beamten im Dienst, wenn jemand zur Fahndung ausgeschrieben wird.

```lua
function Open.OnStatus(src, subject, wanted, title, reason)
    if not wanted then return end
    for _, officer in ipairs(DI.GetPlayersByJob({ 'police', 'fib', 'army' }, true)) do
        TriggerClientEvent('di_tablet:client:notify', officer, ('Gesucht: %s (%s)'):format(subject.name, title), 'inform')
    end
end
```

`Open.OnLicenseRemoved(src, person, keys)`: `person` wie bei `Open.OnCharges`, `keys` die Kachel-Schlüssel aus `Config.Licenses`, die entzogen wurden (`{ 'car', 'weapon' }`).

### Das Log

`Open.Log` bekommt einen Aufruf pro Aktion. Standardmäßig schreibt es eine Zeile in die Konsole, solange `Config.Debug` an ist. `action` nennt die Aktion, `data` hängt davon ab:

| `action` | `data` |
|----------|--------|
| `'charges'` | `profile`, `identifier`, `file`, `added`, `removed`, `fine`, `jail` (die Summen der Akte jetzt). |
| `'close_file'` | `profile`, `identifier`, `file`, `charges` (wie viele sie enthielt). |
| `'status'` | `kind`, `profile`, `subject` (Identifier oder Kennzeichen), `wanted`, `title`, `reason`. `src` ist `nil` beim Export `SetVehicleWanted`. |
| `'licenses'` | `profile`, `identifier`, `licenses` (die Kachel-Schlüssel). |
| `'remark'` | `profile`, `identifier`, `remark` (`''`, wenn sie entfernt wurde). |
| `'photo'` | `profile`, `identifier`, `url`. |
| `'dispatch_accept'`, `'dispatch_close'` | `id`, `service`. |

`profile` ist die `#ID`, `identifier` der Identifier des Charakters.

Beispiel: jede geschlossene Akte in einem Discord-Kanal.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'close_file' then return end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('%s hat Akte #%s von #%s geschlossen (%s Anklagepunkte)'):format(GetPlayerName(src) or src, data.file, data.profile, data.charges),
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

### Personen

`server/open/persons.lua`. Eine Person ist eine Tabelle:

```lua
{ identifier = 'ABC12345', firstname = 'Diego', lastname = 'Belvedere',
  gender = 0,                -- 0 / 1, 'm' / 'f', 'male' / 'female', ...
  birthdate = '1990-04-12',  -- beliebiger Text
  job = 'Mechanic',          -- der Name des Jobs, '' für keinen
  phone = '555-0142' }       -- '', wenn unbekannt
```

Das Tablet räumt das selbst auf: Das Geschlecht wird männlich, weiblich oder divers, ein Geburtsdatum, das es lesen kann, wird `YYYY-MM-DD`. `identifier` ist der Charakter: die citizenid auf Qbox und QBCore, der ESX-Identifier, die License auf Standalone.

| Hook | Wann er läuft |
|------|---------------|
| `Open.SearchPersons(text, limit)` | Die Personensuche. Gibt die Personen zurück, deren Name `text` enthält, höchstens `limit`. |
| `Open.GetPersons(identifiers)` | Die Personen mit diesen Identifiern (eine Liste mit bis zu 200). Personen, die es nicht (mehr) gibt, fehlen. |
| `Open.PersonPhone(identifier, person)` | Die Telefonnummer auf einem Profil, `''` für keine. Standard: `GetPhoneNumberByIdentifier` von di_phone, solange di_phone läuft, sonst `person.phone`. |
| `Open.DepartmentMembers(job, limit)` | Die Mitglieder eines Jobs, die offline sind, für die Mitarbeiter-App: eine Liste aus `{ identifier, name, grade }`. Mitglieder, die online sind, kommen ohnehin aus dem Framework, sie mit zurückzugeben schadet also nicht. |

Standard: die Tabelle `players` von Qbox und QBCore (`charinfo`, die Spalte `job`), die Tabelle `users` von ESX und auf Standalone die eigene Tabelle `di_tablet_people` des Tablets, die es füllt, wenn ein Spieler auf den Server kommt (sein FiveM-Name). Auf Standalone gibt `Open.DepartmentMembers` niemanden zurück.

> [!NOTE]
> Auf einem Qbox-Server mit mehreren Jobs pro Charakter findet `Open.DepartmentMembers` nur die Charaktere, die den Job als Hauptjob haben. Um jeden Inhaber zu listen, lies dort die Tabelle `player_groups` von qbx_core.

### Fahrzeuge

`server/open/vehicles.lua`. Ein Fahrzeug ist eine Tabelle:

```lua
{ plate = 'ABC 123',
  owner = 'ABC12345',          -- der Identifier des Besitzers, nil, wenn unbekannt
  model = 'buffalo2',          -- der Spawn-Name, '', wenn unbekannt
  hash = 1234567,              -- der Model-Hash, oder nil
  label = 'Bravado Buffalo S', -- '' lässt das Spiel des Beamten das Modell aus hash benennen
  paint = 0 }                  -- color1 der Fahrzeug-Properties, nil, wenn unbekannt
```

| Hook | Wann er läuft |
|------|---------------|
| `Open.SearchVehicles(text, limit)` | Die Fahrzeugsuche. Gibt die Fahrzeuge zurück, deren Kennzeichen (oder Modell) `text` enthält, höchstens `limit`. |
| `Open.GetVehicles(plates)` | Die Fahrzeuge mit diesen Kennzeichen (Großbuchstaben, ohne Leerzeichen an den Enden). Kennzeichen ohne Fahrzeug mit Besitzer fehlen. |
| `Open.PersonVehicles(identifier, limit)` | Die Fahrzeuge, die eine Person besitzt, höchstens `limit`. |

Standard: die Tabelle `player_vehicles` von Qbox und QBCore (Suche nach Kennzeichen und Modell, Namen aus der Fahrzeugliste von qbx_core oder qb-core), `owned_vehicles` von ESX (Suche nach Kennzeichen, Namen aus der Tabelle `vehicles` von esx_vehicleshop), auf Standalone `di_garage_vehicles` von di_garage, solange di_garage läuft, sonst keine Fahrzeuge. Kennzeichen, die das Tablet zur Fahndung ausgeschrieben hat, werden so oder so gefunden.

`paint` darf eine Farbnummer des Spiels, eine Tabelle `{ r, g, b }` oder ihr JSON-Text sein: Das Tablet macht daraus ein Farbwort.

### Lizenzen

`server/open/licenses.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.GetLicenses(identifier, src)` | Die Kacheln, die eine Person hat, als `{ car = true, weapon = true }`. `src` ist ihre Server-ID, solange sie online ist, sonst `nil`. Alles andere zählt als nicht vorhanden. |
| `Open.RemoveLicenses(identifier, src, keys)` | Entzieht die Lizenzen dieser Kacheln (`keys`, eine Liste von Kachel-Schlüsseln, die die Person hat). Gib genau `true` zurück, wenn sie weg sind; alles andere lehnt auf dem Tablet ab. |

Die Standards lesen die Orte, die unter [Lizenzen](./configuration.md#lizenzen) stehen.

### Upload der Fahndungsfotos

`server/open/photo.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.PhotoUploadReady()` | Ob Fahndungsfotos überhaupt hochgeladen werden können. Solange es nicht `true` ist, sehen die Beamten keinen Kamera-Button. Gib `true` zurück, oder `false` und einen Grund für die Konsole. Standard: `'fivemanage'` mit einem Schlüssel, oder `'custom'` mit einer `https`-Adresse (und einem Schlüssel, wenn `keyHeader` gesetzt ist). |
| `Open.UploadPhoto(src, picture)` | Lädt ein Fahndungsfoto hoch und gibt seine `https`-Adresse zurück, oder `nil`, wenn es fehlschlug. `src` ist der Beamte, `picture` eine Data-Adresse (`'data:image/jpeg;base64,...'`). Läuft in einem eigenen Thread: Warten ist in Ordnung, aber antworte innerhalb von `Config.Photos.uploadTimeout` Sekunden. Die Adresse muss auf einem Host aus `Config.Photos.hosts` liegen, sonst wird das Foto abgelehnt. |

Beispiel: dein eigener Speicherdienst, mit seinem Schlüssel in der Convar `my_upload_key` (mit `set` gesetzt, nie mit `setr`).

```lua
function Open.UploadPhoto(src, picture)
    local done, url = false, nil
    PerformHttpRequest('https://img.your.site/upload', function(status, body)
        local ok, answer = pcall(json.decode, body or '')
        if status == 200 and ok and type(answer) == 'table' then url = answer.link end
        done = true
    end, 'POST', json.encode({ file = picture }), { ['Content-Type'] = 'application/json', ['X-Key'] = GetConvar('my_upload_key', '') })
    local deadline = GetGameTimer() + 20000
    while not done and GetGameTimer() < deadline do Wait(100) end
    return url
end
```

Trage dann `img.your.site` in `Config.Photos.hosts` ein.

Was ein Fehler in diesen Hooks bewirkt (die Server-Konsole nennt ihn jedes Mal):

- `Open.SearchPersons`, `Open.SearchVehicles`, `Open.PersonVehicles`: Der Beamte liest "Das hat nicht geklappt. Versuch es noch einmal."
- `Open.GetPersons`: Die Person gilt als nicht gefunden.
- `Open.GetVehicles`: Das Fahrzeug erscheint nur mit seinem Kennzeichen.
- `Open.PersonPhone`: keine Nummer auf dem Profil.
- `Open.GetLicenses`: Jede Kachel erscheint als nicht vorhanden, und das Entziehen von Lizenzen wird abgelehnt.
- `Open.RemoveLicenses`: Das Entziehen von Lizenzen wird abgelehnt.
- `Open.DepartmentMembers`: Die Mitarbeiter-App listet die Mitglieder, die online sind.
- `Open.PhotoUploadReady`: kein Kamera-Button. `Open.UploadPhoto`: Das Foto schlägt fehl.

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen()` | Bevor sich das Tablet öffnet. Gib `false` zurück, um es zu blockieren, zum Beispiel in Handschellen: `return not LocalPlayer.state.isCuffed`. Abteilung, Dienst, Rang und Item prüft der Server selbst. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Das Tablet öffnet dann nicht, und ein offenes wird weggesteckt. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Das Tablet wurde geöffnet oder weggesteckt, zum Beispiel um so lange dein HUD auszublenden. |
| `OpenClient.Notify(message, kind)` | Eine Meldung des Tablets außerhalb des Bildschirms: eine Ablehnung, wenn es nicht öffnet, und die Nachrichten, die eine Person bekommt, wenn gegen sie Anklagepunkte erfasst werden oder ihr eine Lizenz entzogen wird. `kind` ist `'inform'`, `'success'` oder `'error'`. Standard: die Benachrichtigung von di_core. |
| `OpenClient.VehicleName(model)` | Der Name eines Fahrzeugs, das der Server nicht benennen konnte. `model` ist der Model-Hash. Standard: Hersteller und Modellname des Spiels, zum Beispiel `'Bravado Buffalo S'`. Gib `''` zurück, wenn das Spiel das Modell nicht kennt. |

Ein Fehler in einem Client-Hook wird in die Client-Konsole (F8) geschrieben, und der Hook wird übersprungen. Ein fehlerhaftes `CanOpen` blockiert das Tablet, ein fehlerhaftes `IsDead` zählt als tot.

## Server-Exports

```lua
-- Ob ein Charakter zur Fahndung ausgeschrieben ist (citizenid auf Qbox und QBCore, der ESX-Identifier).
exports.di_tablet:IsPersonWanted('ABC12345')

-- Ob ein Fahrzeug zur Fahndung ausgeschrieben ist, nach Kennzeichen (Groß- und Kleinschreibung
-- und Leerzeichen an den Enden sind egal). Für Kennzeichenleser und Blitzer.
exports.di_tablet:IsVehicleWanted('ABC 123')

-- Schreibt ein Fahrzeug zur Fahndung aus oder hebt sie auf, wie es ein Beamter auf dem Tablet
-- tut. Der Beamte des Eintrags ist "System". Das Kennzeichen braucht kein Fahrzeug mit Besitzer.
-- Der Titel ist nötig (gekürzt auf Config.Limits.title), der Grund darf '' sein. Gibt true
-- zurück, wenn es gespeichert wurde.
exports.di_tablet:SetVehicleWanted('ABC 123', true, 'Geschwindigkeit', 'Blitzer an der Autobahn: 182 km/h')

-- Die offene Akte eines Charakters, oder nil, wenn es keine gibt:
-- { id, count, fine, jail, charges = { { law, label, category, fine, jail, at }, ... } }
-- fine und jail sind die Summen aller Anklagepunkte, jail in Minuten, at ein os.time().
local file = exports.di_tablet:GetOpenFile('ABC12345')

-- Öffnet das Tablet eines Spielers, wie das Item. Optional: tab = eine App seiner Abteilung,
-- identifier = ein Charakter, dessen Profil sofort öffnet, plate = ein Fahrzeug, dessen Profil
-- sofort öffnet. Gibt false zurück, wenn der Spieler es gerade nicht öffnen darf.
exports.di_tablet:OpenTablet(source, { tab = 'persons', identifier = 'ABC12345' })

-- Nur Standalone: gibt einem Charakter eine Lizenz in der eigenen Tabelle des Tablets
-- (held = true) oder nimmt sie weg (held = false). key = ein Kachel-Schlüssel aus
-- Config.Licenses. Auf Qbox, QBCore und ESX führt das Framework die Lizenzen: Vergib sie dort.
-- Gibt true zurück, wenn es gespeichert wurde.
exports.di_tablet:SetLicense('license:1a2b3c...', 'car', true)
```

Alle lesen die Datenbank: Ruf sie aus einem Thread auf. `SetVehicleWanted` ruft `Open.OnStatus` und `Open.Log` auf wie die Änderung eines Beamten. Einen Export, der eine Person zur Fahndung ausschreibt, gibt es nicht: Das bleibt die Arbeit eines Beamten.

Beispiel: ein Blitzer.

```lua
-- In deinem Blitzer-Script, auf dem Server.
local plate = GetVehicleNumberPlateText(vehicle)
if speed > 150 then
    exports.di_tablet:SetVehicleWanted(plate, true, 'Geschwindigkeit', ('Blitzer an der Autobahn: %d km/h'):format(speed))
end
```

## Client-Exports

```lua
-- Öffnet das Tablet wie das Item. tab: 'persons', 'vehicles', 'wanted', 'laws', 'dispatch'
-- oder 'employees'. Der Server prüft den Beamten zuerst, es öffnet also einen Moment später.
-- Gibt false zurück, wenn es schon offen ist.
exports.di_tablet:OpenTablet({ tab = 'dispatch' })

exports.di_tablet:CloseTablet()   -- steckt es weg
exports.di_tablet:IsOpen()        -- ob es offen ist
```

## Events

| Event | Seite | Was es macht |
|-------|-------|--------------|
| `di_tablet:client:notify` | Client | `message, kind`: eine Meldung über `OpenClient.Notify`. Schick es vom Server mit `TriggerClientEvent`, wie im Beispiel zu `Open.OnStatus`. |
| `di_tablet:client:toggle` | Client | Öffnet das Tablet oder steckt es weg, wie das Item. Schick es vom Server mit `TriggerClientEvent`. |
| `di_phone:server:dispatchChanged` | Server | Das Tablet hört auf dieses lokale Event von di_phone und zeigt einen neuen oder geänderten Notruf auf den offenen Tablets der Mitglieder seines Dienstes. |

Eigene Events löst das Tablet nicht aus: Für das, was auf einem Tablet passiert, nutze `Open.Log` und die Hooks oben.

## Die Tabellen

Das Tablet legt seine Tabellen beim ersten Start an.

| Tabelle | Eine Zeile pro | Spalten |
|---------|----------------|---------|
| `di_tablet_profiles` | Person oder Fahrzeug, die das Tablet je angezeigt hat | `id` (die `#ID`), `kind` (`'person'` oder `'vehicle'`), `subject` (der Identifier des Charakters, oder das Kennzeichen), `wanted`, `photo`, `remark`, `remark_by` (der Name des Beamten), `remark_at`, `created_at`, `updated_at` |
| `di_tablet_records` | Akte, Statusänderung oder entzogene Lizenz | `id`, `profile` (die `id` des Profils), `kind` (`'charges'`, `'status'` oder `'license'`), `open` (`1` für die offene Akte), `wanted`, `title`, `reason`, `license`, `officer` (der Identifier des Beamten, `'system'` bei einem Export), `officer_name`, `officer_rank`, `created_at`, `updated_at`, `closed_at` |
| `di_tablet_charges` | Anklagepunkt einer Akte | `id`, `record` (die `id` der Akte), `law`, `label`, `category`, `fine`, `jail`, `officer` (der Identifier des Beamten), `officer_name`, `officer_rank`, `created_at` |
| `di_tablet_people` | Spieler (nur Standalone) | `identifier`, `firstname`, `lastname`, `updated_at` |
| `di_tablet_licenses` | vorhandene Lizenz (nur Standalone) | `identifier`, `license` (der Kachel-Schlüssel), `created_at` |

Zeiten sind Werte von `os.time()`. Akten und Statusänderungen gehören zu einem Profil, nicht zu einem Identifier: Sie folgen der Person und dem Fahrzeug über ihre `#ID`.

### Gelöschte Charaktere

Diese Spalten enthalten den Identifier eines Charakters:

| Spalte | Wessen Identifier |
|--------|-------------------|
| `di_tablet_profiles.subject` (bei `kind = 'person'`) | Die Person, um die es im Profil geht. |
| `di_tablet_records.officer`, `di_tablet_charges.officer` | Der Beamte, der den Eintrag geschrieben hat. |
| `di_tablet_people.identifier`, `di_tablet_licenses.identifier` | Der Spieler (Standalone). |

Wird ein Charakter gelöscht, entferne sein Profil, damit ein neuer Charakter mit demselben Identifier nicht den Fahndungsstatus, das Fahndungsfoto und die Akten erbt. Lass die Spalten `officer` in Ruhe: Diese Zeilen sind die Akten anderer Personen, und sie behalten den Namen des Beamten für die Anzeige.

**Qbox:** Jeder neue Charakter bekommt eine neue citizenid, es wird also nichts geerbt. Um das Profil trotzdem zu löschen, fügst du eine Zeile zu `characterDataTables` in `qbx_core/config/server.lua` hinzu:

```lua
{'di_tablet_profiles', 'subject'},
```

Die Akten des Profils bleiben dann ohne Profil in `di_tablet_records` und `di_tablet_charges`, und kein Tablet zeigt sie mehr.

**QBCore:** Auch hier bekommt jeder neue Charakter eine neue citizenid, es wird also nichts geerbt. qb-core löscht eine feste Liste von Tabellen über ihre Spalte `citizenid` (`playertables` in `qb-core/server/player.lua`) und findet die Profile des Tablets deshalb nicht. Um sie trotzdem zu löschen, führe die Abfragen aus dem ESX-Beispiel unten aus deinem Code zum Löschen von Charakteren aus, mit der citizenid des gelöschten Charakters.

**ESX:** esx_multicharacter löscht nur Tabellen mit einer Spalte `identifier` oder `owner` und findet die Profile des Tablets deshalb nicht. Ein neuer Charakter im selben Slot würde sie erben. Führe das aus deinem Code zum Löschen von Charakteren aus, mit dem Identifier des gelöschten Charakters:

```lua
local identifier = 'char1:1a2b3c...'
MySQL.update.await([[
    DELETE c FROM di_tablet_charges c
    JOIN di_tablet_records r ON r.id = c.record
    JOIN di_tablet_profiles p ON p.id = r.profile
    WHERE p.kind = 'person' AND p.subject = ?
]], { identifier })
MySQL.update.await([[
    DELETE r FROM di_tablet_records r
    JOIN di_tablet_profiles p ON p.id = r.profile
    WHERE p.kind = 'person' AND p.subject = ?
]], { identifier })
MySQL.update.await("DELETE FROM di_tablet_profiles WHERE kind = 'person' AND subject = ?", { identifier })
```

## Der Bildschirm

Der Bildschirm ist eine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Abteilungen, die Apps, die Wappen, das Strafgesetzbuch und die Texte kommen aus `config.lua` und `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

Der Build schreibt `html/` neu. `pnpm dev` öffnet das Tablet in einem normalen Browser mit Beispieldaten. Oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand, zum Beispiel `?tab=vehicles&lang=de`. Die Schrift ist Inter (SIL Open Font License) und liegt dem Bildschirm bei.
