---
order: 4
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, nutze deine eigenen Symbole, hänge eigenen Code in Radial Menu ein und ändere das Menü selbst. Alles hier bleibt bearbeitbar, wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Was sie enthält |
|-------|-----------------|
| `config.lua` | Jede Einstellung und die Liste der Einträge. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache. |
| `client/open.lua` | Client-Hooks. |
| `client/actions.lua` | Die Aktionen, die die Einträge nennen: Fahrzeug, Kleidung, Behandlungen. |
| `images/` | Deine eigenen Symbole. |
| `html/`, `web/` | Das Menü und sein Quellcode. |

Das Script hat keinen Server-Teil: Das Menü bietet Aktionen an, und jede Aktion wird von dem Script geprüft, zu dem sie gehört.

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core, eine Einstellung dort gilt also für jedes Script von D.I-Store.

So fügst du eine Sprache hinzu:

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales['en']` zu `Locales['fr']` und übersetze die Texte. Behalte jedes `%s`.
3. Setze `Config.Locale = 'fr'`.

Das `label` eines Eintrags kann einen Text dieser Dateien nennen. So sind die Einträge übersetzt, die das Script mitbringt:

```lua
-- locales/de.lua
item_engine = 'Motor an / aus',

-- config.lua
{ id = 'engine', label = 'item_engine', icon = 'power-off', vehicle = 'driver', action = 'engine' },
```

Ein Label, das keinen Text nennt, wird so gezeigt, wie es ist.

## Deine eigenen Symbole

Jedes kostenlose [Font-Awesome](https://fontawesome.com/search?ic=free&s=solid)-Symbol (Solid) funktioniert über seinen Namen: `icon = 'car'`. Ein kostenloses Marken-Symbol funktioniert mit `fab` davor: `icon = 'fab fa-discord'`. Ein Pro-Symbol oder ein falsch geschriebener Name lädt nicht: Das Stück zeigt dann sein Label.

Für ein eigenes Bild:

1. Lege es in den Ordner `images`, zum Beispiel `images/garage.png`. Quadratisch, mindestens 80 x 80 Pixel, PNG oder SVG mit transparentem Hintergrund. Es wird mit 40 x 40 Pixeln gezeigt.
2. Nenne es im Eintrag: `icon = 'images/garage.png'`.
3. Starte die Ressource neu.

Weiße Bilder passen am besten: Ein Symbol ist weiß auf dem dunklen Ring und auf dem leuchtenden Stück. Eine Adresse, die mit `https://` beginnt, funktioniert auch. Ein Bild, das nicht lädt, zeigt stattdessen das Label.

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpen()` | Bevor sich das Menü öffnet, ein paar Mal pro Sekunde, während es offen ist, und wenn ein Eintrag gewählt wird. Gib `false` zurück, um es geschlossen zu halten oder zu schließen. Der Standard lehnt bewusstlose und gefesselte Spieler ab und bleibt zu, solange ein Fortschrittsbalken von ox_lib oder di_interact läuft. Ein Fehler darin schließt das Menü. |
| `OpenClient.HasKeys(vehicle)` | Bevor das Menü einen Motor startet. Gib `false` zurück, um abzulehnen. Der Standard fragt qbx_vehiclekeys, wenn es läuft. |
| `OpenClient.CanLock(vehicle)` | Ob **Ab- / aufschließen** für dieses Fahrzeug erscheint und funktioniert. Der Standard fragt qbx_vehiclekeys, wenn es läuft. Ohne Schlüssel-Script nur das Fahrzeug, in dem der Spieler sitzt oder das er zuletzt gefahren ist. |
| `OpenClient.SetLocked(vehicle, locked)` | Schließt das Fahrzeug ab (`true`) oder auf (`false`). Der Standard geht über qbx_vehiclekeys, wenn es läuft, sonst setzt er das Schloss des Spiels selbst. Rufe hier den Export oder das Event deines Schlüssel-Scripts auf. |
| `OpenClient.TargetLabel(kind, id, entity)` | Gibt zurück, wie die Mitte ein Ziel nennt: allein, solange nichts markiert ist, und als zweite Zeile eines Eintrags für dieses Ziel. `kind` ist `'player'` (`id` ist die Server-ID, `entity` der Ped) oder `'vehicle'` (`entity` ist das Fahrzeug). Gib `nil` zurück für keinen Text. |
| `OpenClient.OnSelect(item, ctx)` | Bevor ein Eintrag seine Arbeit tut. Gib `false` zurück, um ihn zu stoppen. Ein Fehler darin stoppt den Eintrag ebenfalls. |
| `OpenClient.OnOpen()` | Das Menü ist erschienen, zum Beispiel um dein HUD auszublenden. |
| `OpenClient.OnClose()` | Das Menü ist verschwunden. |

Ein Fehler in einem Hook oder in einer Funktion eines Eintrags erscheint einmal in der F8-Konsole, nicht bei jedem Aufruf.

Das Standard-`CanOpen` liest die State Bags `isDead`, `dead`, `isCuffed`, `isHandcuffed` und `handcuffed`, dann auf Qbox die Metadaten (`isdead`, `inlaststand`, `ishandcuffed`) oder auf ESX das Dead-Flag. Ergänze eine Zeile für ein Script, das etwas anderes nutzt:

```lua
function OpenClient.CanOpen()
    if exports.my_ambulance:IsDown() then return false end
    -- ... die Prüfungen, die das Script mitbringt
    return true
end
```

Genauso für dein Schlüssel-Script:

```lua
function OpenClient.HasKeys(vehicle)
    return exports.my_keys:HasKey(GetVehicleNumberPlateText(vehicle))
end

