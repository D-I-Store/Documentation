---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in Farming ein und ändere die Bildschirme. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `routes.lua` | Die Routen: Items, Shops, Sammelstellen, Arbeiter, Ankäufer, Orte und Preise. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf den Bildschirmen. |
| `server/open.lua` | Server-Hooks: deine eigene Regel vor der Arbeit, was nach einer Runde passiert, wie ein Verkauf bezahlt wird, welche Fahrzeuge ein Spieler nutzen darf, Kofferräume, das Shop-Script, die Prüfung auf Tod. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel vor einer Interaktion, der Hinweis, Benachrichtigungen, der Fortschrittsbalken, Callbacks für Arbeit und Bildschirme. |
| `html/`, `web/` | Die Bildschirme und ihr Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Die Bildschirme nehmen ihre Texte aus derselben Datei. Item-Namen kommen aus deinem Inventar. Die Namen von Routen, Sammelstellen, Arbeitern, Ankäufern und Shops sind die `label`-Felder in `routes.lua`, die Namen der eigenen Items einer Route das `label` in ihren `items`.

Eine Arbeitsweise, die du in `Config.Styles` hinzufügst, bekommt ihre Texte ebenfalls hier: Für eine Arbeitsweise namens `fish` fügst du `prompt_fish = 'Angeln'` und `progress_fish = 'Angeln'` hinzu.

## Server-Hooks

`server/open.lua`. `place` ist eine Sammelstelle, ein Arbeiter oder ein Ankäufer, wie `routes.lua` ihn beschreibt, mit `kind` (`'spot'`, `'worker'` oder `'buyer'`), `id`, `route`, `label` und seinen eigenen Feldern.

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanWork(src, action, place)` | Deine eigene Regel, nach allen eingebauten Prüfungen. `action` ist `'gather'`, `'process'` oder `'sell'`. Er läuft, wenn die Arbeit oder der Bildschirm startet, und noch einmal vor jeder Runde und jedem Verkauf. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.OnRound(src, action, data)` | Eine Runde ist zu Ende und hat ausgezahlt. Bei `'gather'` enthält `data` die Felder `place`, `point`, `items` (eine Liste aus `item` und `amount`) und `tool`: was nach dem `toolWear` der Sammelstelle von der Haltbarkeit des Werkzeugs übrig ist (`nil` ohne Abnutzung, oder wo das Inventar keine speichert). Bei `'process'` enthält es `place`, `recipe`, `items`, `round`, `rounds` und `trunk` (`true`, wenn die Waren aus einem Kofferraum kamen). |
| `Open.Pay(src, place, pay, amount, reason)` | Bezahlt einen Verkauf. `pay` ist `{ kind = 'account', account = 'cash' }` oder `{ kind = 'item', item = 'black_money' }`. Gib genau `true` zurück, wenn bezahlt wurde. Die Waren sind schon genommen und kommen bei jeder anderen Antwort zurück. |
| `Open.CanTakePay(src, place, pay, amount)` | Ob der Spieler Platz für eine Zahlung mit einem Item hat. Wird für Konten nicht gefragt, auch dann nicht, wenn das Konto auf deinem Server ein Item ist (Schwarzgeld auf Qbox). |
| `Open.OnSold(src, data)` | Nach einem Verkauf, für deine Logs. `data` enthält `place`, `lines` (`item`, `quantity`, `price`), `total` und `pay`. |
| `Open.CanUseVehicle(src, entity, plate)` | Ob der Spieler aus dem Kofferraum dieses Fahrzeugs verarbeiten darf. Standard: die Schlüssel von qbx_vehiclekeys, wenn es läuft, sonst saß der Spieler zuletzt auf dem Fahrersitz. |
| `Open.Trunk.available`, `.open`, `.count`, `.canCarry`, `.add`, `.remove` | Der Kofferraum eines Fahrzeugs als Inventar, über die `DI.Trunk`-Funktionen von di_core: di_inventory und ox_inventory. Ändere sie, wenn dein Inventar anderen Scripts einen anderen Weg in seine Kofferräume gibt. `available` sagt, ob Kofferräume überhaupt angeboten werden. Ein Kofferraum, der länger als 3 Sekunden zum Öffnen braucht, wird eine Minute lang ausgelassen. |
| `Open.RegisterShop(id, def)` | Stellt einen Shop aus `routes.lua` auf. `id` ist `di_farming:<route>:<nummer>`, `def` ein Shop, wie `shops.lua` von di_shops ihn beschreibt (`name`, `blip`, `groups`, `inventory`, `locations`, `targets` mit dem Ped). Standard: `exports.di_shops:RegisterShop`. Gib genau `true` zurück, wenn der Shop steht, oder `false, 'waiting'`, solange dein Shop-Script installiert, aber nicht gestartet ist, gestoppt oder noch startend (Farming versucht es nach 5 Sekunden noch einmal und stellt die Shops auf, sobald es startet, ohne Konsolenzeile); alles andere steht einmal in der Konsole. Trag hier ein anderes Shop-Script ein, wenn du eines nutzt. Startet di_shops neu, werden die Shops wieder aufgestellt. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Standard: die Gesundheit des Peds, die Tod-Metadaten von Qbox und die State Bags `isDead` / `dead`. |

