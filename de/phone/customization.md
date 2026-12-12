---
order: 5
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge deinen eigenen Code in das Handy ein, rufe es aus anderen Scripts auf, füge eigene Apps hinzu und ändere den Bildschirm. Alles hier bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Inhalt |
|-------|--------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks des Handys selbst: wer ein Handy hat, zusätzliche Regeln, die Todesprüfung, die Nummer eines neuen Handys, das Bild eines Spielers, das Team, das Log. |
| `server/open/*.lua` | Server-Hooks einzelner Apps, eine Datei pro App: `bank`, `camera`, `dispatch`, `faction`, `lifeinvader`, `messages`, `overview`, `picta`, `radio`, `shade`, `squawk`. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor das Handy herauskommt, die Todesprüfung, die Sprache von Anrufen und Funk, eigene Apps, Wegpunkte, Benachrichtigungen. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core. So gilt eine Einstellung dort für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` in `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Ein Text, den du weglässt, erscheint auf Englisch. Der Bildschirm nimmt seine Texte aus derselben Datei, in `html/` gibt es also nichts zu übersetzen.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.HasPhone(src)` | Ob der Spieler ein Handy hat. Standard: `Config.Open.item` im Inventar, oder immer, wenn es `false` ist. Ändere ihn für Handys als Items mit Metadaten oder für ein Handy, das man wegnehmen kann. |
| `Open.CanUse(src, name)` | Vor jeder Anfrage des Handys, nach jeder eingebauten Prüfung. `name` ist die Anfrage (`'messages:send'`, `'bank:transfer'`, `'call:start'`, ...). Gib `false` und eine Meldung zurück, um abzulehnen, zum Beispiel kein Handy im Gefängnis. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann gibt es kein Handy. Standard: die Gesundheit des Peds, die Todes-Metadaten von Qbox und QBCore (`isdead`, `inlaststand`) und die State Bags `isDead` / `dead`. Ändere `OpenClient.IsDead` genauso. |
| `Open.NewNumber(src, player)` | Die Nummer, die ein neues Handy bekommt, als Ziffern, oder `nil`, damit das Handy eine bildet. `player` ist der Spieler von di_core. Siehe [Nummern](./replacing.md#nummern). |
| `Open.GetAvatar(src, player)` | Das Bild eines Spielers in den Einstellungen, als Adresse, oder `nil` für das Standardgesicht. Zum Beispiel ein Polizeifoto, das dein Charakter-Script speichert. |
| `Open.IsStaff(src)` | Ob der Spieler in den sozialen Apps zum Team gehört. Standard: das Ace `di_phone.staff` oder die Admins von di_core. |
| `Open.Log(src, action, data)` | Auf einem Handy ist etwas passiert: für deine Logs oder einen Discord-Webhook. Siehe unten. |

Was ein Fehler in einem Hook bewirkt: Die Server-Konsole nennt ihn, und der Hook zählt als „nein“. Ein Fehler in `Open.HasPhone` heißt kein Handy, in `Open.IsDead` tot, in `Open.CanUse` abgelehnt, in `Open.IsStaff` nicht im Team.

Beispiel: kein Handy im Gefängnis.

```lua
function Open.CanUse(src, name)
    if Player(src).state.jailed then return false, 'Hier drin gibt es keinen Empfang.' end
    return true
