---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge eigenen Code in den Marktplatz ein, nutze ihn aus anderen Scripts und ändere den Bildschirm. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung: Orte, Zugang, Geld, Gebühren, Preise, die Sperrliste. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks: eigene Regeln für die Benutzung und für Angebote, die Todesprüfung, die Haltbarkeit, der Name des Verkäufers, Callbacks für Angebot, Rückzug, Verkauf und Auszahlung, das Log. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel vor dem Öffnen, die Todesprüfung, Benachrichtigungen, der Hinweis. |
| `images/` | Item-Bilder für Inventare ohne eigene. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch sind beim Script dabei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes D.I-Store Script.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales['en']` in `Locales['fr']` und übersetze die Texte. Behalte jedes `%s`.
3. Setz `Config.Locale = 'fr'`.

Ein Text, der in deiner Datei fehlt, kommt aus dem Englischen, mit einem Hinweis in der Konsole.

| Schlüssel | Wo sie erscheinen |
|-----------|-------------------|
| Der erste Block (`msg_slow_down` bis `msg_own`) | Die Ablehnungen: eine kurze Meldung auf dem Bildschirm, oder eine Benachrichtigung, wenn sich der Marktplatz nicht öffnet. |
| `msg_listed`, `msg_cancelled`, `msg_bought` | Die Meldung auf dem Bildschirm nach einer Aktion. |
| `msg_sold`, `msg_payout` | Die Nachrichten außerhalb des Bildschirms: ein Angebot wurde verkauft, Geld aus Verkäufen ist angekommen. |
| `msg_prompt`, `msg_blip` | Der Hinweis (`%s öffnen`) und der Name eines Ortes ohne `label`. |
| `category_<id>` | Die Namen der Kategorien aus `Config.Categories`. |
| `tab_market` bis `nothing_found` | Die Texte des Bildschirms: Tabs, Titel, Spalten, Knöpfe und leere Listen. |

Der Bildschirm bekommt seine Texte aus derselben Datei. Fehlt in der Sprachdatei eines Servers ein Text des Bildschirms, nimmt der Bildschirm seine eigene Kopie aus `web/src/texts.json`. Item-Namen kommen aus deinem Inventar.

## Server-Hooks

`server/open.lua`. `location` ist ein Ort, so wie das Script ihn hält: `{ id, label, coords, jobs, gangs, ace }`, oder `{ id = 'command' }`, wenn der Befehl den Marktplatz geöffnet hat.

`listing` ist ein Angebot, so wie es gespeichert ist:

| Feld | Bedeutung |
|------|-----------|
| `id` | Die Nummer des Angebots. |
| `seller`, `sellerName` | Der Identifier des Verkäufers und der Name, den andere Spieler sehen. |
| `item`, `label` | Das Item und sein Name. |
| `metadata` | Die Metadaten des Items, oder `nil` ohne welche. |
| `durability` | 0 bis 100, oder `nil`. |
| `quantity` | Stück, die noch im Verkauf sind. |
| `price` | Preis pro Stück. |
| `createdAt` | Unix-Sekunden. |

`sale` ist ein Verkauf, so wie er gespeichert ist:

| Feld | Bedeutung |
|------|-----------|
| `ref` | Der eigene Schlüssel des Verkaufs. |
| `listing` | Die Nummer des Angebots, aus dem er kam. |
| `item`, `label`, `quantity` | Was verkauft wurde. |
| `price`, `total` | Preis pro Stück, und was der Käufer gezahlt hat. |
| `fee`, `payout` | Was der Marktplatz behalten hat, und was der Verkäufer bekommt. |
| `seller`, `sellerName`, `buyer`, `buyerName` | Beide Seiten: Identifier und Name. |
| `soldAt` | Unix-Sekunden. |

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUse(src, location)` | Deine eigene Regel, nach den eingebauten Prüfungen (Entfernung, `Config.Access` und die Regeln des Ortes). Er läuft beim Öffnen und bei jeder Anfrage. Gib `false` zurück, um abzulehnen. Ein zweiter Wert kann einen Sprachschlüssel nennen, der mit `msg_` beginnt; ohne ihn sieht der Spieler `msg_no_access`. Standard: `true`. |
| `Open.CanList(src, item, count, price, metadata)` | Deine eigene Regel, bevor ein Item angeboten wird, nach den eingebauten Prüfungen (Sperrliste, Preisgrenzen, Grenze der Angebote). `metadata` ist `{}` für ein Item ohne welche. Gib `false` zurück, um abzulehnen, mit einem optionalen `msg_`-Schlüssel; ohne ihn `msg_blocked`. Standard: `true`. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann kein Handel, und der Bildschirm schließt sich. Standard: Lebenspunkte des Peds, die Todes-Metadaten von Qbox (`isdead`, `inlaststand`) und die State Bags `isDead` / `dead`. Ändere `OpenClient.IsDead` genauso. |
| `Open.Durability(item, metadata)` | Die Haltbarkeit von 0 bis 100, oder `nil` für ein Item ohne (kein Ring und kein Balken auf dem Bildschirm). Standard: `metadata.durability` (di_inventory, ox_inventory) oder `metadata.quality` (qs-inventory). |
| `Open.PlayerName(src)` | Der Name, den andere Spieler als Verkäufer und im Verlauf sehen. Standard: der Name des Charakters, sonst der FiveM-Name. |
| `Open.OnListed(src, listing)` | Ein Angebot wurde erstellt. Die Items und eine Angebotsgebühr sind genommen. |
| `Open.OnCancelled(src, listing)` | Ein Angebot wurde zurückgezogen. Die Items sind zurück. |
| `Open.OnSold(buyerSrc, sale)` | Ein Verkauf ist durch. Der Käufer hat die Items und hat bezahlt; das Geld des Verkäufers ist gespeichert. |
| `Open.OnPayout(src, amount, count)` | Geld aus Verkäufen hat einen Verkäufer erreicht: `amount` ist die Summe, `count` die Zahl der Verkäufe, die es bezahlt. |
| `Open.Log(src, action, data)` | Auf dem Marktplatz ist etwas passiert, für deine Logs oder einen Discord-Webhook. Siehe unten. |

