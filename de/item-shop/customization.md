---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in Item Shop ein und ändere das Shop-Fenster. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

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

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D-I Store.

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
| `Open.HasLicense(src, license)` | Ob der Spieler die Lizenz eines Items hat. Qbox und QBCore: die Metadaten `licences`; ESX: esx_license (oder die Tabelle `user_licenses`). Ändere ihn für dein eigenes Lizenzsystem. |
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
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] 24/7 Supermarket` im Tastenmodus. |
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

-- Server: jeder Shop, so wie Item Shop ihn liest.
local shops = exports.di_shops:GetShops()

-- Ob ein Shop-Fenster offen ist.
exports.di_shops:IsShopOpen(source)   -- Server
exports.di_shops:IsShopOpen()         -- Client

-- Client: das Fenster schließen.
exports.di_shops:CloseShop()
```

## Das Shop-Fenster

Das Fenster ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Farben, Zahlungsarten und das Zahlenformat kommen aus der `config.lua`, die meisten Änderungen brauchen also keinen neuen Build.

Um das Fenster selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet das Fenster mit Beispieldaten in einem normalen Browser. Die Schrift ist Barlow (SIL Open Font License) und liegt dem Fenster bei.
