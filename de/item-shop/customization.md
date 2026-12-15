---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in Item Shop ein, füge Shops aus deinen eigenen Scripts hinzu und ändere das Shop-Fenster. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `shops.lua` | Die eigene Shop-Liste (`Config.Source = 'config'`). |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und im Shop-Fenster. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel pro Shop, Lizenzen, wie Geld genommen, zurückgegeben und ausgezahlt wird, ein Callback pro Kauf und Verkauf. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor ein Shop öffnet, der Hinweis, Benachrichtigungen, Callbacks beim Öffnen und Schließen. |
| `html/`, `web/` | Das Shop-Fenster und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Das Shop-Fenster nimmt seine Texte aus derselben Datei. Item-Namen kommen aus deinem Inventar, Shop-Namen aus der Quelle.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanShop(src, shopType)` | Wenn ein Shop öffnet und vor jedem Kauf, nach allen eingebauten Prüfungen. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.HasLicense(src, license)` | Ob der Spieler die Lizenz eines Items hat. Qbox: die Metadaten `licences`; ESX: esx_license (oder die Tabelle `user_licenses`). Ändere ihn für dein eigenes Lizenzsystem. |
| `Open.Charge(src, currency, method, amount, reason)` | Nimmt das Geld. `currency` ist `'money'` (dann ist `method` `'cash'` oder `'bank'`), `'black_money'` oder ein Item-Name. |
| `Open.Refund(src, currency, method, amount, reason)` | Gibt Geld zurück: den Preis bezahlter Items, die nicht in die Taschen gepasst haben, oder den schon genommenen Teil, wenn eine Zahlung in mehreren Währungen fehlschlägt. Gib `true` zurück, wenn es zurückgegeben wurde. `false` oder ein Fehler steht in der Serverkonsole als fehlgeschlagene Erstattung. |
| `Open.Balance(src, currency, method)` | Was der Spieler von einer Währung hat, geprüft vor dem Abbuchen. |
| `Open.Payout(src, amount, reason)` | Zahlt für zurückverkaufte Waren (im Standard bar). |
| `Open.OnBuy(src, data)` | Nach einem Kauf, für deine Logs. `data` enthält `shop`, `lines` (`name`, `quantity`, `price`, `currency`) mit dem, was der Spieler bekommen hat, `totals` mit dem, was er am Ende bezahlt hat (Erstattungen abgezogen), und `method`. |
| `Open.OnSell(src, data)` | Nach einem Verkauf: `shop`, `name`, `quantity`, `price`. |

Beispiel: ein Discord-Log für große Käufe.

```lua
function Open.OnBuy(src, data)
    if (data.totals.money or 0) >= 5000 then
        PerformHttpRequest('https://discord.com/api/webhooks/...', function() end, 'POST',
            json.encode({ content = ('%s spent $%s at %s'):format(GetPlayerName(src), data.totals.money, data.shop) }),
            { ['Content-Type'] = 'application/json' })
    end
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpenShop(shopType)` | Bevor ein Shop öffnet. Gib `false` zurück, um ihn zu sperren, zum Beispiel in Handschellen. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] 24/7 Supermarket` im Tastenmodus. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Meldungen außerhalb des Fensters. |
| `OpenClient.OnOpen(shopType)`, `OpenClient.OnClose()` | Das Fenster wurde geöffnet oder geschlossen, zum Beispiel um solange dein HUD auszublenden. `shopType` ist der Schlüssel des Shops. Wechselt ein Script das offene Fenster auf einen anderen Shop, läuft `OnClose`, dann `OnOpen` mit dem neuen Shop. |

## Exports

```lua
-- Server: einen Shop aus deinem eigenen Script für einen Spieler öffnen (Job-Gruppe und Open.CanShop gelten weiter).
-- Ohne Punkt hat der Shop einen eigenen Bestand (siehe Deine Shops, Bestand).
exports.di_shops:OpenShop(source, 'General')

-- Server: dasselbe an seinem zweiten Punkt, mit der Reichweitenprüfung und dem Bestand dieses Punkts.
exports.di_shops:OpenShop(source, 'General', 2)

-- Ein Fenster, das schon offen ist, wechselt auf den neuen Shop.

-- Server: jeder Shop, so wie Item Shop ihn liest, mit den Shops anderer Scripts.
local shops = exports.di_shops:GetShops()

-- Ob ein Shop-Fenster offen ist.
exports.di_shops:IsShopOpen(source)   -- Server
exports.di_shops:IsShopOpen()         -- Client