Was `OnListed`, `OnCancelled`, `OnSold` und `OnPayout` zurückgeben, wird ignoriert.

Ein Hook läuft geschützt. Ein Fehler darin wird in der Server-Konsole genannt, und das Script läuft weiter: Eine fehlgeschlagene Prüfung zählt als "nein" (ein Fehler in `Open.IsDead` zählt als tot).

Beispiel: Gestohlene Items können nicht verkauft werden.

```lua
function Open.CanList(src, item, count, price, metadata)
    if metadata.stolen then return false, 'msg_blocked' end
    return true
end
```

Der zweite Wert ist ein Sprachschlüssel, kein Text. Für eine eigene Meldung füge jeder Sprachdatei einen Schlüssel hinzu, der mit `msg_` beginnt (`msg_stolen = 'Gestohlene Ware kauft hier niemand.'`), und gib diesen Schlüssel zurück.

### Das Log

`Open.Log(src, action, data)` bekommt jedes Ereignis auf dem Marktplatz:

| `action` | `data` |
|----------|--------|
| `'list'` | Das Angebot. |
| `'cancel'` | Das Angebot. |
| `'buy'` | Der Verkauf. `src` ist der Käufer. |
| `'payout'` | `{ identifier, amount, count }`. |
| `'lost'` | `{ what, ... }`. Etwas konnte nach einem Fehler nicht zurückgegeben werden, zum Beispiel die Items eines Angebots, dessen Speichern fehlschlug, während das Inventar sie nicht zurücknahm. `data` sagt, was und wie viel: Gib es von Hand. |

Standard: eine Zeile in der Server-Konsole, solange `Config.Debug` an ist, und immer für `'lost'`.

Beispiel: ein Discord-Webhook für jeden Verkauf.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'buy' and action ~= 'lost' then return end
    local text
    if action == 'buy' then
        text = ('%s kaufte %sx %s von %s für %s'):format(data.buyerName, data.quantity, data.label, data.sellerName, data.total)
    else
        text = 'lost: ' .. json.encode(data)
    end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({ content = text }),
        { ['Content-Type'] = 'application/json' })
end
```

## Client-Hooks

`client/open.lua`.

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(locationId)` | Bevor sich der Marktplatz öffnet. Gib `false` zurück, um ihn zu sperren, zum Beispiel in Handschellen: `return not LocalPlayer.state.isCuffed`. Der Server prüft die Entfernung und den Zugang selbst. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt: Dann öffnet sich der Marktplatz nicht, und ein offener Bildschirm schließt sich. Der Server prüft dasselbe in `Open.IsDead`. |
| `OpenClient.OnOpen(locationId)`, `OpenClient.OnClose()` | Der Bildschirm hat sich geöffnet oder geschlossen, zum Beispiel um dein HUD so lange auszublenden. |
| `OpenClient.Notify(message, kind)` | Jede Nachricht außerhalb des Bildschirms: ein Verkauf, eine Auszahlung, eine Ablehnung, wenn sich der Marktplatz nicht öffnet. `kind` ist `'inform'`, `'success'` oder `'error'`. Standard: die Benachrichtigung von di_core. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] Marketplace öffnen` im Tasten-Modus. Standard: die Text-UI von di_core. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |

Ein Client-Hook, der einen Fehler wirft, wird in der Client-Konsole (F8) genannt. Ein Fehler in `CanOpen` oder `IsDead` hält den Marktplatz geschlossen.

## Exports

Server:

```lua
-- Öffnet den Marktplatz für einen Spieler, wie der Hinweis. Der Spieler muss am Ort stehen
-- ('command' geht überall, solange Config.Command an ist). Gibt false zurück, wenn der Spieler
-- ihn gerade nicht benutzen darf.
exports.di_marketplace:OpenMarketplace(source, 'legion')

