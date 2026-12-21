---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, schließe deine Dispatch-, Beweis- und Verkaufs-Scripts an, ergänze eigene Regeln und ändere den Kochbildschirm selbst. Alles hier bleibt editierbar, wenn die Ressource escrowed ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Kochbildschirm. |
| `server/open.lua` | Server-Hooks: zusätzliche Regeln für das Einbauen, Kochen, Helfen, Verpacken und Verkaufen, die Reinheit und die Daten auf dem Item, die Prüfung der Gasmaske, Dispatch, der Brand, der Verkaufspreis und wie er gezahlt wird, ein Log, die Tot-Prüfung. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel für den Hinweis, der Hinweis, Benachrichtigungen, der Fortschrittsbalken, Callbacks beim Öffnen und Schließen des Bildschirms und was Dämpfe, Feuer und ein abgebranntes Labor im Spiel tun. |
| `html/`, `web/` | Der Kochbildschirm und sein Quellcode. |

## Sprachen

Englisch und Deutsch werden mitgeliefert. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` in `Locales.fr` und übersetze die Texte. Behalte jedes `%s`, und behalte `%%`, wo ein Prozentzeichen gemeint ist.
3. Setze `Config.Locale = 'fr'`.

Der Kochbildschirm bekommt seine Texte aus derselben Datei. Namen, die aus der Config kommen, haben einen eigenen Text, der Vorrang vor dem `label` des Config-Eintrags hat:

| Text | Benennt |
|------|---------|
| `recipe_<key>` | Ein Rezept, zum Beispiel `recipe_crystal`. |
| `step_<key>` | Einen Schritt, zum Beispiel `step_heat`. |
| `event_<key>` | Ein Ereignis, zum Beispiel `event_foam`. |
| `grade_<key>` | Eine Güte aus `Config.Purity.grades`, zum Beispiel `grade_high`. Es ist auch das Wort im Label eines Güte-Items (`item_graded`, `Crystal Tray (hoch)`). |

Ein Rezept, ein Schritt oder ein Ereignis, das du selbst hinzufügst, braucht entweder einen solchen Text in jeder Sprachdatei oder ein `label` in der Config.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanInstall(src, plate, model)` | Bevor ein Labor-Set in ein Fahrzeug eingebaut wird, nach jeder eingebauten Prüfung. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.CanCook(src, lab, recipe)` | Bevor ein Kochvorgang startet, nach jeder eingebauten Prüfung und bevor die Items genommen werden. `recipe` ist der Schlüssel in `Config.Recipes`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.CanHelp(src, cook, lab)` | Bevor ein zweiter Spieler als Helfer einsteigt. `cook` ist die Server-ID des Kochs. Gib `false` und eine Meldung zurück, um abzulehnen. Im Auslieferungszustand kann jeder am Labor einsteigen, und der Koch kann ihn wegschicken. |
| `Open.GetPurity(src, cook, purity, outcome)` | Gibt die Reinheit einer Charge zurück, die ausgegeben wird, 0 bis 100. `outcome` ist `'done'` oder `'salvaged'`. |
| `Open.GetMetadata(src, item, purity, metadata)` | Gibt die Daten zurück, die auf dem Blech und den Tüten stehen, in jedem Inventar, das Metadaten speichert. `metadata` ist, was `Config.Purity.metadata` geschrieben hat (`{ purity, description }`), oder `nil`. Behalte `purity` darin: Das Verpacken und die Abnehmer lesen es. |
| `Open.SupportsMetadata()` | Ob die Reinheit überhaupt auf Items stehen kann. Standard: Das Inventar, das di_core nutzt, speichert Metadaten und hält zwei Reinheiten getrennt, auch wenn ein Spieler einen Stapel auf einen anderen zieht (di_inventory und ox_inventory). Das ESX-Standardinventar und qs-inventory antworten false. |
| `Open.HasMask(src)` | Ob ein Spieler vor den Dämpfen geschützt ist. Standard: Er hat das Masken-Item aus `Config.Fumes` dabei. |
| `Open.Dispatch(src, reason, coords, lab)` | Mit der Chance aus `Config.Alert`. `reason` ist `'vent'`, `'smoke'` oder `'fire'`. Standardmäßig leer: Rufe hier dein Dispatch-Script auf. |
| `Open.OnFire(src, lab, coords, outcome, destroyed)` | Das Labor hat gebrannt oder ist explodiert. `outcome` ist `'fire'` oder `'explosion'`, `destroyed` sagt, ob das Set verloren ist. Das Script hat den Kochvorgang schon beendet und den Effekt gestartet. |
| `Open.CanProcess(src, action, place)` | Vor dem Verpacken (`action` = `'pack'`) und dem Verkaufen (`'sell'`). `place` ist der Config-Eintrag des Abnehmers, `nil` beim Verpacken. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetSellPrice(src, buyer, item, purity, grade, price)` | Gibt zurück, was ein Abnehmer für eine Tüte zahlt. `price` ist, was der Abnehmer für diese Reinheit zahlt. |
| `Open.Payout(src, pay, amount, reason)` | Zahlt für verkaufte Tüten. `pay` ist `{ kind = 'account', account }` oder `{ kind = 'item', item }`. Gib genau `true` zurück, wenn gezahlt wurde. |
| `Open.CanTakePay(src, pay, amount)` | Ob der Spieler Platz für eine Zahlung mit einem Item hat. |
| `Open.Log(src, action, data)` | Nach `'install'`, `'remove'`, `'start'`, `'finish'`, `'fail'`, `'collect'`, `'pack'` und `'sell'`, und für `'owed'`: Items, die nicht von selbst zurückgegeben werden konnten. Für deine Logs oder einen Discord-Webhook. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann wird nicht gekocht, und ein laufender Kochvorgang endet. Ergänze hier die Prüfung deines Death-Scripts, falls es eine eigene nutzt. |

Ein Hook, der einen Fehler wirft, wird in der Server-Konsole genannt. Ein Hook, der etwas entscheidet (eine Regel, die Tot-Prüfung, die Auszahlung), lehnt die Aktion dann ab, und was genommen wurde, kommt zurück. Ein Hook, der nur einen Wert ändert oder etwas meldet, wird übersprungen. Keiner von beiden lässt ein Labor gesperrt oder einen Spieler festhängen.

> [!IMPORTANT]
> `Open.Payout` muss genau `true` zurückgeben. Die Tüten sind schon genommen, wenn er läuft, und kommen bei jeder anderen Antwort zurück. Eine eigene Auszahlung, die nichts zurückgibt, würde also zahlen und die Tüten zurückgeben.

### Das Labor und der Kochvorgang

Die Hooks, die Exports und die Events bekommen ein Labor als Tabelle:

| Feld | Inhalt |
|------|--------|
| `lab.key` | `v:<Kennzeichen>` für ein Fahrzeug, `p:<id>` für ein festes Labor. |
| `lab.kind` | `'vehicle'` oder `'place'`. |
| `lab.plate`, `lab.model` | Fahrzeuge: das Kennzeichen und der Modellname aus `Config.Lab.models`. |
| `lab.id` | Feste Labore: die ID aus der Config. |
| `lab.label` | Der Titel seines Bildschirms. |
| `lab.owner` | Der Identifier des Spielers, der das Set eingebaut hat (citizenid auf Qbox, der ESX-Identifier). `nil` bei einem festen Labor. |
| `lab.coords` | `{ x, y, z }`, wo es gerade steht. `nil` bei einem Fahrzeug, das nicht auf der Karte ist. |
| `lab.cooking` | `true`, solange darin gekocht wird. |

Und einen Kochvorgang:

| Feld | Inhalt |
|------|--------|
| `cook.lab` | Das Labor, wie oben. |
| `cook.recipe` | Der Schlüssel in `Config.Recipes`. |
| `cook.cook`, `cook.helper` | Die Server-IDs. `helper` ist `nil`, wenn es keinen gibt. |
| `cook.step`, `cook.steps` | Der Schritt, in dem er steht, und wie viele das Rezept hat. |
| `cook.purity`, `cook.danger` | Je 0 bis 100. |
| `cook.seconds` | Sekunden seit dem Start. |

### Zusätzliche Regeln

Nur Gang-Mitglieder bauen Labore, und ohne Polizei in der Stadt startet kein Kochvorgang:

```lua
function Open.CanInstall(src, plate, model)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false, 'Nur Gangs bauen Labore.' end
    return true
