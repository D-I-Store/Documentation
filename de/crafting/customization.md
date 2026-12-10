---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in Crafting ein, nutze es aus anderen Scripts und ändere den Bildschirm. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung: Items, Werkbänke, Rezepte, Aufträge, Fahrzeuge. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks: deine eigene Regel an einer Werkbank, die Prüfung auf Tod, eigene Fahrzeuge und Kofferräume, Callbacks für Start, Abholen und Abbruch, das Log. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor sich eine Werkbank öffnet, die Prüfung auf Tod, Benachrichtigungen, der Hinweis, Fahrzeugnamen. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D-I Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales['en']` zu `Locales['fr']` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Ein Text, der in deiner Datei fehlt, kommt aus dem Englischen, mit einem Hinweis in der Konsole.

Die Locale-Datei enthält diese Texte:

| Schlüssel | Wo sie erscheinen |
|-----------|-------------------|
| Der erste Block (`msg_slow_down`, `msg_not_ready`, ...) | Die Ablehnungen: ein kurzer Hinweis auf dem Bildschirm, oder eine Benachrichtigung, wenn sich eine Werkbank nicht öffnet. |
| `msg_ready`, `msg_waiting`, `msg_claimed`, `msg_claimed_trunk`, `msg_output_gone` | Die Nachrichten außerhalb des Bildschirms. |
| `msg_prompt`, `msg_blip` | Der Hinweis (`%s benutzen`) und der Name eines Blips ohne `label`. |
| `title` bis `time_hours_minutes` | Die Texte des Bildschirms: Titel, Schaltflächen, Beschriftungen und die Zeitformate. |

Der Bildschirm nimmt seine Texte aus derselben Datei. Fehlt einer Locale-Datei ein Text des Bildschirms, nutzt der Bildschirm seine eigene Kopie aus `web/src/texts.json`. Item-Namen kommen aus deinem Inventar. Die Namen der Werkbänke und die Beschreibungen der Rezepte sind die Felder `label` und `description` in `config.lua`.

## Server-Hooks

`server/open.lua`. `station` ist eine Werkbank, wie das Script sie führt: `{ id, label, coords, recipes, jobs, gangs, item }`. `order` ist ein Auftrag, wie er gespeichert ist:

| Feld | Bedeutung |
|------|-----------|
| `id` | Die Nummer des Auftrags. |
| `identifier` | Der Identifier des Charakters. |
| `station`, `recipe` | Die IDs der Werkbank und des Rezepts. |
| `amount` | Die Menge. |
| `item`, `count` | Das Produkt und wie viele davon. |
| `ingredients` | Was genommen wurde: `{ { item, amount }, ... }`. |
| `plate` | Das Kennzeichen des Fahrzeugs, das für die Lieferung gewählt wurde, oder `nil`. |
| `startedAt`, `finishesAt` | Unix-Sekunden. |
| `to` | Nur in `Open.OnClaim`: `'inventory'` oder `'trunk'`. |

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUseStation(src, station)` | Deine eigene Regel, nach den eingebauten Prüfungen (Entfernung, Jobs, Gangs, das Item der Werkbank). Er läuft, wenn sich der Bildschirm öffnet, und bei jeder Anfrage. Gib `false` zurück, um abzulehnen. Ein zweiter Wert darf einen Locale-Schlüssel nennen, der mit `msg_` beginnt; ohne ihn sieht der Spieler `msg_no_access`. Standard: `true`. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann gibt es kein Crafting, und der Bildschirm schließt sich. Standard: die Gesundheit des Peds, die Tod-Metadaten von Qbox und QBCore (`isdead`, `inlaststand`) und die State Bags `isDead` / `dead`. Ändere `OpenClient.IsDead` genauso. |
| `Open.TrunkSupported()` | Ob Produkte überhaupt in einen Kofferraum können. Standard: `true` mit di_inventory, ox_inventory und qb-inventory auf QBCore (den Inventaren, deren Kofferräume di_core füllen kann), `false` mit qs-inventory und dem ESX-Standardinventar. `Config.Vehicles.enabled = false` schaltet die Lieferung aus, egal was das hier antwortet. |
| `Open.OwnedVehicles(src)` | Die Fahrzeuge, die dem Spieler gehören: eine Liste aus `{ plate = 'ABC 123', id = 519 }`. `id` ist die Nummer auf der Kachel, `nil` für keine. Ein Eintrag darf auch ein `label` haben, den Namen auf der Kachel (ohne ihn benennt das Spiel das Modell). Welche davon an der Werkbank parken, findet das Script selbst. Standard: `player_vehicles` von Qbox und QBCore, `owned_vehicles` von ESX (dort ohne `id`) und auf Standalone `di_garage_vehicles`, solange di_garage läuft. |
| `Open.CanCarryTrunk(plate, netId, item, count)` | Ob `count` von `item` in den Kofferraum passen. Gib genau `true` zurück, wenn sie passen. Standard: `DI.Trunk(netId)` und `DI.TrunkCanCarry` von di_core, mit jedem Inventar. Kein Kofferraum (`DI.Trunk` antwortet `nil`) zählt als kein Platz. |
| `Open.AddToTrunk(plate, netId, item, count)` | Legt das Produkt in den Kofferraum. Prüfe den Platz selbst direkt vor dem Hinzufügen: Der Kofferraum kann sich seit der Prüfung beim Abholen gefüllt haben. Gib genau `true` zurück, wenn alles hineingegangen ist. Standard: `DI.Trunk(netId)`, dann noch einmal `DI.TrunkCanCarry` und `DI.TrunkAdd`. Die zweite Prüfung gibt es, weil manche Inventare bei Items, die sich nicht stapeln, `true` antworten, auch wenn nicht jedes Stück einen Platz gefunden hat. |
| `Open.OnStart(src, order)` | Ein Auftrag hat begonnen, die Materialien sind genommen. |
| `Open.OnClaim(src, order)` | Ein Auftrag wurde abgeholt. `order.to` sagt, wohin das Produkt ging. `src` ist `nil`, wenn eine späte Antwort eines Kofferraums kommt, nachdem der Spieler offline gegangen ist. |
| `Open.OnCancel(src, order)` | Ein Auftrag wurde abgebrochen, die Materialien sind zurück. |
| `Open.Log(src, action, data)` | An einer Werkbank ist etwas passiert, für deine Logs oder einen Discord-Webhook. Siehe unten. |

