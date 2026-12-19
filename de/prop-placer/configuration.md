---
order: 4
---

# Konfiguration

Die Einstellungen stehen in der `config.lua`, die Kategorien der Props in der `categories.lua`. Beide bleiben bearbeitbar, wenn die Ressource verschlüsselt ist. Starte `di_propplacer` nach einer Änderung neu. Kategorien, die im Spiel angelegt werden, brauchen keinen Neustart.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte. `'auto'` folgt `Config.Locale` von di_core. Oder nenn eine Datei aus `locales/`: `'en'` oder `'de'`. Eine Sprache ohne Datei nutzt Englisch, mit einem Hinweis in der Konsole. Ein Text, der in `de.lua` fehlt, kommt aus dem Englischen. Der alte Name `Config.Language` zählt noch, wenn `Config.Locale` nicht gesetzt ist. |
| `Config.Debug` | `false` | Schreibt jede Log-Zeile und mehr Details in die Serverkonsole und schaltet die Debug-Befehle an. Lass es auf einem Live-Server aus. |

Die Debug-Befehle, nur mit `Config.Debug = true`:

| Befehl | Wo | Was er macht |
|--------|----|--------------|
| `/ppdoortest [Modell]` | Spiel | Baut ein Türmodell vor dir und meldet es abgeschlossen beim Türsystem des Spiels an. Prüft, ob ein Modell als Tür taugt. |
| `/ppdoortoggle` | Spiel | Schließt jede Test-Tür ab oder auf. |
| `/ppdoorclear` | Spiel | Entfernt die Test-Türen. |
| `/ppcatalogcheck` | Spiel | Nennt jedes Modell der Kategorien, das das Spiel nicht hat: die Kategorien der `categories.lua` und, solange der Editor offen ist, die im Spiel angelegten, die du siehst. |
| `ppymaptest` | Serverkonsole oder Spiel (Ace) | Schreibt einen Stuhl neben dir als Test-ymap `di_pp_test` in die Map-Ressource. Führ `ensure di_propplacer_maps` aus, um sie zu laden. |
| `ppselftest` | Serverkonsole oder Spiel (Ace) | Prüft die Mathematik, die Datenbank und die Map-Ressource. |

## Filter

Zugriffsregeln nutzen ein Format, den Filter. Team-Zugang, jedes Team-Recht, die Zonen und die Türen nutzen ihn.

```lua
{
    jobs = { police = 2 },                         -- Job police ab Rang 2
    gangs = { ballas = 0 },                        -- Gang ballas, jeder Rang
    identifiers = { 'license:abc...', 'ABC12345' }, -- FiveM-Identifier oder Charakter-IDs
    items = { 'key_lab' },                         -- wer dieses Item dabei hat
    ace = 'propplacer.mapper',                     -- ein Ace-Recht
    admin = true,                                  -- die Admin-Prüfung von di_core
    public = true,                                 -- alle
}
```

Jeder Teil ist optional. Ein Filter lässt durch, wenn **irgendein** Teil passt.

| Teil | Passt, wenn |
|------|-------------|
| `jobs` | Der Spieler einen dieser Jobs hat, im genannten Rang oder höher (Rang 0–100). |
| `gangs` | Dasselbe für Gangs. |
| `identifiers` | Die Charakter-ID des Spielers (die citizenid auf Qbox, der ESX-Identifier) oder einer seiner FiveM-Identifier (`license:...`, `discord:...`) auf der Liste steht. |
| `items` | Der Spieler mindestens eines dieser Items dabei hat. |
| `ace` | `IsPlayerAceAllowed` dieses Ace erlaubt. |
| `admin` | di_core den Spieler als Admin zählt. |
| `public` | Immer. |

Ein leerer Filter `{}` lässt niemanden durch. Eine Liste hat höchstens 50 Einträge. Namen haben 1–64 Zeichen.

Beispiele:

```lua
{ admin = true }                                   -- nur Admins (überall der Standard)
{ admin = true, ace = 'propplacer.mapper' }        -- Admins und dein Mapping-Team
{ jobs = { realestate = 0 } }                      -- jeder Makler des Jobs realestate
{ jobs = { police = 3 }, items = { 'master_key' } } -- Polizei ab Rang 3, oder wer den Generalschlüssel dabei hat
{}                                                 -- niemand
```

Für das Ace-Beispiel gibst du deinem Team das Ace in der `server.cfg`:

