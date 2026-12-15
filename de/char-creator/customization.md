---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge deinen eigenen Code in Character Creator ein, öffne ihn aus deinen eigenen Scripts und ändere die Seite selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und im Creator, und die Namen von Frisuren, Bärten, Augenbrauen und Augenfarben. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel, bevor sich der Creator öffnet, die Todesprüfung, wo ein Aussehen und die Datenseite gespeichert werden, was auf einen fertigen Charakter folgt. |
| `client/open.lua` | Client-Hooks: Callbacks beim Öffnen und Schließen, die Übergabe eines Aussehens an dein Appearance-Script, der Modellwechsel. |
| `data/decorations.json` | Die Haar-Fades und Tattoos, die der Creator anbietet. |
| `html/`, `web/` | Die Seite und ihr Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Creator nimmt seine Texte aus derselben Datei. Am Ende der Datei stehen die Namenslisten (`names_hair_male`, `names_beards`, `names_eye_colors` und so weiter). Sie folgen der Reihenfolge des Spiels, behalte also die Anzahl der Einträge. Eine Frisur hinter dem Ende der Listen, zum Beispiel aus einem Frisurenpaket, wird als "Stil 80" angezeigt (`style_n`).

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanOpen(src, mode)` | Bevor sich der Creator öffnet, nach allen eingebauten Prüfungen. `mode` ist `'new'` oder `'edit'`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann gibt es keinen Creator für einen bestehenden Charakter. Ergänze hier die Prüfung deines Death-Scripts, wenn es eine eigene nutzt. |
| `Open.LoadLook(src, system)` | Liest das gespeicherte Aussehen des Charakters. Gibt drei Werte zurück: das Aussehen im Format des Creators, den Datensatz, wie er gespeichert ist, und ob der Charakter überhaupt ein Aussehen hat. Der dritte ist auch für ein Aussehen `true`, das der Creator nicht bearbeiten kann (ein Ped-Modell): So ein Charakter bekommt den Creator eines neuen Charakters nie von selbst. `system` ist `'illenium'`, `'esx_skin'` oder `'own'`. |
| `Open.SaveLook(src, look, system, previous)` | Speichert ein fertiges Aussehen, das jede Prüfung bestanden hat. `previous` ist der Datensatz, den `Open.LoadLook` zurückgegeben hat. Gibt `true` und den Datensatz zurück, wie er jetzt gespeichert ist, oder `false` und einen Grund für die Konsole. |
| `Open.SaveIdentity(src, identity)` | Speichert die Datenseite: `{ firstName, lastName, birthdate = 'YYYY-MM-DD', gender = 'male' oder 'female' }`. Ohne Datenseite ist nur `gender` gesetzt, und nur, wenn der Spieler es geändert hat. Gib `false` und einen Grund zurück, um das Speichern abzubrechen. |
| `Open.LoadIdentity(src)` | Was der Standalone-Speicher für den Spieler enthält, für `exports.di_charcreator:GetIdentity`. |
| `Open.OnSaved(src, look, mode, identity)` | Ein Aussehen wurde gespeichert. Mit `mode == 'new'` ist der Charakter fertig: der Ort für einen Spawn, Start-Items oder ein Tutorial. |
| `Open.OnClosed(src, mode, saved)` | Der Creator wurde geschlossen. `saved` ist `false`, wenn der Spieler ihn ohne Speichern verlassen hat (Escape, ein Verbindungsabbruch, ein Charakterwechsel). |

Ein Fehler in einem Hook wird in die Server-Konsole geschrieben und lässt nie einen Spieler im Creator hängen.

Beispiel: kein Creator in Handschellen.

```lua
function Open.CanOpen(src, mode)
    if Player(src).state.isCuffed then
        return false, 'Nicht, solange du gefesselt bist.'
    end
    return true
end
```

Beispiel: Start-Items und ein Tutorial für einen neuen Charakter.

```lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'new' then
        DI.AddItem(src, 'phone', 1)
        TriggerClientEvent('my_tutorial:start', src)
    end