end

function Open.CanCook(src, lab, recipe)
    if DI.CountJob(Config.Police.jobs, true) < 2 then return false, 'Zu wenig Polizei in der Stadt.' end
    return true
end
```

Ein Reinheitsbonus für einen Skill und ein Helfer nur aus derselben Gang:

```lua
function Open.GetPurity(src, cook, purity, outcome)
    if exports.my_skills:GetLevel(src, 'chemistry') >= 5 then return purity + 5 end
    return purity
end

function Open.CanHelp(src, cook, lab)
    local mine, theirs = DI.GetGang(src), DI.GetGang(cook)
    if not mine or not theirs or mine.name ~= theirs.name then return false, 'Nicht deine Crew.' end
    return true
end
```

Das Ergebnis von `Open.GetPurity` wird zwischen 0 und 100 gehalten. Eine Antwort, die keine Zahl ist, ändert nichts.

### Dispatch

`Config.Alert` legt fest, wie oft `Open.Dispatch` läuft. Trage den Aufruf deines Dispatch-Scripts dort ein:

```lua
function Open.Dispatch(src, reason, coords, lab)
    local messages = { vent = 'Chemischer Geruch gemeldet', smoke = 'Qualm aus einem geparkten Camper', fire = 'Fahrzeugbrand' }
    exports['my_dispatch']:CustomAlert({
        coords = vec3(coords.x, coords.y, coords.z),
        message = messages[reason],
        jobs = Config.Police.jobs,
    })
