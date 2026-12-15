---
order: 4
---

# Anpassung

Ändere die Texte, ergänze eine Sprache, binde deine Dispatch-, Beweis- und Verkaufs-Scripts an, füge eigene Regeln hinzu und ändere die Pflanzenkarte selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf der Pflanzenkarte. |
| `server/open.lua` | Server-Hooks: zusätzliche Regeln für das Pflanzen, für jede Aktion an einer Pflanze und für Verpacken und Verkaufen, die Erntemenge, die Daten auf dem geernteten Item, Beweise, Dispatch, der Verkaufspreis und wie er gezahlt wird, ein Log, die Tot-Prüfung. |
| `client/open.lua` | Client-Hooks: zusätzliche Regeln für den Hinweis und die Pflanzvorschau, der Hinweis, Benachrichtigungen, der Arbeitsbalken und Callbacks, wenn die Karte sich öffnet und schließt. |
| `html/`, `web/` | Die Pflanzenkarte und ihr Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So ergänzt du eine Sprache:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Die Pflanzenkarte bekommt ihre Texte aus derselben Datei. Der Name einer Sorte ist der Text `strain_<Schlüssel>`, zum Beispiel `strain_green_leaf` für eine Sorte mit dem Schlüssel `green_leaf`. Eine Sorte ohne solchen Text zeigt das `label` ihres Config-Eintrags. Die Sprachdateien bringen keine Sortennamen mit, nur ein auskommentiertes Beispiel.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanPlant(src, strain, coords)` | Bevor ein Samen gepflanzt wird, nach jeder eingebauten Prüfung. `strain` ist der Schlüssel in `Config.Strains`, `coords` ist `{ x, y, z }`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.CanUse(src, action, plant)` | Vor jeder Aktion an einer Pflanze, nach jeder eingebauten Prüfung. `action` ist `'open'` (die Karte), `'water'`, `'fertilize'`, `'harvest'`, `'dig'` oder `'destroy'`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetHarvest(src, plant, amount)` | Gibt zurück, wie viele Items eine Ernte gibt. `amount` ist das, was die Spanne der Sorte, die Qualität und der Dünger daraus gemacht haben. |
| `Open.GetHarvestMetadata(src, plant, metadata)` | Gibt die Daten zurück, die auf das geerntete Item geschrieben werden, oder `nil` für ein normales Item. `metadata` ist das, was `Config.Quality.metadata` geschrieben hat (`potency`, `strain` = der Schlüssel der Sorte, `description`), oder `nil`. Es erreicht über di_core jedes Inventar, das Item-Daten speichert. Das Verpacken liest `potency` und `strain`. Nutze keine eigenen Schlüssel des Inventars: `quality` ist bei qs-inventory die Haltbarkeit. |
| `Open.OnDestroyed(src, plant)` | Ein Polizist hat eine Pflanze vernichtet: der Platz für dein Beweis-Script. |
| `Open.Dispatch(src, action, coords, plant)` | Mit der Chance aus `Config.Police.alert`, nach `action` = `'plant'` oder `'harvest'`. Standardmäßig leer: Rufe hier dein Dispatch-Script auf. |
| `Open.CanProcess(src, action, place)` | Vor dem Verpacken (`action` = `'pack'`) und dem Verkaufen (`'sell'`). `place` ist der Eintrag aus der Config, oder `nil` beim Packtisch. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetSellPrice(src, buyer, item, price)` | Gibt zurück, was ein Abnehmer für ein Stück zahlt. `price` ist das, was der Abnehmer gewürfelt hat. |
| `Open.Payout(src, account, amount, reason)` | Zahlt verkaufte Ware aus. Gib `true` zurück, wenn gezahlt wurde. Standard: `AddMoney` von di_core. |
| `Open.Log(src, action, data)` | Nach `'plant'`, `'water'`, `'fertilize'`, `'harvest'`, `'dig'`, `'destroy'`, `'remove'` (Team), `'pack'` und `'sell'`, und für `'owed'`: Items, die nicht von selbst zurückgegeben werden konnten. Für deine Logs oder einen Discord-Webhook. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann wird nicht gegärtnert. Ergänze hier die Prüfung deines Death-Scripts, wenn es eine eigene nutzt. |

Ein Hook, der einen Fehler wirft, wird in der Serverkonsole genannt. Ein Hook, der etwas entscheidet (eine Regel, die Tot-Prüfung, die Auszahlung), lehnt die Aktion dann ab, und was genommen wurde, kommt zurück. Ein Hook, der nur einen Wert ändert oder etwas meldet, wird übersprungen. Keiner von beiden lässt eine Pflanze gesperrt oder einen Spieler hängen.

### Die Pflanzen-Tabelle

Die Hooks, die Exports und die Events bekommen eine Pflanze als Tabelle:

