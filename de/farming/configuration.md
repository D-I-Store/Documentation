---
order: 2
---

# Konfiguration

Die Routen stehen in `routes.lua`: was gesammelt, verarbeitet und verkauft wird, wo und für wie viel. Jede andere Einstellung steht in `config.lua`.

Es sind keine Routen vorgegeben: Jede Route auf deinem Server baust du selbst. `routes.lua` kommt leer (`Routes = {}`), darunter steht eine vollständige Beispiel-Route als Kommentar. Der Code auf dieser Seite zeigt Felder und Orte als Beispiele; keines davon ist als Route dabei.

## Routen

Ein Block pro Route enthält alles: ihre Items, den Shop, der ihr Werkzeug verkauft, die Sammelstellen (sammeln), die Arbeiter (verarbeiten) und die Ankäufer (verkaufen). Jede Liste darf fehlen: Eine Route kann ein einzelner Ankäufer sein.

```lua
Routes = {
    wood = {
        label = 'Lumber yard',
        items = { ... },
        shops = { ... },
        spots = { ... },
        workers = { ... },
        buyers = { ... },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name der Route. Ein Ort ohne eigenes `label` nutzt ihn. Ein Label, das kein Text ist, steht in der Konsole, und der Schlüssel der Route gilt. |
| `groups` | Nur diese Jobs oder Gangs, für alles in der Route. Siehe [Jobs und Gangs](#jobs-und-gangs). |
| `items` | Die Items der Route, die beim Start an dein Inventar gehen. Siehe [Items einer Route](#items-einer-route). |
| `shops` | Shops, die an die Spieler verkaufen, zum Beispiel das Werkzeug der Route. Siehe [Shops](#shops). |
| `spots`, `workers`, `buyers` | Die Orte der Route. |

Für eine neue Route kopierst du das kommentierte Beispiel unten in `routes.lua` (`example`: ihre Items, ein Werkzeughändler, eine Sammelstelle, ein Arbeiter mit einem Rezept und ein Ankäufer, mit jedem Feld) zwischen die Klammern von `Routes = {}` und entfernst die Kommentarzeichen (`--`). Gib ihr einen eigenen Schlüssel und ändere Koordinaten, Namen, Peds, Items und Preise. Kopiere es für jede weitere Route erneut. Starte `di_farming` nach einer Änderung neu.

Solange `Routes` leer ist, sagt die Konsole das beim Start:

```bash
[di_farming] routes.lua has no routes yet. The documentation explains how to build one (farming/configuration.md).
```

Die Koordinaten nimmst du dort, wo du im Spiel stehst: ein `vec3` für jeden Punkt einer Sammelstelle, ein `vec4` mit deiner Blickrichtung für einen Arbeiter, einen Ankäufer oder einen Shop. Nimm deine Position in Stehhöhe; Peds und Props werden auf den Boden gesetzt.

Ein Fehler in einer Route (ein fehlendes Feld, ein falscher Wert) steht beim Start in der Konsole, mit Route und Ort. Der Ort mit dem Fehler wird weggelassen, oder das Feld fällt auf seinen Standard zurück, wo die Zeile das sagt; der Rest läuft weiter.

### IDs

Jeder Ort bekommt eine ID aus dem Schlüssel seiner Route und seinem Platz in der Liste. In einer Route mit dem Schlüssel `wood` ist zum Beispiel die erste Sammelstelle `wood_spot_1`, der zweite Arbeiter `wood_worker_2` und der erste Ankäufer `wood_buyer_1`. Hooks, Exports und Events nennen Orte bei dieser ID. Gib einer Sammelstelle, einem Arbeiter oder einem Ankäufer in `routes.lua` eine eigene `id`, wenn du einen Namen willst, der bleibt, wenn du die Liste umsortierst. Ein Shop heißt `di_farming:<route>:<nummer>`, zum Beispiel `di_farming:wood:1`.

## Items einer Route

```lua
items = {
    log = { label = 'Log', weight = 2000 },
    axe = { label = 'Axe', weight = 1500, description = 'Sharp' },
},
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | (Pflicht) | Der Name, den Spieler sehen. |
| `weight` | `0` | Gramm. Fehlt es: 0, und die Konsole nennt es. |
| `description` | keine | Eine Zeile im Inventar. |
| `stack` | `true` | `false`: Jede Einheit bekommt ihren eigenen Platz. Ein Werkzeug mit Haltbarkeit stapelt nicht, außer du setzt `true`. |
| `close` | `true` | `false`: Das Inventar bleibt offen, wenn das Item benutzt wird. |
| `image` | `<name>.png` | Der Dateiname seines Bildes im Inventar. |
| `durability` | keine | `true`: Das Item trägt eine Haltbarkeit von 0 bis 100, neue starten bei 100. Ein Werkzeug, das eine Sammelstelle abnutzt (`toolWear`), bekommt sie von selbst. |
| `usable` | `false` | `true` markiert das Item im Inventar als benutzbar. di_farming registriert selbst keine Benutzung. |