-- Client: das Fenster schließen.
exports.di_shops:CloseShop()
```

## Shops aus deinen eigenen Scripts

Ein Script von dir kann einen eigenen Shop hinzufügen, zum Beispiel einen Werkzeugladen neben einer Farm. Er sieht aus und funktioniert wie jeder andere Shop: Blip, Verkäufer, Target oder Tastenhinweis, dasselbe Fenster, dieselben Prüfungen und Hooks. Die Definition ist ein Eintrag aus der `shops.lua` (siehe [Konfiguration](./configuration.md)).

```lua
-- Server, in deiner eigenen Ressource.
local function addShop()
    local ok, reason = exports.di_shops:RegisterShop('my_farm:tools', {
        name = 'Tool Shed',
        blip = { id = 566, colour = 25, scale = 0.7 },
        inventory = {
            { name = 'axe', price = 150 },
            { name = 'pickaxe', price = 200, count = 20 },
        },
        locations = { vec3(2030.5, 4980.2, 41.1) },
        targets = {
            { loc = vec4(2030.5, 4980.2, 41.1, 225.0), ped = 's_m_m_gardener_01', scenario = 'WORLD_HUMAN_CLIPBOARD' },
        },
        groups = nil, -- alle
    })
    if not ok then print('tool shop not added: ' .. reason) end
end

CreateThread(function()
    if GetResourceState('di_shops') == 'started' then addShop() end
end)

-- di_shops wurde neu gestartet: seine Shops aus anderen Scripts sind weg, also füge deinen wieder hinzu.
AddEventHandler('onResourceStart', function(resource)
    if resource == 'di_shops' then addShop() end
end)

-- Selbst wieder entfernen (er geht auch von allein, wenn deine Ressource stoppt).
exports.di_shops:RemoveShop('my_farm:tools')
```

| Export | Was er macht |
|--------|--------------|
| `RegisterShop(id, def)` | Fügt den Shop unter `id` hinzu und antwortet `true`. Eine falsche Definition wird abgelehnt: die Antwort ist `false` und der Grund, zum Beispiel `inventory[2] needs a name and a price from 0 to 1000000000` oder `locations[1] is not a position on the map`. Die Server-Konsole zeigt ihn auch. Dieselbe `id` noch einmal ersetzt den Shop: sein Bestand beginnt neu und ein Fenster, das dort offen ist, schließt sich mit der Meldung, dass sich der Laden geändert hat. |
| `RemoveShop(id)` | Entfernt den Shop. Antwortet `true`, wenn es einen gab. |

- Nimm eine `id`, die deiner Ressource gehört, zum Beispiel `my_farm:tools`. Eine `id`, die schon ein Shop deiner Quelle ist (`General`, `TwentyFourSeven`, ...), wird abgelehnt. In der ersten halben Sekunde nach dem Start von di_shops ist die Quelle noch nicht gelesen: ein Shop, der dann registriert wird und dessen `id` die Quelle auch hat, antwortet `true`, aber der Shop der Quelle gewinnt und die Konsole sagt es. Eine `id` mit dem Namen deiner Ressource darin stößt nie mit einer anderen zusammen.
- Jede Ressource darf jeden registrierten Shop ersetzen oder entfernen. Ein Shop gehört der Ressource, die ihn zuletzt registriert hat, und geht, wenn diese Ressource stoppt.
- Positionen sind `vec3`, `vec4` oder einfache Tabellen `{ x = ..., y = ..., z = ... }`. Ein `vec4` oder ein `w` im `loc` eines Targets dreht den Verkäufer. `ped = false` in einem Target heißt: kein Verkäufer, nur die Target-Zone. Ein Shop ohne `locations`, `targets` und `model` öffnet nur mit `OpenShop`.
- Wenn deine Ressource stoppt, gehen ihre Shops mit. Jeder Spieler sieht einen Shop sofort erscheinen und verschwinden, ohne neu zu verbinden. Ein Shop mit `groups` geht nur an die Mitglieder dieser Jobs oder Gangs und kommt oder geht, wenn sich Job oder Gang eines Spielers ändert. Wer dieses Fenster gerade offen hat, bekommt es geschlossen und die Meldung, dass der Laden geschlossen hat.
- `GetShops()` listet diese Shops auch, jeden mit `resource`: der Ressource, die ihn hinzugefügt hat. `OpenShop`, `Config.BuyBack` (mit der `id` als Schlüssel), `Open.CanShop` und `Open.OnBuy` funktionieren mit ihnen wie mit jedem anderen Shop.

## Das Shop-Fenster

Das Fenster ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Farben, Zahlungsarten und das Zahlenformat kommen aus der `config.lua`, die meisten Änderungen brauchen also keinen neuen Build.

Um das Fenster selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet das Fenster mit Beispieldaten in einem normalen Browser. Die Schrift ist Barlow (SIL Open Font License) und liegt dem Fenster bei.
