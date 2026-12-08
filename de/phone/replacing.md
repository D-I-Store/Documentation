---
order: 1
---

# Dein Handy ersetzen

Phone ersetzt das Handy, das dein Server jetzt hat. Zwei Handys auf einem Server nutzen dasselbe Item, dieselbe Taste und denselben Befehl, und beide reagieren. Schalte das alte ab, bevor du `di_phone` startest.

## Qbox: npwd

Die offizielle Server-Vorlage von Qbox bringt npwd mit seiner Qbox-Bridge und zwei npwd-Apps mit. Stoppe alle in deiner `server.cfg`:

```bash
# ensure [npwd-apps]
# ensure qbx_npwd
# ensure npwd
```

Liegen sie in einem Ordner, der als Ganzes gestartet wird, nimm sie aus diesem Ordner heraus. Die Zeilen `set npwd:...`, `SCREENSHOT_BASIC_TOKEN` und `NPWD_AUDIO_TOKEN` der Vorlage liest nur npwd. Sie können bleiben oder weg.

Was npwd sonst noch nutzt:

- **ox_inventory:** Das Item `phone` öffnet npwd, siehe [Das Handy-Item](#das-handy-item). Ändere es, sonst macht das Item nichts.
- **qbx_vehicleshop:** Lässt den Käufer einen Fahrzeugtausch über eine npwd-Benachrichtigung bestätigen. Ohne npwd fragt es stattdessen in einem Dialog. Nichts zu ändern.
- **qbx_core:** `characterDataTables` in `qbx_core/config/server.lua` nennt die Tabellen von npwd, damit sie beim Löschen eines Charakters geleert werden. Ohne npwd schaden die Zeilen nicht.

> [!TIP]
> Qbox gibt jedem Charakter eine eigene Telefonnummer (`charinfo.phone`), und npwd zeigt diese Nummer. Setze `Config.Number.fromFramework = true` vor dem ersten Start, dann behält jeder Charakter seine bisherige Nummer. Siehe [Nummern](#nummern).

## QBCore: qb-phone

Das offizielle Server-Rezept von QBCore bringt qb-phone im Ordner `[qb]` mit, und seine `server.cfg` startet diesen ganzen Ordner (`ensure [qb]`). Verschiebe `qb-phone` in einen Ordner, der nicht gestartet wird, zum Beispiel `resources/[disabled]`, und starte den Server neu.

Was qb-phone sonst noch nutzt:

- **qb-inventory:** Das Item `phone` von QBCore lässt sich im Inventar-Fenster nicht benutzen, siehe [Das Handy-Item](#das-handy-item).
- **qb-policejob und qb-ambulancejob:** qb-policejob schickt Polizei-Meldungen und Mails an qb-phone, qb-ambulancejob schickt Mails. Eine Strafe von `/bill`, die der Spieler nicht sofort zahlen kann, wird zu einer Rechnung in qb-phone. Ohne qb-phone kommt nichts davon an.
- **qb-radialmenu:** Sein Eintrag **Give Contact Details** fragt qb-phone und tut ohne es nichts.
- **qb-weapons:** Schickt über qb-phone eine Mail, wenn eine Waffenreparatur fertig ist. Ohne qb-phone zeigt die Server-Konsole in diesem Moment einen Fehler. Die Reparatur selbst funktioniert.
- **qb-core:** Löscht die Tabellen von qb-phone mit einem Charakter. Ohne qb-phone schadet das nicht.

> [!TIP]
> QBCore gibt jedem Charakter eine eigene Telefonnummer (`charinfo.phone`), und qb-phone zeigt diese Nummer. Setze `Config.Number.fromFramework = true` vor dem ersten Start, dann behält jeder Charakter seine bisherige Nummer. Siehe [Nummern](#nummern).

## ESX

Die offizielle Vorlage von ESX Legacy bringt kein Handy mit. Hast du eines hinzugefügt (gcphone, esx_phone, qs-smartphone, lb-phone, ...), stoppe es in deiner `server.cfg` oder entferne seinen Ordner aus `resources`. Schau in seiner Dokumentation nach Ressourcen, die seine Exports brauchen, und schalte deren Handy-Teile ebenfalls ab.

ESX hat außerdem standardmäßig kein Item `phone`, siehe [Das Handy-Item](#das-handy-item).

## Andere Handy-Scripts

Schalte jedes andere Handy genauso ab: stoppe es, entferne sein Item und seine Taste, und prüfe, welche Ressourcen seine Exports aufrufen.

## Das Handy-Item

Standardmäßig braucht ein Spieler ein Item namens `phone` (`Config.Open.item`). Benutzt er es, holt er das Handy heraus oder steckt es weg. Mit `Config.Open.item = false` hat jeder Spieler ein Handy, ohne Item.

### ox_inventory

Das Item `phone` von ox_inventory (in `ox_inventory/data/items.lua`) ist für npwd gemacht: `consume = 0` lässt ox_inventory eine eigene Client-Aktion ausführen, die npwd umschaltet, und das Item kommt nie beim Handy an. Ersetze das Item durch:

```lua
['phone'] = {
    label = 'Phone',
    weight = 190,
    stack = false,
    close = true,
},
```

Starte danach ox_inventory und das Handy neu. Taste und Befehl funktionieren auch ohne diese Änderung.

### qb-inventory (QBCore)

QBCore hat schon ein Item `phone`, aber es ist mit `useable = false` markiert: Das Inventar-Fenster von qb-inventory benutzt es nicht, nur die Hotbar-Tasten tun es. Setze in `qb-core/shared/items.lua` in der Zeile von `phone` `useable = true` (und `shouldClose = true`, damit sich das Inventar schließt, wenn das Handy herauskommt):

```lua
phone = { name = 'phone', label = 'Phone', weight = 700, type = 'item', image = 'phone.png', unique = true, useable = true, shouldClose = true, description = 'Neat phone ya got there' },
```

Starte danach den Server neu. Taste und Befehl funktionieren auch ohne diese Änderung.

### ESX-Standardinventar

In deiner Datenbank:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('phone', 'Handy', 1, 0, 1);
```

Starte den Server danach neu: ESX liest seine Items beim Start.

### qs-inventory und andere

Lege ein Item `phone` so an, wie dein Inventar es beschreibt, oder trag den Namen deines Handy-Items in `Config.Open.item` ein. Das Handy meldet das Item über di_core bei deinem Framework als benutzbar an.

### Handys als Items mit Metadaten

Manche Server geben jedem Handy eine eigene Nummer auf dem Item. Das Handy führt eine Nummer pro Charakter, nicht pro Item. Um dein eigenes Item oder seine Metadaten zu prüfen, ändere `Open.HasPhone` (siehe [Anpassung](./customization.md#server-hooks)).

## Nummern

Jeder Charakter bekommt eine Nummer, sobald das Handy ihn zum ersten Mal lädt, und behält sie. Woher sie kommt, in dieser Reihenfolge:

1. Aus `Open.NewNumber` in `server/open.lua`, wenn du den Hook ausfüllst.
2. Mit `Config.Number.fromFramework = true`: aus der Nummer, die Qbox oder QBCore dem Charakter gegeben hat (`charinfo.phone`).
3. Eine zufällige freie Nummer aus `Config.Number.prefix` und `digits`.

Eine Nummer wird nie doppelt vergeben: Hat ein anderer Charakter sie schon, bekommt der Charakter stattdessen eine zufällige freie Nummer. Die Nummern von Qbox und QBCore haben zehn Ziffern, stelle also auch die Anzeige auf zehn Ziffern, zum Beispiel:

```lua
Config.Number.fromFramework = true
Config.Number.format = '###-###-####'
```

Eine Nummer, die nicht zum Format passt, erscheint als ihre Ziffern.

> [!IMPORTANT]
> Ein Charakter, der im Handy schon eine Nummer hat, behält sie. `fromFramework` und `Open.NewNumber` entscheiden nur die Nummer eines Charakters, den das Handy noch nicht kennt. Stelle sie vor dem ersten Start ein.

### Andere Scripts, die eine Nummer zeigen

Scripts, die die Nummer des Frameworks lesen (zum Beispiel der Kontakt einer [Lifeinvader](../lifeinvader/README.md)-Anzeige auf Qbox oder QBCore), zeigen nur mit `fromFramework = true` dieselbe Nummer wie das Handy. Sonst verweise sie mit dem Export auf die Nummer des Handys:

```lua
local number = exports.di_phone:GetPhoneNumber(source)  -- "555-0142", oder nil
```

Für di_lifeinvader ist das sein Hook `Open.GetPhoneNumber`:

```lua
function Open.GetPhoneNumber(src, player)
    return exports.di_phone:GetPhoneNumber(src)
end
```

## Was übernommen wird

- **Nummern:** auf Qbox und QBCore ja, mit `Config.Number.fromFramework = true` (siehe oben). Andere Handys führen ihre Nummern in eigenen Tabellen: Fülle `Open.NewNumber` aus, um sie dort zu lesen.
- **Kontakte, Nachrichten, Anrufe, Notizen, Fotos, Beiträge:** nein. Das Handy beginnt mit eigenen, leeren Tabellen. Die Daten des alten Handys bleiben in dessen Tabellen.
- **Geld auf der Bank:** ja. Die Bank-App zeigt das Bankkonto des Frameworks, jeder Spieler behält also sein Geld.
- **Fahrzeuge, Häuser und Jobs:** ja. Die Apps Übersicht und Fraktion lesen sie aus deinem Framework und deinen Scripts.

## Gelöschte Charaktere

Wird ein Charakter gelöscht, sollten seine Handydaten mitgehen. Sonst kann ein neuer Charakter die alten Kontakte, Notizen oder Fotos bekommen.

**Qbox:** qbx_core leert die Tabellen, die in `characterDataTables` (`qbx_core/config/server.lua`) stehen. Trag die Tabellen des Handys in diese Liste ein:

```lua
characterDataTables = {
    -- ... die Zeilen, die schon da sind
    {'di_phone_phones', 'identifier'},
    {'di_phone_contacts', 'owner'},
    {'di_phone_calls', 'owner'},
    {'di_phone_notes', 'owner'},
    {'di_phone_gallery', 'owner'},
    {'di_phone_bank', 'owner'},
    {'di_phone_faction', 'owner'},
    {'di_phone_radio', 'owner'},
    {'di_phone_picta_profiles', 'owner'},
    {'di_phone_squawk_profiles', 'owner'},
    {'di_phone_amora_profiles', 'owner'},
    {'di_phone_amora_reports', 'target'},
    {'di_phone_amora_reports', 'reporter'},
    {'di_phone_amora_blocks', 'a'},
    {'di_phone_amora_blocks', 'b'},
    {'di_phone_shade_members', 'owner'},
    {'di_phone_shade_messages', 'owner'},
},
```

**QBCore:** qb-core löscht einen Charakter aus einer festen Liste von Tabellen, und nur über deren Spalte `citizenid` (`playertables` in `qb-core/server/player.lua`). Die Tabellen des Handys nutzen andere Spalten, sie lassen sich dort also nicht eintragen. Jeder neue Charakter bekommt eine neue citizenid und erbt deshalb nie Daten des Handys. Die Zeilen eines gelöschten Charakters bleiben ohne Schaden in den Tabellen.

**ESX:** esx_multicharacter leert jede Tabelle mit einer Spalte `identifier` oder `owner` von selbst. Es sucht diese Tabellen beim Start, starte den Server also einmal neu, nachdem das Handy seine Tabellen angelegt hat. Meldungen und Sperren von Amora nutzen andere Spalten und bleiben: Ein neuer Charakter im selben Slot behält sie, bis das Team die Meldungen verwirft.
