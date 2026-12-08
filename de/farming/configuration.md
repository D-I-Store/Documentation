---
order: 2
---

# Konfiguration

Die Routen stehen in `routes.lua`: was gesammelt, verarbeitet und verkauft wird, wo und für wie viel. Jede andere Einstellung steht in `config.lua`.

## Routen

Eine Route besteht aus Sammelstellen (sammeln), Arbeitern (verarbeiten) und Ankäufern (verkaufen). Jede der drei Listen darf fehlen: Eine Route kann ein einzelner Ankäufer sein.

```lua
Routes = {
    wood = {
        label = 'Lumber yard',
        spots = { ... },
        workers = { ... },
        buyers = { ... },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name der Route. Eine Sammelstelle, ein Arbeiter oder ein Ankäufer ohne eigenes `label` nutzt ihn. |
| `groups` | Nur diese Jobs oder Gangs, für alles in der Route. Siehe [Jobs und Gangs](#jobs-und-gangs). |
| `spots`, `workers`, `buyers` | Die Orte der Route. |

Für eine neue Route kopierst du einen der Blöcke in `routes.lua`, gibst ihm einen neuen Schlüssel und änderst Items und Orte. Starte `di_farming` nach einer Änderung neu.

Die fertigen Routen:

| Route | Sammeln | Verarbeiten | Verkaufen |
|-------|---------|-------------|-----------|
| `wood` | Holz mit einer Axt, 1 bis 2 pro Runde | Kohlenmeiler: aus 2 Holz werden 3 Holzkohle | Exporthändler |
| `stone` | Stein mit einer Spitzhacke, 1 bis 3 pro Runde | - | Exporthändler |
| `ore` | Eisenerz mit einer Spitzhacke, 1 bis 2 pro Runde, und Schwefelerz in einer von vier Runden | Gießerei: aus 5 Eisenerz wird 1 Eisen; aus 3 Eisen und 1 Holzkohle wird 1 Stahl. Schwefelraffinerie: aus 4 Schwefelerz wird 1 Schwefel | Exporthändler |
| `fruit` | Orangen von Hand, 1 bis 3 pro Runde | Saftpresse: aus 4 Orangen wird 1 Orangensaft | Obstgroßhändler |
| `export` | - | - | Exporthändler: Holz, Stein, Holzkohle, Eisen, Schwefel, Stahl |

In `routes.lua` steht außerdem eine Route `fence` als Kommentar: ein Ankäufer ohne Blip, nur für zwei Gangs, der mit einem Item bezahlt und ein Limit pro Stunde hat.

### IDs

Jeder Ort bekommt eine ID aus seiner Route und seinem Platz in der Liste: `wood_spot_1`, `ore_worker_2`, `export_buyer_1`. Hooks, Exports und Events nennen Orte bei dieser ID. Gib einem Ort in `routes.lua` eine eigene `id`, wenn du einen Namen willst, der bleibt, wenn du die Liste umsortierst.

## Sammelstellen

```lua
{
    label = 'Ore mine',
    tool = 'pickaxe',
    style = 'mine',
    gives = {
        { item = 'iron_ore', min = 1, max = 2 },
        { item = 'sulfur_ore', min = 1, max = 1, chance = 0.25 },
    },
    stock = 25,
    seconds = 8,
    respawn = { 6, 10 },
    model = 'prop_rock_4_big2',
    range = 4.0,
    points = {
        vec3(2963.90, 2778.60, 40.90),
        vec3(2925.50, 2771.00, 43.70),
    },
    blip = true,
}
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | das der Route | Steht im Hinweis und am Blip. |
| `tool` | `false` | Das Item, das der Spieler dabeihaben muss. Es wird nicht verbraucht. `false` heißt mit bloßen Händen. |
| `style` | `'pick'` | Die Arbeitsweise, ein Name aus `Config.Styles`: `'chop'`, `'mine'` oder `'pick'`. |
| `gives` | (Pflicht) | Was eine Runde ergibt: `item`, `min`, `max` und optional `chance`. Ohne `chance` kommt das Item in jeder Runde; `0.25` heißt in einer von vier Runden. |
| `stock` | `20` | Einheiten, die ein Punkt hergibt, bevor er leer ist. |
| `seconds` | `6` | Wie lange eine Runde dauert. |
| `respawn` | `{ 5, 8 }` | Minuten, bis ein leerer Punkt zurück ist, ausgelost zwischen den beiden Zahlen. |
| `model` | keins | Der Prop, der an jedem Punkt steht, solange er Bestand hat: ein Modellname, eine Liste von Namen (einer pro Punkt, der Reihe nach) oder `false`, wenn der Ort Teil der Karte ist, wie ein Baum. |
| `points` | (Pflicht) | Die Orte, als `vec3`. Eine Sammelstelle ist ein Ort oder ein Gebiet mit mehreren. |
| `range` | `Config.Gather.range` | Meter um einen Punkt, in denen die Arbeit startet und der Spieler bleiben muss. Erhöhe den Wert bei einem großen Prop. |
| `blip`, `groups` | keine | Siehe [Blips](#blips) und [Jobs und Gangs](#jobs-und-gangs). |

### So läuft das Sammeln

1. Der Spieler geht zu einem Punkt und drückt die Taste (oder nutzt das Target). Der Server prüft den Ort, den Job, den Bestand und das Werkzeug und startet dann die erste Runde.
2. Die Animation der Arbeitsweise läuft, das Werkzeug ist in der Hand und der Fortschrittsbalken läuft. Die Zeit der Runde führt der Server selbst.
3. Ist die Zeit um, prüft der Server noch einmal, ob der Spieler noch da ist, und gibt die Runde aus. Die nächste Runde startet von selbst.
4. Die Arbeit endet, wenn der Spieler die Abbruchtaste (`X`) drückt, weggeht, in ein Fahrzeug steigt oder stirbt, wenn die Taschen voll sind oder wenn der Punkt leer ist. Die Runde, die gerade lief, zahlt dann nicht aus.

### Bestand

Jeder Punkt hat seinen eigenen Bestand, und jede ausgegebene Einheit kommt daraus. Was nicht in die Taschen passt, geht zurück in den Bestand. Zwei Spieler am selben Punkt teilen ihn sich: Zusammen bekommen sie nie mehr, als er hält.

Ein Punkt ohne Bestand verschwindet für alle, mit Prop, Hinweis und Target, und kommt nach seiner Respawn-Zeit zurück. Während der Arbeit zeigt der Fortschrittsbalken, was der Punkt noch hat (`Noch 14`); das schaltest du mit `Config.Gather.showStock = false` ab. Der Bestand liegt im Arbeitsspeicher: Ein Neustart von `di_farming` füllt jeden Punkt auf.

## Arbeiter

```lua
{
    label = 'Foundry',
    ped = 's_m_m_dockwork_01',
    coords = vec4(1109.40, -2008.30, 31.00, 55.0),
    recipes = {
        { needs = { { item = 'iron_ore', amount = 5 } }, gives = { item = 'iron', amount = 1 }, seconds = 12 },
        {
            needs = { { item = 'iron', amount = 3 }, { item = 'charcoal', amount = 1 } },
            gives = { item = 'steel', amount = 1 },
            seconds = 15,
        },
    },
    blip = true,
}
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | das der Route | Der Titel des Bildschirms, der Hinweis und der Blip. |
| `ped` | keiner | Das Modell des Arbeiters. Ohne eines markiert ein Bodenmarker (Taste) oder eine Target-Zone den Ort. |
| `scenario` | keins | Ein Szenario, das der Ped spielt, zum Beispiel `'WORLD_HUMAN_CLIPBOARD'`. |
| `coords` | (Pflicht) | Position und Blickrichtung, als `vec4`. |
| `recipes` | (Pflicht) | Was er herstellt. Jedes Rezept hat `needs` (eine Liste aus `item` und `amount`), `gives` (`item` und `amount`), `seconds` pro Runde (Standard `10`) und optional ein `label`. Ohne `label` zeigt das Rezept den Namen seines Produkts. |
| `trunk` | `true` | `false`: Dieser Arbeiter arbeitet nie aus einem Kofferraum. |
| `range` | `Config.Processing.range` | Meter um den Arbeiter, in denen der Bildschirm öffnet und der Spieler wartet. |
| `blip`, `groups` | keine | Siehe unten. |

### So läuft das Verarbeiten

1. Der Spieler öffnet den Bildschirm des Arbeiters. Er listet die Rezepte, was eine Runde braucht und ergibt, was der Spieler von jeder Ware hat und für wie viele Runden das reicht.
2. Der Spieler wählt ein Rezept und die Runden und drückt **Verarbeitung starten**. Der Bildschirm schließt sich und ein Fortschrittsbalken zeigt die Runde.
3. Am Ende jeder Runde nimmt der Server die Waren und übergibt das Produkt. Eine Runde gilt ganz oder gar nicht: Passt das Produkt nicht, kommen die Waren zurück und die Arbeit stoppt.
4. Der Spieler wartet beim Arbeiter. Wer nicht da ist, wenn eine Runde endet, bekommt nichts dafür und verliert nichts: Die Arbeit stoppt. Die Abbruchtaste (`X`) stoppt sie sofort.

Der Server kürzt die Runden auf das, wofür die Waren wirklich reichen, und auf `Config.Processing.maxRounds`.

### Waren aus dem Kofferraum

Mit ox_inventory listet der Bildschirm auch die Fahrzeuge, die höchstens `Config.Processing.vehicleRange` Meter vom Arbeiter entfernt stehen und die der Spieler nutzen darf. Ein Klick auf eines arbeitet aus seinem Kofferraum: Die Waren verlassen den Kofferraum und die Produkte gehen hinein.

- Welche Fahrzeuge der Spieler nutzen darf, entscheidet `Open.CanUseVehicle` (`server/open.lua`): die Schlüssel von qbx_vehiclekeys oder qb-vehiclekeys (QBCore), wenn eines davon läuft, sonst saß der Spieler zuletzt auf dem Fahrersitz. Trag dort dein eigenes Schlüssel-Script ein.
- Fährt das Fahrzeug weg, stoppt die Arbeit am Ende der laufenden Runde.
- Mit jedem anderen Inventar zeigt der Bildschirm nur die Taschen. `Open.Trunk` in `server/open.lua` enthält die Funktionen, die du änderst, wenn dein Inventar das kann.

## Ankäufer

```lua
{
    label = 'Export trader',
    ped = 's_m_m_dockwork_01',
    coords = vec4(1181.64, -3113.75, 6.03, 89.3),
    buys = {
        { item = 'log', min = 18, max = 26 },
        { item = 'steel', min = 380, max = 460 },
    },
    pay = { 'cash', 'bank' },
    blip = true,
}
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label`, `ped`, `scenario`, `coords` | | Wie bei einem Arbeiter. |
| `description` | eine Standardzeile | Die Zeile unter dem Titel des Bildschirms. |
| `buys` | (Pflicht) | Was er kauft: `item`, `min` und `max`. Der Preis einer Einheit wird zwischen den beiden ausgelost, beide eingeschlossen. `price = 20` setzt einen festen Preis. |
| `pay` | `'cash'` | Wie er bezahlt. Ein Konto: `'cash'`, `'bank'`, `'black'` oder jedes Konto aus `Config.Accounts` von di_core. Eine Liste von Konten (`{ 'cash', 'bank' }`): Der Spieler wählt. Ein Item: `{ item = 'black_money' }`, ein Item pro Geldeinheit. Nicht `markedbills` von QBCore, siehe [Markiertes Geld](./items.md#markiertes-geld). |
| `limit` | keins | Die meisten Einheiten, die er pro Stunde kauft: `200` (pro Spieler) oder `{ amount = 200, per = 'everyone' }` (alle Spieler zusammen). |
| `range` | `Config.Selling.range` | Meter um den Ankäufer, in denen der Bildschirm öffnet. |
| `blip`, `groups` | keine | Siehe unten. |

### Preise

```lua
Config.Prices = {
    interval = 60,
    announce = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `interval` | Minuten, nach denen jeder Ankäufer neue Preise innerhalb seiner Spannen auslost. Die erste Auslosung passiert beim Start der Ressource. |
| `announce` | Eine Benachrichtigung an jeden Spieler, wenn sich die Preise ändern. |

Die Preise sind für jeden Spieler gleich. Der Bildschirm zeigt einen Pfeil nach oben oder unten an einer Ware, die mit der letzten Auslosung teurer oder billiger wurde, und die Zeit bis zur nächsten. Ein Bildschirm, der während einer Auslosung offen ist, bekommt die neuen Preise sofort. Ein Verkauf zahlt immer die Preise, die der Bildschirm gezeigt hat: Ein Verkauf mit den Preisen der Auslosung davor wird abgelehnt, und der Spieler sieht zuerst die neuen.

### Das Limit pro Stunde

Ein Ankäufer mit einem `limit` nimmt so viele Einheiten pro Stunde, alle seine Waren zusammengezählt. Die Stunde beginnt mit dem ersten Verkauf. Mit `per = 'player'` hat jeder Charakter sein eigenes Limit (es folgt dem Charakter, nicht der Server-ID); mit `per = 'everyone'` teilen sich alle Spieler eines. Der Bildschirm zeigt, was er noch nimmt. Die Limits liegen im Arbeitsspeicher: Ein Neustart von `di_farming` setzt sie zurück.

## Jobs und Gangs

`groups` an einer Route, einer Sammelstelle, einem Arbeiter oder einem Ankäufer beschränkt den Ort auf Jobs oder Gangs:

```lua
groups = 'lumber'                     -- ein Job oder eine Gang
groups = { 'lumber', 'miner' }        -- einer davon, jeder Rang
groups = { lumber = 0, ballas = 2 }   -- Name = Mindestrang
```

Jobs und Gangs zählen beide (Gangs gibt es nur auf Qbox und QBCore). Ein Spieler ohne Zugang sieht weder den Blip noch den Prop, den Ped oder den Hinweis, und der Server lehnt die Arbeit ab. Der Zugang folgt einem Jobwechsel sofort.

## Blips

`blip = true` an einem Ort zeigt den Blip seiner Art aus `Config.Blips`. Ein Ort kann seinen eigenen mitbringen: `blip = { sprite = 1, color = 2, scale = 0.8, label = 'Name' }`. Ohne `blip` hat der Ort keinen. Eine Sammelstelle bekommt einen Blip, an ihrem ersten Punkt.

```lua
Config.Blips = {
    enabled = true,
    spot = { sprite = 285, color = 25, scale = 0.6 },
    worker = { sprite = 480, color = 4, scale = 0.7 },
    buyer = { sprite = 478, color = 69, scale = 0.8 },
}
```

`enabled = false` schaltet jeden Farming-Blip ab.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf den Bildschirmen. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jede Runde, jeden Verkauf und jede fehlerhafte Anfrage in die Serverkonsole. |
| `Config.ImagePath` | `'auto'` | Woher die Item-Bilder kommen, siehe [Bilder](#bilder). |

## Die Bildschirme

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe der Schaltflächen, des Fortschrittsbalkens und des Rings auf dem Bildschirm des Arbeiters. |
| `highlight` | Farbe der Preise und der Summe auf dem Bildschirm des Ankäufers. |
| `currency` | Steht bei jedem Preis. |
| `numberLocale` | Zahlenformat: `'en-US'` zeigt `1,250`, `'de-DE'` zeigt `1.250`. Benachrichtigungen schreiben ein Komma für die englischen Formate und einen Punkt für alle anderen. |

### Bilder

`Config.ImagePath = 'auto'` zeigt die Bilder des Inventars: `nui://ox_inventory/web/images/<item>.png`, `nui://qs-inventory/html/images/<item>.png` oder, mit qb-inventory, die Datei aus dem Feld `image` des Items in den Shared Items von qb-core (in `nui://qb-inventory/html/images/`). Ohne eines davon sucht es in `images/` von di_farming. Setze deinen eigenen Pfad mit `%s` für den Item-Namen, zum Beispiel `'nui://my_images/items/%s.webp'`. Dem Script liegen keine Bilder bei: Ein Item ohne Bild zeigt ein Kisten-Symbol.

## Sammeln

```lua
Config.Gather = {
    range = 2.5,
    showStock = true,
    notifyRounds = true,
    toolProp = true,
    propDistance = 80.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um einen Punkt, in denen die Arbeit startet und der Spieler bleiben muss. Eine Sammelstelle kann ihren eigenen Wert setzen. |
| `showStock` | Der Fortschrittsbalken zeigt, was der Punkt noch hat. |
| `notifyRounds` | Eine Benachrichtigung mit dem, was jede Runde ergeben hat. |
| `toolProp` | Das Werkzeug in der Hand während der Arbeit. |
| `propDistance` | Meter, ab denen der Prop eines Punktes im Spiel eines Spielers existiert. |

### Arbeitsweisen

```lua
Config.Styles = {
    chop = {
        anim = { dict = 'melee@hatchet@streamed_core', clip = 'plyr_rear_takedown_b', flag = 1 },
        fallback = { dict = 'amb@world_human_hammering@male@base', clip = 'base' },
        prop = { model = 'prop_w_me_hatchet', bone = 57005, pos = vec3(0.09, 0.03, -0.02), rot = vec3(-78.0, 13.0, 28.0) },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `anim` | Die Animation, die in einer Schleife läuft, solange eine Runde läuft. |
| `fallback` | Die Animation, die genutzt wird, wenn die erste nicht lädt. |
| `prop` | Das Werkzeug in der Hand: `model`, `bone`, `pos` und `rot`. `false` für leere Hände. |

`chop`, `mine` und `pick` sind fertig dabei. Füge eigene mit beliebigem Namen hinzu und nutze sie als `style` einer Sammelstelle. Der Hinweis und der Fortschrittsbalken lesen die Texte `prompt_<style>` und `progress_<style>` aus den Sprachdateien; eine Arbeitsweise ohne sie zeigt die Texte von `gather`.

## Verarbeiten

```lua
Config.Processing = {
    range = 3.0,
    maxRounds = 50,
    trunks = true,
    vehicleRange = 15.0,
    maxVehicles = 6,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um den Arbeiter, in denen der Bildschirm öffnet und der Spieler wartet. |
| `maxRounds` | Die meisten Runden, die ein Start laufen kann. |
| `trunks` | Waren aus dem Kofferraum eines Fahrzeugs beim Arbeiter (nur ox_inventory). `false` schaltet das für jeden Arbeiter ab. |
| `vehicleRange` | Meter vom Arbeiter zum Fahrzeug. |
| `maxVehicles` | Die meisten Fahrzeuge, die der Bildschirm listet. |

## Verkaufen

```lua
Config.Selling = {
    range = 3.0,
    maxQuantity = 5000,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um den Ankäufer, in denen der Bildschirm öffnet. |
| `maxQuantity` | Das meiste von einem Item in einem Verkauf. |

## Interaktion

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    cancelKey = 73,
    cancelLabel = 'X',
    spotIcon = 'fa-solid fa-hammer',
    workerIcon = 'fa-solid fa-industry',
    buyerIcon = 'fa-solid fa-sack-dollar',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'auto'` nutzt ox_target oder qb-target, wo eines läuft, und sonst überall die Taste. `'key'` oder `'target'` erzwingt eines. Ohne Target-Script fällt `'target'` auf die Taste zurück. |
| `key`, `keyLabel` | Control-ID der Taste (`38` ist `E`) und ihr Name im Hinweis. |
| `cancelKey`, `cancelLabel` | Die Taste, die die Arbeit stoppt (`73` ist `X`), und ihr Name unter dem Fortschrittsbalken. |
| `spotIcon`, `workerIcon`, `buyerIcon` | Symbole der Target-Optionen. |

Im Target-Modus sitzt das Target auf dem Prop eines Punktes und auf dem Ped eines Arbeiters oder Ankäufers. Ein Ort ohne Prop oder Ped bekommt eine Target-Zone.

```lua
Config.Marker = {
    enabled = true,
    type = 27, color = { 9, 164, 252, 140 }, size = 0.8, drawDistance = 15.0,
}
```

Der Bodenmarker im Tasten-Modus, an Punkten ohne Prop und bei Arbeitern und Ankäufern ohne Ped.

```lua
Config.Ped = {
    spawnDistance = 60.0,
    snapToGround = true,
}
```

Arbeiter und Ankäufer mit einem `ped`: die Entfernung, ab der der Ped im Spiel eines Spielers existiert, und ob er auf den Boden unter seinen Koordinaten gestellt wird.

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 2.0,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Der Client sagt nur, was der Spieler will: welchen Punkt, welches Rezept und wie viele Runden, welche Waren und wie viele. Den Rest macht der Server:

- Eine Runde ist ein Timer auf dem Server. Der Client kann sie nicht verkürzen, und eine Runde, die nicht abgewartet wurde, wird nie bezahlt.
- Bevor die Arbeit startet und noch einmal am Ende jeder Runde prüft der Server, dass der Spieler am Ort steht (dessen Reichweite plus `rangeTolerance`), nicht in einem Fahrzeug sitzt und nicht tot ist, zu den Jobs oder Gangs des Ortes gehört und deine eigene Regel besteht (`Open.CanWork`).
- Was eine Runde ergibt, wird auf dem Server ausgelost und im selben Schritt aus dem Bestand des Punktes genommen, sodass zwei Spieler nie dieselben Einheiten bekommen.
- Jedes übergebene Item wird vorher und nachher gezählt. Was nicht ankommt, geht zurück in den Bestand, oder beim Arbeiter kommen die Waren zurück.
- Ein Spieler macht eine Sache zur selben Zeit: eine Arbeit, und kein Bildschirm während der Arbeit.
- Ein Verkauf wird aus den Preisen des Ankäufers berechnet, nie aus dem Bildschirm. Der Server prüft die Waren, das Limit und die Auslosung der Preise, nimmt die Waren und zahlt erst dann. Schlägt die Zahlung fehl, kommen die Waren zurück.
- Was nicht zurückgegeben werden kann, steht immer rot in der Serverkonsole, mit Name, Server-ID und Identifier des Spielers und den Items, damit du es von Hand zurückgeben kannst.
- Ein Bildschirm, den 5 Minuten niemand nutzt, wird vergessen. Der nächste Klick schließt ihn mit der Meldung, ihn noch einmal zu öffnen.
- Eine Anfrage zur selben Zeit. `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde. Fehlerhafte Anfragen über `invalidLimit` innerhalb von `invalidWindow` Sekunden werden so lange ignoriert.