Was `OnStart`, `OnClaim` und `OnCancel` zurückgeben, wird ignoriert.

Ein Hook läuft geschützt. Ein Fehler darin steht in der Serverkonsole, und das Script macht weiter: Eine fehlgeschlagene Prüfung zählt als "nein" (ein Fehler in `Open.IsDead` zählt als tot), eine fehlgeschlagene Lieferung als "nicht geliefert".

> [!IMPORTANT]
> `Open.AddToTrunk` läuft, nachdem der Auftrag gelöscht wurde. Jede andere Antwort als `true` schreibt den Auftrag zurück. Ein Hook, der die Items hinzufügt und nichts zurückgibt, würde sie doppelt ausgeben.

Braucht ein Kofferraum länger als 3 Sekunden für eine Antwort, wartet das Abholen: Der Spieler sieht `Keine Antwort vom Server.`, und `Open.Log` bekommt eine Zeile `'pending'` mit dem ganzen Auftrag. Bis die Antwort kommt, bleibt der Auftrag an seiner Werkbank und zählt zu `Config.Orders.max`. Abholen oder Abbrechen wird mit `msg_delivery_pending` abgelehnt. Kommen die Items an, zählt das Abholen (`Open.OnClaim`, die Log-Zeile `'claim'` und das Event `di_crafting:server:claimed`); wenn nicht, wird der Auftrag zurückgeschrieben. Ist der Spieler bis dahin offline, ist `src` in allen dreien `nil`.

### Das Log

`Open.Log(src, action, data)` bekommt jedes Ereignis an einer Werkbank:

| `action` | `data` |
|----------|--------|
| `'start'` | Der Auftrag. |
| `'claim'` | Der Auftrag, mit `to`. |
| `'cancel'` | Der Auftrag. |
| `'refund'` | Der Auftrag. Ein Abholen, dessen Produkt es in deinem Inventar nicht mehr gibt, hat die Materialien zurückgegeben. |
| `'expired'` | Der Auftrag, gelöscht durch `Config.Orders.expireDays`. `src` ist `nil`. |
| `'pending'` | Der Auftrag, mit `to = 'trunk'`. Ein Kofferraum hat auf ein Abholen nicht rechtzeitig geantwortet. Der Auftrag wartet auf die Antwort und wird dann abgeholt oder zurückgeschrieben. Der ganze Auftrag steht in `data`, damit du ihn von Hand geben kannst, falls der Server vorher stoppt. |
| `'lost'` | Der Auftrag, `{ reason, items }` oder `{ reason, order }`. Items ließen sich nicht zurückgeben, ein Auftrag ließ sich nach einer fehlgeschlagenen Lieferung nicht zurückschreiben, oder die Ressource wurde gestoppt, während eine Lieferung in einen Kofferraum unterwegs war (`src` ist dann `nil`): Gib sie von Hand. |

`src` ist `nil` bei `'expired'`, und bei `'claim'` und `'lost'`, wenn der Spieler bis dahin offline ist. Standard: eine Zeile in der Serverkonsole, solange `Config.Debug` an ist, und immer bei `'pending'` und `'lost'`.