end
```

Um Aussehen in einem eigenen System zu speichern, setze `Config.Appearance = 'own'` und ändere `Open.LoadLook` und `Open.SaveLook`: Lies und schreibe das Aussehen dort, wo du es haben willst. Der Zweig `'own'` jeder der beiden Funktionen ist zwei Zeilen lang.

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.OnOpen(mode)` | Der Creator hat sich auf dem Bildschirm dieses Spielers geöffnet. Standardmäßig verschwindet die Minimap (`Config.Scene.hideRadar`). Blende hier dein HUD aus. |
| `OpenClient.OnClose(mode, saved)` | Der Creator wurde geschlossen. |
| `OpenClient.Sync(system, stored, look)` | Übergibt ein gespeichertes Aussehen an dein Appearance-Script, nach dem Speichern und nachdem der Spieler ohne Speichern gegangen ist. Standardmäßig legen illenium-appearance und skinchanger den Datensatz selbst an. |
| `OpenClient.OnModelChanged(ped)` | Ein Wechsel des Geschlechts hat dem Spieler ein anderes Modell gegeben. Sag es hier deinem Inventar, wenn es vom neuen Ped wissen muss. |
| `OpenClient.OnSaved(mode, look)` | Ein Aussehen wurde gespeichert und liegt am Spieler an. Start-Items gehören in den Server-Hook. |

## Exports

```lua
-- Server: den Creator für einen Charakter öffnen, der ein Aussehen hat (ein
-- Schönheitschirurg, ein Menü). Speichern übernimmt die Änderungen, Escape stellt alles wieder her.
-- Gibt true zurück, oder false und den Grund: 'no_look' für einen Charakter ohne Aussehen,
-- das der Creator bearbeiten kann (gar keines oder ein Ped-Modell). Nimm für ihn OpenNew.
exports.di_charcreator:Open(source)

-- Server: dasselbe mit deiner eigenen Auswahl. Jede Option ist optional,
-- die Standardwerte stehen in Config.Edit.
exports.di_charcreator:Open(source, { lockGender = false, tattoos = true, cancel = true })

-- Server: der Creator eines neuen Charakters. Er startet bei null, auch für einen Charakter,
-- der ein Aussehen hat. Optionen: lockGender, tattoos, cancel, identity (die Datenseite).
exports.di_charcreator:OpenNew(source, { identity = false })

-- Server: den Creator eines Spielers ohne Speichern schließen und sein Aussehen wiederherstellen.
exports.di_charcreator:Close(source)

-- Server: ob der Spieler im Creator ist.
exports.di_charcreator:IsOpen(source)

-- Server: das gespeicherte Aussehen des Charakters im Format des Creators, oder nil.
local look = exports.di_charcreator:GetLook(source)

-- Server: ein geändertes Aussehen speichern, z. B. aus einem Kleidungsladen oder Tattoo-Studio.
-- Es durchläuft dieselben Prüfungen wie ein Aussehen aus dem Creator; das Geschlecht bleibt.
-- Gibt true, den gespeicherten Datensatz und den Speicher zurück ('illenium', 'esx_skin'
-- oder 'own'), oder false und einen Grund.
local ok, stored, system = exports.di_charcreator:SaveLook(source, look)

-- Server: was die Datenseite auf einem Server ohne Framework gespeichert hat, oder nil.
local identity = exports.di_charcreator:GetIdentity(source)

-- Client: ob der Creator auf dem Bildschirm dieses Spielers ist.
exports.di_charcreator:IsOpen()

-- Client: den Creator eines neuen Charakters anfordern. Die Funktion ist optional.
exports.di_charcreator:NewCharacter(function(saved) end)

-- Client: wieder anlegen, was das Script selbst anlegt (das ganze Aussehen mit
-- Config.Appearance 'own', Tattoos und den Haar-Fade neben einem ESX-Skin), zum Beispiel
-- nachdem ein anderes Script die Tattoos des Spielers entfernt hat.
exports.di_charcreator:ApplyLook()
```

`Open` und `OpenNew` geben `true` zurück, oder `false` und den Grund: `'already_open'`, `'not_loaded'`, `'dead'`, `'cannot_now'`, `'internal'` oder die Meldung deines `Open.CanOpen`. `Open.CanOpen` und die Todesprüfung gelten auch für die Exports und den Team-Befehl.