```bash
add_ace group.mapper propplacer.mapper allow
add_principal identifier.license:abc... group.mapper
```

## Team-Zugang und Rechte

```lua
Config.Staff = {
    command = 'propplacer',
    key = '',
    access = { admin = true },
    rights = {
        place = { admin = true },
        editOthers = { admin = true },
        delete = { admin = true },
        publish = { admin = true },
        doors = { admin = true },
        worldDoors = { admin = true },
        zones = { admin = true },
        hide = { admin = true },
        history = { admin = true },
        export = { admin = true },
        import = { admin = true },
        categories = { admin = true },
        reloadMaps = { admin = true },
    },
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `command` | `'propplacer'` | Öffnet und schließt den Team-Modus. `''` legt keinen Befehl an. |
| `key` | `''` | Standardtaste der Tastenbelegung, zum Beispiel `'F7'`. `''` heißt keine: Spieler legen sie unter **Einstellungen > Tastenbelegung > FiveM** fest. |
| `access` | `{ admin = true }` | Wer den Team-Modus überhaupt öffnen darf. |
| `rights` | alle `{ admin = true }` | Ein Filter pro Werkzeug, siehe unten. Ein Recht, das in der Tabelle fehlt, ist `{ admin = true }`. |

Ein Recht zählt nur, solange auch `access` passt. Der Server prüft den Zugang bei jeder Anfrage erneut und wenn sich Job oder Gang eines Spielers ändern. Wer den Zugang verliert, wird aus dem Editor geschickt.

| Recht | Was es erlaubt |
|-------|----------------|
| `place` | Props setzen, Projekte öffnen, anlegen, umbenennen und duplizieren, Gruppen, Props zwischen Projekten verschieben. |
| `editOthers` | Props verschieben, ändern und löschen, die andere Teammitglieder gesetzt haben. Sie zu gruppieren oder eine Gruppe aufzulösen, die sie enthält, braucht es auch. |
| `delete` | Props und Projekte löschen. |
| `publish` | Projekte veröffentlichen, sichtbar machen oder verstecken, sperren und entsperren. |
| `doors` | Gesetzte Props zu Türen machen und Türen ändern. |
| `worldDoors` | Türen der Map abschließbar machen. |
| `zones` | Zonen zum Einrichten anlegen und ändern. |
| `hide` | Objekte der Map ausblenden. |
| `history` | Der Verlauf, eine einzelne Änderung zurücknehmen, Schnappschüsse. |
| `export` | `.ymap`-Dateien schreiben, Props zurückholen, Dateien entfernen. |
| `import` | `.ymap.xml`-Dateien von CodeWalker importieren. |
| `categories` | Kategorien im Spiel anlegen, ändern und löschen (**Platzieren > Kategorien verwalten**) und mit `K` Props hineinlegen. Siehe [Kategorien aus dem Spiel](#kategorien-aus-dem-spiel). |
| `reloadMaps` | Die Map-Ressource neu starten. Jeder Spieler bekommt einen kurzen Ruckler. |

Das Menü **YMAP** erscheint mit einem der Rechte `export`, `import` oder `reloadMaps` und zeigt nur die Zeilen der Rechte, die das Teammitglied hat.

Die Suche über jedes Prop des Spiels und das Setzen eines Modells über seinen Namen sind keine Rechte dieser Tabelle. Sie stehen in [`Config.Props`](#props), für Team und Spieler gleich. Gib deinem Mapping-Team auch `Config.Props.search`, sonst sieht es nur die Kategorien.

## Spielermodus

```lua
Config.Player = {
    command = 'decorate',
    freecam = false,
    reach = 10.0,
    account = 'bank',
    refund = 0.5,
    ownerChange = 'transfer',
    zoneRemoved = 'refund',
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `command` | `'decorate'` | Öffnet und schließt den Spielermodus. Die Tastenbelegung hat keine Standardtaste. |
| `freecam` | `false` | Spieler dürfen die Freecam in ihrer Zone nutzen. |
| `reach` | `10.0` | Meter vom Ped zu einem Prop, das ein Spieler setzt oder verschiebt. |
| `account` | `'bank'` | Das Konto von di_core, von dem Preise bezahlt werden. |
| `refund` | `0.5` | Anteil des Preises, der zurückkommt, wenn ein Prop entfernt wird. Eine Zone kann ihren eigenen setzen. |
| `ownerChange` | `'transfer'` | Eine Zone bekommt einen neuen Besitzer: `'transfer'` (die Props bleiben und gehören dem neuen Besitzer), `'refund'` (sie gehen, jeder Besitzer bekommt den Erstattungsanteil) oder `'delete'` (sie gehen, keine Erstattung). Ist der neue Besitzer `nil` (das Haus gehört wieder niemandem), werden die Props des alten Besitzers immer wie bei `'refund'` behandelt. |
| `zoneRemoved` | `'refund'` | Eine Zone wird mit ihren Props entfernt: `'refund'` (jeder Besitzer bekommt den Erstattungsanteil) oder `'delete'`. |

Wie das zusammenspielt, steht in [Einrichten](./decorating.md).

## Editor

```lua
Config.Editor = {
    undo = 50,
    batch = 200,
    reach = 60.0,
    grid = { 0, 0.05, 0.1, 0.25, 0.5, 1.0 },
    angles = { 0, 1, 5, 15, 45, 90 },
    defaultGrid = 0.1,
    defaultAngle = 15,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `undo` | `50` | Schritte zum Rückgängigmachen und Wiederholen pro Spieler. |
| `batch` | `200` | Props in einer Anfrage: Reihen, Raster, Kreise und Einfügen. |
| `reach` | `60.0` | Team: Meter von der Kamera zu einem Prop. |
| `grid` | `0` bis `1.0` | Die Rasterschritte in Metern, durch die die Einstellung blättert. `0` ist aus. |
| `angles` | `0` bis `90` | Die Winkelschritte in Grad. `0` ist aus. |
| `defaultGrid` | `0.1` | Der Rasterschritt eines Spielers, der ihn nie geändert hat. |
| `defaultAngle` | `15` | Der Winkelschritt eines Spielers, der ihn nie geändert hat. |

## Freecam

```lua
Config.Freecam = {
    maxDistance = 300.0,
    playerMargin = 5.0,
    speed = 8.0,
    fast = 4.0,
    slow = 0.25,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `maxDistance` | `300.0` | Team: Meter, die sich die Kamera vom Ped entfernen darf. |
| `playerMargin` | `5.0` | Spieler: Meter, die die Kamera die Zone verlassen darf. |
| `speed` | `8.0` | Meter pro Sekunde zu Beginn. |
| `fast` | `4.0` | Faktor auf das Tempo, solange `Shift` gedrückt ist. |
| `slow` | `0.25` | Faktor auf das Tempo, solange `Strg` gedrückt ist. |

Der Server erlaubt dem Team Arbeit bis `maxDistance + Editor.reach + 5` Meter vom Ped entfernt.

## Streaming

Gesetzte Props sind lokale Objekte. Jedes Spiel baut die Props um sich herum.

```lua
Config.Stream = {
    cell = 64.0,
    radius = 200.0,
    buffer = 50.0,
    perFrame = 10,
    maxObjects = 800,
    lod = 150,
    interval = 500,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `cell` | `64.0` | Meter einer Zelle im Index des Servers. |
| `radius` | `200.0` | Meter um den Spieler, in denen Props gebaut werden. |
| `buffer` | `50.0` | Meter über den Radius hinaus, bevor ein Prop wieder entfernt wird. |
| `perFrame` | `10` | Props, die pro Frame gebaut werden. |
| `maxObjects` | `800` | Props gleichzeitig pro Spieler. |
| `lod` | `150` | Standard-Sichtweite eines Props in Metern, höchstens `radius`. Jedes Prop kann seine eigene haben. |
| `interval` | `500` | Millisekunden zwischen zwei Prüfungen der Position des Spielers. |

## Lichter

```lua
Config.Lights = { max = 32, distance = 60.0 }
```

Jedes Spiel zeichnet die `max` nächsten Lichter im Umkreis von `distance` Metern.

## Türen

```lua
Config.Doors = {
    system = 'auto',
    interaction = 'auto',
    saveState = true,
    distance = 2.0,
    locked = true,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `system` | `'auto'` | `'auto'`: neue Türen gehen an ox_doorlock, solange es läuft, sonst eingebaut. `'builtin'`: immer eingebaut. `'ox_doorlock'`: ox_doorlock (eingebaut, mit Warnung in der Konsole, wenn es nicht läuft). |
| `interaction` | `'auto'` | `'auto'`: fragt `OpenClient.UseTarget`, das [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion) folgt: standardmäßig der Hinweis mit `E`, solange di_interact installiert ist, sonst das Target, wenn di_core eines hat. `'target'`: immer das Target, nie der Hinweis (Türen lassen sich nicht benutzen, wenn kein Target läuft). `'key'`: immer der Hinweis. |
| `saveState` | `true` | Abgeschlossen und offen über einen Neustart behalten. `false`: Jede Tür startet so, wie sie im Menü eingestellt wurde. |
| `distance` | `2.0` | Standard-Meter zum Benutzen einer neuen Tür. |
| `locked` | `true` | Standardzustand einer neuen Tür. |

Siehe [Türen](./mapping.md#türen).

## Ymap

```lua
Config.Ymap = {
    resource = 'di_propplacer_maps',
    maxImport = 5000,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `resource` | `'di_propplacer_maps'` | Die Ressource, die die exportierten Dateien streamt. Wenn du sie umbenennst, ändere die `ensure`-Zeile und den Namen am Ende der Zeile `add_filesystem_permission`, und behalte die `add_ace`-Zeile für `di_propplacer`. |
| `maxImport` | `5000` | Höchstens so viele Objekte einer importierten Datei. |

Fehlt die Ressource, sagt die Konsole das, und Export und Import sind aus.

## Verlauf

```lua
Config.History = { days = 30 }
```

Tage, die der Verlauf der Änderungen behalten wird (1–3650). Schnappschüsse sind davon nicht betroffen.

## Grenzen

```lua
Config.Limits = {
    props = 20000,
    perProject = 5000,
    perPlayer = 0,
    requests = 15,
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `props` | `20000` | Props aller Projekte und Zonen zusammen. |
| `perProject` | `5000` | Props eines Team-Projekts. |
| `perPlayer` | `0` | Props, die ein Teammitglied in Team-Projekten gesetzt hat. `0` heißt keine Grenze. |
| `requests` | `15` | Anfragen pro Sekunde und Spieler. Mehr werden abgelehnt mit `Nicht so schnell.` |

Zonen haben eigene Grenzen, siehe [Zonen](./decorating.md#zonen).

## Props

Was das Menü **Platzieren** anbietet und wer was setzen darf, im Team-Modus und im Spielermodus gleich.

```lua
Config.Props = {
    search = { admin = true },
    searchPrice = 100,
    custom = { admin = true },
    parts = {
        search = true,
        categories = true,
        favourites = true,
        recent = true,
    },
    results = 50,
}
```

Ein Prop kommt aus einer von drei Quellen:

| Quelle | Was sie ist | Wer daraus setzen darf |
|--------|-------------|------------------------|
| Eine Kategorie | Eine Kategorie der `categories.lua` oder eine im Spiel angelegte, siehe [Kategorien](#kategorien). | Wer durch den Filter `access` der Kategorie kommt. In einer Zone nur, wenn die Zone die Kategorie erlaubt. |
| Die Suche | Jedes platzierbare Objekt des Spiels: die Liste `data/models.txt`, 16.541 Namen aus dem Grundspiel und den DLCs. | Wer durch `search` kommt. In einer Zone nur, wenn die Zone die Suche erlaubt. |
| Ein Name | Ein Modell, das nicht in der Liste des Spiels steht, über seinen genauen Namen eingetippt. Zum Beispiel ein Prop, das eine andere Ressource streamt. | Wer durch `custom` kommt. In einer Zone nur, wenn die Zone die Suche erlaubt. |

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `search` | `{ admin = true }` | Ein [Filter](#filter): wer jedes Prop des Spiels suchen und setzen darf. `{ public = true }` lässt jeden Spieler suchen, in den Zonen, die es erlauben. |
| `searchPrice` | `100` | Spielermodus: der Preis eines gesuchten oder eingetippten Props, das in keiner Kategorie steht, und eines Kategorie-Props ohne eigenen Preis und ohne Preis seiner Kategorie. `0` ist gratis. Der Faktor der Zone zählt. |
| `custom` | `{ admin = true }` | Ein Filter: wer ein Modell, das nicht in der Liste des Spiels steht, über seinen genauen Namen setzen darf. |
| `parts` | alle `true` | Die Teile des Menüs **Platzieren**. `false` blendet einen für alle aus. `search = false` blendet das Suchfeld aus und damit auch die eingetippten Namen: Nur die Kategorien bleiben. |
| `results` | `50` | Zeilen pro Seite der Suchergebnisse. Eine Zeile **Mehr Ergebnisse** zeigt die nächste Seite. |

Die Sperrliste und `allowOnly` der [Modelle](#modelle) gelten für alle drei. Ein gesuchtes Modell, das auch in einer Kategorie steht, die der Spieler hier nutzen darf, zählt als Prop dieser Kategorie, mit ihrem Preis. Im Team-Modus zahlt niemand.

`parts` ändern nur, was das Menü zeigt. Wer was setzen darf, legen `search`, `custom` und die Kategorien fest.

## Modelle

```lua
Config.Models = {
    allowOnly = false,
    block = {
        'prop_crashed_heli',
        'prop_shamal_crash',
        'prop_flagpole_2b',
    },
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `allowOnly` | `false` | `false` oder eine Liste von Modellnamen. Mit einer Liste lassen sich nur diese Modelle und die Modelle der Kategorien setzen: Die Suche bietet nur diese Namen an, und ein eingetippter Name muss auf der Liste stehen. `CreateProp` und der Import halten sich auch an die Liste. |
| `block` | drei Modelle | Modelle, die niemand setzen darf, auch nicht aus einer Kategorie, über die Exports oder einen Import. Die Suche bietet sie nicht an. Die Startliste stammt aus der Objekt-Blacklist von Badger-Anticheat. Ergänze, was dein Anticheat sperrt. |

## Zonen

`Config.Zones` enthält feste Zonen zum Einrichten, nach Schlüssel. Standardmäßig ist es leer. Die `config.lua` enthält dieses Beispiel als Kommentar:

```lua
Config.Zones = {
    nightclub = {
        label = 'Nightclub',
        origin = { x = -1590.0, y = -3012.0, z = -78.0, h = 0.0 },
        shape = { type = 'box', size = { x = 40.0, y = 30.0, z = 10.0 } },
        bucket = 0,
        build = { jobs = { nightclub = 3 } },
        doors = { jobs = { nightclub = 0 } },
        limits = { props = 150, perCategory = { lights = 20 } },     -- 0 = no limit (props and each category)
        categories = { 'furniture', 'lights', 'decoration', 'plants' },
        search = false,
        prices = 1.0,
        refund = 0.5,
    },
}
```

Mitglieder des Jobs `nightclub` ab Rang 3 richten den Club ein, mit bis zu 150 Props, davon höchstens 20 Lichter, aus vier Kategorien zum vollen Preis, ohne die Suche. Jedes Mitglied des Jobs darf die Türen benutzen, die dort stehen.

`categories` und `search` wirken zusammen:

| Einstellung | Was die Zone anbietet |
|-------------|-----------------------|
| `categories` weggelassen | Jede Kategorie, die der Spieler sehen darf, dazu die Suche, wenn der Spieler durch `Config.Props.search` kommt. |
| `categories = { 'furniture', ... }` | Nur diese Kategorien. Die Suche nur mit `search = true`. |
| `search = false` | Keine Suche in dieser Zone, egal was `categories` sagt. |

So legst du eine Zone an:

1. Stell dich im Spiel an den Ort und notier Position und Blickrichtung (zum Beispiel mit dem Koordinaten-Werkzeug deines Admin-Menüs).
2. Füg einen Eintrag in `Config.Zones` hinzu. Der Schlüssel (`nightclub`) nutzt Buchstaben, Ziffern, `_` und `-`.
3. Leg die Form um diesen Ursprung fest. Jedes Feld ist in [Zonen](./decorating.md#zonen) erklärt.
4. Starte `di_propplacer` neu. Prüf die Zone im Team-Modus mit **Zonen > Zonen zeigen**.

Eine Zone mit Fehler wird in der Konsole genannt (`Config.Zones.<key> is not valid and stays off`), der Rest läuft weiter.

Eine Zone aus `Config.Zones` wird auch in der Datenbank gespeichert. Das Team-Menü kann sie weder ändern noch entfernen.

> [!IMPORTANT]
> Eine Zone, die du aus `Config.Zones` nimmst, lädt beim nächsten Start nicht, aber ihre Props bleiben in der Datenbank. Die Konsole nennt sie. Nimm sie wieder in die `config.lua` auf, um sie mit ihren Props zu laden, oder entferne sie endgültig mit `exports.di_propplacer:RemoveZone('<key>')`. Ihre Props werden dann erstattet oder gelöscht, wie `Config.Player.zoneRemoved` sagt. `RemoveZone('<key>', true)` behält sie stattdessen als Team-Projekt, siehe [Anpassung](./customization.md#server-exports). Solange die Zone nicht lädt, kann keine andere Zone ihren Schlüssel nehmen.

Ein Besitzer, den ein Housing-Script gesetzt hat, bleibt über einen Neustart erhalten, auch bei einer Zone aus der Config.

## Kategorien

Die `categories.lua` enthält die Kategorien deines Servers: was das Menü **Platzieren** zeigt und was Spieler in ihren Zonen kaufen dürfen. Teammitglieder mit dem Recht `categories` können im Spiel weitere anlegen, siehe [Kategorien aus dem Spiel](#kategorien-aus-dem-spiel). Beide sind eine Liste. Eine ID gibt es über beide nur einmal, und die Kategorien der Datei kommen zuerst, in der Reihenfolge der Datei.

```lua
Categories = {
    {
        id = 'furniture', label = { en = 'Furniture', de = 'Möbel' },
        props = {
            { model = 'prop_bench_01a', label = { en = 'Park bench', de = 'Parkbank' }, price = 120, tags = 'bench seat park outdoor' },
            'prop_bench_02',
            ...
        },
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `id` | `a-z`, `0-9` und `_`, höchstens 32 Zeichen. Zonen und ihre Grenzen nennen die Kategorie damit. |
| `label` | Ein einfacher Text oder `{ en = '...', de = '...' }`. |
| `access` | Optional: ein [Filter](#filter), wer die Kategorie sieht und ihre Props setzen darf. Weggelassen: alle, die platzieren dürfen. |
| `price` | Optional: der Spielerpreis jedes Props darin, das keinen eigenen Preis hat. |
| `props` | Die Props, siehe unten. |

Die Reihenfolge in der Datei ist die Reihenfolge im Menü. Die fertigen Kategorien, mit rund 310 Props:

| `id` | Angezeigt als |
|------|---------------|
| `furniture` | Möbel |
| `office` | Büro |
| `kitchen` | Küche |
| `bathroom` | Bad |
| `lights` | Licht |
| `decoration` | Deko |
| `plants` | Pflanzen |
| `signs` | Schilder |
| `construction` | Absperrung und Bau |
| `garage` | Garage und Werkzeug |
| `service` | Polizei und Rettung |
| `doors` | Türen und Tore |
| `blockers` | Blocker |
| `misc` | Sonstiges |

Für eine neue Kategorie fügst du einen Block in `Categories` hinzu. Ein Fehler (eine ungültige ID, eine doppelte ID, ein ungültiges Prop) wird in der Konsole genannt, der Rest lädt trotzdem.

### Props einer Kategorie

Ein Prop ist ein reiner Modellname oder eine Tabelle:

```lua
'prop_bench_02',                                    -- das Label ist der Modellname, der Preis der der Kategorie
{ model = 'prop_bench_01a', label = { en = 'Park bench', de = 'Parkbank' }, price = 120, tags = 'bench seat park outdoor' },
```

| Feld | Bedeutung |
|------|-----------|
| `model` | Der Modellname im Spiel. |
| `label` | Ein einfacher Text oder `{ en, de }`. Steht im Menü und wird von der Suche gefunden. |
| `price` | Ganze Dollar im Spielermodus. `0` ist gratis. Eine Zone kann ihn skalieren. Weggelassen: der `price` der Kategorie, sonst `Config.Props.searchPrice`. |
| `item` | Optional: Das Setzen nimmt eines dieses Items statt Geld. |
| `door = true` | Das Modell taugt als Tür: Spieler dürfen es abschließen und öffnen. |
| `tags` | Weitere Wörter für die Suche. |

Ein reines Licht hat kein Modell, nur ein Licht:

```lua
{ light = { kind = 'point', r = 255, g = 214, b = 170, range = 6.0, intensity = 4.0 }, label = { en = 'Warm light', de = 'Warmes Licht' }, price = 120, tags = 'light lamp warm' },
```

Jedes Modell der fertigen Kategorien gehört zum Grundspiel. `/ppcatalogcheck` (mit `Config.Debug`) nennt jedes Modell der Kategorien, das dein Spiel nicht hat. Die Türen sind die eigenen Tür-Props des Spiels: Drehtüren, Garagentore, Rolltore und Schiebetore. Die Blocker sind Kisten und Wände mit einfacher Kollision, gedacht zum Unsichtbarmachen. Sie kosten nichts.

### Preise

Der Preis eines Props ist sein eigener `price`, sonst der `price` seiner Kategorie, sonst `Config.Props.searchPrice`. Ein gesuchtes oder eingetipptes Prop, das in keiner Kategorie steht, kostet ebenfalls `Config.Props.searchPrice`. Gratis ist ein Prop nur, wo ein Preis von `0` das sagt.

| Prop | In einer Zone mit `prices = 1.5` | In einer Zone mit `prices = 'free'` |
|------|----------------------------------|-------------------------------------|
| `price = 120` | $ 180 | Gratis |
| `price = 0` | Gratis | Gratis |
| `item = 'furniture_voucher'` | 1x Furniture Voucher | Gratis |
| Aus der Suche, `searchPrice = 100` | $ 150 | Gratis |

Ein Item-Preis ignoriert den Faktor. Das Team zahlt nie. Siehe [Preise und Bezahlung](./decorating.md#preise-und-bezahlung).

### Kategorien aus dem Spiel

Teammitglieder mit dem Recht `categories` öffnen **Platzieren > Kategorien verwalten**:

- **Neue Kategorie**: ein Name, dann eine ID (fest, `a-z`, `0-9` und `_`). Die ID startet als der Name in diesen Zeichen.
- Jede im Spiel angelegte Kategorie: **Name**, **Zugang** (wer sie sieht und ihre Props setzen darf, ein [Filter](#filter)), **Wieder allen zeigen**, **Preis**, die Liste ihrer Props und **Kategorie löschen**. Jedes Prop hat einen eigenen **Preis** (leer: der der Kategorie) und **Aus der Kategorie nehmen**.
- Eine Kategorie der `categories.lua` steht als **Aus der Datei** da. Sie wird nur in der Datei geändert: Das Spiel lehnt ab mit `Diese Kategorie kommt aus categories.lua und wird dort geändert.`

Um eine Kategorie zu füllen, wähle eine Zeile im Menü **Platzieren** (ein Suchergebnis, ein Prop einer Kategorie, einen Favoriten, eine Zeile `Modell <Name> platzieren`) und drück `K` (**In eine Kategorie**). Wähle eine im Spiel angelegte Kategorie oder **Neue Kategorie**. Das Prop behält Label, Preis, Item, Tür-Angabe und Suchwörter der Zeile, aus der es kommt. Ein Prop aus der Suche hat keinen eigenen Preis, es kostet also den Preis der Kategorie, oder `searchPrice`, wenn die Kategorie keinen hat. Für gratis Props setz den Preis auf `0`.

Jede Änderung erreicht sofort jeden offenen Editor, ohne Neustart. Die Kategorien stehen in der Tabelle `di_propplacer_categories`. Wird eine Kategorie gelöscht, bleiben die Props, die aus ihr gesetzt wurden, stehen. Eine Kategorie der Datenbank, deren ID schon eine Kategorie der `categories.lua` nutzt, bleibt draußen, mit einem Hinweis in der Konsole.

### Ein eigenes Prop hinzufügen

1. Such den Modellnamen. Die meisten Props findet schon die Suche. Ein Prop aus einem gestreamten Paket steht nicht in der Liste des Spiels: Teammitglieder mit `Config.Props.custom` setzen es über seinen genauen Namen, und jeder Spieler braucht das Paket.
2. Leg es in eine Kategorie: im Spiel findest du es im Menü **Platzieren** (oder tippst seinen genauen Namen) und drückst `K`. Oder in der `categories.lua`:

```lua
{ model = 'my_couch_01', label = { en = 'Leather couch', de = 'Ledercouch' }, price = 900, tags = 'couch sofa leather seat' },
```

3. Bei einem Türmodell ergänze `door = true`. Prüf es vorher mit `/ppdoortest my_door_01` (mit `Config.Debug`): Wenn das Türsystem des Spiels es nicht annimmt, kann es keine Tür sein.
4. Starte `di_propplacer` nach einer Änderung der `categories.lua` neu.
