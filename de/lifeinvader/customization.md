---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, nutze deinen eigenen Namen und dein eigenes Logo, hänge eigenen Code in Lifeinvader ein und ändere den Bildschirm selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Bildschirm. |
| `server/open.lua` | Server-Hooks: zusätzliche Regeln, bevor sich der Bildschirm öffnet und bevor eine Anzeige angenommen wird, die Telefonnummer, Abbuchen und Erstatten, Callbacks pro aufgegebener und entfernter Anzeige, die Prüfung auf tote Spieler. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor sich der Bildschirm öffnet, wie eine neue Anzeige angekündigt wird, die Prüfung auf tote Spieler, der Prompt, Callbacks beim Öffnen und Schließen. |
| `images/` | Dein eigenes Logo. |
| `html/`, `web/` | Der Bildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Bildschirm nimmt seine Texte aus derselben Datei. Um die Zeile unter dem Namen zu ändern, ändere `tagline`:

```lua
tagline = 'Deine Anzeige, gesehen von der ganzen Stadt.',
```

## Dein eigener Name und dein eigenes Logo

Der Name im Kopf des Bildschirms hat einen fetten und einen leichten Teil:

```lua
Config.Look = {
    name = 'City',
    nameSuffix = 'ads',
}
```

Beide Teile zusammen ("Cityads") sind der Titel der Benachrichtigungen, der Name des Blips und der Verwendungszweck auf dem Kontoauszug. Lass `nameSuffix` leer (`''`) für einen Namen in einer Schriftstärke.

Für dein eigenes Logo:

1. Lege ein quadratisches Bild in den Ordner `images`, zum Beispiel `images/my_logo.png`. Am besten eignet sich ein PNG mit transparentem Hintergrund, mindestens 80 x 80 Pixel.
2. Setze `Config.Look.logo = 'images/my_logo.png'`.
3. Starte die Ressource neu.

