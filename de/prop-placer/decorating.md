---
order: 3
---

# Einrichten

Im Spielermodus richten Spieler Zonen ein: eine Wohnung, einen Laden, einen Club, einen Garten. Sie wählen Props aus den Kategorien (oder suchen jedes Prop des Spiels, wo du es erlaubst), bezahlen sie, verschieben sie und entfernen sie wieder. Diese Seite erklärt die Zonen, was ein Spieler sieht und zahlt, und wie ein Housing-Script die Zonen über Exports steuert.

## Zonen

Eine Zone ist ein Ort mit einem Ursprung (Position und Blickrichtung) und einer Form um diesen Ursprung. Ihre Props werden relativ zum Ursprung gespeichert: Wenn der Ursprung wandert, wandert jedes Prop der Zone mit.

| Feld | Bedeutung |
|------|-----------|
| `key` | Der Name der Zone: Buchstaben, Ziffern, `_` und `-`, höchstens 48 Zeichen. Eine Zone ohne Schlüssel bekommt einen erzeugten. |
| `label` | Der Name, den Spieler sehen, höchstens 64 Zeichen. |
| `origin` | `{ x, y, z, h }`: Position und Blickrichtung. |
| `shape` | Ein Quader, eine Kugel oder ein Vieleck um den Ursprung, siehe unten. |
| `bucket` | Der Routing-Bucket. Standard `0`. Die Zone und ihre Props gibt es nur in diesem Bucket. |
| `build` | Wer einrichten darf, ein [Filter](./configuration.md#filter). |
| `doors` | Wer die Türen in der Zone benutzen darf, ein Filter. |
| `owner` | Ein Identifier, gesetzt von einem Housing-Script. Der Besitzer kommt immer durch beide Filter und verwaltet jedes Prop der Zone. |
| `limits` | `props`: Props in der Zone (0–5000, Standard 50). `perCategory`: eine Grenze pro Kategorie, zum Beispiel `{ lights = 20 }`. `0` heißt keine Grenze, für `props` und für jede Kategorie. Ein gesuchtes oder eingetipptes Prop zählt nur zu `props`. |
| `categories` | Die IDs der Kategorien, die hier erlaubt sind. Weggelassen: jede Kategorie, die der Spieler sehen darf. Bei einer Änderung (`UpdateZone`, das Team-Menü) führt `false` zurück zu jeder Kategorie. |
| `search` | Ob Spieler hier jedes Prop des Spiels suchen und Namen eintippen dürfen. Weggelassen: ja ohne Liste in `categories`, nein mit einer. `true` oder `false` legt es fest. Der Spieler braucht trotzdem `Config.Props.search` (oder `Config.Props.custom` für Namen), siehe [Props](./configuration.md#props). |
| `prices` | Ein Faktor auf die Preise (0–100, Standard `1.0`) oder `'free'`. |
| `refund` | Der Anteil des Preises, den ein Spieler zurückbekommt, wenn ein Prop entfernt wird (0–1). Weggelassen: `Config.Player.refund`. |
| `persistent` | Nur für Zonen aus Exports. Standard `true`. `false` hält die Zone aus der Datenbank, für ein Script, das sie bei jedem Start neu anlegt. |

Formen:

```lua
shape = { type = 'box', size = { x = 10.0, y = 8.0, z = 4.0 } }   -- mittig um den Ursprung, 0,5 bis 500 m pro Seite
shape = { type = 'sphere', radius = 6.0 }                           -- 0,5 bis 500 m
shape = { type = 'poly', points = { { x = -4, y = -4 }, { x = 4, y = -4 }, { x = 0, y = 5 } }, minZ = -1.0, maxZ = 3.0 }
```

Ein Vieleck hat 3–64 Ecken relativ zum Ursprung (innerhalb von 500 m) und eine Höhe von `minZ` bis `maxZ` relativ zum Ursprung.

> [!NOTE]
> Eine Zone ohne `limits`-Tabelle bekommt 50 Props. Setz `limits.props = 0` für eine Zone ohne Grenze. `Config.Limits.props` gilt trotzdem für alle Props zusammen.

### Woher Zonen kommen

| Quelle | Angelegt über | Geändert über |
|--------|---------------|---------------|
| `config` | `Config.Zones` in der `config.lua`, siehe [Zonen](./configuration.md#zonen). | Nur die `config.lua`. Das Team-Menü kann diese Zonen weder ändern noch entfernen. Der Export `RemoveZone` entfernt sie endgültig. |
| `game` | Das Team-Menü, **Zonen** (Recht `zones`). | Das Team-Menü und die Exports. |
| `script` | Den Export `CreateZone`. | Die Exports und das Team-Menü. |

Jede Zone wird in der Datenbank gespeichert, außer einer Script-Zone mit `persistent = false`.

### Zonen im Team-Menü

**Zonen > Neue Zone**: ein Name, dann die Form: ein Quader (Standard 10 x 10 x 5 m), eine Kugel (Radius 10 m) oder ein Vieleck. Beim Vieleck klickst du die Ecken, `Enter` beendet, `Rücktaste` bricht ab. Seine Höhe ist 1–100 m (Standard 4). **Hier erstellen** legt die Zone an deinem Ped an. Ein Quader steht auf dem Boden unter dem Ped.

Eine neue Zone startet mit: wer einrichten darf `{ admin = true }`, wer ihre Türen benutzen darf `{ admin = true }`, 50 Props, Preise `x1`, die Erstattung aus `Config.Player.refund`, Bucket `0`.

**Zonen zeigen** zeichnet die Zonen um dich herum. **Alle Zonen** zeigt jede Zone, die nächste zuerst. Jede Zone hat:

| Zeile | Was sie macht |
|-------|---------------|
| **Name** | Das Label. |
| **Hierher verschieben** | Der Ursprung wandert zu deinem Ped. Die Props wandern mit. |
| Zeilen der Form | Größe (je eine Zeile für x, y und z), Radius oder Höhe der Form. |
| **Routing-Bucket** | Der Bucket der Zone. |
| **Wer einrichten darf** | Der Filter `build`. |
| **Wer ihre Türen benutzen darf** | Der Filter `doors`. |
| **Höchstens Props** | 0–5000 in Schritten von 5. `0` steht als **Aus** da und heißt keine Grenze. |
| **Kategorien** | Alle Kategorien oder eine Auswahl. |
| **Suche** | Ob Spieler hier jedes Prop des Spiels suchen dürfen. Ohne Auswahl von Kategorien standardmäßig an, mit einer aus. Spieler brauchen trotzdem `Config.Props.search`. |
| **Preise** | Gratis, x0.5, x1, x1.5, x2, x3. |
| **Erstattung beim Entfernen** | 0, 25, 50, 75 oder 100 %. |
| **Speichern** | Speichert die Änderungen. |
| **Entfernen, Props behalten** | Die Zone verschwindet. Ihre Props werden ein Team-Projekt namens `<Label> (zone)` (`<Label> (zone 2)` und so weiter, wenn der Name vergeben ist) mit Weltpositionen, im Bucket der Zone. Ihre Türen behalten den Filter `doors` der Zone als Zugriff, oder `{ admin = true }`, wenn dieser Filter leer war. |
| **Mit allen Props entfernen** | Die Zone verschwindet mit ihren Props. `Config.Player.zoneRemoved` entscheidet über Erstattungen. |

Das Filter-Menü nimmt Jobs und Gangs als Text wie `police:2, ambulance` (ein Job ohne Rang heißt Rang 0), Items und Identifier als Listen mit Komma, ein Ace und die Schalter **Admins** und **Alle**. Drück **Fertig**.

## Was ein Spieler sieht

1. Der Spieler geht in eine Zone und gibt `/decorate` ein (oder drückt die Taste, die darauf liegt). Der Server nimmt die Zonen im Routing-Bucket des Spielers, in denen der Ped steht, und öffnet die erste (nach Schlüssel), die der Spieler einrichten darf. Außerhalb jeder Zone: `Du bist an keinem Ort, den du einrichten kannst.` In einer Zone, die der Spieler nicht einrichten darf: `Das darfst du hier nicht.`
2. Die Info-Leiste zeigt die Zone und wie viele Props sie von ihrer Grenze hat.
3. **Platzieren** zeigt die Kategorien, die die Zone erlaubt, mit dem Preis jedes Props: `$ 1,250`, `1x <Item>` oder `Gratis`. Erlaubt die Zone die Suche und kommt der Spieler durch `Config.Props.search`, kann er auch jedes Prop des Spiels suchen, zu `Config.Props.searchPrice`. Ein Name, der nicht in der Liste des Spiels steht, geht nur mit `Config.Props.custom`.
4. Der Spieler setzt das Prop wie das Team (siehe [Platzieren](./mapping.md#platzieren)). Der Geist ist rot, wenn das Prop aus der Zone ragen würde oder mehr als `Config.Player.reach` Meter (10) vom Ped entfernt ist.
5. Der Server prüft noch einmal: woher das Prop kommt (eine Kategorie, die Suche oder ein Name), die Form der Zone, die Reichweite, die Grenzen, dann `Open.CanPlace`. Dann nimmt er den Preis und speichert das Prop.

Spieler können Props auswählen, verschieben, drehen, kopieren und löschen. Sie verschieben und entfernen ihre eigenen Props. Der Besitzer der Zone verwaltet jedes Prop der Zone. Spieler haben keine Gruppen, kein Projekt und keine ausgeblendeten Map-Objekte.

Spieler können Props nur verschieben und drehen. Kollision, Fixiert, Unsichtbar, Sichtweite, Licht, Räume und Gruppen sind Einstellungen des Teams. Von einem Spieler lehnt der Server sie ab mit `Diese Einstellung kann nur das Team ändern.` Ein Prop eines Spielers hat immer Kollision, ist fixiert und hat die Standard-Sichtweite. Ein Licht kommt nur aus seinem Eintrag in der Kategorie.

Mit `Config.Player.freecam = true` dürfen Spieler die Freecam in ihrer Zone nutzen. Die Kamera darf die Zone um `Config.Freecam.playerMargin` Meter (5) verlassen.

Der Editor schließt sich, wenn der Spieler stirbt, durch `SetZoneBucket` nicht mehr im Bucket der Zone ist, nicht mehr einrichten darf (ein Jobwechsel, ein neuer Besitzer) oder wenn die Zone entfernt wird (`Dieser Ort wurde entfernt.`).

### Türen in einer Zone

Ein Spieler kann ein eigenes Prop zur abschließbaren Tür machen, wenn sein Eintrag in der Kategorie `door = true` hat. Ein gesuchtes oder eingetipptes Prop wird nie zur Tür eines Spielers. Das Prop auswählen, **Tür** öffnen, **Zur abschließbaren Tür machen** drücken. Der Spieler stellt Name, Zustand, automatisches Abschließen, Abstand zum Benutzen und das Paar ein. Die Zeile **Wer die Tür benutzen darf** zeigt `Legt der Ort fest`: Die Türen einer Zone benutzen darf der Besitzer der Zone plus wer durch den Filter `doors` der Zone kommt, nie ein Filter der Tür. Ein neuer Besitzer oder ein geänderter Filter `doors` gilt sofort, für eingebaute Türen und für Türen in ox_doorlock.

## Preise und Bezahlung

Der Preis eines Props in einer Zone:

1. Eine Zone mit `prices = 'free'`: alles ist gratis.
2. Ein Eintrag einer Kategorie mit `item`: eines dieser Items.
3. Sonst `floor(price x zone.prices)` Dollar. `price` ist der eigene Preis des Eintrags, sonst der seiner Kategorie, sonst `Config.Props.searchPrice`. Ein gesuchtes oder eingetipptes Prop, das in keiner Kategorie steht, kostet ebenfalls `Config.Props.searchPrice`. Ein Ergebnis von 0 oder weniger ist gratis.

Das Team zahlt nie. Spieler zahlen von `Config.Player.account` (`bank`) über den Hook `Open.TakePayment`. Eine Reihe, ein Raster oder Einfügen wird als Ganzes bezahlt, bevor etwas gespeichert wird. Scheitert eine Zahlung, kommt das bereits Genommene zurück und nichts wird gesetzt. Der Spieler sieht `Du hast nicht genug Geld.`, `Dir fehlt der Gegenstand dafür.` oder `Die Zahlung hat nicht geklappt.`

Jedes Prop merkt sich, was dafür bezahlt wurde.

## Erstattungen

Wenn ein Prop einer Zone entfernt wird, bekommt sein Besitzer einen Teil zurück:

- Ein Item kommt ganz zurück.
- Geld: `floor(paid x refund)`, wobei `refund` der Anteil der Zone oder `Config.Player.refund` (0,5) ist. Es geht auf das Konto zurück, von dem es bezahlt wurde. Ein Anteil von 0 gibt nichts zurück.

Die Erstattung geht an den Besitzer des Props, auch wenn der Besitzer der Zone es entfernt hat. Er sieht `Du hast $ 300 zurückbekommen.` oder `Du hast dein <Item> zurückbekommen.`

### Besitzer, die offline sind

Eine Erstattung für einen Spieler, der nicht online ist oder keinen Platz für das Item hat, wird in `di_propplacer_payouts` gespeichert. Sie wird beim nächsten Login des Spielers ausgezahlt, mit `Du hast $ 300 für die Einrichtung eines entfernten Orts zurückbekommen.` Scheitert eine Auszahlung beim Login, wartet sie auf den nächsten. Lässt sich eine Erstattung nicht speichern, geht eine `lost`-Zeile an `Open.Log`, die immer in der Konsole erscheint.

### Ein neuer Besitzer

Wenn `SetZoneOwner` einer Zone mit Besitzer einen neuen Besitzer gibt, entscheidet `Config.Player.ownerChange`:

| Wert | Was passiert |
|------|--------------|
| `'transfer'` (Standard) | Die Props bleiben und gehören dem neuen Besitzer. |
| `'refund'` | Die Props werden entfernt. Jeder Besitzer bekommt den Erstattungsanteil. |
| `'delete'` | Die Props werden entfernt. Keine Erstattung. |

Eine Zone ohne Besitzer, die einen bekommt, behält ihre Props, wie sie sind. Wird der Besitzer `nil` (das Haus gehört wieder niemandem), werden die Props des alten Besitzers immer mit dem Erstattungsanteil entfernt, egal was `ownerChange` sagt.

### Eine entfernte Zone

`RemoveZone(key, false)` und **Mit allen Props entfernen** folgen `Config.Player.zoneRemoved`: `'refund'` (Standard, jeder Besitzer bekommt den Erstattungsanteil) oder `'delete'`. `RemoveZone(key, true)` und **Entfernen, Props behalten** machen die Props stattdessen zu einem Team-Projekt, ohne Erstattungen.

## Housing-Scripts

Ein Housing-Script steuert Zonen über die [Server-Exports](./customization.md#server-exports):

| Export | Wofür |
|--------|-------|
| `CreateZone(data)` | Legt eine Zone für ein Haus an oder ersetzt die mit demselben Schlüssel. Gibt den Schlüssel zurück. |
| `UpdateZone(key, data)` | Ändert einzelne Felder einer Zone, zum Beispiel ihre Kategorien oder die Suche. |
| `SetZoneOwner(key, identifier)` | Der Käufer oder Mieter. `nil`, wenn das Haus wieder frei ist. |
| `SetZoneAccess(key, 'doors', filter)` | Schlüsselbesitzer, die die Türen benutzen dürfen. |
| `SetZoneOrigin(key, coords, heading)` | Das Haus ist umgezogen: Zone und Props folgen. |
| `SetZoneBucket(key, bucket)` | Das Haus liegt in einem eigenen Routing-Bucket. |
| `RemoveZone(key, keepProps)` | Das Haus wird gelöscht. |
| `OpenDecorate(src, key)` | Öffnet den Editor über einen eigenen Menüknopf. |

`OpenDecorate` prüft, ob die Zone existiert und der Spieler sie einrichten darf. Es prüft nicht, wo der Spieler steht. `/decorate` geht auch, solange der Spieler in der Zone und in ihrem Bucket steht.

### Beispiel: qbx_properties

> [!NOTE]
> Das ist ein Beispiel, das du anpasst, kein Teil des Prop Placer. Prop Placer liefert keine Brücke für ein bestimmtes Housing-Script. Teste es auf deinem Server und pass die Zahlen an deine Shells an.

qbx_properties spawnt eine Shell 50 m unter dem Haus (`shellUndergroundOffset` in seiner `config/shared.lua`) und speichert seine Punkte als Versatz von dieser Stelle. Die Shells werden nicht gedreht. Eine Zone pro Immobilie hat ihren Ursprung also bei den Koordinaten des Hauses minus 50 m in z, mit Blickrichtung 0. Weil Prop Placer die Props einer Zone relativ zum Ursprung speichert, bleiben sie an ihrem Platz, solange der Ursprung der Zone der Immobilie folgt.

qbx_properties sendet kein Event, wenn eine Immobilie gekauft, gemietet oder aufgegeben wird. Das Beispiel liest deshalb einmal pro Minute seine Tabelle `properties`:

- Eine neue Immobilie mit Shell bekommt eine Zone.
- Der Besitzer (`owner`, die citizenid) wird Besitzer der Zone. `nil`, wenn die Immobilie frei ist: Die Props des alten Besitzers werden dann mit Erstattung entfernt.
- Die Schlüsselbesitzer (`keyholders`) dürfen die Türen benutzen.
- Eine Immobilie mit geänderten Koordinaten verschiebt ihre Zone.
- Eine Immobilie, die es nicht mehr gibt, entfernt ihre Zone, mit Erstattungen.

Leg eine Ressource an, zum Beispiel `my_property_zones`, und starte sie nach `qbx_properties` und `di_propplacer`.

`fxmanifest.lua`:

```lua
fx_version 'cerulean'
game 'gta5'
lua54 'yes'

dependencies { 'oxmysql', 'qbx_properties', 'di_propplacer' }

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server.lua',
}
```

`server.lua`:

```lua
-- Beispiel: eine Prop-Placer-Zone für jede Shell von qbx_properties. Pass es an deinen Server an.
local PP = exports.di_propplacer
local OFFSET = 50.0                                -- shellUndergroundOffset von qbx_properties
local SIZE = { x = 30.0, y = 30.0, z = 12.0 }      -- groß genug für deine größte Shell
local CATEGORIES = { 'furniture', 'kitchen', 'bathroom', 'lights', 'decoration', 'plants', 'doors' }

local function keyOf(id) return ('qbx_property_%d'):format(id) end

-- Wo qbx_properties die Shell dieser Immobilie spawnt.
local function originOf(row)
    local c = json.decode(row.coords)
    return { x = c.x + 0.0, y = c.y + 0.0, z = c.z - OFFSET, h = 0.0 }
end

-- Die Schlüsselbesitzer dürfen die Türen der Zone benutzen. Der Besitzer darf es immer.
local function doorsOf(row)
    local holders = json.decode(row.keyholders or '[]') or {}
    if #holders == 0 then return {} end
    return { identifiers = holders }
end

local function moved(a, b)
    return math.abs(a.x - b.x) > 0.01 or math.abs(a.y - b.y) > 0.01 or math.abs(a.z - b.z) > 0.01
end

local function sync()
    local rows = MySQL.query.await('SELECT id, property_name, coords, owner, interior, keyholders FROM properties') or {}
    local known = json.decode(GetResourceKvpString('zones') or '{}') or {}
    local seen = {}

    for _, row in ipairs(rows) do
        if tonumber(row.interior) then -- nur Shells: ein IPL-Interior hat keinen Versatz
            local key = keyOf(row.id)
            local origin, doors = originOf(row), doorsOf(row)
            local zone = PP:GetZone(key)

            if not zone then
                PP:CreateZone({
                    key = key,
                    label = row.property_name,
                    origin = origin,
                    shape = { type = 'box', size = SIZE },
                    build = {},            -- niemand über den Filter: der Besitzer darf immer einrichten
                    doors = doors,
                    limits = { props = 100 },
                    categories = CATEGORIES,
                })
            else
                if moved(zone.origin, origin) then PP:SetZoneOrigin(key, origin) end
                if json.encode(zone.doors) ~= json.encode(doors) then PP:SetZoneAccess(key, 'doors', doors) end
            end

            if (zone and zone.owner or nil) ~= row.owner then PP:SetZoneOwner(key, row.owner) end
            seen[key] = true
        end
    end

    -- Immobilien, die es nicht mehr gibt: ihre Zonen gehen, jeder Besitzer bekommt den Erstattungsanteil.
    for key in pairs(known) do
        if not seen[key] then PP:RemoveZone(key, false) end
    end
    SetResourceKvp('zones', json.encode(seen))
end

CreateThread(function()
    while GetResourceState('di_propplacer') ~= 'started' do Wait(1000) end
    while true do
        sync()
        Wait(60000)
    end
end)

-- /decorhouse in einer Immobilie öffnet den Editor für ihre Zone.
RegisterCommand('decorhouse', function(src)
    local player = exports.qbx_core:GetPlayer(src)
    local id = player and player.PlayerData.metadata.currentPropertyId
    if id then PP:OpenDecorate(src, keyOf(id)) end
end, false)
```

Hinweise zum Beispiel:

- `CreateZone` und `SetZoneOrigin` nehmen als `origin` einen `vector4`, einen `vector3` (Blickrichtung 0) oder eine einfache Tabelle.
- Der Quader der Zone liegt mittig um den Spawnpunkt der Shell. Prüf ihn einmal im Team-Modus mit **Zonen > Zonen zeigen** und ändere `SIZE`, bis er deine Shells abdeckt.
- `SetZoneAccess` wird nur aufgerufen, wenn sich die Schlüsselbesitzer geändert haben, weil jede Änderung eines Tür-Filters jedes Spiel seine Türen neu abfragen lässt.
- Auf Qbox ist der Identifier von di_core die citizenid, derselbe Wert, den qbx_properties in `owner` und `keyholders` speichert.
- Die Deko aus dem eigenen Möbelmodus von qbx_properties bleibt unberührt. Beides lässt sich nebeneinander nutzen.
- Bis Prop Placer bereit ist, antworten die Exports mit `nil` und `false`. Die Schleife versucht es einfach eine Minute später noch einmal.

Wenn dein Housing-Script jedes Haus in einen eigenen Routing-Bucket legt statt unter die Map, gib der Zone diesen Bucket. Spieler, deren Editor in einem anderen Bucket läuft, werden aus dem Editor geschickt:

```lua
exports.di_propplacer:SetZoneBucket(key, bucket)
```