end
```

Für eine Feuerwehr oder ein Beweis-Script nutzt du den Brand-Hook:

```lua
function Open.OnFire(src, lab, coords, outcome, destroyed)
    exports.my_evidence:Add('lab_fire', coords, { plate = lab.plate, owner = lab.owner })
end
```

### Eine Maske, die getragen werden muss

Standardmäßig schützt die Gasmaske, solange sie in den Taschen ist. Um stattdessen dein Kleidungs-Script zu fragen:

```lua
function Open.HasMask(src)
    return exports.my_clothing:IsWearingMask(src) == true
end
```

### Dein eigenes Verkaufs-Script

Die Bleche und die Tüten sind normale Items, jedes Script, das Items ankauft, kann sie also verkaufen. Schalte die eingebauten Abnehmer ab:

```lua
Config.Buyers.enabled = false
```

Im ESX-Standardinventar oder mit `Config.Purity.metadata = false` erkennt dein Script die Reinheit am Item-Namen (`meth_bag_high`). Mit Metadaten liest es `purity` aus den Daten des Items.

Um die Abnehmer zu behalten und zu ändern, was oder wie sie zahlen:

```lua
-- 10 % mehr für eine Gang.
function Open.GetSellPrice(src, buyer, item, purity, grade, price)
    if DI.HasGang(src, 'lost') then return math.floor(price * 1.1) end
    return price
end

-- In eine Gang-Kasse statt in die Taschen.
function Open.Payout(src, pay, amount, reason)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false end
    exports.my_gangs:AddMoney(gang.name, amount)
    return true
end
```

### Server-Events

Für andere Scripts auf dem Server (lokale Events, nicht von Spielern gesendet):

```lua
-- src ist nil, wenn ein Script das Labor für einen Identifier angelegt hat.
AddEventHandler('di_methlab:server:installed', function(src, lab) end)
-- reason = 'player', 'admin', 'fire' oder 'export'. src ist nil bei der Konsole und beim Export.
AddEventHandler('di_methlab:server:removed', function(lab, reason, src) end)