Das Client-Event `di_charcreator:client:newCharacter` tut dasselbe wie der Export `NewCharacter`, siehe [Deinen Creator ersetzen](./replacing-your-creator.md#ein-anderer-creator-oder-dein-eigenes-script).

Beispiel: ein Schönheitschirurg, der für den Besuch Geld nimmt. Das Geld wird genommen, wenn das Aussehen gespeichert wurde.

```lua
-- Dein Script, Serverseite: Der Spieler hat den Chirurgen benutzt.
exports.di_charcreator:Open(source, { tattoos = false })
```

```lua
-- server/open.lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'edit' then
        -- nimm den Preis mit den Geldfunktionen deines Frameworks
    end
end
```

## Das Aussehen

`Open.SaveLook`, `Open.OnSaved`, `GetLook` und `SaveLook` nutzen das eigene Format des Creators. `shared/formats.lua` wandelt es in die anderen Formate um und zurück.

| Feld | Inhalt |
|------|--------|
| `gender` | `0` männlich, `1` weiblich. |
| `parents` | `{ father, mother, faceSimilarity, skinSimilarity }`. Die Eltern sind Zahlen von 0 bis 45, die Ähnlichkeiten von 0 bis 1. |
| `eyeColor` | 0 bis 31. |
| `faceFeatures` | 20 Zahlen von -1 bis 1, in der Reihenfolge des Spiels. |
| `overlays` | `{ id = {...}, opacity = {...}, color = {...} }`, je 12 Einträge, in der Reihenfolge des Spiels (Unreinheiten, Bart, Augenbrauen, Alterung, Make-up, Rouge, Teint, Sonnenschäden, Lippenstift, Sommersprossen, Brusthaar, Körperunreinheiten). `id` -1 heißt keines. |
| `hair` | `{ style, color, highlight, fade }`. `fade` ist `{ collection, overlay }` oder fehlt. |
| `tattoos` | Eine Liste aus `{ collection, overlay, zone }`. `zone` ist `head`, `torso`, `leftArm`, `rightArm`, `leftLeg` oder `rightLeg`. |
| `clothing` | `{ components = {...}, props = {...} }`, je eine Liste aus `{ slot, id, texture }`. `id` ist die Nummer des Teils, wie das Spiel sie zählt. Der Creator hat keine Kleidungsseite und ändert das nicht: Es ist das, was das gespeicherte Aussehen enthielt, oder das Start-Outfit eines neuen Charakters. |

## Fades und Tattoos

`data/decorations.json` listet jeden Haar-Fade und jedes Tattoo auf, das der Creator anbietet. Der Server nimmt einen Fade oder ein Tattoo von einem Client nur an, wenn es auf dieser Liste steht. Die Datei ist also auch der Ort, um welche hinzuzufügen oder zu entfernen.

```json
{
  "collections": ["mpbeach_overlays", "mpbiker_overlays"],
  "fades": {
    "male": [[0, "FM_Hair_Fuzz"]],
    "female": [[0, "FM_Hair_Fuzz"]]
  },
  "tattoos": {
    "male": { "head": [[1, "MP_MP_Biker_Tat_009_M"]], "torso": [], "leftArm": [], "rightArm": [], "leftLeg": [], "rightLeg": [] },
    "female": { "head": [], "torso": [], "leftArm": [], "rightArm": [], "leftLeg": [], "rightLeg": [] }
  }
}
```

Jeder Eintrag ist `[Kollektion, Name]`: die Stelle der Kollektion in `collections`, gezählt ab 0, und der Name des Overlays in den Spieldateien. Um die Tattoos eines Addon-Pakets hinzuzufügen, setze seine Kollektion ans Ende von `collections` und seine Tattoos unter die Körperteile. Namen dürfen Buchstaben, Ziffern und `_` enthalten. Starte die Ressource nach einer Änderung neu.

Ein Charakter behält ein Tattoo, das von der Liste entfernt wurde, bis es im Creator abgenommen wird.

## Die Seite

Die Seite ist eine kleine Vue-App: `html/` enthält die fertigen Dateien, die das Spiel lädt, `web/` den Quellcode. Die Akzentfarbe, die Seiten und die Texte kommen aus `config.lua` und `locales/`, die meisten Änderungen brauchen also keinen neuen Build.

So änderst du die Seite selbst:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet die Seite in einem normalen Browser mit Beispieldaten und den Texten deiner Locale-Dateien. Hänge `?page=hair` an die Adresse, um eine Seite zu öffnen (`identity`, `heritage`, `hair`, `nose`, `lips`, `face`, `skin`, `tattoos`), `&lang=de` für eine Sprache und `&mode=edit` für den Creator eines bestehenden Charakters.

Die Schrift ist Barlow (SIL Open Font License), die Icons sind Font Awesome Free. Beides ist in der Seite enthalten.