end
```

### Das Log

`Open.Log` wird einmal pro Aktion aufgerufen. `action` nennt sie, `data` hängt von ihr ab:

| `action` | Wann |
|----------|------|
| `'call'` | Ein Anruf endete: `from`, `to`, `answered`, `duration`. |
| `'message'` | Eine Nachricht wurde gesendet: `from`, `to`, `kind`, `text`, `delivered`. `src` ist `0` bei einer Nachricht des Exports `SendMessage`. |
| `'transfer'` | Geld wurde in der Bank-App überwiesen: `from`, `to`, `toName`, `amount`, `offline`. |
| `'photo'` | Die Kamera hat ein Foto gespeichert: `url`. |
| `'dispatch'` | Ein Notruf wurde gesendet, angenommen oder abgeschlossen: `what`, `id`, `service`, und `text` beim Senden. |
| `'faction'` | Ein Verwalter hat einen Rang, ein Gehalt oder ein Recht geändert oder ein Mitglied entlassen: `action`, `kind`, `faction`, `member` und die Änderung. |
| `'radio'` | Ein Spieler ist einer Frequenz beigetreten, hat sie verlassen oder wurde herausgenommen: `action`, `frequency`. |
| `'overview_remove_key'` | Ein Schlüssel wurde zurückgenommen: `kind`, `key`, `holder`. |
| `'picta_profile'`, `'picta_post'`, `'picta_staff_remove'` | Picta: ein Profil gespeichert, ein Beitrag, ein Entfernen durch das Team. |
| `'squawk_profile'`, `'squawk_post'`, `'squawk_delete'`, `'squawk_remove'`, `'squawk_remove_avatar'` | Squawk: ein Profil gespeichert, ein Beitrag oder eine Antwort, ein Beitrag vom Autor gelöscht oder vom Team entfernt, ein Bild vom Team entfernt. |
| `'amora_profile'`, `'amora_delete'`, `'amora_match'`, `'amora_message'`, `'amora_unmatch'`, `'amora_report'` | Amora: was Spieler tun. |
| `'amora_dismiss'`, `'amora_remove_profile'`, `'amora_remove_photo'` | Amora: was das Team tut. |
| `'shade_create'`, `'shade_join'`, `'shade_message'`, `'shade_leave'` | Shade: Räume, Aliase und Nachrichten. `src` ist der Spieler hinter dem Alias. |

Beispiel: jede Überweisung in einem Discord-Kanal.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'transfer' then return end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('%s hat %s $ an %s überwiesen'):format(GetPlayerName(src) or src, data.amount, data.toName),
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

### Nachrichten

`server/open/messages.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.OnMessage(src, data)` | Ein Spieler hat eine Nachricht gesendet (einen Text, eine Position oder ein Foto), nachdem sie gespeichert wurde. `data` enthält `from`, `to` (so wie das Handy sie zeigt), `kind`, `text` und `delivered` (`false`, wenn kein Charakter die Nummer hat). Nachrichten des Exports `SendMessage` kommen hier nicht an. |

Nutze ihn für Nummern von Diensten, zum Beispiel eine Taxinummer, die antwortet:

```lua
function Open.OnMessage(src, data)
    if data.to == '555-0100' then
        exports.di_phone:SendMessage({ name = 'Taxi', number = '555-0100' }, data.from, 'Ein Wagen ist unterwegs.')
    end