| Feld | Inhalt |
|------|--------|
| `plant.id` | Die Nummer der Pflanze. |
| `plant.owner` | Der Identifier des Spielers, der sie gepflanzt hat (citizenid auf Qbox, der ESX-Identifier). |
| `plant.strain`, `plant.label` | Der Schlüssel in `Config.Strains` und der Name der Sorte. |
| `plant.coords`, `plant.heading`, `plant.bucket` | Wo sie steht: `{ x, y, z }`, ihre Ausrichtung und ihr Routing-Bucket. |
| `plant.status` | `'growing'`, `'dry'`, `'ripe'` oder `'dead'`. `'unknown'` bei einer Pflanze, deren Sorte nicht mehr in der Config steht. |
| `plant.stage`, `plant.stages` | Die Stufe, die sie zeigt, und wie viele ihre Sorte hat. |
| `plant.growth`, `plant.water`, `plant.quality` | Jeweils 0 bis 100. |
| `plant.fertilized` | `true`, solange eine Portion wirkt. |
| `plant.secondsLeft` | Sekunden, bis sie reif ist, wenn sie nie trocken läuft. |
| `plant.harvests` | Wie oft sie geerntet wurde (nachwachsende Sorten). |
| `plant.plantedAt` | Wann sie gepflanzt wurde, als Unix-Zeit. |

### Zusätzliche Regeln

Nur Gang-Mitglieder pflanzen, und niemand erntet in Handschellen:

```lua
function Open.CanPlant(src, strain, coords)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false, 'Hier bauen nur Gangs an.' end
    return true
end

function Open.CanUse(src, action, plant)
    if action == 'harvest' and Player(src).state.isCuffed then
        return false, 'Nicht in Handschellen.'
    end
    return true
end
```

Ein Item mehr pro Ernte für einen Skill:

```lua
function Open.GetHarvest(src, plant, amount)
    if exports.my_skills:GetLevel(src, 'farming') >= 5 then return amount + 1 end
    return amount
end
```

### Dispatch und Beweise

`Config.Police.alert` legt fest, wie oft `Open.Dispatch` läuft. Trage dort den Aufruf deines Dispatch-Scripts ein:

```lua
function Open.Dispatch(src, action, coords, plant)
    exports['my_dispatch']:CustomAlert({
        coords = vec3(coords.x, coords.y, coords.z),
        message = action == 'harvest' and 'Verdächtige Ernte' or 'Verdächtige Gartenarbeit',
        jobs = Config.Police.jobs,
    })
end
```

`Config.Police.evidence` gibt dem Beamten, der eine Pflanze vernichtet, ein Item. Für alles Weitere nutzt du den Hook:

```lua
function Open.OnDestroyed(src, plant)
    exports.my_evidence:Add(src, 'plant', { strain = plant.label, owner = plant.owner, coords = plant.coords })
end
```

### Dein eigenes Verkaufs-Script

Die Ernte und die abgepackten Tüten sind normale Items, jedes Script, das Items ankauft, kann sie also verkaufen. Schalte die eingebauten Abnehmer ab:

```lua
Config.Buyers.enabled = false
```

Um die Abnehmer zu behalten und zu ändern, was sie zahlen oder wie:

```lua
-- 10 % mehr für eine Gang.
function Open.GetSellPrice(src, buyer, item, price)
    if DI.HasGang(src, 'ballas') then return math.floor(price * 1.1) end
    return price
end

-- In markierten Scheinen statt in Geld zahlen.
function Open.Payout(src, account, amount, reason)
    return DI.AddItem(src, 'marked_bills', 1, { worth = amount })
end
```

### Server-Events

Für andere Scripts auf dem Server (lokale Events, nicht von Spielern gesendet):

```lua
AddEventHandler('di_drugplants:server:planted', function(src, plant) end)
AddEventHandler('di_drugplants:server:harvested', function(src, plant, item, amount, quality) end)
-- reason = 'dig', 'destroy', 'admin' oder 'export'. src ist nil bei der Konsole und beim Export.
AddEventHandler('di_drugplants:server:removed', function(plant, reason, src) end)
AddEventHandler('di_drugplants:server:packed', function(src, item, amount) end)
-- lines = { { item, amount, price }, ... }
AddEventHandler('di_drugplants:server:sold', function(src, buyerId, lines, total) end)
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanInteract(plant)` | Bevor eine Pflanze ihren Hinweis zeigt und bevor die Karte angefragt wird. Gib `false` zurück, um das zu blockieren, zum Beispiel in Handschellen. |
| `OpenClient.CanPlace(strain, coords)` | Bevor die Pflanzvorschau an einer Stelle grün wird. Gib `false` und einen kurzen Text zurück, damit sie rot bleibt. Der Hook färbt nur die Vorschau: Die Regel selbst gehört in `Open.CanPlant` auf dem Server. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der `[E]`-Hinweis an einer Pflanze, einem Verpackungsort oder einem Abnehmer, und die Tasten der Pflanzvorschau. Standard: die Text-UI von di_core. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.Notify(message, kind)` | Eine Ablehnung, während die Karte geschlossen ist. Standard: die Benachrichtigung von di_core. |
| `OpenClient.Work(kind, options)` | Eine Arbeit mit Balken. `kind` ist `'plant'`, `'water'`, `'fertilize'`, `'harvest'`, `'dig'`, `'destroy'`, `'pack'` oder `'sell'`, `options` ist das Progress-Format von ox_lib. Gib `true` zurück, wenn der Spieler sie durchgezogen hat. Standard: der Fortschrittsbalken von di_core. |
| `OpenClient.OnOpen(plant)`, `OpenClient.OnClose()` | Die Pflanzenkarte wurde geöffnet oder geschlossen, zum Beispiel, um währenddessen dein HUD auszublenden. |

Auf dem Client ist `plant` gleich `{ id, strain, label, coords, stage, stages, status }`.

Beispiel: ein Minispiel vor jeder Ernte. Der Server misst die Zeit der Arbeit selbst, ein Minispiel darf also länger dauern als der Balken, aber nicht kürzer:

```lua
function OpenClient.Work(kind, options)
    if kind == 'harvest' and not exports.my_minigame:Play() then return false end
    return DI.Progress(options)