`Config.Look.logo = false` zeigt kein Logo. Eine Adresse, die mit `https://` oder `http://` beginnt, geht auch. Das Standard-Logo ist ein Megafon in der Akzentfarbe.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanOpen(src, office)` | Bevor sich der Bildschirm öffnet, nach allen eingebauten Prüfungen. `office` ist der Platz des Büros in `Config.Offices`, oder `nil`, wenn der Befehl den Bildschirm abseits eines Büros geöffnet hat. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.CanPost(src, kind, text)` | Bevor eine Anzeige angenommen und bezahlt wird, nach allen eingebauten Prüfungen. `kind` ist `'request'` oder `'offer'`, `text` ist die Anzeige, wie sie gezeigt wird. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetPhoneNumber(src, player)` | Gibt die Telefonnummer zurück, die eine Anzeige dieses Spielers zeigt, oder `nil`. `player` ist der Spieler von di_core. Ändere ihn für dein Handy-Script. |
| `Open.Charge(src, account, amount, reason)` | Bucht den Preis einer Anzeige ab. `account` ist ein Eintrag aus `Config.Payment`. Gib `true` zurück, wenn bezahlt wurde, `false`, um das nächste Konto zu versuchen. |
| `Open.Refund(src, account, amount, reason)` | Gibt den Preis zurück, wenn die Anzeige nach dem Bezahlen nicht gespeichert werden konnte. Gib `true` zurück, wenn erstattet wurde. |
| `Open.OnAd(src, ad)` | Eine Anzeige ist online gegangen, für deine Logs oder einen Discord-Webhook. |
| `Open.OnRemove(ad, by)` | Eine Anzeige wurde aus der Liste genommen, bevor ihre Zeit abgelaufen ist. `by` ist die Server-ID des Autors, der sie entfernt hat, `'left'`, wenn der Autor den Server verlassen hat (`Config.Ads.removeOnLeave`), `'cap'`, wenn eine neuere Anzeige sie hinausgeschoben hat (`Config.Ads.maxActive`), `nil` für ein anderes Script. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann gibt es keinen Bildschirm und keine Anzeige. Ergänze hier die Prüfung deines Death-Scripts, wenn es eine eigene nutzt, und dieselbe in `OpenClient.IsDead`. |

Was ein Fehler in einem Hook bewirkt:

- `Open.CanOpen`, `Open.CanPost`: Die Anfrage wird abgelehnt, bevor Geld fließt.
- `Open.IsDead`: Der Spieler gilt als tot, die Anfrage wird also abgelehnt.
- `Open.GetPhoneNumber`: Die Anzeige zeigt stattdessen den Namen (oder keinen Kontakt bei `mode = 'phone'`).
- `Open.Charge`: Die Anzeige wird abgelehnt und kein weiteres Konto versucht. Das Script kann nicht wissen, ob dein Code das Geld abgebucht hat, bevor er fehlschlug. Es schreibt deshalb eine Zeile, die mit `PAYMENT STATE UNKNOWN` beginnt und den Spieler, das Konto und den Betrag nennt. Prüfe diesen Spieler von Hand.
- `Open.OnAd`, `Open.OnRemove`: Der Fehler wird in die Serverkonsole geschrieben, an der Anzeige ändert sich nichts.

### Die Tabelle der Anzeige

`Open.OnAd`, `Open.OnRemove` und die Server-Exports geben eine Anzeige als Tabelle:

| Feld | Inhalt |
|------|--------|
| `ad.id` | Die Nummer der Anzeige, seit dem Start der Ressource von 1 hochgezählt. |
| `ad.kind` | `'request'` oder `'offer'`: was der Spieler mit dem Schalter oben im Bildschirm gewählt hat, oder was `PostAd` bekommen hat. |
| `ad.text` | Der bereinigte Text. |
| `ad.name` | Der Name, den die Anzeige zeigt, oder `nil` (`Config.Contact.showName`). |
| `ad.contact` | Was die Anzeige als Kontakt zeigt, oder `nil`. |
| `ad.contactKind` | `'phone'` oder `'name'`. |
| `ad.at`, `ad.expires` | `os.time()` des Starts und des Endes. |
| `ad.author` | Der Identifier des Charakters. |
| `ad.authorName`, `ad.authorSrc` | Der Name des Charakters und die Server-ID zu dem Zeitpunkt, als die Anzeige aufgegeben wurde. |
| `ad.price` | Was bezahlt wurde. `0` für eine kostenlose Anzeige. |
| `ad.account` | Das Konto, das bezahlt hat, oder `nil` für eine kostenlose Anzeige. |

Spieler bekommen immer nur `id`, `kind`, `text`, `name`, `contact` und `contactKind`, in der Liste außerdem das Alter, die Restzeit und ob sie die Anzeige entfernen dürfen. Der Identifier und die Server-ID hinter einer Anzeige verlassen den Server nie. Mit `showName = false` bleibt auch der Name dort.

Beispiel: Nur Spieler mit Job dürfen Angebote aufgeben.

```lua
function Open.CanPost(src, kind, text)
    if kind == 'offer' and DI.HasJob(src, 'unemployed') then
        return false, 'Du brauchst einen Job, um ein Angebot aufzugeben.'
    end
    return true
end
```

Beispiel: jede Anzeige in einem Discord-Kanal.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.OnAd(src, ad)
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({
        content = ('**%s** von %s (%s): %s'):format(ad.kind, ad.authorName, ad.author, ad.text),
        -- Ohne diese Zeile würde eine Anzeige mit "@everyone" deinen ganzen Discord anpingen.
        allowed_mentions = { parse = {} },
    }), { ['Content-Type'] = 'application/json' })
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen(office)` | Bevor der Spieler den Bildschirm anfordert. `office` ist der Platz des Büros in `Config.Offices`, oder `nil` abseits eines Büros. Gib `false` zurück, um es zu blockieren. Ein Fehler in einem Client-Hook wird in die Client-Konsole (F8) geschrieben: Ein fehlerhaftes `CanOpen` blockiert, jeder andere wird übersprungen. |
| `OpenClient.Announce(ad)` | Eine neue Anzeige ist online gegangen: wie dieser Spieler davon erfährt. `ad` enthält `id`, `kind`, `text`, `name`, `contact` und `contactKind`. Standard ist eine Benachrichtigung. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Dann öffnet sich der Bildschirm nicht, und ein offener schließt sich. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Prompt am Büro im Tasten-Modus. Standard ist die Text-UI von di_core. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Der Bildschirm wurde geöffnet oder geschlossen, zum Beispiel um dein HUD solange auszublenden. |
| `OpenClient.CanReachByPhone()`, `OpenClient.CallNumber(number)`, `OpenClient.MessageNumber(number)` | Die Anruf- und Nachrichten-Buttons neben einer Telefonnummer in der Liste. Sie erscheinen, wenn `CanReachByPhone` `true` zurückgibt, standardmäßig wenn di_phone läuft. Ein Button schließt den Bildschirm und öffnet den Ziffernblock mit der Nummer oder den Chat mit ihr. Für ein anderes Handy-Script gib `true` zurück und öffne dort dessen Anruf und Chat. |

