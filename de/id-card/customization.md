---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, nutze dein eigenes Siegel, hänge eigenen Code in ID Card ein und ändere den Ausweis selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und auf dem Ausweis. |
| `server/open.lua` | Server-Hooks: eine zusätzliche Regel, bevor ein Ausweis gezeigt wird, die Lizenzen, was auf dem Ausweis steht, ein Callback pro gezeigtem Ausweis, die Prüfung auf tote Spieler. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor der Spieler seinen Ausweis anfordert, dein eigenes Foto, Callbacks beim Erscheinen und Verschwinden. |
| `images/` | Dein eigenes Siegel. |
| `html/`, `web/` | Der Ausweis und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D-I Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` zu `Locales.fr` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Der Ausweis nimmt seine Texte aus derselben Datei. Um deinen eigenen Staat auf den Ausweis zu schreiben, ändere `government` und `title`:

```lua
government = 'State of San Andreas',
title = 'Personalausweis',
```

## Dein eigenes Siegel

1. Lege ein quadratisches Bild in den Ordner `images`, zum Beispiel `images/my_seal.png`. Am besten eignet sich ein PNG mit transparentem Hintergrund, mindestens 166 x 166 Pixel.
2. Setze `Config.Look.seal = 'images/my_seal.png'`.
3. Starte die Ressource neu.

`Config.Look.seal = false` zeigt kein Siegel. Eine Adresse, die mit `https://` beginnt, geht auch.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanShow(src, mode)` | Bevor ein Ausweis gezeigt wird, nach allen eingebauten Prüfungen. `mode` ist `'show'` oder `'view'`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.GetLicenses(src)` | Gibt die Lizenzen des Spielers als `{ name = true }` zurück. Qbox und QBCore: die Metadaten `licences`. ESX: esx_license (oder die Tabelle `user_licenses`). Ändere ihn für dein eigenes Lizenzsystem. |
| `Open.BuildCard(src, card, player)` | Der Ausweis ist fertig und wird gleich gezeigt. Ändere oder ergänze, was auf ihm steht. `player` ist der Spieler von di_core. |
| `Open.OnShow(src, viewers, card, mode)` | Nachdem ein Ausweis gezeigt wurde, für deine Logs. `viewers` enthält die Server-IDs der anderen Spieler, die ihn sehen. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Dann wird kein Ausweis gezeigt. Ergänze hier die Prüfung deines Death-Scripts, wenn es eine eigene nutzt. |

### Die Tabelle des Ausweises

`Open.BuildCard` bekommt den Ausweis als Tabelle. Ändere eine Zeile, oder setze sie auf `nil` oder `false`, um sie auszublenden:

| Feld | Inhalt |
|------|--------|
| `card.firstName`, `card.lastName` | Texte. |
| `card.nationality`, `card.birthdate`, `card.job` | Texte. |
| `card.gender` | `'male'`, `'female'` oder ein beliebiger anderer Text. |
| `card.extra` | Die Zeile oben rechts: `{ key = 'id', value = '...' }`, oder eine eigene Zeile mit `{ label = '...', value = '...' }`. |
| `card.licenses` | Die Felder: `{ { icon = 'car', held = true }, ... }`. |

Beispiel: ein Visum-Level aus den Metadaten des Spielers in der Zeile oben rechts.

```lua
function Open.BuildCard(src, card, player)
    card.extra = { label = 'Visum-Level', value = tostring(player.metadata.visa or 1) }
end
```

Beispiel: kein Ausweis in Handschellen.

```lua
function Open.CanShow(src, mode)
    if Player(src).state.isCuffed then
        return false, 'Deine Hände sind gefesselt.'
    end
    return true
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanShow(mode)` | Bevor der Spieler seinen Ausweis anfordert. Gib `false` zurück, um es zu blockieren. |
| `OpenClient.GetPhoto(holder)` | Gib die Adresse eines Bildes zurück (`https://...` oder eine `data:`-URL), um es statt des Porträts aus dem Spiel als Foto zu nutzen. `holder` ist die Server-ID des Besitzers des Ausweises. Gib `nil` für den Standard zurück. |
| `OpenClient.OnShow(card)`, `OpenClient.OnHide()` | Ein Ausweis ist auf dem Bildschirm dieses Spielers erschienen oder verschwunden, zum Beispiel um dein HUD solange auszublenden. |

## Exports

```lua
-- Client: wie die Befehle, für ein Radialmenü oder eine Target-Option.
exports.di_idcard:ShowCard()
exports.di_idcard:ViewCard()
exports.di_idcard:HideCard()
exports.di_idcard:IsCardVisible()

-- Server: den Ausweis eines Spielers den Leuten neben ihm zeigen.
exports.di_idcard:ShowCard(source)

-- Server: ihn genau diesen Spielern zeigen, zum Beispiel dem Polizisten, der danach gefragt hat.
exports.di_idcard:ShowCard(source, { officerId })

-- Server: der Spieler sieht seinen eigenen Ausweis an.
exports.di_idcard:ViewCard(source)

-- Server: was auf dem Ausweis eines Spielers steht, für ein Polizei-Tablet oder dein eigenes Menü.
local card = exports.di_idcard:GetCard(source)
```

Die Server-Exports `ShowCard` und `ViewCard` geben `true` zurück, wenn der Ausweis gezeigt wurde, oder `false` und den Grund. Sie überspringen den Cooldown und `Config.Show.perViewer`. Die Prüfung auf tote Spieler, das Pflicht-Item und `Open.CanShow` gelten weiter. Mit einer Liste von Zuschauern misst das Script den Abstand nicht: Dein Script entscheidet, wer den Ausweis sieht.

## Der Ausweis

Der Ausweis ist eine kleine Vue-App: `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Farbe, Siegel, Position und Größe kommen aus der `config.lua`, die meisten Änderungen brauchen also keinen neuen Build.

Um den Ausweis selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` öffnet den Ausweis mit Beispieldaten in einem normalen Browser. Die Schriften sind Barlow und Allura (beide SIL Open Font License) und liegen dem Ausweis bei.