Beispiel: ein Discord-Webhook für jedes Abholen.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'claim' and action ~= 'lost' then return end
    local name = '-'
    if src then name = GetPlayerName(src) or '-' end
    local text = ('%s: %s (%s) %sx %s at %s'):format(action, name, data.identifier or '-',
        data.count or 0, data.item or '-', data.station or '-')
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({ content = text }),
        { ['Content-Type'] = 'application/json' })
end
```

Beispiel: Die Mechaniker-Werkbank geht nur im Dienst.

```lua
function Open.CanUseStation(src, station)
    if station.id == 'mechanic' and not DI.IsOnDuty(src) then return false, 'msg_not_now' end
    return true
end
```

Der zweite Wert ist ein Locale-Schlüssel, kein Text. Für eine eigene Meldung fügst du jeder Locale-Datei einen Schlüssel hinzu, der mit `msg_` beginnt (`msg_off_duty = 'Geh zuerst in den Dienst.'`), und gibst diesen Schlüssel zurück.

## Client-Hooks

`client/open.lua`.

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(stationId)` | Bevor sich eine Werkbank öffnet. Gib `false` zurück, um es zu verhindern, zum Beispiel in Handschellen: `return not LocalPlayer.state.isCuffed`. Die Entfernung, die Jobs, die Gangs und das Item der Werkbank prüft der Server selbst. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt: Dann öffnet sich keine Werkbank, und ein offener Bildschirm schließt sich. Der Server prüft dasselbe in `Open.IsDead`. |
| `OpenClient.OnOpen(stationId)`, `OpenClient.OnClose()` | Der Bildschirm hat sich geöffnet oder geschlossen, zum Beispiel um dein HUD so lange auszublenden. |
| `OpenClient.Notify(message, kind)` | Jede Nachricht außerhalb des Bildschirms: "Dein Auftrag ist fertig", eine Ablehnung, wenn sich eine Werkbank nicht öffnet, "2x Lockpick abgeholt". `kind` ist `'inform'`, `'success'` oder `'error'`. Standard: die Benachrichtigung von di_core. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] Workbench benutzen` im Tasten-Modus. Standard: die Text-UI von di_core. |
| `OpenClient.VehicleName(model)` | Der Name, den eine Fahrzeug-Kachel zeigt, wenn der Server keinen geliefert hat. `model` ist der Hash des Modells. Standard: Hersteller und Modellname aus dem Spiel, zum Beispiel `Bravado Buffalo S`. Gib `''` zurück, wenn das Spiel das Modell nicht kennt. |

Ein Client-Hook, der einen Fehler wirft, steht in der Client-Konsole (F8). Ein Fehler in `CanOpen` oder `IsDead` hält die Werkbank geschlossen.

## Exports

Server:

```lua
-- Öffnet einem Spieler den Bildschirm einer Werkbank, wie es der Hinweis tut. Der Spieler muss an der
-- Werkbank stehen und sie benutzen dürfen. Gibt false zurück, wenn er sie gerade nicht benutzen darf.
exports.di_crafting:OpenStation(source, 'workbench')

-- Die Aufträge eines Charakters über alle Werkbänke: eine Liste von Aufträgen (siehe die Tabelle oben,
-- ohne `to`) mit `finished` (true, wenn er abgeholt werden kann) und `pending` (true, solange eine
-- Lieferung davon in einen Kofferraum unterwegs ist).
local orders = exports.di_crafting:GetOrders(identifier)

-- Jede Werkbank: eine Liste aus { id, label, coords, recipes, jobs, gangs, item, runtime }.
-- `runtime` ist true für eine Werkbank, die ein anderes Script hinzugefügt hat.
local stations = exports.di_crafting:GetStations()

-- Fügt eine Werkbank hinzu, während der Server läuft, in der Form einer Zeile von Config.Stations.
-- Gibt true zurück, oder false und den Grund.
local ok, why = exports.di_crafting:AddStation({
    id = 'house_12',
    label = 'Workbench',
    coords = vec4(-14.3, -1441.2, 31.1, 180.0),
    recipes = { 'my_product' },
    blip = false,
})

-- Entfernt eine Werkbank bis zum nächsten Neustart. Gibt true zurück, wenn es die Werkbank gab.
exports.di_crafting:RemoveStation('house_12')
```

Client:

```lua
-- Ob der Crafting-Bildschirm offen ist.
exports.di_crafting:IsOpen()