Beispiel: neue Anzeigen als Chat-Nachricht statt als Benachrichtigung.

```lua
function OpenClient.Announce(ad)
    local title = Lifeinvader.Brand()
    local message = ad.contact and L('ad_with_contact', ad.text, ad.contact) or ad.text
    TriggerEvent('chat:addMessage', { color = { 244, 39, 40 }, args = { title, message } })
end
```

Der Text einer Anzeige ist reiner Text: Der Server hat Zeilenumbrüche und alles entfernt, was eine Benachrichtigung oder ein Chat als Formatierung lesen könnte.

## Exports

```lua
-- Client: wie der Befehl, für ein Radialmenü oder eine Handy-App.
exports.di_lifeinvader:OpenAds()
exports.di_lifeinvader:CloseAds()
exports.di_lifeinvader:IsOpen()

-- Server: eine Anzeige für einen Spieler aufgeben, zum Beispiel aus deiner Handy-App.
local ok, ad = exports.di_lifeinvader:PostAd(source, 'offer', 'Jeden Morgen frischer Fisch am Pier.')

-- Server: die laufenden Anzeigen, die älteste zuerst.
local ads = exports.di_lifeinvader:GetAds()

-- Server: eine Anzeige aus der Liste nehmen. Gibt true zurück, wenn sie lief.
exports.di_lifeinvader:RemoveAd(ad.id)

-- Server: ob ein Spieler den Bildschirm offen hat.
exports.di_lifeinvader:IsOpen(source)
```

`PostAd` wendet jede Regel des Bildschirms an: Der Text wird bereinigt und gefiltert, der Preis ist der des Servers und wird dem Spieler abgebucht, beide Wartezeiten zählen und `Open.CanPost` läuft. Nur das Büro wird übersprungen. Die Art ist `'request'` oder `'offer'`.

Der Export gibt `true` und die Anzeige zurück (siehe [Die Tabelle der Anzeige](#die-tabelle-der-anzeige)). Wird die Anzeige abgelehnt, gibt er `false`, den Grund und die Meldung in der Sprache des Servers zurück:

```lua
local ok, reason, message = exports.di_lifeinvader:PostAd(source, 'offer', text)
if not ok then
    -- reason: 'cooldown', 'board_busy', 'cant_pay', 'text_too_short', 'text_too_long',
    -- 'blocked_word', 'invalid_input', 'cannot_now', 'slow_down', 'internal',
    -- oder der Text, den dein Hook Open.CanPost zurückgegeben hat ('not_available' ohne Text)
    print(message)
end
```

### Ereignis

Sobald sich die laufenden Anzeigen ändern (eine Anzeige wird aufgegeben, entfernt oder läuft ab), löst der Server ein lokales Ereignis ohne Daten aus. Andere Ressourcen auf dem Server können dann `GetAds` neu lesen; di_phone macht das, um neue Anzeigen sofort zu zeigen:

```lua
AddEventHandler('di_lifeinvader:server:changed', function()
    local ads = exports.di_lifeinvader:GetAds()
end)
```

## Der Bildschirm

Der Bildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Name, Logo, Farben und Größe kommen aus der `config.lua` und die Texte aus `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

Um den Bildschirm selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet den Bildschirm mit Beispieldaten in einem normalen Browser. Oben in `web/src/dev.ts` stehen die Adressen für jeden Zustand, zum Beispiel `?view=list&lang=de`. Die Schrift ist Barlow (SIL Open Font License) und liegt dem Bildschirm bei.
