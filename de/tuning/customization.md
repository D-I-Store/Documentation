---
order: 5
---

# Anpassung

Ändere die Texte, ergänze eine Sprache, lege Preise pro Spieler fest, schicke das Geld auf das Konto der Werkstatt, ergänze eigene Regeln und ändere den Bildschirm selbst. Alles hier bleibt bearbeitbar, wenn die Resource mit Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `shops.lua` | Die Werkstätten. |
| `parts.lua` | Die Teile und ihre Preise. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks: eine eigene Regel pro Aktion, der Preis pro Spieler, wie bezahlt wird und wohin das Geld geht, deine eigene Fahrzeugtabelle, ein Log, die Tot-Prüfung. |
| `client/open.lua` | Client-Hooks: eine eigene Regel vor dem Öffnen, der Hinweis, die Benachrichtigungen, der Fortschrittsbalken eines Schritts, die Markierungen, Callbacks für den Bildschirm und die Arbeit. |
| `html/`, `web/` | Der Bildschirm und sein Quelltext. |

## Sprachen

Englisch und Deutsch sind dabei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes D.I-Store-Script.

So ergänzt du eine Sprache:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Bildschirm bekommt seine Texte aus derselben Datei. Die Namen der Zeilen sind die Texte `part_<id>`, die Lacke `color_<index>`, die Felgen-Familien `wheels_<id>`.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUse(src, action, shop, vehicle)` | Vor jeder Aktion, nach allen eingebauten Prüfungen. `action` ist `'open'` (der Bildschirm), `'buy'` oder `'mount'` (ein Schritt des Einbaus von Hand). Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetPrice(src, shop, part, value, price)` | Gibt zurück, was ein Teil diesen Spieler kostet. `price` ist der Preis aus `parts.lua`. Der Bildschirm zeigt den zurückgegebenen Preis, und dieser Preis wird abgebucht. |
| `Open.Charge(src, method, amount, reason)` | Nimmt den Preis eines Warenkorbs von einem Konto. Gib `true` zurück, wenn bezahlt ist. |
| `Open.Refund(src, method, amount, reason)` | Gibt Geld zurück für Teile, die bezahlt und nicht eingebaut wurden, und für einen Kauf, der nicht in der Fahrzeugtabelle gespeichert werden konnte. |
| `Open.Deposit(src, shop, amount)` | Läuft, nachdem ein Warenkorb bezahlt wurde (nicht für einen Kauf, der zurückgebucht wird, weil er nicht gespeichert werden konnte): Schicke das Geld hier auf das Konto des Werkstatt-Jobs. Standard: nirgendwohin. |
| `Open.FindVehicle(plate)` | Mit `Config.Storage = 'custom'`: Gib `{ owner = <identifier> }` für ein Fahrzeug deiner Tabelle zurück, oder `nil`. |
| `Open.SaveVehicle(plate, changes, removed, props)` | Mit `Config.Storage = 'custom'`: Schreibe das Tuning. `changes` ist das Gekaufte in den Namen von ox_lib und ESX (`{ modEngine = 2, color1 = 27 }`), `removed` die Namen, die aus dem gespeicherten Zustand entfernt werden, `props` der ganze Zustand des Fahrzeugs. Gib `true` zurück, wenn gespeichert ist. |
| `Open.Log(src, action, data)` | Für deine Logs oder einen Discord-Webhook. `action` ist `'buy'`, `'mount'`, `'refund'` oder `'owed'`. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. |

Ein Rabatt für Mechaniker:

```lua
function Open.GetPrice(src, shop, part, value, price)
    if DI.HasJob(src, 'mechanic') then return math.floor(price * 0.8) end
    return price
end
```

Nur während ein Mechaniker im Dienst ist:

```lua
function Open.CanUse(src, action, shop, vehicle)
    if action == 'buy' and DI.CountJob('mechanic', true) == 0 then
        return false, 'Kein Mechaniker ist im Dienst.'
    end
    return true
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(shop, vehicle)` | Bevor der Bildschirm öffnet. Gib `false` zurück, um abzulehnen, zum Beispiel in Handschellen. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Ein offener Bildschirm schließt sich dann. |
| `OpenClient.GetProperties(vehicle)` | Der ganze Zustand eines Fahrzeugs in dem Format, das deine Fahrzeugtabelle speichert. Wird nur gebraucht, wo die Tabelle nichts als einen ganzen Zustand annimmt. |
| `OpenClient.OnApplied(vehicle, lines)` | Teile sind endgültig am Fahrzeug. `lines` ist eine Liste aus `{ slot, value }`. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis in einer Werkstatt und an einer Markierung. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Die Meldungen der Werkstatt. |
| `OpenClient.Progress(options, part, vehicle)` | Ein Schritt des Einbaus von Hand. Gib `true` zurück, wenn er zu Ende gelaufen ist. |
| `OpenClient.DrawMark(coords, color)` | Die Markierung an einer Stelle mit offener Arbeit, jeden Frame gezeichnet, solange jemand in der Nähe arbeitet. |
| `OpenClient.OnOpen(shop, vehicle)`, `OpenClient.OnClose()` | Der Bildschirm wurde geöffnet oder geschlossen, zum Beispiel um dein HUD auszublenden. |
| `OpenClient.OnWorkStart(vehicle, lines)`, `OpenClient.OnWorkEnd(vehicle, finished)` | Der Einbau von Hand hat begonnen oder ist zu Ende. |

## Exports

Client:

| Export | Was er tut |
|--------|------------|
| `exports.di_tuning:OpenTuning(shopId)` | Öffnet den Bildschirm einer Werkstatt für das Fahrzeug, das der Spieler fährt, zum Beispiel aus deinem eigenen Menü. Ohne ID die Werkstatt, in der das Fahrzeug steht. Das Fahrzeug muss trotzdem in der Werkstatt stehen. |
| `exports.di_tuning:CloseTuning()` | Schließt den Bildschirm. |
| `exports.di_tuning:IsTuningOpen()` | Ob der Bildschirm offen ist. |
| `exports.di_tuning:HasWork()` | Ob Teile darauf warten, von diesem Spieler eingebaut zu werden. |

Server:

| Export | Was er tut |
|--------|------------|
| `exports.di_tuning:IsTuningOpen(src)` | Ob der Spieler den Bildschirm offen hat. |
| `exports.di_tuning:HasWork(src)` | Ob der Spieler noch Teile einzubauen hat. |
| `exports.di_tuning:GetShops()` | Jede Werkstatt: `{ [id] = { id, label, position, radius, groups } }`. |
| `exports.di_tuning:GetListPrice(partId, value)` | Der Preis aus `parts.lua` für einen Wert eines Teils. |

## Der Bildschirm

Der Bildschirm ist eine Vue-Seite. Ihr Build liegt in `html/`, ihr Quelltext in `web/`:

```bash
cd web
pnpm install
pnpm dev      # der Bildschirm im Browser, mit Beispieldaten
pnpm build    # schreibt html/
```

Im Browser nimmt die Adresse Schalter für die Beispieldaten an: `?tab=wheels`, `?cart=1`, `?lang=de`, `?accent=%23E11D48`.
