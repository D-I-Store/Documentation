---
order: 2
---

# Deinen Creator ersetzen

Dein Framework öffnet einen eigenen Creator, wenn ein Charakter neu ist. Diese Seite sagt dir, was du abschaltest, damit sich an seiner Stelle Character Creator öffnet. Bestehende Charaktere brauchen nichts: Für sie öffnet sich der Creator über den [Team-Befehl](./configuration.md#bestehende-charaktere-und-der-team-befehl) oder einen [Export](./customization.md#exports).

## Wie ein neuer Charakter den Creator bekommt

Der Creator eines neuen Charakters öffnet sich auf einem von drei Wegen:

| Weg | Wer ihn nutzt |
|-----|---------------|
| Ein Client-Event aus `Config.NewCharacter.events` wird ausgelöst | Qbox und QBCore: `qb-clothes:client:CreateFirstCharacter` steht schon auf der Liste. |
| Das Client-Event `di_charcreator:client:newCharacter` wird ausgelöst oder `exports.di_charcreator:NewCharacter()` aufgerufen | ESX nach den Änderungen unten und deine eigenen Scripts. |
| Ein Charakter lädt ganz ohne gespeichertes Aussehen (`Config.NewCharacter.openOnLoad`) | Qbox, QBCore, ESX ohne esx_identity und Standalone. Das fängt auch den Spieler auf, der in seinem ersten Creator die Verbindung verloren hat. |

Der Server öffnet den Creator eines neuen Charakters nur, wenn dieser Charakter kein gespeichertes Aussehen hat. Ein Charakter mit Aussehen bleibt unberührt, egal wer fragt. Das gilt auch für ein Aussehen, das der Creator nicht bearbeiten kann, etwa ein Ped-Modell aus illenium-appearance.

Solange der Creator eines neuen Charakters offen ist, steht der Spieler in einem eigenen Routing-Bucket (`Config.NewCharacter.privateBucket`), kann ihn nicht mit Escape verlassen (`Config.NewCharacter.cancel`) und trägt das [Start-Outfit](./configuration.md#das-start-outfit).

## Qbox

Auf Qbox gehören die Aussehen illenium-appearance, und illenium-appearance öffnet auch seinen Creator, wenn qbx_core meldet, dass ein Charakter neu ist. Nimm diesen einen Handler heraus:

1. Öffne `illenium-appearance/client/framework/qb/main.lua`.
2. Suche diesen Block und lösche ihn, oder setze `--` vor jede seiner Zeilen:

```lua
RegisterNetEvent("qb-clothes:client:CreateFirstCharacter", function()
    QBCore.Functions.GetPlayerData(function(pd)
        PlayerData = pd
        setClientParams()
        InitializeCharacter(Framework.GetGender(true))
    end)
end)
```

3. Starte deinen Server neu.

Sonst ändert sich nichts. illenium-appearance behält seine Kleidungsläden, Friseure und Tattoo-Studios und legt das Aussehen weiterhin an, wenn ein Charakter beitritt. Character Creator schreibt das Aussehen im Format von illenium-appearance in die Tabelle `playerskins`.

qbx_core meldet nur ein einziges Mal, dass ein Charakter neu ist. Ein Spieler, der den Server mitten in seinem ersten Creator verlässt, bekommt ihn deshalb beim nächsten Beitritt wieder: Der Creator öffnet sich auch für einen Charakter, der ganz ohne Aussehen lädt (`Config.NewCharacter.openOnLoad`).

Ein Aussehen aus illenium-appearance kann mehr enthalten, als die Seiten des Creators anbieten: einen Hautton von anderen Eltern als das Gesicht, einen dritten Elternteil, die Variante einer Frisur, ein dunkler gestochenes Tattoo. Der Creator zeigt das an und behält es, solange der Spieler den Teil nicht ändert, zu dem es gehört.

qbx_core fragt beim Erstellen des Charakters nach Name, Geburtsdatum und Geschlecht, die Datenseite bleibt also aus. Der Creator startet mit dem Geschlecht, das qbx_core gespeichert hat. Wählt der Spieler im Creator das andere, wird das Geschlecht des Charakters beim Speichern angepasst. Setze `Config.NewCharacter.lockGender = true`, damit das Geschlecht des Charakters bleibt.

> [!NOTE]
> Lässt du den Handler drin, öffnen sich beide Creator gleichzeitig.

## QBCore

Auf QBCore gehören die Aussehen qb-clothing, und qb-clothing öffnet seinen Creator, wenn ein Charakter neu ist. Ohne qb-apartments fordert qb-multicharacter ihn mit dem Client-Event `qb-clothes:client:CreateFirstCharacter` an. Mit qb-apartments setzt qb-spawn den neuen Charakter in die erste Wohnung, und qb-interior löst dort dasselbe Event aus. Nimm den Handler von qb-clothing heraus:

1. Öffne `qb-clothing/client.lua`.
2. Suche diesen Handler (etwa in Zeile 1016) und lösche den ganzen Block bis zu seinem schließenden `end)`, oder setze `--` vor jede seiner Zeilen:

```lua
RegisterNetEvent('qb-clothes:client:CreateFirstCharacter', function()
    QBCore.Functions.GetPlayerData(function(pData)
        ...
    end)
end)
```

3. Starte deinen Server neu.

Sonst ändert sich nichts. qb-clothing behält seine Kleidungsläden, Friseure und Outfits und legt das Aussehen weiterhin an, wenn ein Charakter beitritt. Character Creator schreibt das Aussehen im Format von qb-clothing in die Tabelle `playerskins`. Was ein qb-clothing-Skin nicht fassen kann (Tattoos, der Haar-Fade, die Stärke eines Overlays, der zweite Haarton, fünf Overlays, Sommersprossen im Stil 0), liegt im eigenen Speicher des Scripts und wird nach qb-clothing wieder angelegt, siehe [Was ein qb-clothing-Skin nicht fassen kann](./README.md#was-ein-qb-clothing-skin-nicht-fassen-kann).

Der Creator öffnet sich dort, wo der neue Charakter gespawnt ist, und der Spieler bleibt dort, wenn er sich schließt. Mit qb-apartments ist das in der Wohnung. Wenn die Kamera dort in eine Wand ragt, setze `Config.Scene.location.new` auf einen festen Ort, siehe [Die Szene und die Kamera](./configuration.md#die-szene-und-die-kamera).

qb-multicharacter meldet nur ein einziges Mal, dass ein Charakter neu ist. Wie auf Qbox öffnet sich der Creator deshalb auch für einen Charakter, der ganz ohne Aussehen lädt (`Config.NewCharacter.openOnLoad`).

qb-multicharacter fragt beim Erstellen des Charakters nach Name, Geburtsdatum und Geschlecht, die Datenseite bleibt also aus. Der Creator startet mit diesem Geschlecht. Wählt der Spieler im Creator das andere, wird `charinfo.gender` des Charakters sofort angepasst, damit qb-clothing das richtige Modell lädt. Setze `Config.NewCharacter.lockGender = true`, damit das Geschlecht des Charakters bleibt.

> [!NOTE]
> Lässt du den Handler drin, öffnen sich beide Creator gleichzeitig.

### QBCore mit illenium-appearance

Läuft illenium-appearance auf QBCore, ist es der Speicher (`Config.Appearance = 'auto'` wählt es vor qb-clothing). Nimm denselben Handler heraus wie auf Qbox, in `illenium-appearance/client/framework/qb/main.lua`, siehe [Qbox](#qbox). Läuft qb-clothing daneben weiter, nimm auch seinen Handler heraus.

## ESX mit esx_skin

Auf ESX gehören die Aussehen esx_skin, und esx_skin öffnet sein Menü für einen Charakter ohne Skin. Zwei kleine Änderungen ersetzen es.

### esx_skin

1. Öffne `esx_skin/client/main.lua` und suche den Handler von `esx_skin:playerRegistered`.
2. Ersetze diese zwei Zeilen:

```lua
exports['skinchanger']:LoadSkin({ sex = 0 })
Menu:Saveable(nil, nil, nil, true)
```

durch diese eine:

```lua
TriggerEvent('di_charcreator:client:newCharacter')
```

### esx_multicharacter

Nur wenn du esx_multicharacter nutzt:

1. Öffne `esx_multicharacter/client/modules/multicharacter.lua` und suche `Multicharacter:LoadSkinCreator`.
2. Ersetze diesen Block:

```lua
TriggerEvent("esx_skin:openSaveableMenu", function()
    Multicharacter.finishedCreation = true
end, function()
    Multicharacter.finishedCreation = true
end)
```

durch diesen:

```lua
TriggerEvent('di_charcreator:client:newCharacter', function()
    Multicharacter.finishedCreation = true
end)
```

Die Funktion, die du übergibst, wird aufgerufen, sobald der Creator geschlossen ist. So spawnt esx_multicharacter den Charakter mit dem neuen Aussehen.

### Was ESX speichert

Das Aussehen wird über den Export von esx_skin gespeichert, esx_skin prüft es also und hält seinen Cache aktuell. Die Kleidungsläden von esx_skin und jedes Script, das `users.skin` liest, funktionieren weiter. Tattoos und der Haar-Fade gehören nicht zu einem ESX-Skin: Character Creator hält sie in seinem eigenen Speicher und legt sie wieder an, nachdem skinchanger den Spieler eingekleidet hat.

esx_identity fragt vor dem Aussehen nach Name, Geburtsdatum und Geschlecht, die Datenseite bleibt also aus. Ohne esx_identity erscheint die Datenseite und schreibt `firstname`, `lastname`, `dateofbirth` und `sex` so, wie esx_identity es tut. Dann meldet niemand einen neuen Charakter. Der Creator öffnet sich deshalb, wenn ein Charakter ohne Skin lädt (`Config.NewCharacter.openOnLoad`), und die Änderung an esx_skin oben ist nicht nötig.

ESX hält Vor- und Nachnamen in Spalten mit 16 Buchstaben. Auf ESX ist ein Name der Datenseite deshalb nie länger (`Config.Identity.name.esxMax`).

## ESX mit illenium-appearance

Läuft illenium-appearance auf ESX, beantwortet es die Events von esx_skin. Beide Änderungen stehen in `illenium-appearance/client/framework/esx/compatibility.lua`:

1. Ersetze im Handler von `esx_skin:playerRegistered`

```lua
InitializeCharacter(Framework.GetGender(true))
```

durch

```lua
TriggerEvent('di_charcreator:client:newCharacter')
```

2. Ersetze im Handler von `esx_skin:openSaveableMenu`

```lua
InitializeCharacter(Framework.GetGender(true), onSubmit, onCancel)
```

durch

```lua
TriggerEvent('di_charcreator:client:newCharacter', onSubmit)
```

Das Aussehen wird dann im Format von illenium-appearance in `users.skin` geschrieben.

## Ein Charakter pro Spieler

Statt eines Auswahlbildschirms kann jeder Spieler einen Charakter haben, der beim Beitritt von selbst lädt ([`Config.Characters`](./configuration.md#ein-charakter-pro-spieler)). Mit `enabled = 'auto'` schaltet sich das ein, sobald die eigene Auswahl deines Frameworks aus ist:

| Framework | Ausschalten | Außerdem |
|-----------|-------------|----------|
| Qbox | In `config/client.lua` von qbx_core `characters.useExternalCharacters = true` setzen. | Den Handler von illenium-appearance herausnehmen, wie unter [Qbox](#qbox) beschrieben. Mit `characters.startingApartment = true` setzt qbx_properties einen neuen Charakter nach dem Creator ins Hotel und fordert dann noch einmal einen Creator an: Ohne diesen Handler antwortet nur Character Creator, und der lässt einen fertigen Charakter in Ruhe. |
| QBCore | `ensure qb-multicharacter` aus deiner `server.cfg` entfernen, oder den Ordner aus `resources` nehmen. | Den Handler von qb-clothing herausnehmen, wie unter [QBCore](#qbcore) beschrieben. qb-spawn und qb-apartments öffnen sich nur über qb-multicharacter und bleiben still. |
| ESX | esx_multicharacter und esx_identity stoppen: ihre `ensure`-Zeilen entfernen oder sie in einen Ordner verschieben, den deine `server.cfg` nicht startet, etwa `[disabled]`. | Den Ordner von esx_multicharacter in `resources` lassen. Dann behält es_extended die IDs `char1:license`, und bestehende Charaktere bleiben, wo sie sind. |

Die Datenseite kommt dann auf jedem Framework vor dem Creator: Vorname, Nachname, Herkunft und Geburtsdatum. Das Geschlecht wählt der Spieler im Creator. Bestehende Charaktere laden wie sie sind und sehen die Datenseite nie.

## Standalone

Nichts abzuschalten. `Config.Appearance = 'auto'` findet kein Appearance-Script, das Script speichert die Aussehen also selbst, und `Config.NewCharacter.openOnLoad = 'auto'` öffnet den Creator, wenn ein Charakter ohne Aussehen lädt. Zuerst kommt die Datenseite. Das Script legt dem Spieler das gespeicherte Aussehen bei jedem Beitritt und nach jedem Respawn an.

## Ein anderer Creator oder dein eigenes Script

Jeder Creator lässt sich auf dieselbe Weise ersetzen: Suche die Stelle, an der er sich für einen neuen Charakter öffnet, und löse dort das Event aus.

```lua
-- Client: den Creator eines neuen Charakters anfordern.
TriggerEvent('di_charcreator:client:newCharacter')

-- Client: dasselbe, und weitermachen, sobald der Creator geschlossen ist.
exports.di_charcreator:NewCharacter(function(saved)
    -- saved ist true, wenn ein Aussehen gespeichert wurde, und false, wenn der Server den
    -- Creator nicht geöffnet hat (der Charakter hat schon ein Aussehen) oder der Spieler
    -- ihn ohne Speichern verlassen hat
end)
```

Löst dein Framework für einen neuen Charakter ein eigenes Client-Event aus, kannst du auch dessen Namen in `Config.NewCharacter.events` eintragen und musst gar keinen Code ändern. Eine Funktion als erstes Argument des Events wird aufgerufen, sobald der Creator geschlossen ist.

So öffnest du den Creator eines neuen Charakters vom Server aus, auch für einen Charakter, der schon ein Aussehen hat:

```lua
exports.di_charcreator:OpenNew(source)
```

## Wenn der Charakter fertig ist

`Open.OnSaved` in `server/open.lua` läuft, wenn ein Aussehen gespeichert wurde. Hier gehört hin, was auf einen neuen Charakter folgt: ein Spawn, Start-Items, ein Tutorial.

```lua
function Open.OnSaved(src, look, mode, identity)
    if mode == 'new' then
        DI.AddItem(src, 'phone', 1)
        TriggerClientEvent('my_tutorial:start', src)
    end
end
```

Alle Hooks findest du unter [Anpassung](./customization.md#server-hooks).

## Prüfe es

1. Erstelle einen neuen Charakter. Nur Character Creator öffnet sich, mit dem Start-Outfit.
2. Baue ein Aussehen und drücke **Charakter erstellen**.
3. Verlasse den Server und tritt mit diesem Charakter wieder bei. Er sieht aus, wie du ihn gebaut hast, und der Creator öffnet sich nicht noch einmal.
4. Besuche einen Kleidungsladen oder einen Friseur deines Appearance-Scripts. Er zeigt das Aussehen, das der Creator gespeichert hat.