Ein Hook, der einen Fehler wirft, wird in der Serverkonsole genannt. Die Anfrage, zu der er gehörte, wird dann abgelehnt, und ein Verkauf, den er bezahlen sollte, gibt die Waren zurück.

Beispiel: Abbauen in einer deiner Routen mit dem Schlüssel `ore` braucht ein Level aus deinem Skill-Script, und jede Runde gibt Skill-Punkte.

```lua
function Open.CanWork(src, action, place)
    if action == 'gather' and place.route == 'ore' and exports.my_skills:Get(src, 'mining') < 5 then
        return false, 'Du brauchst Bergbau-Level 5.'
    end
    return true
end

function Open.OnRound(src, action, data)
    if action == 'gather' and data.place.route == 'ore' then
        exports.my_skills:Add(src, 'mining', 1)
    end
end
```

Werkzeuge nutzen sich mit `toolWear` in `routes.lua` von selbst ab, siehe [Abnutzung der Werkzeuge](./configuration.md#abnutzung-der-werkzeuge). Beispiel: eine Meldung, wenn das Werkzeug fast abgenutzt ist.

```lua
function Open.OnRound(src, action, data)
    if action == 'gather' and data.tool and data.tool > 0 and data.tool <= 10 then
        TriggerClientEvent('di_farming:client:notify', src, 'Dein Werkzeug hält nicht mehr lange.', 'inform')
    end
end
```

Beispiel: Eine deiner Routen mit dem Schlüssel `wood` zahlt auf ein Firmenkonto statt in die Tasche des Spielers.

```lua
function Open.Pay(src, place, pay, amount, reason)
    if place.route == 'wood' then
        exports.my_banking:AddToSociety('lumber', amount)
        return true
    end
    if pay.kind == 'item' then return DI.AddItem(src, pay.item, amount) end
    return DI.AddMoney(src, pay.account, amount, reason)
end
```

Gib genau `true` zurück, wenn das Geld gebucht ist. Jede andere Antwort gilt als nicht bezahlt und die Waren gehen an den Spieler zurück. Ein Zahlweg, der nichts zurückgibt, würde also zahlen und die Waren trotzdem zurückgeben.

## Client-Hooks

`client/open.lua`. `place` enthält `kind`, `id`, `label` und bei einer Sammelstelle `style` und `tool`.

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanInteract(place)` | Bevor der Spieler zu sammeln beginnt oder einen Arbeiter oder Ankäufer öffnet. Gib `false` zurück, um es zu sperren, zum Beispiel in Handschellen. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis im Tasten-Modus, zum Beispiel `[E] Holz hacken (Lumber yard)` an einer Sammelstelle mit diesem Namen. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Jede Meldung außerhalb der Bildschirme. |
| `OpenClient.ShowProgress(info)`, `OpenClient.HideProgress()` | Der Fortschrittsbalken einer Runde. Gib aus `ShowProgress` `true` zurück, wenn du deinen eigenen Balken gezeigt hast; dann bleibt der eingebaute verborgen. Ohne eigenen Balken nutzt Farming [Progress & Prompt](../interact/README.md) (`di_interact`), wenn es läuft, und sonst seinen eingebauten Balken. `info` enthält `kind`, `label`, `detail`, `duration` (Millisekunden), `round`, `rounds`, `left`, `total` und `hint`. |
| `OpenClient.OnWorkStart(place)`, `OpenClient.OnWorkEnd(place)` | Die Arbeit hat begonnen oder ist zu Ende, zum Beispiel um solange deine eigenen Menüs zu sperren. |
| `OpenClient.OnOpen(place)`, `OpenClient.OnClose()` | Ein Bildschirm wurde geöffnet oder geschlossen, zum Beispiel um solange dein HUD zu verbergen. |

Beispiel: der Fortschrittsbalken von ox_lib statt des eingebauten. Die Zeit der Runde führt der Server, der Balken zeigt sie also nur und lässt sich nicht abbrechen; die Abbruchtaste von Farming funktioniert weiter.

```lua
function OpenClient.ShowProgress(info)
    CreateThread(function()
        lib.progressBar({ duration = info.duration, label = info.label, canCancel = false })
    end)
    return true
end

function OpenClient.HideProgress()
    if lib.progressActive() then lib.cancelProgress() end
    return true
end
```

## Exports

Die IDs unten (`wood_spot_1`, `export_buyer_1`) sind Beispiele: Nutze die IDs deiner eigenen Orte (siehe [IDs](./configuration.md#ids)).

```lua
-- Server: die Routen, wie Farming sie liest: Sammelstellen, Arbeiter, Ankäufer und Shops nach ID,
-- und die Items der Routen nach Name.
local routes = exports.di_farming:GetRoutes()

-- Server: ob ein Spieler gerade sammelt oder verarbeitet.
-- false, oder 'gather' | 'process' und die ID des Ortes.
local kind, placeId = exports.di_farming:IsWorking(source)

-- Server: die Arbeit eines Spielers aus deinem eigenen Script stoppen (Handschellen, ein Gefängnis).
exports.di_farming:StopWork(source)

-- Server: was ein Punkt einer Sammelstelle noch hat, und sein voller Bestand.
local left, full = exports.di_farming:GetStock('wood_spot_1', 1)

-- Server: eine Sammelstelle sofort wieder auffüllen (jeden Punkt oder einen).
exports.di_farming:Restock('wood_spot_1')
exports.di_farming:Restock('wood_spot_1', 2)

-- Server: die aktuellen Preise eines Ankäufers nach Item, und die Sekunden bis zu seiner nächsten Auslosung.
local prices, seconds = exports.di_farming:GetPrices('export_buyer_1')

-- Server: jetzt neue Preise für jeden Ankäufer auslosen.
exports.di_farming:RollPrices()

-- Client: ob der Spieler arbeitet, und ob ein Bildschirm offen ist.
exports.di_farming:IsWorking()
exports.di_farming:IsScreenOpen()

-- Client: die Arbeit stoppen (wie die Abbruchtaste), den offenen Bildschirm schließen.
exports.di_farming:StopWork()
exports.di_farming:CloseScreen()
```

## Events

Server-Events für andere Scripts. Höre sie mit `AddEventHandler` ab; Clients können sie nicht auslösen.

| Event | Argumente |
|-------|-----------|
| `di_farming:server:gathered` | `src`, `spotId`, `point`, `items` (eine Liste aus `item` und `amount`) |
| `di_farming:server:processed` | `src`, `workerId`, `recipe`, `round` |
| `di_farming:server:sold` | `src`, `buyerId`, `lines` (`item`, `quantity`, `price`), `total`, `pay` |
| `di_farming:server:pricesChanged` | `draw` (die Nummer der Auslosung), `buyers` (die IDs der Ankäufer mit neuen Preisen) |

```lua
AddEventHandler('di_farming:server:sold', function(src, buyerId, lines, total)
    print(('%s sold goods worth %s at %s'):format(GetPlayerName(src), total, buyerId))
end)
```

## Die Bildschirme

Der Bildschirm des Arbeiters, der Bildschirm des Ankäufers und der Fortschrittsbalken sind eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Farben, die Währung und das Zahlenformat kommen aus `config.lua`, die Texte aus den Sprachdateien, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du die Bildschirme selbst:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet die Bildschirme in einem normalen Browser mit Beispieldaten; die Schaltflächen oben links wechseln zwischen dem Arbeiter, dem Ankäufer und dem Fortschrittsbalken. Die Schrift ist Barlow (SIL Open Font License), sie liegt den Bildschirmen bei. Die Symbole sind Font Awesome Free.