AddEventHandler('di_methlab:server:started', function(src, cook) end)
-- outcome = 'done' oder 'salvaged'. Ab hier wartet das Blech im Labor.
AddEventHandler('di_methlab:server:finished', function(src, cook, purity, outcome) end)
-- reason = 'burned', 'left', 'died', 'drove_off', 'vehicle_gone', 'disconnect', 'idle' oder 'removed'.
-- Eine Charge, die ab der Gefahr aus Config.Danger.abandonAt verlassen wurde, meldet 'burned'.
AddEventHandler('di_methlab:server:failed', function(src, cook, reason) end)

AddEventHandler('di_methlab:server:collected', function(src, lab, item, amount, purity) end)
AddEventHandler('di_methlab:server:packed', function(src, item, amount, purity) end)
-- lines = { { item, amount, price, purity }, ... }
AddEventHandler('di_methlab:server:sold', function(src, buyerId, lines, total) end)
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanInteract(kind, data)` | Bevor ein Labor oder ein Abnehmer seinen Hinweis oder sein Target anbietet. `kind` ist `'lab'` (`data` = `{ vehicle }` oder `{ place }`) oder `'buyer'` (`data` = `{ id, label }`). Gib `false` zurück, um es zu sperren, zum Beispiel in Handschellen. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der `[E]`-Hinweis an einem Labor und an einem Abnehmer. Standard: die Text-UI von di_core. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Eine Meldung des Scripts, während der Bildschirm zu ist. Standard: die Benachrichtigung von di_core. |
| `OpenClient.Work(kind, options)` | Eine Arbeit mit Balken. `kind` ist `'install'`, `'remove'`, `'pack'` oder `'sell'`, `options` hat das Progress-Format von ox_lib. Gib `true` zurück, wenn der Spieler sie durchgezogen hat. Standard: der Fortschrittsbalken von di_core. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Der Kochbildschirm wurde geöffnet oder geschlossen, zum Beispiel um dein HUD so lange auszublenden. |
| `OpenClient.Fumes(damage)` | Der Spieler steht ohne Maske in den Dämpfen. Standard: ein kurzer Schleier, ein Husten und der Schaden. |
| `OpenClient.Fire(damage)` | Der Spieler steht an einem brennenden Labor. Standard: der Schaden. |
| `OpenClient.Burned(outcome, vehicle, coords)` | Das eigene Labor des Spielers hat gebrannt oder ist explodiert. Läuft einmal, nur im Spiel des Kochs. Standard: Ein Brand schadet dem Motor (`Config.Danger.fire.engine`), eine Explosion ist eine echte. |

Beispiel: ein Minispiel, bevor ein Labor eingebaut wird. Der Server misst die Zeit der Arbeit selbst, ein Minispiel darf also länger dauern als der Balken, aber nicht kürzer:

```lua
function OpenClient.Work(kind, options)
    if kind == 'install' and not exports.my_minigame:Play() then return false end
    return DI.Progress(options)
end
```

Beispiel: Der Schaden der Dämpfe läuft über dein Medical-Script statt über die Gesundheitsleiste:

```lua
function OpenClient.Fumes(damage)
    exports.my_medical:AddPoison(damage)
end
```

Ein Hook in `client/open.lua`, der einen Fehler wirft, wird in der Client-Konsole (F8) genannt und zählt als keine Antwort, er blockiert das Labor also nie.

## Exports

```lua
-- Server: jedes Labor, so wie die Hooks es bekommen.
local labs = exports.di_methlab:GetLabs()

-- Server: ob das Fahrzeug mit diesem Kennzeichen ein Labor-Set hat.
local isLab = exports.di_methlab:HasLab('ABC 123')

-- Server: baut ein Set ohne das Item und ohne die Prüfungen in ein Fahrzeug ein.
-- owner = eine Server-ID oder ein Identifier. model ist optional.
-- Gibt true zurück, oder false und 'invalid', 'exists' oder 'database'.
local ok, why = exports.di_methlab:CreateLab('ABC 123', source, 'journey')

