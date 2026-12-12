---
order: 3
---

# Konfiguration

Alle Einstellungen von Character Creator stehen in der `config.lua`.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und im Creator. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt in die F8- und die Server-Konsole, was das Script tut. |
| `Config.Look.accent` | `'#09a4fc'` | Farbe der Knöpfe, der Regler und der gewählten Optionen. |

## Wo das Aussehen liegt

```lua
Config.Appearance = 'auto'
```

| Wert | Bedeutung |
|------|-----------|
| `'auto'` | `'illenium'`, wenn illenium-appearance läuft, `'esx_skin'`, wenn esx_skin läuft, `'qb-clothing'`, wenn qb-clothing läuft, sonst `'own'`. |
| `'illenium'` | Das Format von illenium-appearance: die Tabelle `playerskins` auf Qbox und QBCore, `users.skin` auf ESX. Tattoos werden so geschrieben, wie das Tattoo-Studio von illenium-appearance sie kennt. |
| `'esx_skin'` | Das Format von esx_skin und skinchanger in `users.skin`, gespeichert über den Export von esx_skin. Tattoos und der Haar-Fade liegen im eigenen Speicher des Scripts. |
| `'qb-clothing'` | Das Format von qb-clothing in der Tabelle `playerskins` (QBCore). Tattoos, der Haar-Fade, die Stärke eines Overlays, der zweite Haarton, fünf Overlays und Sommersprossen im Stil 0 liegen im eigenen Speicher des Scripts. |
| `'own'` | Das Script speichert das ganze Aussehen selbst (im Schlüssel-Wert-Speicher der Ressource, ohne Datenbanktabelle) und legt es dem Spieler beim Beitritt und beim Respawn an. |

