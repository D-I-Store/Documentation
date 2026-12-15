---
order: 3
---

# Anpassung

Ändere die Texte, ergänze eine Sprache, setze Preise pro Spieler, schicke das Geld auf das Konto eines Ladens, füge eigene Regeln hinzu und ändere den Bildschirm selbst. Alles hier bleibt bearbeitbar, wenn die Resource verschlüsselt ist.

## Texte und Sprachen

Die Texte stehen in `locales/en.lua` und `locales/de.lua`, für das Spiel und den Bildschirm. Für eine neue Sprache kopierst du `locales/en.lua` nach `locales/<code>.lua`, änderst `Locales.en` in `Locales.<code>` und übersetzt die Werte. Setze `Config.Locale = '<code>'`, oder lass `'auto'` und setze den Code in di_core. Ein Text, der in deiner Datei fehlt, kommt aus dem Englischen, und die Konsole nennt ihn einmal.

Einige Texte nehmen Werte auf:

| Text | Wert |
|------|------|
| `style`, `color` | Die Nummer des Styles oder der Farbe ("Style 3"). |
| `cart_count_clothing`, `cart_count_tattoo` | Die Zahl der Zeilen im Einkaufswagen. Die `_one`-Texte gelten für eine. |
| `cart_line` | Kategorie und Linie ("Jacken · Luxus"), der Name im Einkaufswagen. |
| `tattoo_name` | Paket und Nummer ("Beach 3"). |
| `removal` | Der Name eines Tattoos, für sein Entfernen im Einkaufswagen. |
| `prompt_clothing`, `prompt_tattoo` | Die Taste. |
| `paid`, `not_enough` | Der Betrag, mit Währung. |
| `tattoo_limit` | `Config.Tattoos.max`. |

## Server-Hooks

`server/open.lua`:

| Hook | Wann | Rückgabe |
|------|------|----------|
| `Open.CanUse(src, action, shop)` | Bevor ein Laden öffnet (`action = 'open'`) und vor jedem Kauf (`'buy'`), nach allen eingebauten Prüfungen. | `false, 'Nachricht'` lehnt ab. |
| `Open.GetPrice(src, shop, item, price)` | Für jeden Preis, den der Bildschirm zeigt und der Server berechnet. `item` ist `{ kind = 'clothing', category, collection, line }`, `{ kind = 'tattoo', zone }` oder `{ kind = 'removal', zone }`. | Der Preis für diesen Spieler. |
| `Open.Charge(src, method, amount, reason)` | Nimmt das Geld eines Einkaufswagens. | `true`, wenn bezahlt. |
| `Open.Refund(src, method, amount, reason)` | Gibt Geld zurück, wenn ein bezahltes Aussehen nicht gespeichert werden konnte. | `true`, wenn zurückgegeben. |
| `Open.Deposit(src, shop, amount)` | Nach einem Kauf: wohin das Geld geht. Standard: nirgendwohin. | Nichts. |
| `Open.Log(src, action, data)` | `'buy'`, `'refund'` und `'owed'`, für deine Logs oder einen Discord-Webhook. | Nichts. |
| `Open.IsDead(src)` | Ob der Spieler tot oder am Boden ist. | `true` sperrt das Einkaufen. |
| `Open.LoadTattoos`, `Open.SaveClothing`, `Open.SaveTattoos` | Nur mit `Config.Appearance = 'custom'`: dein eigener Speicher. Die Kommentare in der Datei nennen das Format. | Siehe Datei. |

20 Prozent Rabatt für die Polizei:

```lua
function Open.GetPrice(src, shop, item, price)
    if DI.HasJob(src, 'police') then return math.floor(price * 0.8) end
    return price
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann |
|------|------|
| `OpenClient.CanOpen(shop)` | Vor der Anfrage, einen Laden zu öffnen. `false` stoppt sie, z. B. in Handschellen. |
| `OpenClient.IsDead()` | Ob der Spieler tot oder am Boden ist. Ein offener Bildschirm schließt. |
| `OpenClient.Sync(system, stored)` | Wenn der Bildschirm nach einem Kauf schließt: gibt das gespeicherte Aussehen an illenium-appearance oder skinchanger, damit deren Stand wieder zum Spieler passt. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | Der Hinweis "[E] Kleidungsladen". Standard: die Text-UI von di_core. |
| `OpenClient.Notify(message, kind)` | Jede Nachricht des Ladens. Standard: die Benachrichtigung von di_core. |
| `OpenClient.OnOpen(shop)`, `OpenClient.OnClose(shop, bought)` | Der Bildschirm hat sich geöffnet oder geschlossen, z. B. um dein HUD auszublenden. Standard: die Minimap verschwindet (`Config.Camera.hideRadar`). |

## Exports

Server:

| Export | Gibt zurück |
|--------|-------------|
| `exports.di_clothing:IsShopOpen(src)` | Ob der Spieler einen Laden offen hat. |
| `exports.di_clothing:GetShops()` | Jeden Laden: `{ [id] = { id, kind, label, position, radius, groups } }`. |
| `exports.di_clothing:GetStorage()` | Wo Aussehen gespeichert werden: `'di_charcreator'`, `'illenium'`, `'esx_skin'`, `'own'` oder `'custom'`. |

Client:

| Export | Was er tut |
|--------|------------|
| `exports.di_clothing:OpenShop(shopId)` | Öffnet einen Laden, z. B. aus deinem eigenen Menü. Der Spieler muss trotzdem darin stehen: der Server prüft es. Ohne ID der Laden, in dem der Spieler steht. |
| `exports.di_clothing:CloseShop()` | Schließt den Bildschirm. |
| `exports.di_clothing:IsShopOpen()` | Ob der Bildschirm offen ist. |

## Der Bildschirm

Der Bildschirm ist eine Vue-Seite in `web/`, gebaut nach `html/`. Um ihn zu ändern, führe in `web/` aus:

```bash
pnpm install
pnpm dev     # der Bildschirm im Browser mit Beispieldaten
pnpm build   # schreibt html/
```

Die Browserseite nimmt `?kind=tattoo` für das Tattoostudio, `?lang=de` für Deutsch und `?accent=` für eine andere Farbe. Starte die Resource nach `pnpm build` neu.