function OpenClient.CanLock(vehicle)
    return OpenClient.HasKeys(vehicle)
end

function OpenClient.SetLocked(vehicle, locked)
    TriggerServerEvent('my_keys:server:setLocked', NetworkGetNetworkIdFromEntity(vehicle), locked)
end
```

> [!NOTE]
> Das Standard-`TargetLabel` nennt einen Spieler nur mit seiner Server-ID. Den Namen, den ein Spieler in FiveM einstellt, kann jeder tragen. Zeige ihn also nicht so, als wäre er der Name des Charakters.

## Deine eigenen Aktionen

`OpenClient.Actions` in der `client/actions.lua` enthält die Funktionen, die die Einträge mit `action = '...'` nennen. Diese bringt das Script mit:

| Aktion | Werte nach `ctx` | Was sie tut |
|--------|------------------|-------------|
| `engine` | keine | Startet oder stoppt den Motor, als Fahrer. |
| `door` | die Tür: `0` vorne links, `1` vorne rechts, `2` hinten links, `3` hinten rechts, `4` Motorhaube, `5` Kofferraum | Öffnet oder schließt sie, als Fahrer. |
| `window` | das Fenster: `0` vorne links, `1` vorne rechts, `2` hinten links, `3` hinten rechts | Fährt es herunter oder hoch, als Fahrer. |
| `seat` | der Sitz: `-1` Fahrer, `0` Beifahrer, `1` hinten links, `2` hinten rechts | Setzt den Spieler dorthin. |
| `extra` | das Extra, `1` bis `14` | Schaltet es an oder aus, als Fahrer. |
| `clothing` | das Teil: `'hat'`, `'glasses'`, `'ear'`, `'watch'`, `'bracelet'`, `'mask'`, `'neck'`, `'bag'`, `'vest'`, `'top'`, `'pants'`, `'shoes'` | Legt es ab oder legt wieder an, was das Menü abgelegt hat. |
| `dress` | keine | Legt alles wieder an, was das Menü abgelegt hat. |
| `revive` | das Server-Event, das Item, das es braucht | Herzdruckmassage beim Spieler im Blick, dann das Server-Event mit seiner Server-ID. |
| `heal` | das Server-Event, die Art, das Item, das es braucht | Versorgen im Knien neben dem Spieler im Blick, dann das Server-Event mit seiner Server-ID und der Art. |

`revive` und `heal` passen zu einem Rettungsdienst-Script, dessen Aktionen Server-Events sind, wie esx_ambulancejob. Für dein eigenes:

```lua
{ id = 'revive', label = 'item_revive', icon = 'heart-pulse', target = 'player', jobs = { 'ambulance' },
  onDuty = true, action = 'revive', args = { 'my_ems:server:revive', 'medikit' } },
```

Füge deine eigenen Aktionen in dieselbe Datei ein:

```lua
function OpenClient.Actions.hazards(ctx)
    if not ctx.vehicle then return end
    local on = not Entity(ctx.vehicle).state.hazards
    Entity(ctx.vehicle).state:set('hazards', on, true)
    SetVehicleIndicatorLights(ctx.vehicle, 0, on)
    SetVehicleIndicatorLights(ctx.vehicle, 1, on)
end
```

```lua
-- config.lua
{ id = 'hazards', label = 'Warnblinker', icon = 'triangle-exclamation', vehicle = 'driver', action = 'hazards' },
```

Eine Aktion bekommt zuerst den [Kontext](./menu-items.md#der-kontext), dann die Werte aus den `args` des Eintrags:

```lua
-- { id = 'door0', label = 'item_door_front_left', action = 'door', args = { 0 } }
function OpenClient.Actions.door(ctx, door) ... end
```

## Exports

Alle Exports sind Client-Exports.

| Export | Bedeutung |
|--------|-----------|
| `exports.di_radialmenu:AddItem(item)` | Fügt einen Eintrag oder eine Liste von Einträgen hinzu. Gibt `true` zurück, wenn einer hinzugefügt wurde. Siehe [Einträge aus anderen Scripts](./menu-items.md#einträge-aus-anderen-scripts). |
| `exports.di_radialmenu:RemoveItem(id)` | Entfernt einen Eintrag, den die aufrufende Ressource hinzugefügt hat, über seine `id`. Gibt `true` zurück, wenn es ihn gab. |
| `exports.di_radialmenu:Open()` | Öffnet das Menü wie die Taste, für einen Klick. Gibt `false` zurück, wenn es geschlossen bleibt. |
| `exports.di_radialmenu:Close()` | Schließt das Menü. |
| `exports.di_radialmenu:IsOpen()` | `true`, solange das Menü auf dem Bildschirm ist. |
| `exports.di_radialmenu:SetDisabled(state)` | `true` schließt das Menü und hält es geschlossen, zum Beispiel während einer Zwischensequenz oder eines Minispiels. `false` erlaubt es wieder. Jede Ressource hat ihren eigenen Schalter: Das Menü ist wieder da, wenn jede Ressource, die es abgeschaltet hat, es wieder erlaubt hat oder gestoppt wurde. |
| `exports.di_radialmenu:IsDisabled()` | `true`, solange eine Ressource das Menü geschlossen hält. |

## Das Menü selbst

Das Menü ist eine kleine Webseite in `html/`. Ihr Quellcode liegt in `web/` (Vue 3, Tailwind CSS, Vite):

```bash
cd web
pnpm install
pnpm dev      # zeigt ein Beispielmenü im Browser
pnpm build    # schreibt das Ergebnis nach ../html
```

Im Browser probiert die Adresse die Einstellungen aus: `?count=8&active=2&level=0&lang=de&scale=1.2&accent=%23aa3344&dim=0&title=ID%2012`.