Wie ein Aussehen gelesen und geschrieben wird, steht in `Open.LoadLook` und `Open.SaveLook`, siehe [Anpassung](./customization.md#server-hooks). Die Umwandlung zwischen den Formaten steht in `shared/formats.lua`.

## Ein Charakter pro Spieler

Character Creator kann die Charakterauswahl deines Frameworks übernehmen. Jeder Spieler hat dann einen Charakter: Er lädt beim Beitritt von selbst, an der Stelle, an der der Spieler ausgeloggt hat. Ein neuer Spieler füllt die Datenseite aus, baut sein Aussehen und spielt los. Niemand sieht einen Auswahlbildschirm.

```lua
Config.Characters = {
    enabled = 'auto',
    newSpawn = false,
    lastLocation = true,
    starterItems = true,
    esxPrefix = 'char',
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `'auto'`: an, wenn die eigene Auswahl deines Frameworks aus ist, siehe [Ein Charakter pro Spieler](./replacing-your-creator.md#ein-charakter-pro-spieler). `true`: immer (die Konsole warnt, solange die alte Auswahl noch läuft). `false`: nie. Standalone hat keine Auswahl, dort ändert sich nichts. |
| `newSpawn` | Wo ein neuer Charakter erscheint. `false`: der Standard-Spawn deines Frameworks (`defaultSpawn` in `config/shared.lua` von qbx_core, `QBCore.Config.DefaultSpawn`, der ESX-Standard-Spawn). Oder ein eigener Ort, etwa `vec4(-1037.7, -2737.9, 20.2, 330.0)`. |
| `lastLocation` | Ein zurückkehrender Charakter erscheint dort, wo er ausgeloggt hat. Ein Charakter, der in einer Immobilie von qbx_properties (Qbox), einer Wohnung von qb-apartments oder einem Haus von qb-houses (QBCore) ausgeloggt hat, kommt wieder dort hinein, mit dem Weg nach draußen. |
| `starterItems` | Ein neuer Charakter bekommt die Start-Items deines Frameworks, sobald der Creator fertig ist. So trägt der Ausweis schon den richtigen Namen: `starterItems` in `config/shared.lua` von qbx_core auf Qbox, `QBCore.Shared.StarterItems` auf QBCore. ESX hat keine. Ändern kannst du sie in `Open.StarterItems`, siehe [Anpassung](./customization.md#server-hooks). |
| `esxPrefix` | ESX gibt jedem Charakter eine ID wie `char1:license`. Das ist der Teil vor der Zahl. Der Spieler spielt immer den Charakter mit der niedrigsten Zahl. |

Ein neuer Charakter auf ESX bekommt wieder die ID `char1:`, nachdem der alte gelöscht wurde. Der Creator vergisst dann, was er für den alten Charakter gespeichert hatte, und der neue startet leer.

## Neue Charaktere

```lua
Config.NewCharacter = {
    events = { 'qb-clothes:client:CreateFirstCharacter' },
    openOnLoad = 'auto',
    lockGender = false,
    cancel = false,
    privateBucket = true,
    bucketBase = 41000,
}
```

| Option | Bedeutung |
|--------|-----------|
| `events` | Client-Events, die den Creator eines neuen Charakters anfordern. Qbox und QBCore (qb-multicharacter, oder qb-interior in der ersten Wohnung) lösen das Event auf der Liste aus. Siehe [Deinen Creator ersetzen](./replacing-your-creator.md). |
| `openOnLoad` | Den Creator öffnen, wenn ein Charakter ganz ohne gespeichertes Aussehen lädt. Das fängt auch den Spieler auf, der in seinem ersten Creator die Verbindung verloren hat. `'auto'`: auf Qbox und QBCore, auf ESX ohne esx_identity (esx_identity meldet einen Charakter ohne Skin selbst, bei jedem Beitritt) und mit `Config.Appearance` `'own'`. `true`: immer. `false`: nie. Ein Charakter, dessen Aussehen der Creator nicht bearbeiten kann, etwa ein Ped-Modell, bleibt in jedem Fall unberührt. |
| `lockGender` | `true`: Das Geschlecht kommt vom Charakter (oder von der Datenseite) und lässt sich im Creator nicht ändern. |
| `cancel` | `true`: Escape verlässt den Creator eines neuen Charakters ohne Aussehen. Mit `false` gibt es keinen Knopf zum Abbrechen. |
| `privateBucket` | Der Spieler baut sein Aussehen in einem eigenen Routing-Bucket, damit niemand durchs Bild läuft. Er kommt zurück, sobald der Creator schließt oder er sich mehr als 50 m von der Stelle entfernt, an der der Creator geöffnet wurde. Der Creator hält den Spieler fest, es bewegt sich also nur ein Cheat. |
| `bucketBase` | Der Bucket ist diese Zahl plus die Server-ID des Spielers. |

## Die Datenseite

Die Datenseite fragt nach Vorname, Nachname, Herkunft und Geburtsdatum, bevor sich der Creator eines neuen Charakters öffnet. Das Geschlecht wählt der Spieler im Creator selbst.

```lua
Config.Identity = {
    enabled = 'auto',
    background = true,
    name = {
        min = 2,
        max = 20,
        esxMax = 16,
        accents = true,
        extra = " -'",
        capitalize = true,
    },
    age = { min = 18, max = 90 },
    nationality = {
        enabled = true,
        countries = {},
    },
    blockedWords = { 'admin', 'moderator', 'support', 'server' },
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `'auto'`: erscheint dort, wo vorher niemand gefragt hat, also auf Standalone, auf ESX ohne esx_identity und auf jedem Framework, auf dem [`Config.Characters`](#ein-charakter-pro-spieler) die Auswahl übernommen hat. Die eigene Auswahl von qbx_core und qb-multicharacter sowie esx_identity fragen selbst. `true`: immer. `false`: nie. |
| `background` | Das Bild hinter der Datenseite. Mit `false` ist dahinter die Spielwelt zu sehen, abgedunkelt. |
| `name.min`, `name.max` | Buchstaben pro Name, mindestens und höchstens. |
| `name.esxMax` | ESX hält Vor- und Nachnamen in Spalten mit 16 Buchstaben, auf ESX ist ein Name also nie länger als dieser Wert. Erhöhe ihn erst, nachdem du `users.firstname` und `users.lastname` verbreitert hast. |
| `name.accents` | Buchstaben wie ä, é, ñ und ø sind erlaubt. Mit `false` nur A bis Z. |
| `name.extra` | Weitere Zeichen, die ein Name enthalten darf: standardmäßig Leerzeichen, Bindestrich und Apostroph. Nie als erstes Zeichen. |
| `name.capitalize` | Aus "anna" wird "Anna". |
| `age.min`, `age.max` | Das Alter in Jahren, gerechnet ab dem Geburtsdatum. |
| `nationality.enabled` | Das Feld Herkunft: eine Liste der Länder mit ihren Flaggen und einer Suche. Die Namen erscheinen in der Sprache des Spielers. Mit `false` gibt es kein Feld, und Qbox und QBCore speichern `Unknown`. |
| `nationality.countries` | Leer: alle Länder. Oder die ISO-Codes der Länder, die angeboten werden, etwa `{ 'US', 'MX', 'DE' }`. Alle Codes stehen in `shared/countries.lua`. |
| `blockedWords` | Ein Name, der eines dieser Wörter enthält, wird abgelehnt. Groß- und Kleinschreibung spielt keine Rolle. |

Der Server prüft jedes Feld und antwortet mit dem, was falsch ist. Ein veränderter Client kann die Regeln also nicht umgehen. Was mit den Antworten passiert, steht in `Open.SaveIdentity`: Qbox über qbx_core, QBCore im `charinfo` des Charakters, ESX so, wie esx_identity sie speichert, Standalone im eigenen Speicher des Scripts. Die Herkunft wird als englischer Name des Landes gespeichert, etwa `Germany`: in `charinfo.nationality` auf Qbox und QBCore, im eigenen Speicher des Scripts auf ESX und Standalone. Siehe [Anpassung](./customization.md#server-hooks).

## Bestehende Charaktere und der Team-Befehl

`exports.di_charcreator:Open(source, options)` öffnet den Creator für einen Charakter, der ein Aussehen hat, mit Speichern und Abbrechen. Für einen Charakter ohne Aussehen, das der Creator bearbeiten kann (gar keines oder ein Ped-Modell), gibt er `false, 'no_look'` zurück. Der Team-Befehl öffnet sich auch für so einen Charakter und startet mit einem Standardgesicht. Das sind die Standardwerte, wenn `options` sie weglässt:

```lua
Config.Edit = {
    lockGender = true,
    tattoos = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `lockGender` | Ein bestehender Charakter behält sein Geschlecht: Die Knöpfe für das Geschlecht erscheinen nicht. |
| `tattoos` | Die Tattoo-Seite. Mit `false` behält der Charakter die Tattoos, die er hat. |

```lua
Config.Staff = {
    command = 'charcreator',
    ace = 'di_charcreator.staff',
    lockGender = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `command` | `/charcreator` öffnet den Creator für dich selbst, `/charcreator 12` für den Spieler mit der Server-ID 12. `false`: kein Befehl. Die Server-Konsole kann ihn mit einer ID ausführen. |
| `ace` | Die Berechtigung, die der Befehl braucht: `add_ace group.admin di_charcreator.staff allow`. |
| `lockGender` | `false`: Das Team darf das Geschlecht eines Charakters ändern. |

Der Creator öffnet sich nicht für einen toten oder am Boden liegenden Spieler, und nicht, solange `Open.CanOpen` ablehnt.

## Die Tattoo-Seite

```lua
Config.Tattoos = {
    enabled = true,
    max = 50,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | Die Tattoo-Seite. Mit `false` behält ein Charakter die Tattoos, die er hat. |
| `max` | So viele Tattoos kann ein Charakter tragen, höchstens 100. Ein Charakter, der schon mehr trägt, behält sie, bekommt aber keine weiteren. |

Unter dem Tattoo-Browser listet die Seite jedes Tattoo, das der Charakter trägt, nach Körperteil. Ein Klick auf eine Zeile springt zu diesem Tattoo, das Kreuz nimmt es ab.

Welche Fades und Tattoos es gibt, steht in `data/decorations.json`, siehe [Fades und Tattoos](./customization.md#fades-und-tattoos).

Tattoos aus einem anderen Tattoo-Script bleiben dran. Der Creator entfernt Tattoos und Fades eines Charakters nur, wenn das Aussehen Tattoos oder einen Fade aus dem Creator hat oder wenn der Spieler sie im Creator geändert hat. Nimmt der Spieler im Creator jedes Tattoo ab, sind sie für diese Sitzung trotzdem weg.

## Das Start-Outfit

Der Creator hat keine Kleidungsseite: Kleidung kommt aus den Kleidungsläden deines Servers. Das hier trägt ein neuer Charakter, wenn sich der Creator öffnet, und damit startet das andere Geschlecht nach einem Wechsel. Ein bestehender Charakter behält, was er trägt.

```lua
Config.StartingOutfit = {
    enabled = true,
    male = {
        components = { [3] = { 1, 0 }, [4] = { 28, 3 }, [6] = { 70, 2 }, [7] = { 22, 2 }, [8] = { 4, 2 }, [11] = { 23, 2 } },
        props = {},
    },
    female = {
        components = { [3] = { 3, 0 }, [4] = { 12, 2 }, [6] = { 20, 10 }, [7] = { 85, 0 }, [8] = { 111, 5 }, [11] = { 25, 2 } },
        props = {},
    },
}
```

Jeder Eintrag ist `[Slot] = { Drawable, Textur }`. Ein Slot, der nicht aufgeführt ist, zeigt den Standard des Modells. Mit `enabled = false` zeigt jeder Slot den Standard.

| Components | | Props | |
|------------|---|-------|---|
| 1 | Maske | 0 | Hut |
| 3 | Arme | 1 | Brille |
| 4 | Hose | 2 | Ohren |
| 5 | Tasche | 6 | Uhr |
| 6 | Schuhe | 7 | Armband |
| 7 | Accessoire | | |
| 8 | Unterhemd | | |
| 9 | Weste | | |
| 10 | Aufdruck | | |
| 11 | Oberteil | | |

## Die Szene und die Kamera

```lua
Config.Scene = {
    location = { new = false, edit = false },
    returnAfter = true,
    hideRadar = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `location.new`, `location.edit` | Wo der Spieler steht, solange der Creator offen ist, für neue und für bestehende Charaktere. `false`: dort, wo er ist. Oder ein eigener Ort: `vec4(402.9, -996.6, -100.0, 180.0)`. |
| `returnAfter` | Zurück an die Stelle, an der er stand, sobald der Creator schließt. Gilt nur mit einer `location`. |
| `hideRadar` | Keine Minimap, solange der Creator offen ist. |

Solange der Creator offen ist, steht der Spieler fest und kann nicht verletzt werden.

```lua
Config.Camera = {
    head = { distance = 1.2, height = 0.65, target = 0.62, fov = 30.0 },
    body = { distance = 2.6, height = 0.3, target = 0.1, fov = 40.0 },
    legs = { distance = 1.8, height = -0.3, target = -0.45, fov = 35.0 },
}
```

Die Kamera steht vor dem Spieler und fährt zu dem Teil, der gerade bearbeitet wird: zum Kopf bei den Gesichtsseiten, zum Körper oder zu den Beinen bei Tattoos.

| Wert | Bedeutung |
|------|-----------|
| `distance` | Wie weit die Kamera vom Spieler entfernt steht. |
| `height` | Wie hoch die Kamera steht, gerechnet von der Körpermitte. |
| `target` | Die Höhe, auf die sie zielt, gerechnet von der Körpermitte. |
| `fov` | Das Sichtfeld. Eine kleinere Zahl zoomt heran. |

## Waffen nach einem Geschlechtswechsel

Ein Wechsel des Geschlechts gibt dem Spieler ein anderes Modell, und das nimmt ihm jede Waffe aus der Hand. Leben und Rüstung bleiben immer erhalten.

```lua
Config.KeepWeapons = 'auto'
Config.ExtraWeapons = {}
Config.ExtraAttachments = {}
```

| Option | Bedeutung |
|--------|-----------|
| `Config.KeepWeapons` | `true`: Der Spieler bekommt die Waffen zurück, die er hält, mit Munition, Lackierung und Aufsätzen. `false`: Nichts wird zurückgegeben. `'auto'`: `true`, außer mit ox_inventory, dessen Waffen Items sind: Der Spieler nimmt seine wieder aus dem Inventar. |
| `Config.ExtraWeapons` | Die Waffen des Spiels sind bekannt. Addon-Waffen, die ebenfalls zurückgegeben werden sollen, trägst du hier mit Namen ein, zum Beispiel `{ 'WEAPON_MYRIFLE' }`. |
| `Config.ExtraAttachments` | Dasselbe für Addon-Aufsätze, zum Beispiel `{ 'COMPONENT_MYRIFLE_CLIP_02' }`. |

> [!NOTE]
> Ein Anticheat, das ein geändertes Spielermodell bestraft, braucht eine Ausnahme für die beiden Freemode-Modelle, solange der Creator offen ist.

## Sicherheit

```lua
Config.Security = {
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `burst`, `perSecond` | Wie viele Anfragen ein Spieler auf einmal senden kann und wie viele pro Sekunde nachgefüllt werden. |
| `invalidLimit`, `invalidWindow` | Mehr fehlerhafte Anfragen als `invalidLimit` innerhalb von `invalidWindow` Sekunden, und die Anfragen des Spielers werden so lange ignoriert. |

Ändere diese Werte nur, wenn du weißt, warum. Der Server prüft jeden Wert eines Aussehens gegen die Grenzen des Spiels, nimmt Fades und Tattoos nur aus `data/decorations.json` und speichert ein Aussehen nur für den Spieler, von dem es kam, und nur solange er den Creator für ihn geöffnet hat.