-- Schließt den Crafting-Bildschirm.
exports.di_crafting:CloseStation()
```

### Werkbänke aus anderen Scripts

`AddStation` prüft eine Werkbank so streng wie `config.lua`: die `id` (Buchstaben, Ziffern, `_` und `-`), `coords`, das Modell des Props, `blip` (eine Tabelle oder `false`), die Liste der `recipes`, die Job- und Gang-Filter und das `item`. Eine Rezept-ID, die es in `Config.Recipes` nicht gibt, wird mit einer Zeile in der Konsole weggelassen. Eine `id`, die schon vergeben ist, wird abgelehnt. Die Gründe, die der Export zurückgibt, sind kurze englische Zeilen, zum Beispiel `needs coords = vec4(x, y, z, heading)` oder `the id is taken`.

Eine hinzugefügte Werkbank funktioniert wie eine aus `config.lua`: Jeder Spieler, der sie sehen darf, bekommt sie sofort, mit Prop, Blip und Hinweis. Sie liegt nur im Speicher: Nach einem Neustart von `di_crafting` fügst du sie erneut hinzu, zum Beispiel wenn dein Script `onResourceStart` für `di_crafting` hört.

`RemoveStation` gilt für Werkbänke aus `config.lua` und für hinzugefügte, bis zum nächsten Neustart. Offene Bildschirme der Werkbank schließen sich. Ihre Aufträge bleiben gespeichert und lassen sich wieder abholen, sobald eine Werkbank mit derselben `id` zurück ist. Bis dahin zählen sie nicht zu `Config.Orders.max`. Ist die Werkbank zurück, zählen sie wieder, ein Spieler kann also eine Zeit lang mehr Aufträge haben als die Grenze: Einen neuen startet er erst, wenn er wieder darunter ist.

## Events

Server-Event für andere Scripts. Hör mit `AddEventHandler` zu; Clients können es nicht auslösen.

| Event | Argumente |
|-------|-----------|
| `di_crafting:server:claimed` | `src` (`nil`, wenn eine späte Antwort eines Kofferraums kommt, nachdem der Spieler offline gegangen ist), `order` (der Auftrag, mit `to`) |

```lua
AddEventHandler('di_crafting:server:claimed', function(src, order)
    local who = order.identifier
    if src then who = GetPlayerName(src) or who end
    print(('%s claimed %sx %s'):format(who, order.count, order.item))
end)
```

Um einem Spieler eine Nachricht so zu schicken, wie Crafting es tut, löst du vom Server das Client-Event `di_crafting:client:notify` mit `message, kind` aus. Es geht über `OpenClient.Notify`.

## Die Tabelle

Crafting legt seine Tabelle beim ersten Start an.

| Tabelle | Eine Zeile pro | Spalten |
|---------|----------------|---------|
| `di_crafting_orders` | Auftrag | `id`, `identifier` (der Identifier des Charakters), `station`, `recipe`, `amount` (die Menge), `output_item`, `output_amount`, `ingredients` (was genommen wurde, als JSON), `plate`, `vehicle_label`, `vehicle_model`, `started_at`, `finishes_at`, `notified` (`1`, sobald der Besitzer die Fertig-Nachricht bekommen hat) |

Zeiten sind Werte von `os.time()`. Ein Charakter hat höchstens eine Zeile pro Werkbank und Rezept. Ein abgeholter oder abgebrochener Auftrag wird gelöscht.

### Gelöschte Charaktere

`di_crafting_orders.identifier` enthält den Identifier des Charakters: die citizenid auf Qbox und QBCore, den ESX-Identifier, die License auf Standalone.

**Qbox:** Jeder neue Charakter bekommt eine neue citizenid, es wird also nichts geerbt. Um die Aufträge eines gelöschten Charakters zu löschen, fügst du eine Zeile zu `characterDataTables` in `qbx_core/config/server.lua` hinzu:

```lua
{'di_crafting_orders', 'identifier'},
```

**QBCore:** Auch hier bekommt jeder neue Charakter eine neue citizenid, es wird also nichts geerbt. qb-core löscht einen Charakter nur aus seiner eigenen Liste von Tabellen (`playertables` in `qb-core/server/player.lua`) und nur über eine Spalte `citizenid`, diese Tabelle erreicht es also nicht. Die Aufträge eines gelöschten Charakters bleiben dort, ohne zu stören. Um sie auch zu entfernen, löschst du die Zeilen, deren `identifier` diese citizenid ist, zum Beispiel in dem Script, das deine Charaktere löscht.

**ESX:** esx_multicharacter löscht beim Löschen eines Charakters die Tabellen mit einer Spalte `identifier` und findet diese Tabelle deshalb selbst.

## Der Bildschirm

Der Bildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Werkbänke, die Rezepte und die Texte kommen aus `config.lua` und `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

Der Build schreibt `html/` neu. `pnpm dev` öffnet den Bildschirm in einem normalen Browser mit Beispieldaten. Oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand, zum Beispiel `?state=progress&lang=de`. Die Schrift ist Barlow (SIL Open Font License) und liegt dem Bildschirm bei.