end
```

### Bank

`server/open/bank.lua`. Das Konto ist das Bankgeld des Frameworks, das di_core bewegt. Diese Hooks erreichen, wofür di_core keine Funktion hat.

| Hook | Wann er läuft |
|------|---------------|
| `Open.BankFindCharacters(firstName, lastName)` | Eine Überweisung sucht den Empfänger. Gibt jeden Charakter mit diesem Namen zurück, online oder nicht, als `{ identifier, firstName, lastName }`. Standard: die Tabelle `players` von Qbox und QBCore und `users` von ESX. Standalone: `{}` (nur Spieler, die online sind). |
| `Open.BankCreditOffline(identifier, amount)` | Bucht Geld auf das Konto eines Charakters, der offline ist. Gib genau `true` zurück, wenn es angekommen ist. Alles andere gibt dem Absender das Geld zurück. Standard: der Bankwert in `players.money` (Qbox und QBCore) oder `users.accounts` von ESX. |
| `Open.BankOtherHistory(identifier, limit)` | Zeilen eines anderen Bank-Scripts, angezeigt neben den eigenen des Handys. Standard: der Verlauf von di_banking, solange es läuft. |

### Kamera

`server/open/camera.lua`: `Open.PhotoUploadReady` und `Open.UploadPhoto`. Siehe [Fotos](./photos.md#dein-eigener-upload-code).

### Notruf

`server/open/dispatch.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.IsDispatchMember(src, service)` | Ob ein Spieler Mitglied eines Dienstes ist: Er sieht dessen Notrufe und bearbeitet sie. `service` ist die Zeile aus `Config.Dispatch.services`. Gib für ein Mitglied genau `true` zurück. Standard: die Jobs der Zeile, und im Dienst bei `duty = true`. Wird bei jeder Anfrage gefragt, ein Spieler, der den Job verlässt, verliert den Zugang also sofort. |
| `Open.OnDispatchCall(call)` | Ein neuer Notruf, von einem Spieler oder dem Export `SendDispatch`. Für dein MDT oder ein Log. `call` enthält `id`, `service`, `text`, `name`, `number`, `coords` (ein `vector3` oder `nil`), `at` und `source`. Läuft in einem eigenen Thread. |
| `Open.OnDispatchUpdate(call, src)` | Ein Mitglied hat einen Notruf angenommen oder abgeschlossen. `call` enthält `id`, `service`, `status` (`'accepted'` oder `'done'`) und `acceptedBy`. |

Beispiel: Gangmitglieder als Mitglieder eines Dienstes.

```lua
function Open.IsDispatchMember(src, service)
    if service.id == 'lost' then return DI.HasGang(src, 'lostmc') == true end
    if service.jobs == nil then return false end
    if not DI.HasJob(src, service.jobs) then return false end
    if service.duty and not DI.IsOnDuty(src) then return false end
    return true
end
```

### Export

`server/open/export.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.GetExportPrices(src)` | `src` hat die Export-App geöffnet. Gib die Waren als Liste von `{ item, price, label?, description?, image? }` zurück, wie in `Config.Export.items`. Standard: `Config.Export.items`. |

Beispiel: ein Export-Script mit eigenen Preisen.

```lua
function Open.GetExportPrices(src)
    return exports['my-export']:GetPrices()