-- Server: baut ein Set endgültig aus, ohne das Item zurückzugeben. Ein Kochvorgang darin endet.
-- True, wenn es da war. False und 'tray_waiting', solange ein fertiges Blech darin wartet:
-- Sein Koch muss das Blech erst herausnehmen.
exports.di_methlab:RemoveLab('ABC 123')

-- Server: der Kochvorgang, den ein Spieler führt oder bei dem er hilft, oder nil.
-- Und jeder Kochvorgang, der gerade läuft.
local cook = exports.di_methlab:GetCook(source)
local cooks = exports.di_methlab:GetCooks()

-- Server: beendet den Kochvorgang eines Spielers, zum Beispiel wenn dein Polizei-Script ihn festnimmt.
-- Die Charge wird wie verlassen behandelt (Config.Cook.onLeave und Config.Danger.abandonAt). True, wenn ein Kochvorgang endete.
exports.di_methlab:StopCook(source)

-- Server: die Rezepte, wie das Script sie führt, und die Abnehmer dieses Starts mit ihren Preisen.
local recipes = exports.di_methlab:GetRecipes()
local buyers = exports.di_methlab:GetBuyers()   -- { { id, label, coords, prices = { item = { low, mid, high, pure } } }, ... }

-- Server: benutzt ein Item des Scripts für einen Spieler, für ein Inventar mit eigener Benutzen-Aktion.
-- data ist optional: was das Inventar über das benutzte Item weiß ({ slot, metadata }).
exports.di_methlab:UseItem(source, 'lab_kit')