Beim Start gibt di_farming diese Items über di_core an dein Inventar. Item-Namen sind kleingeschrieben. Ein Item, das dein Inventar schon hat, bleibt genau so, wie es ist. Der Rest hängt vom Inventar ab:

| Inventar | Was passiert |
|----------|--------------|
| di_inventory | Beim Start hinzugefügt, sofort nutzbar. |
| ESX-Standardinventar, ox_inventory auf ESX | In die Tabelle `items` deiner Datenbank geschrieben: nutzbar nach dem nächsten Serverneustart. |
| ox_inventory auf Qbox oder Standalone, qs-inventory | Die Konsole druckt einen Block zum Einfügen in `ox_inventory/data/items.lua` oder `qs-inventory/shared/items.lua`, einmal pro Start. |

Das Script läuft weiter, wenn ein Item fehlt: Nur die Orte, die ein Item ausgeben oder nehmen, das das Inventar noch nicht kennt, können das erst, wenn es da ist. Dasselbe Item in zwei Routen wird aus der ersten Route gelesen (nach Schlüssel, alphabetisch); eine zweite, abweichende Angabe steht einmal in der Konsole. Ein Item, das eine Route nutzt, aber nicht in `items` listet, muss in deinem Inventar existieren: Die Konsole nennt diese kurz nach dem Start. Mehr unter [Items](./items.md).

## Shops

```lua
shops = {
    {
        label = 'Tools',
        ped = 's_m_m_gardener_01',
        coords = vec4(-570.00, 5300.00, 70.20, 90.0),
        scenario = 'WORLD_HUMAN_CLIPBOARD',
        sells = {
            { item = 'axe', price = 150 },
        },
        blip = true,
    },
},
```