end
```

Ein Hook in `client/open.lua`, der einen Fehler wirft, wird in der Client-Konsole (F8) genannt und zählt als keine Antwort, er blockiert die Pflanzen also nie.

## Exports

```lua
-- Server: eine Pflanze, oder nil.
local plant = exports.di_drugplants:GetPlant(12)

-- Server: jede Pflanze, oder die Pflanzen eines Spielers.
-- target = eine Server-ID oder ein Identifier (citizenid auf Qbox, der ESX-Identifier).
local all = exports.di_drugplants:GetPlants()
local mine = exports.di_drugplants:GetPlants(source)

-- Server: die Pflanzen um einen Ort, die nächste zuerst.
local near = exports.di_drugplants:GetPlantsNear(vec3(2220.0, 5577.0, 53.8), 50.0)

-- Server: entfernt eine Pflanze endgültig. True, wenn es sie gab.
exports.di_drugplants:RemovePlant(12)

-- Server: pflanzt ohne Samen und ohne die Pflanzregeln, für deine eigenen Scripts.
-- Gibt die Nummer der Pflanze zurück, oder false und 'invalid' oder 'database'.
local id = exports.di_drugplants:CreatePlant(source, 'green_leaf', vec3(2220.0, 5577.0, 53.8), {
    heading = 90.0,
    bucket = 0,
    water = 100,      -- 0 bis 100
    growth = 0,       -- 0 bis 100
})

-- Server: setzt den Wasserstand einer Pflanze, für Regen oder ein Sprinkler-Script. True, wenn geschrieben.
exports.di_drugplants:SetWater(12, 100)

-- Server: die Sorten, wie das Script sie führt, und die Abnehmer dieses Starts mit ihren Preisen.
local strains = exports.di_drugplants:GetStrains()
local buyers = exports.di_drugplants:GetBuyers()   -- { { id, label, coords, prices = { item = price } }, ... }

-- Server: benutzt ein Item des Scripts für einen Spieler, für ein Inventar mit eigener Benutzen-Aktion.
exports.di_drugplants:UseItem(source, 'seed_green_leaf')

-- Client: die Karte, die Pflanzvorschau und die nächste Pflanze.
exports.di_drugplants:IsCardOpen()
exports.di_drugplants:CloseCard()
exports.di_drugplants:IsPlacing()
exports.di_drugplants:OpenPlant(12)                 -- false, wenn dieses Spiel die Pflanze nicht kennt
local nearest = exports.di_drugplants:GetNearestPlant()   -- oder GetNearestPlant(5.0); nil, wenn es keine gibt
```

`OpenPlant` ist für deine eigene Interaktion gedacht, zum Beispiel ein Radialmenü. Der Server prüft die Entfernung trotzdem. `CreatePlant` setzt die Höhe dorthin, wo du sie angibst: Nimm die Höhe des Bodens, nicht die des Spielers.

Regen, der jede Pflanze gießt, als Beispiel:

```lua
for _, plant in ipairs(exports.di_drugplants:GetPlants()) do
    if plant.status ~= 'dead' and plant.water < 60 then
        exports.di_drugplants:SetWater(plant.id, 60)
    end
end
```

## Die Karte

Die Pflanzenkarte ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Die Farben und die Seite kommen aus der `config.lua`, die Texte aus `locales/`, die meisten Änderungen brauchen also keinen neuen Build. Das Bild des Erntewerkzeugs kommt über di_core aus deinem Inventar (siehe [Items](./items.md#bilder)). Das Wachstum auf der Karte wird in Lua gezählt, mit demselben Code, mit dem der Server entscheidet: Die Seite zeichnet nur, was sie bekommt.

So änderst du die Karte selbst:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet die Karte mit Beispieldaten in einem normalen Browser. Die Adresse steuert sie, zum Beispiel `?state=dry`, `?state=ripe&lang=de`, `?state=dead`, `?police=1`, `?other=1` (nicht die Pflanze des Spielers), `?side=left` oder `?error=1`. Die Schrift ist Barlow (SIL Open Font License) und liegt der Karte bei.