-- Die Angebote eines Charakters: eine Liste von Angeboten (siehe die Tabelle oben).
local listings = exports.di_marketplace:GetListings(identifier)

-- Der Marktwert eines Items: { item, lowest, highest, days = { { day, low, high }, ... } }.
-- lowest und highest sind die Preise pro Stück, die gerade im Verkauf sind (nil ohne Angebote).
local value = exports.di_marketplace:GetMarketValue('water')

-- Das Geld aus Verkäufen, das auf einen Charakter wartet, der beim Verkauf offline war.
local waiting = exports.di_marketplace:GetPendingPayout(identifier)
```

Client:

```lua
-- Ob der Bildschirm des Marktplatzes offen ist.
exports.di_marketplace:IsOpen()

-- Schließt den Bildschirm des Marktplatzes.
exports.di_marketplace:Close()
```

## Events

Server-Event für andere Scripts. Hör mit `AddEventHandler` zu; Clients können es nicht auslösen.

| Event | Argumente |
|-------|-----------|
| `di_marketplace:server:sold` | `buyerSrc`, `sale` (siehe die Tabelle oben) |

```lua
AddEventHandler('di_marketplace:server:sold', function(buyerSrc, sale)
    print(('%s kaufte %sx %s für %s'):format(sale.buyerName, sale.quantity, sale.item, sale.total))
end)
```

## Wie ein Verkauf bezahlt wird

Der Käufer zahlt zuerst, und die Stücke verlassen das Angebot nur, wenn sie noch da sind, zu dem Preis, den der Käufer gesehen hat. Dann werden der Verkauf und das Geld des Verkäufers zusammen gespeichert, und die Items gehen an den Käufer. Schlägt ein Schritt fehl, werden die Schritte davor rückgängig gemacht: Der Käufer bekommt das Geld zurück, die Stücke kehren ins Angebot zurück.

Das Geld des Verkäufers wird als Auszahlung in `di_marketplace_payouts` gespeichert und sofort gezahlt, wenn der Verkäufer online ist, sonst beim nächsten Einloggen (auch nach einem Neustart der Ressource). Jede Zeile einer Auszahlung wird gelöscht, bevor das Geld gegeben wird, sie wird also genau einmal gezahlt; kann das Geld nicht gegeben werden, wird die Zeile zurückgeschrieben und später gezahlt.

## Die Tabellen

Der Marktplatz legt beim ersten Start drei Tabellen an.

| Tabelle | Eine Zeile pro | Spalten |
|---------|----------------|---------|
| `di_marketplace_listings` | Angebot | `id`, `seller`, `seller_name`, `item`, `label`, `metadata` (JSON), `durability`, `quantity`, `price` (pro Stück), `created_at` |
| `di_marketplace_sales` | Verkauf | `id`, `ref`, `listing_id`, `item`, `label`, `quantity`, `price`, `total`, `fee`, `payout`, `seller`, `seller_name`, `buyer`, `buyer_name`, `sold_at` |
| `di_marketplace_payouts` | Geld, das auf einen Verkäufer wartet | `id`, `identifier`, `amount`, `ref` (der Verkauf), `created_at` |

Zeiten sind Werte von `os.time()`. Ein ausverkauftes oder zurückgezogenes Angebot wird gelöscht. Verkäufe, die älter als `Config.Market.keepDays` sind, werden bei jedem Start gelöscht.

### Gelöschte Charaktere

`seller`, `buyer` und `identifier` enthalten den Identifier des Charakters: die citizenid auf Qbox, den ESX-Identifier, die License auf Standalone.

**Qbox:** Jeder neue Charakter bekommt eine neue citizenid, es wird also nichts geerbt. Um die Angebote und wartenden Auszahlungen eines gelöschten Charakters zu löschen, füge diese Zeilen zu `characterDataTables` in `qbx_core/config/server.lua` hinzu:

```lua
{'di_marketplace_listings', 'seller'},
{'di_marketplace_payouts', 'identifier'},
```

Die Items eines gelöschten Angebots sind mit ihm weg. Die Verkäufe bleiben als Verlauf der anderen Seite.

**ESX:** esx_multicharacter leert beim Löschen eines Charakters die Tabellen mit einer Spalte `identifier`, findet `di_marketplace_payouts` also selbst. Angebote des Charakters bleiben im Verkauf; lösch sie von Hand, wenn sie weg sollen.

## Der Bildschirm

Der Bildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Texte und die Währung kommen aus `config.lua` und `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

Der Build schreibt `html/` neu. `pnpm dev` öffnet den Bildschirm in einem normalen Browser mit Beispieldaten. Oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand, zum Beispiel `?tab=market&select=c4&offer=101&lang=de`. Die Schrift ist Inter (SIL Open Font License) und wird mit dem Bildschirm ausgeliefert.