| Feld | Standard | Bedeutung |
|------|----------|-----------|
| `label` | das der Route | Der Titel des Shops und seines Blips (ein `label` in `blip` gilt bei einem Shop nicht). |
| `ped` | keiner | Der Verkäufer. Ohne ihn hat der Shop einen Bodenmarker. |
| `scenario` | keins | Ein Szenario, das der Verkäufer spielt. Braucht einen `ped`; ohne ihn steht es in der Konsole und wird weggelassen. |
| `coords` | (Pflicht) | Position und Blickrichtung, als `vec4`. |
| `sells` | (Pflicht) | Was der Shop verkauft: `item`, ein ganzzahliger `price` (0 oder mehr) und optional `currency`: `'money'` (Standard) oder ein Item wie `'black_money'`. Eine Zeile ohne Item-Namen oder mit falschem Preis steht in der Konsole und wird weggelassen. |
| `range` | die von di_shops | Meter, ab denen der Verkäufer genutzt werden kann. |
| `blip`, `groups` | keine | Siehe [Blips](#blips) und [Jobs und Gangs](#jobs-und-gangs). `blip = true` nutzt `Config.Blips.shop`. |

Die Shops werden über [di_shops](../item-shop/README.md) aufgestellt, wenn es läuft: Sie sehen aus und kassieren wie jeder andere Shop deines Servers und verschwinden, wenn di_farming stoppt. Startet di_shops nach di_farming oder neu, werden die Shops dann wieder aufgestellt. Solange di_shops gestoppt ist oder noch startet, warten die Shops ohne Konsolenzeile: Nach 5 Sekunden werden sie noch einmal versucht, und aufgestellt, sobald di_shops startet. Ist di_shops nicht installiert, sagt die Konsole einmal, dass sie nicht aufgestellt sind; alles andere der Route funktioniert. `Open.RegisterShop` in `server/open.lua` ist die Stelle für ein anderes Shop-Script.

## Sammelstellen

```lua
{
    label = 'Ore mine',
    tool = 'pickaxe',
    toolWear = 2,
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
| `toolWear` | `0` | Haltbarkeit (0 bis 100), die das Werkzeug pro Runde verliert, die etwas ergeben hat. Bei 0 ist das Werkzeug kaputt und die Arbeit stoppt. `0` heißt, das Werkzeug nutzt sich nie ab. Ein anderer Wert steht in der Konsole und nutzt nichts ab. Ohne `tool` steht es ebenfalls in der Konsole und wirkt nicht. |
| `style` | `'pick'` | Die Arbeitsweise, ein Name aus `Config.Styles`: `'chop'`, `'mine'` oder `'pick'`. |
| `anim` | die der Arbeitsweise | Eine eigene Animation für diese Sammelstelle: `{ dict = '...', clip = '...', flag = 1 }`. |
| `prop` | der der Arbeitsweise | Ein eigenes Werkzeug in der Hand: ein Modellname, `{ model, bone, pos, rot }` wie in `Config.Styles`, oder `false` für leere Hände. |
| `gives` | (Pflicht) | Was eine Runde ergibt: `item`, `min`, `max` und optional `chance`. Ohne `chance` kommt das Item in jeder Runde; `0.25` heißt in einer von vier Runden. |
| `stock` | `20` | Einheiten, die ein Punkt hergibt, bevor er leer ist. |
| `seconds` | `6` | Wie lange eine Runde dauert. |
| `respawn` | `{ 5, 8 }` | Minuten, bis ein leerer Punkt zurück ist, ausgelost zwischen den beiden Zahlen. |
| `model` | keins | Der Prop, der an jedem Punkt steht, solange er Bestand hat: ein Modellname, eine Liste von Namen (einer pro Punkt, der Reihe nach) oder `false`, wenn der Ort Teil der Karte ist, wie ein Baum. Eine von GTAs eigenen Pflanzen zeigt die Umrandung von di_interact erst, wenn ihr Modell dort eingetragen ist, siehe [Ein Modell ohne Umrandung](../interact/configuration.md#ein-modell-ohne-umrandung). |
| `points` | (Pflicht) | Die Orte, als `vec3`. Eine Sammelstelle ist ein Ort oder ein Gebiet mit mehreren. |
| `range` | `Config.Gather.range` | Meter um einen Punkt, in denen die Arbeit startet und der Spieler bleiben muss. Erhöhe den Wert bei einem großen Prop. |
| `id` | `<route>_spot_<n>` | Eine eigene ID, siehe [IDs](#ids). |
| `blip`, `groups` | keine | Siehe [Blips](#blips) und [Jobs und Gangs](#jobs-und-gangs). |

### So läuft das Sammeln

1. Der Spieler geht zu einem Punkt und drückt die Taste (oder nutzt das Target). Der Server prüft den Ort, den Job, den Bestand und das Werkzeug (dabei und nicht kaputt) und startet dann die erste Runde.
2. Die Animation der Sammelstelle (oder ihrer Arbeitsweise) läuft, das Werkzeug ist in der Hand und der Fortschrittsbalken läuft. Die Zeit der Runde führt der Server selbst.
3. Ist die Zeit um, prüft der Server noch einmal, ob der Spieler noch da ist, und gibt die Runde aus. Eine Runde, die etwas ergeben hat, nutzt das Werkzeug um `toolWear` ab. Die nächste Runde startet von selbst.
4. Die Arbeit endet, wenn der Spieler die Abbruchtaste (`X`) drückt, weggeht, in ein Fahrzeug steigt oder stirbt, wenn die Taschen voll sind, wenn der Punkt leer ist oder wenn das Werkzeug fehlt oder kaputt ist. Die Runde, die gerade lief, zahlt dann nicht aus.

### Abnutzung der Werkzeuge

Die Abnutzung läuft über di_core und funktioniert so mit jedem Inventar, das Item-Metadaten speichert: `metadata.durability` bei di_inventory und ox_inventory, `info.quality` bei qs-inventory. Ein Werkzeug ohne Wert zählt als neu (100). Hat der Spieler mehrere Werkzeuge derselben Art, wird das mit der meisten Haltbarkeit zuerst genutzt. Ein kaputtes Werkzeug bleibt im Inventar; der Spieler braucht ein neues. Das ESX-Standardinventar speichert keine Metadaten: Dort nutzen sich Werkzeuge nie ab und gehen nie kaputt. Mit einem di_core älter als 0.5.0 sagt die Konsole das beim Start; ein Werkzeug, das der Spieler dabeihat, zählt dann als nutzbar und nutzt sich nie ab.

### Bestand

Jeder Punkt hat seinen eigenen Bestand, und jede ausgegebene Einheit kommt daraus. Was nicht in die Taschen passt, geht zurück in den Bestand. Zwei Spieler am selben Punkt teilen ihn sich: Zusammen bekommen sie nie mehr, als er hält.

Ein Punkt ohne Bestand verschwindet für alle, mit Prop, Hinweis und Target, und kommt nach seiner Respawn-Zeit zurück. Während der Arbeit zeigt der eingebaute Fortschrittsbalken von Farming, was der Punkt noch hat (`Noch 14`); das schaltest du mit `Config.Gather.showStock = false` ab. Der Balken von di_interact zeigt nur den Text. Der Bestand liegt im Arbeitsspeicher: Ein Neustart von `di_farming` füllt jeden Punkt auf.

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

Mit di_inventory und ox_inventory listet der Bildschirm auch die Fahrzeuge, die höchstens `Config.Processing.vehicleRange` Meter vom Arbeiter entfernt stehen und die der Spieler nutzen darf. Ein Klick auf eines arbeitet aus seinem Kofferraum: Die Waren verlassen den Kofferraum und die Produkte gehen hinein. Die Kofferräume erreicht das Script über di_core.

- Welche Fahrzeuge der Spieler nutzen darf, entscheidet `Open.CanUseVehicle` (`server/open.lua`): die Schlüssel von qbx_vehiclekeys, wenn es läuft, sonst saß der Spieler zuletzt auf dem Fahrersitz. Trag dort dein eigenes Schlüssel-Script ein.
- Ein Kofferraum, der sich nicht innerhalb von 3 Sekunden öffnet (das Inventar fragt vielleicht erst das Spiel des Fahrzeugbesitzers), fehlt eine Minute lang in der Liste.
- Fährt das Fahrzeug weg, stoppt die Arbeit am Ende der laufenden Runde.
- qs-inventory und das ESX-Standardinventar bieten keinen Weg in Kofferräume: Der Bildschirm zeigt nur die Taschen. `Open.Trunk` in `server/open.lua` enthält die Funktionen, die du änderst, wenn dein Inventar das kann.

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
| `pay` | `'cash'` | Wie er bezahlt. Ein Konto: `'cash'`, `'bank'`, `'black'` oder jedes Konto aus `Config.Accounts` von di_core. Eine Liste von Konten (`{ 'cash', 'bank' }`): Der Spieler wählt. Ein Item: `{ item = 'black_money' }`, ein Item pro Geldeinheit. Siehe [Markiertes Geld](./items.md#markiertes-geld). |
| `prices` | `Config.Prices.interval` | Minuten zwischen zwei Auslosungen seiner Preise, zum Beispiel `30`, mindestens 1. Ein Wert unter 1 wird zu 1; ein Wert, der keine Zahl über 0 ist, nutzt den Standard. Beides steht in der Konsole. |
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
| `interval` | Minuten, nach denen ein Ankäufer neue Preise innerhalb seiner Spannen auslost. Die erste Auslosung passiert beim Start der Ressource. Ein Ankäufer mit `prices` in `routes.lua` lost nach seiner eigenen Zeit aus. |
| `announce` | Eine Benachrichtigung an jeden Spieler, wenn sich Preise ändern. |

Die Preise sind für jeden Spieler gleich. Der Bildschirm zeigt einen Pfeil nach oben oder unten an einer Ware, die mit der letzten Auslosung teurer oder billiger wurde, und die Zeit bis zur nächsten. Ein Bildschirm, der während einer Auslosung offen ist, bekommt die neuen Preise sofort. Ein Verkauf zahlt immer die Preise, die der Bildschirm gezeigt hat: Ein Verkauf mit den Preisen der Auslosung davor wird abgelehnt, und der Spieler sieht zuerst die neuen.

### Das Limit pro Stunde

Ein Ankäufer mit einem `limit` nimmt so viele Einheiten pro Stunde, alle seine Waren zusammengezählt. Die Stunde beginnt mit dem ersten Verkauf. Mit `per = 'player'` hat jeder Charakter sein eigenes Limit (es folgt dem Charakter, nicht der Server-ID); mit `per = 'everyone'` teilen sich alle Spieler eines. Der Bildschirm zeigt, was er noch nimmt. Die Limits liegen im Arbeitsspeicher: Ein Neustart von `di_farming` setzt sie zurück.

## Jobs und Gangs

`groups` an einer Route, einer Sammelstelle, einem Arbeiter, einem Ankäufer oder einem Shop beschränkt den Ort auf Jobs oder Gangs. Fehlt es, oder ist es `false` oder `{}`, darf jeder (an einem Ort: die Gruppen der Route gelten):

```lua
groups = 'lumber'                     -- ein Job oder eine Gang
groups = { 'lumber', 'miner' }        -- einer davon, jeder Rang
groups = { lumber = 0, ballas = 2 }   -- Name = Mindestrang
```

Jobs und Gangs zählen beide (Gangs gibt es nur auf Qbox). Ein Spieler ohne Zugang sieht weder den Blip noch den Prop, den Ped oder den Hinweis, und der Server lehnt die Arbeit ab. Der Zugang folgt einem Jobwechsel sofort.

## Blips

`blip = true` an einem Ort zeigt den Blip seiner Art aus `Config.Blips` (den Blip eines Shops zeichnet di_shops). Ein Ort kann seinen eigenen mitbringen: `blip = { sprite = 1, color = 2, scale = 0.8, label = 'Name' }`. Ohne `blip` hat der Ort keinen, und ein `blip`, der nicht `true`, `false` oder eine Tabelle ist, steht in der Konsole. Eine Sammelstelle bekommt einen Blip, an ihrem ersten Punkt. Der Blip eines Shops zeigt immer das `label` des Shops.

```lua
Config.Blips = {
    enabled = true,
    spot = { sprite = 285, color = 25, scale = 0.6 },
    worker = { sprite = 480, color = 4, scale = 0.7 },
    buyer = { sprite = 478, color = 69, scale = 0.8 },
    shop = { sprite = 52, color = 2, scale = 0.7 },
}
```

`enabled = false` schaltet jeden Farming-Blip ab, auch die der Shops.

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

`Config.ImagePath = 'auto'` fragt di_core nach dem Bild des Inventars für jedes Item: das von di_inventory, ox_inventory oder qs-inventory. Wo das Inventar keines hat, sucht es in `images/` von di_farming. Setze deinen eigenen Pfad mit `%s` für den Item-Namen, zum Beispiel `'nui://my_images/items/%s.webp'`. Dem Script liegen keine Bilder bei: Ein Item ohne Bild zeigt ein Kisten-Symbol.

## Sammeln

```lua
Config.Gather = {
    range = 2.5,
    turnMs = 200,
    showStock = true,
    notifyRounds = true,
    toolHint = true,
    toolProp = true,
    propDistance = 80.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um einen Punkt, in denen die Arbeit startet und der Spieler bleiben muss. Eine Sammelstelle kann ihren eigenen Wert setzen. |
| `turnMs` | Millisekunden, in denen sich der Spieler beim Start der Arbeit zum Punkt dreht, bei kleinem Winkel weniger. Die Animation startet sofort, neben der Drehung. `0`: der Spieler schaut sofort zum Punkt. |
| `showStock` | Der Fortschrittsbalken zeigt, was der Punkt noch hat. |
| `notifyRounds` | Eine Benachrichtigung mit dem, was jede Runde ergeben hat. |
| `toolHint` | An einer Stelle, deren Werkzeug der Spieler nicht dabeihat, nennt eine Zeile auf dem Bildschirm es: "Das brauchst du hier: Axt". Mit `false` erfährt der Spieler es erst, nachdem er die Arbeit gestartet hat. |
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

`chop`, `mine` und `pick` sind fertig dabei. Füge eigene mit beliebigem Namen hinzu und nutze sie als `style` einer Sammelstelle. Eine einzelne Sammelstelle kann auch ihre eigene `anim` und ihren eigenen `prop` in `routes.lua` mitbringen, ohne neue Arbeitsweise. Der Hinweis und der Fortschrittsbalken lesen die Texte `prompt_<style>` und `progress_<style>` aus den Sprachdateien; eine Arbeitsweise ohne sie zeigt die Texte von `gather`.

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
| `trunks` | Waren aus dem Kofferraum eines Fahrzeugs beim Arbeiter (di_inventory, ox_inventory). `false` schaltet das für jeden Arbeiter ab. |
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
| `method` | `'auto'` folgt [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion): standardmäßig die Taste, solange di_interact installiert ist, sonst ox_target, wo eines läuft. `'key'` oder `'target'` erzwingt eines. Ohne Target-Script fällt `'target'` auf die Taste zurück. |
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
- Bevor die Arbeit startet und noch einmal am Ende jeder Runde prüft der Server, dass der Spieler am Ort steht (dessen Reichweite plus `rangeTolerance`), nicht in einem Fahrzeug sitzt und nicht tot ist, zu den Jobs oder Gangs des Ortes gehört, das Werkzeug heil dabeihat und deine eigene Regel besteht (`Open.CanWork`).
- Was eine Runde ergibt, wird auf dem Server ausgelost und im selben Schritt aus dem Bestand des Punktes genommen, sodass zwei Spieler nie dieselben Einheiten bekommen.
- Jedes übergebene Item wird vorher und nachher gezählt. Was nicht ankommt, geht zurück in den Bestand, oder beim Arbeiter kommen die Waren zurück.
- Ein Spieler macht eine Sache zur selben Zeit: eine Arbeit, und kein Bildschirm während der Arbeit.
- Ein Verkauf wird aus den Preisen des Ankäufers berechnet, nie aus dem Bildschirm. Der Server prüft die Waren, das Limit und die Auslosung der Preise, nimmt die Waren und zahlt erst dann. Schlägt die Zahlung fehl, kommen die Waren zurück.
- Was nicht zurückgegeben werden kann, steht immer rot in der Serverkonsole, mit Name, Server-ID und Identifier des Spielers und den Items, damit du es von Hand zurückgeben kannst.
- Ein Bildschirm, den 5 Minuten niemand nutzt, wird vergessen. Der nächste Klick schließt ihn mit der Meldung, ihn noch einmal zu öffnen.
- Eine Anfrage zur selben Zeit. `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde. Fehlerhafte Anfragen über `invalidLimit` innerhalb von `invalidWindow` Sekunden werden so lange ignoriert.