-- Client: der Bildschirm.
exports.di_methlab:IsScreenOpen()
exports.di_methlab:IsCooking()                -- der Bildschirm zeigt einen laufenden Kochvorgang, als Koch oder Helfer
exports.di_methlab:CloseScreen()              -- wie Esc
exports.di_methlab:OpenLab(vehicle)           -- false, wenn die Entity kein vernetztes Fahrzeug ist
```

`OpenLab` ist für deine eigene Interaktion gedacht, zum Beispiel ein Radialmenü. Der Server prüft trotzdem, dass das Fahrzeug ein Set hat und der Spieler an seinem Heck steht.

Ein Polizei-Script, das ein Labor beschlagnahmt, als Beispiel:

```lua
RegisterNetEvent('my_police:seizeLab', function(plate)
    local src = source
    if not DI.HasJob(src, Config.Police.jobs) then return end
    if exports.di_methlab:RemoveLab(plate) then
        DI.AddItem(src, 'evidence_lab_kit', 1, { plate = plate })
    end
end)
```

## Der Bildschirm

Der Kochbildschirm ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Farben, die Seite und die Tasten kommen aus der `config.lua`, die Texte aus `locales/`, die meisten Änderungen brauchen also keinen neuen Build. Die Seite zeichnet nur, was der Server sendet: die Anzeigen, den Schritt, die Reinheit und die Gefahr, etwa einmal pro Sekunde und nach jedem Tastendruck. Sie zählt selbst nichts.

So änderst du den Bildschirm selbst:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet den Bildschirm in einem normalen Browser mit Beispieldaten. Die Adresse steuert ihn:

| Adresse | Was sie zeigt |
|---------|---------------|
| `?state=ready` | Den Anfang: Rezept, Zutaten, **Kochen starten**. |
| `?state=missing` | Eine Zutat fehlt. |
| `?state=cooldown` | Das Labor muss auslüften. |
| `?state=running` | Einen Kochvorgang mit beiden Anzeigen im grünen Bereich. |
| `?state=out` | Eine Anzeige außerhalb ihres Bereichs, die Gefahr steigt. |
| `?state=event` | Ein Ereignis mit seinem Countdown. |
| `?state=waiting` | Einen Schritt, der auf seine Zutat wartet. |
| `?state=helper` | Den Bildschirm des Helfers. |
| `?state=helped` | Den Bildschirm des Kochs mit einem Helfer, samt der Schaltfläche, die den Helfer wegschickt. |
| `?state=done`, `?state=salvaged` | Eine fertige Charge mit ihrer Reinheit. |
| `?state=failed`, `?state=lost` | Ein abgebranntes Labor und eine verlorene Charge. |

Hänge `&lang=de` für Deutsch an, `&side=left` für die andere Seite, `&error=1` für eine Ablehnung. Die Schrift ist Barlow (SIL Open Font License), mit dem Bildschirm gebündelt.

## Was ein manipuliertes Spiel trotzdem kann

Der Server führt den ganzen Kochvorgang. Die Anzeigen, die Ereignisse, die Reinheit, die Gefahr, jedes Item, jeder Preis und jede Zeit werden auf dem Server gezählt, und ein Spiel sendet nur, welche Taste gedrückt wurde, welches Labor es öffnen will und welches Rezept starten soll. Keine Zahl, die ein Spiel sendet, wird je verwendet. Anfragen sind pro Spieler begrenzt, fehlerhafte werden gezählt, und jede Aktion prüft die Entfernung, die Items und den Zustand des Labors neu.

Manches bleibt dem Spiel überlassen, weil nur ein Spiel es tun kann, und ein Spieler mit einem manipulierten Spiel könnte es ändern:

| Was | Warum der Server es nicht verhindern kann | Was es begrenzt |
|-----|-------------------------------------------|-----------------|
| Mit einem Script im richtigen Moment die richtige Taste drücken | Der Bildschirm muss die Anzeigen und das Ereignis zeigen, ein Script kann sie also auch lesen. Ein Script, das kocht, ist für den Server dasselbe wie ein sehr aufmerksamer Spieler. | Es braucht trotzdem die volle Zeit des Rezepts, ein Kochvorgang pro Spieler, die Cooldowns und die Grenze. Der Zeitpunkt des nächsten Ereignisses wird nie gesendet. |
| Die Animation eines Balkens überspringen | Die Animation läuft im Spiel. | Der Server misst die Zeit selbst: Eine Antwort, die zu früh kommt, wird abgelehnt. |
| Den Schaden von Dämpfen und Feuer übergehen, keinen Qualm zeigen | Gesundheit und Partikel gehören dem Spiel. | Der Server entscheidet, wen es trifft, und sagt es dem Spiel. Setze ein Anticheat gegen God Mode ein. |
| Die Explosion oder den Motorschaden des eigenen Labors nicht erzeugen | Explosionen und Fahrzeugschaden werden von einem Spiel erzeugt. | Der Kochvorgang, die Charge und das Set sind auf dem Server in jedem Fall weg. |
| Woanders stehen, als der Server glaubt | Der Server liest Positionen aus OneSync, das sie von den Spielen bekommt. | Ein Anticheat gegen Teleportieren. Jede Aktion wird gegen diese Position geprüft. |
| Als Fahrer des Fahrzeugs behaupten, ein laufender Motor sei aus | Motorzustand und Geschwindigkeit kommen von dem Spiel, das das Fahrzeug steuert. | Der Koch muss zu Fuß sein, und das Fahrzeug darf sich nicht von seinem Platz bewegen. |
| Erfahren, ob ein Fahrzeug in der Nähe ein Labor hat, ohne hinzugehen | Der Hinweis braucht diese Antwort. | Nur für Fahrzeuge innerhalb von 30 Metern, höchstens ein paar Mal pro Sekunde. Ein Labor, das eingebaut oder ausgebaut wird, erfahren nur die Spiele innerhalb derselben 30 Meter. Eine Liste der Labore gibt es für ein Spiel nicht. |
| Sehen, wo jeder Abnehmer dieses Starts steht, auch ohne Blip | Die Spiele stellen die Peds der Abnehmer auf. | Die Preise werden nie gesendet. Zum Verkaufen muss der Spieler trotzdem beim Abnehmer stehen. |
| Qualm aus größerer Entfernung sehen | Jedes Spiel innerhalb von `Config.Smoke.range` erfährt, wo ein Labor qualmt. | Außerhalb dieser Reichweite wird nichts mitgeteilt. |