end
```

Die App säubert jedes Feld: Eine Zeile ohne Item-Namen oder ganzen Preis fällt weg, und es erscheinen höchstens 200 Zeilen.

### Fraktion

`server/open/faction.lua`. Mitglieder, die online sind, ändern sich über di_core. Diese Hooks erreichen Mitglieder, die offline sind.

| Hook | Wann er läuft |
|------|---------------|
| `Open.FactionMembers(kind, name, limit)` | Jedes Mitglied eines Jobs oder einer Gang, online oder nicht, als `{ identifier, name, grade }`. Standard: die Tabelle `players` von Qbox und QBCore (der Hauptjob eines Charakters) und `users` von ESX. |
| `Open.FactionSetGrade(kind, name, identifier, grade)` | Gibt einem Mitglied, das offline ist, einen anderen Rang. Gib genau `true` zurück, wenn es gespeichert ist. Standard: `SetJob` / `SetGang` von qbx_core auf Qbox, die Spalte `job` / `gang` der Tabelle `players` auf QBCore (so gebaut, wie qb-core sie baut; einen Rang, den QBCore nicht kennt, lehnt es ab), die Tabelle `users` auf ESX, auf Standalone abgelehnt. Auf QBCore und ESX nur, solange das Mitglied den Job oder die Gang noch hat. |
| `Open.FactionDismiss(kind, name, identifier)` | Entfernt ein Mitglied, das offline ist. Gib genau `true` zurück, wenn es gespeichert ist. Standard: wie oben, auf `Config.Faction.dismissJob` (oder `dismissGang`). |
| `Open.OnFactionPayday(kind, name, identifier, payday, src)` | Ein Verwalter hat ein Gehalt gesetzt. `payday` ist eine ganze Zahl, oder `nil` für das Gehalt des Rangs. Gib es hier an dein Gehalts-Script weiter, oder lass das Script `GetFactionPayday` fragen. |

> [!NOTE]
> Auf einem Qbox-Server mit mehreren Jobs pro Charakter findet `Open.FactionMembers` nur die Charaktere, die den Job als Hauptjob haben. Um jeden Inhaber zu listen, lies dort die Tabelle `player_groups` von qbx_core (`exports.qbx_core:GetGroupMembers(name, kind)`).

### LifeInvader

`server/open/lifeinvader.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.GetLifeInvaderAds()` | Die Anzeigen, die gerade laufen, als Liste von `{ id, kind, text, name, number, at, expires }`. `kind` ist `'offer'` oder `'request'`, `name` der Inserent, wie er gezeigt wird, und `number` die Telefonnummer (`''` für keine). Standard: der Export `GetAds` von di_lifeinvader. |

Die App liest die Anzeigen alle `Config.LifeInvader.refresh` Sekunden. di_lifeinvader löst außerdem das lokale Server-Event `di_lifeinvader:server:changed` aus, sobald sich seine Anzeigen ändern, und das Handy liest sie dann sofort. Ein anderes Anzeigen-Script kann dasselbe Event auslösen:

```lua
TriggerEvent('di_lifeinvader:server:changed')
```

### Übersicht

`server/open/overview.lua`. Die Listen kommen aus deinen anderen Ressourcen. Jeder Hook hat einen Standard für die verbreiteten. Ändere einen Hook, um deine eigenen zu lesen.

| Hook | Wann er läuft |
|------|---------------|
| `Open.OverviewVehicles(src, identifier, limit)` | Die Fahrzeuge eines Spielers. Standard: di_garage, sonst `player_vehicles` von Qbox und QBCore oder `owned_vehicles` von ESX. |
| `Open.OverviewHouses(src, identifier, limit)` | Die Häuser eines Spielers. Standard: qbx_properties, qb-houses oder esx_property. |
| `Open.OverviewWarehouses(src, identifier, limit)` | Die Lagerhallen eines Spielers. Standard: keine. |
| `Open.OverviewLocate(src, kind, entry, identifier)` | Wo ein Eintrag ist, für den Wegpunkt. Gib `{ x, y, z }` zurück, oder `false` und einen Text. |
| `Open.OverviewKeyHolders(src, kind, entry, identifier)` | Wer einen Schlüssel hat: eine Liste von Identifiern oder von `{ identifier, name }`. |
| `Open.OverviewRemoveKey(src, kind, entry, holder, identifier)` | Nimmt einen Schlüssel zurück. Gib genau `true` zurück, wenn er weg ist. |

Ein Eintrag einer Liste ist eine Tabelle mit einem `key` (womit deine Ressource ihn kennt, eine ID oder ein Kennzeichen; er erreicht nie das Spiel des Spielers), einer optionalen `id` (die Nummer, die das Handy zeigt) und den Feldern der Liste:

| Liste | Felder |
|-------|--------|
| Fahrzeuge | `plate`, `name` (oder `nil`, damit das Spiel das Modell benennt), `model`, `modelName` |
| Häuser | `name`, `tenants`, `tenantSlots`, `parked`, `garageSlots`, `coords`, `holders` |
| Lagerhallen | `name`, `slots`, `coords`, `holders` |

Jedes andere Feld, das du hinzufügst, bleibt auf dem Server und kommt bei den anderen Hooks als `entry` zurück. Das Handy handelt nur bei einem Eintrag, der gerade in der eigenen Liste des Spielers steht, und bei einem Schlüsselinhaber, der gerade in der Liste des Eintrags steht.

Beispiel: Lagerhallen aus deiner eigenen Tabelle.

```lua
function Open.OverviewWarehouses(src, identifier, limit)
    local out = {}
    local rows = MySQL.query.await('SELECT id, label, slots, x, y, z FROM my_warehouses WHERE owner = ? LIMIT ?', { identifier, limit })
    for _, row in ipairs(rows or {}) do
        out[#out + 1] = { key = row.id, id = row.id, name = row.label, slots = row.slots, coords = { x = row.x, y = row.y, z = row.z } }
    end
    return out
end
```

### Funk

`server/open/radio.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.HasRadio(src)` | Ob der Spieler neben dem Handy hat, was der Funk braucht. Geprüft beim Beitreten und danach alle paar Sekunden. Standard: `Config.Radio.item`. |
| `Open.CanJoinRadio(src, frequency)` | Eine zusätzliche Regel, bevor ein Spieler beitritt, nach den reservierten Bereichen. Gib `false` und einen Text zurück, um abzulehnen. |
| `Open.GuardRadioChannels(channels, check, started)` | Schützt die reservierten Frequenzen im Voice-Script selbst, damit ein verändertes Spiel keiner am Handy vorbei beitreten kann. Läuft beim Start und immer, wenn eine andere Ressource startet. Standard: `addChannelCheck` von pma-voice. Für ein anderes Voice-Script meldest du hier dessen Prüfung an. |

### Soziale Apps

| Hook | Datei | Wann er läuft |
|------|-------|---------------|
| `Open.PictaCheckText(src, kind, text)` | `picta.lua` | Bevor ein Name, eine Bio, eine Bildunterschrift oder ein Kommentar rausgeht. Gib `false` und eine Meldung zurück, um abzulehnen, für einen Wortfilter. |
| `Open.OnPictaPost(src, post)` | `picta.lua` | Ein Spieler hat ein Foto gepostet: `id`, `handle`, `photo`, `caption`. |
| `Open.SquawkCanPost(src, text, photo)` | `squawk.lua` | Bevor ein Beitrag oder eine Antwort rausgeht. Gib `false` und eine Meldung zurück, um abzulehnen. Ein Fehler lehnt den Beitrag ab. |
| `Open.CanUseShade(src)` | `shade.lua` | Vor jeder Anfrage von Shade. Gib `false` und einen Text zurück, um abzulehnen. Standard: `Config.Shade.item`. |

Beispiel: Shade nur nachts.

```lua
function Open.CanUseShade(src)
    local hour = os.date('*t').hour
    if hour >= 6 and hour < 22 then return false, 'Shade funktioniert nur nachts.' end
    return true
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen()` | Bevor das Handy herauskommt. Gib `false` zurück, um es zu blockieren, zum Beispiel in Handschellen. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Das Handy kommt dann nicht heraus, und ein offenes wird weggesteckt. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Das Handy kam heraus oder wurde weggesteckt, zum Beispiel um dein HUD in der Zeit auszublenden. |
| `OpenClient.SetCallChannel(channel)` | Setzt den Spieler in den Voice-Kanal eines Anrufs oder nimmt ihn heraus (`0`). Standard: pma-voice. |
| `OpenClient.SetCallMuted(channel, muted)` | Schaltet den Spieler in einem Anruf stumm. Standard: verlässt den Kanal des Anrufs, solange er stumm ist, weil pma-voice keine Stummschaltung für Anrufe hat. |
| `OpenClient.SetRadioChannel(frequency)` | Setzt den Spieler auf eine Funkfrequenz (MHz) oder nimmt ihn herunter (`0`). Standard: pma-voice. |
| `OpenClient.SetRadioMode(mode, frequency)` | `'ptt'` oder `'voice'`. Standard: nichts, siehe `Config.Radio.voiceActivation`. |
| `OpenClient.OpenCustomApp(id)` | Eine eigene App wurde angetippt. Siehe unten. |
| `OpenClient.OpenCamera()` | Der Kamera-Button des Sperrbildschirms. Standard: öffnet die Kamera-App. |
| `OpenClient.Notify(message, kind)` | Eine Meldung des Handys außerhalb des Bildschirms, zum Beispiel „Du hast kein Handy.“ Standard: die Benachrichtigung von di_core. |
| `OpenClient.SetMessageWaypoint(x, y)` | Eine geteilte Position wurde angetippt. Standard: der Wegpunkt der Karte. |
| `OpenClient.OverviewWaypoint(x, y)` | Der Wegpunkt der Übersicht-App. Standard: der Wegpunkt der Karte. |
| `OpenClient.OverviewVehicleName(model, modelName)` | Der Name eines Fahrzeugs, das der Server nicht benennen konnte. Standard: Hersteller und Modellname aus dem Spiel. |

Ein Fehler in einem Client-Hook wird in der Client-Konsole (F8) ausgegeben, und der Hook wird übersprungen. Ein fehlerhaftes `CanOpen` blockiert das Handy, ein fehlerhaftes `IsDead` zählt als tot.

Beispiel: ein anderes Voice-Script für Anrufe.

```lua
function OpenClient.SetCallChannel(channel)
    exports['my-voice']:setCallChannel(channel)
end
```

## Eigene Apps

Eine eigene App ist eine Zeile in `Config.Apps`:

```lua
{ id = 'taxi', label = 'Taxi', icon = 'https://your.site/taxi.png' },
```

Das Symbol erscheint auf dem Home-Bildschirm mit dem Label darunter. Ein Tippen ruft `OpenClient.OpenCustomApp` mit der ID auf. Was dann passiert, entscheidest du: das Handy schließen und ein Menü öffnen, ein Event auslösen, den Bildschirm einer anderen Ressource öffnen.

```lua
function OpenClient.OpenCustomApp(id)
    if id == 'taxi' then
        exports.di_phone:ClosePhone()
        TriggerEvent('my-taxi:openMenu')
        return
    end
end
```

Deine App kann außerdem mit `SendNotification` und der ID ihrer Zeile Banner zeigen.

## Server-Exports

```lua
-- Die Nummer eines Spielers, der online ist, so wie sie angezeigt wird ("555-0142"), oder nil.
exports.di_phone:GetPhoneNumber(source)

-- Die Nummer eines Charakters, online oder nicht, so wie sie angezeigt wird ("555-0142"), oder nil,
-- wenn er nie ein Handy hatte. identifier = die citizenid auf Qbox und QBCore, der ESX-Identifier. Liest die
-- Datenbank: Rufe es aus einem Thread auf.
exports.di_phone:GetPhoneNumberByIdentifier('ABC12345')

-- Die Server-ID des Spielers mit dieser Nummer, der online ist, oder nil.
exports.di_phone:GetSourceByNumber('555-0142')

-- Ob der Spieler gerade ein Handy hat.
exports.di_phone:HasPhone(source)

-- Ob der Spieler in einem Anruf ist oder einer klingelt.
exports.di_phone:IsInCall(source)

-- Ein Banner auf dem Handy eines Spielers mit seinem Benachrichtigungston. app = das Symbol, das es zeigt,
-- und die App, die ein Tippen öffnet (eine ID aus Config.Apps). false, wenn er kein Handy hat,
-- im Flugmodus oder offline ist.
exports.di_phone:SendNotification(source, { app = 'messages', title = 'Bank', text = 'Dein Kredit wurde genehmigt.' })
```

### Nachrichten

```lua
-- Ein Dienst: Der Chat zeigt "Mechaniker". Seine Nummer wird aus dem Namen gebildet, alle seine
-- Texte landen also in einem Chat.
exports.di_phone:SendMessage('Mechaniker', '555-0142', 'Dein Auto ist repariert.')

-- Ein Dienst mit einer eigenen Nummer, die ein Spieler als Kontakt speichern kann.
exports.di_phone:SendMessage({ name = 'Mechaniker', number = '555-0100' }, '555-0142', 'Dein Auto ist repariert.')

-- Als Handy eines Spielers: Es erscheint in seinem Chat als seine eigene Nachricht.
exports.di_phone:SendMessage('555-0199', '555-0142', 'Wir sehen uns am Pier.')

-- Ungelesene Nachrichten eines Spielers, der online ist, in allen Chats.
local unread = exports.di_phone:GetUnreadMessages(source)
```

`SendMessage` gibt die ID der Nachricht zurück, oder `nil` und einen Grund: `'not_ready'`, `'invalid_from'`, `'invalid_to'`, `'self'`, `'empty'`, `'unknown_number'` oder `'internal'`. Es gilt keine Wartezeit. Rufe beide aus einem Thread auf: Sie warten auf die Datenbank.

### Bank

```lua
-- Eine Zeile in der Bank-App für Geld, das dein Script über das Framework bewegt hat. Bewegt selbst kein Geld.
-- target: eine Server-ID oder ein Charakter-Identifier. kind: 'deposit', 'withdraw', 'incoming', 'outgoing'.
if DI.RemoveMoney(source, 'bank', 250, 'clothing store') then
    exports.di_phone:AddBankTransaction(source, 'outgoing', 'Kleidungsgeschäft', 250)
end
```

### Notruf

```lua
-- Ein Notruf aus einem Script, zum Beispiel ein Überfallalarm.
local id, reason = exports.di_phone:SendDispatch({
    service = 'police',                          -- eine ID aus Config.Dispatch.services
    text = 'Stiller Alarm beim Juwelier',
    coords = vector3(-630.0, -236.0, 38.0),      -- wohin der Wegpunkt führt
    name = 'Alarmanlage',                        -- optional: wen die Mitglieder als Anrufer sehen
    number = '',                                 -- optional: unter dem Namen angezeigt
    source = nil,                                -- optional: ein Spieler, von dem der Notruf kommt
})
```

Er gibt die ID des Notrufs zurück, oder `false` und `'service'`, `'text'` oder `'coords'`. Mit `source` füllen Name, Nummer und Position des Spielers, was fehlt, und der Notruf erscheint in seiner eigenen Liste. Es gilt keine Wartezeit.

Die Notrufe lassen sich auch auf einem anderen Bildschirm bearbeiten, zum Beispiel auf dem [Polizei-Tablet](../police-tablet/README.md). Diese Exports handeln als der Spieler `src`, prüfen bei jedem Aufruf, ob er Mitglied des Dienstes des Notrufs ist (`Open.IsDispatchMember`), und brauchen kein Handy:

```lua
-- Die Dienste, in denen der Spieler gerade Mitglied ist, in der Reihenfolge von Config.Dispatch.services:
-- { { id = 'police', name = 'Los Santos\nPolice Department' }, ... }. Der Name behält seinen Zeilenumbruch.
local services = exports.di_phone:GetDispatchServices(src)

-- Jeder Notruf dieser Dienste, die neuesten zuerst, so wie die Mitglieder ihn sehen:
-- { { id, service, status, name, number, text, at, acceptedBy, acceptedAt }, ... }
-- status ist 'open', 'accepted' oder 'done'.
local calls = exports.di_phone:GetDispatchCalls(src)

-- Nimmt einen offenen Notruf an oder schließt einen angenommenen ab. Gibt den Notruf wie oben
-- zurück, oder false und einen Grund.
local call, reason = exports.di_phone:AcceptDispatch(src, id)
local call, reason = exports.di_phone:CloseDispatch(src, id)

-- Woher ein Notruf kam, für einen Wegpunkt: { x, y, z }, oder false und ein Grund.
local position, reason = exports.di_phone:GetDispatchPosition(src, id)
```

| Grund | Bedeutung |
|-------|-----------|
| `'dispatch_error_member'` | Der Spieler ist kein Mitglied des Dienstes des Notrufs. |
| `'dispatch_error_gone'` | Kein Notruf hat (mehr) diese ID, oder `src` oder `id` ist keine gültige Zahl. |
| `'dispatch_error_taken'` | `AcceptDispatch`: Der Notruf ist nicht mehr offen, jemand hat ihn zuerst angenommen. |
| `'dispatch_error_not_accepted'` | `CloseDispatch`: Nur ein angenommener Notruf lässt sich abschließen. |
| `'dispatch_error_position'` | `GetDispatchPosition`: Der Notruf hat keine Position. |

Annehmen und Abschließen wirken genau wie in der App: Die anderen Mitglieder und der Anrufer sehen die Änderung, der Anrufer bekommt ein Banner (`Config.Dispatch.notifySender`), und `Open.OnDispatchUpdate` und `Open.Log` laufen. Unter "übernommen von" steht der Name des Charakters.

### Fraktion

```lua
-- Das Gehalt, das ein Verwalter gesetzt hat, oder nil für das Gehalt des Rangs. Für dein Gehalts-Script.
local payday = exports.di_phone:GetFactionPayday(source)
local payday = exports.di_phone:GetFactionPayday('ABC12345', 'police')   -- jeder Charakter und Job

-- Ob ein Spieler, der online ist, ein Recht hat: 'storage', 'bank' oder 'manage'. Ein Chef-Rang hat jedes Recht.
if exports.di_phone:HasFactionRight(source, 'storage') then
    -- das Fraktionslager öffnen
end
```

Rufe beide aus einem Thread auf: Sie lesen die Datenbank.

### Galerie und Picta

```lua
-- Ein Foto in die Galerie eines Charakters (eine Adresse auf einem Host aus Config.Photos.hosts).
-- target: eine Server-ID oder ein Charakter-Identifier. Gibt die ID zurück, oder nil und
-- 'not_ready', 'invalid_target', 'invalid_url', 'full' oder 'internal'.
exports.di_phone:AddPhoto(source, 'https://r2.fivemanage.com/.../photo.jpg')

-- Die Fotos eines Charakters, die neuesten zuerst: { { id, url, at }, ... }.
local photos = exports.di_phone:GetPhotos(source)

-- Ein Picta-Profil nach Spieler oder Handle, oder nil:
-- { id, handle, name, bio, avatar, posts, followers, following }.
local profile = exports.di_phone:GetPictaProfile('diego.b')
```

### Funk und Übersicht

```lua
-- Die Frequenz (MHz), auf der ein Spieler ist, oder nil.
exports.di_phone:GetRadioFrequency(source)

-- Nimmt einen Spieler aus seiner Frequenz, zum Beispiel wenn er Handschellen trägt.
exports.di_phone:LeaveRadio(source)

-- Etwas, das einem Spieler gehört, hat sich geändert: Eine offene Übersicht-App liest ihre Listen neu.
exports.di_phone:RefreshOverview(source)
```

## Client-Exports

```lua
exports.di_phone:OpenPhone()             -- holt das Handy heraus
exports.di_phone:OpenPhone('messages')   -- holt es auf einer App heraus
exports.di_phone:ClosePhone()            -- steckt es weg
exports.di_phone:IsOpen()                -- ob es draußen ist

-- Öffnet sofort die Kamera des Spiels, wie der Auslöser der Kamera-App. true: die vordere Kamera.
-- Rufe es aus einem Thread auf. Gibt true zurück, wenn sie geöffnet wurde.
exports.di_phone:OpenCamera(false)
```

`OpenPhone` folgt denselben Regeln wie die Taste: kein Handy ohne das Item, keines, solange der Spieler tot ist.

## Events

Das Handy hört auf das lokale Server-Event `di_lifeinvader:server:changed` und liest dann die Anzeigen neu (siehe [LifeInvader](#lifeinvader)).

Es löst ein lokales Server-Event aus: `di_phone:server:dispatchChanged`, sobald ein Notruf erstellt, angenommen oder abgeschlossen wird. Es trägt den Notruf so, wie die Mitglieder ihn sehen (`id`, `service`, `status`, `name`, `number`, `text`, `at`, `acceptedBy`, `acceptedAt`), ohne die Position. Notrufe, deren Zeit abläuft, verschwinden ohne das Event. Ein Client kann es nicht senden, andere Ressourcen können ihm also trauen:

```lua
AddEventHandler('di_phone:server:dispatchChanged', function(call)
    print(('Notruf #%s von %s ist jetzt %s'):format(call.id, call.service, call.status))
end)
```

Für alles andere, was auf einem Handy passiert, nutze `Open.Log` und die Hooks oben.

## Der Bildschirm

Der Bildschirm ist eine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Apps, das Dock, die Hintergründe, die Töne und die Texte kommen aus `config.lua` und `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

Der Build schreibt `html/` neu. `pnpm dev` öffnet das Handy in einem normalen Browser mit Beispieldaten. Oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand, zum Beispiel `?app=bank&lang=de`. Die Schrift ist Inter (SIL Open Font License) und liegt dem Bildschirm bei.
