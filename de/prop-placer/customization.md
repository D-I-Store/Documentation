---
order: 5
---

# Anpassung

Ändere die Texte, häng eigene Regeln in Prop Placer ein, nutze es aus anderen Scripts und lies seine Tabellen. Alles hier bleibt bearbeitbar, wenn die Ressource verschlüsselt ist.

## Was bearbeitbar bleibt

| Datei | Was darin steht |
|-------|-----------------|
| `config.lua` | Jede Einstellung, siehe [Konfiguration](./configuration.md). |
| `categories.lua` | Die Kategorien und Props des Menüs, siehe [Kategorien](./configuration.md#kategorien). |
| `locales/en.lua`, `locales/de.lua` | Die Texte. |
| `server/open.lua` | Server-Hooks: Regeln vor dem Öffnen, dem Setzen und dem Benutzen von Türen, die Prüfung auf Tod, Bezahlung, Erstattungen, das Log. |
| `client/open.lua` | Client-Hooks: eine Regel vor dem Öffnen, die Prüfung auf Tod, Öffnen und Schließen, Benachrichtigungen, der Tür-Hinweis, das Target. |
| `html/`, `web/` | Die Menü-Seite und ihr Quellcode. Bau sie in `web/` mit `pnpm install` und `pnpm build`. |

## Texte

`Config.Locale` wählt die Datei in `locales/`. `'auto'` (der Standard) folgt der Sprache von di_core. Ein Text, der in der deutschen Datei fehlt, kommt aus der englischen.

| Schlüssel | Wo sie erscheinen |
|-----------|-------------------|
| `msg_...` | Die Ablehnungen und Meldungen des Servers, gezeigt über `OpenClient.Notify`. |
| `menu_...`, `dlg_...` | Die Zeilen, Titel und Dialoge des Menüs. |
| `door_...` | Der Tür-Hinweis. |
| `info_...` | Hinweise des Editors, zum Beispiel nach einem Export. |
| `log_...` | Die Namen der Aktionen im Log. |

Die Namen der Kategorien und ihrer Props stehen in der `categories.lua` (`label = { en, de }`). Eine im Spiel angelegte Kategorie hat einen einfachen Namen.

## Server-Hooks

`server/open.lua`. Ein Hook läuft geschützt: Ein Fehler wird in der Serverkonsole genannt und das Script läuft weiter. Eine gescheiterte Prüfung zählt als "nein", eine gescheiterte Zahlung als "nicht bezahlt".

| Hook | Wann er läuft | Rückgabe | Standard |
|------|---------------|----------|----------|
| `Open.CanOpen(src, mode, zone)` | Bevor sich der Editor öffnet, nach den eingebauten Prüfungen (`Config.Staff.access`, oder eine Zone, in der der Spieler steht und die er einrichten darf). `mode` ist `'staff'` oder `'player'`. `zone` ist im Spielermodus der Schlüssel der Zone, sonst `nil`. | `false` lehnt ab. Ein zweiter Wert kann einen `msg_`-Schlüssel nennen, ohne ihn sieht der Spieler `msg_no_access`. | `true` |
| `Open.CanPlace(src, prop, zone)` | Nur im Spielermodus, einmal für jedes neue Prop. Er läuft nach allen eingebauten Prüfungen (Rechte, Kategorien und Suche, Form der Zone, Reichweite, Grenzen) und vor jeder Bezahlung. `prop` ist `{ model, category, pos, rot, price }`. `model` ist bei einem reinen Licht `nil`, `category` bei einem gesuchten oder eingetippten Prop. `price` ist `{ money, account }`, `{ item }` oder `{ free = true }`. `zone` ist `{ key, label, origin, shape, bucket, owner, limits, count, counts, categories, search, prices, refund }`, wobei `owner` `true` ist, wenn `src` die Zone besitzt. | `false` lehnt ab, optional mit `msg_`-Schlüssel. | `true` |
| `Open.CanUseDoor(src, door, allowed)` | Ein Spieler will eine eingebaute Tür ab- oder aufschließen, und wenn der Server entscheidet, wem er den Hinweis einer Tür zeigt. `door` ist `{ id, prop, model, pos, label, locked, zone }` (`zone` ist der Schlüssel der Zone oder `nil`). `allowed` ist die eingebaute Antwort. | Die endgültige Antwort, `true` oder `false`. Alles andere behält `allowed`. | `allowed` |
| `Open.IsDead(src)` | Bei jeder Anfrage und jede Sekunde für Spieler mit offenem Editor. | `true` bei tot oder am Boden. Ein Fehler zählt als tot. | Gesundheit des Peds, die State Bags `isDead` und `dead`, die Metadaten `isdead` und `inlaststand` von Qbox. |
| `Open.TakePayment(src, price, reason)` | Ein Spieler setzt ein Prop, das etwas kostet. `price` ist `{ money, account }` oder `{ item }`. | Genau `true`, wenn bezahlt. | `DI.RemoveItem(src, item, 1)` oder `DI.RemoveMoney(src, account, money, reason)`. |
| `Open.Refund(src, price, reason)` | Geld oder ein Item geht an einen Spieler zurück, der online ist: ein entferntes Prop, eine entfernte Zone, ein neuer Besitzer mit `'refund'`, eine Auszahlung beim Login. Gleicher `price` wie oben. | Genau `true`, wenn gegeben. Bei allem anderen wartet sie auf den nächsten Login des Spielers. | `DI.AddItem(src, item, 1)` oder `DI.AddMoney(src, account, money, reason)`. |
| `Open.Log(src, action, data)` | Etwas hat sich geändert. Siehe unten. | Wird ignoriert. | Konsole und Webhook, siehe unten. |

Beispiel: Eine Razzia der Polizei darf jede Tür öffnen.

```lua
function Open.CanUseDoor(src, door, allowed)
    if DI.HasJob(src, { police = 3 }) then return true end
    return allowed
end
```

`Open.CanUseDoor` läuft nicht für Türen, die ox_doorlock gehören. ox_doorlock prüft die selbst.

`Open.TakePayment` läuft für jedes neue Prop einer Anfrage, das etwas kostet, bevor etwas gespeichert wird. Scheitert eine Zahlung, kommen die schon genommenen Zahlungen über `Open.Refund` zurück und nichts wird gesetzt. Gibt der Hook etwas anderes als `true` zurück, sieht der Spieler `msg_no_money` oder `msg_no_item`. Wirft der Hook einen Fehler, sieht der Spieler `msg_payment_failed`.

> [!IMPORTANT]
> `Open.TakePayment` und `Open.Refund` müssen genau `true` zurückgeben. Ein Hook, der das Geld nimmt und nichts zurückgibt, zählt als nicht bezahlt, und eine Erstattung, die nichts zurückgibt, wird als `lost` geloggt.

### Das Log

`Open.Log(src, action, data)` bekommt jede Änderung. `src` ist `nil`, wenn ein anderes Script sie über einen Export gemacht hat.

| `action` | Was passiert ist |
|----------|------------------|
| `place`, `update`, `remove` | Props wurden gesetzt, geändert oder entfernt. |
| `moveTo` | Props sind in ein anderes Projekt gewandert. |
| `group` | Eine Gruppe wurde angelegt, geändert oder aufgelöst. |
| `project` | Ein Projekt wurde angelegt, geändert, veröffentlicht, dupliziert oder gelöscht. |
| `snapshot` | Ein Schnappschuss wurde gespeichert oder wiederhergestellt. |
| `revert` | Eine einzelne Änderung wurde aus dem Verlauf zurückgenommen. |
| `door` | Eine Tür wurde angelegt, geändert oder entfernt. |
| `door_toggle` | Ein Spieler hat eine Tür ab- oder aufgeschlossen. |
| `zone` | Eine Zone wurde angelegt, geändert, bekam einen Besitzer oder wurde entfernt. |
| `category` | Eine Kategorie wurde im Spiel angelegt, geändert oder gelöscht. |
| `hide` | Ein Map-Objekt wurde ausgeblendet oder wieder gezeigt. |
| `ymap` | Ein Export, ein Import, ein Zurückholen, eine entfernte Datei oder ein Neuladen. |
| `lost` | Eine Erstattung konnte nicht gegeben werden. `data` enthält den Identifier, den Preis und den Grund. |
| `payout` | Eine gespeicherte Erstattung wurde beim Login ausgezahlt. |

Der Standard schreibt `lost` rot in die Konsole, mit `Config.Debug` jede Zeile, und jede Zeile an einen Discord-Webhook, wenn einer gesetzt ist:

```bash
set di_propplacer_webhook "https://discord.com/api/webhooks/..."
```

Trag das in die `server.cfg` ein, nie in die `config.lua`: Die `config.lua` erreicht jedes Spiel. Die Zeilen werden gesammelt und alle 5 Sekunden geschickt, 15 Zeilen pro Nachricht, als Nutzer `Prop Placer`. Eine Zeile wird nach 130 Zeichen abgeschnitten, und höchstens 500 Zeilen warten. Ersetze `Open.Log` für dein eigenes Log-System.

## Client-Hooks

`client/open.lua`. Ein Hook, der einen Fehler wirft, wird in der F8-Konsole genannt, und der Editor macht weiter, als hätte er mit seinem Standard geantwortet.

| Hook | Wann er läuft | Rückgabe | Standard |
|------|---------------|----------|----------|
| `OpenClient.CanOpen(mode)` | Bevor sich der Editor öffnet. `mode` ist `'staff'` oder `'player'`. Rechte und Zonen prüft der Server selbst. | `false` lehnt ab. | `true` |
| `OpenClient.IsDead()` | Vor dem Öffnen und alle 500 ms, solange der Editor offen ist. | `true` bei tot oder am Boden. | Ped tot, die State Bags `isDead` und `dead`, die Metadaten `isdead` und `inlaststand` von Qbox. |
| `OpenClient.OnOpen(mode)` | Der Editor hat sich geöffnet, zum Beispiel um dein HUD auszublenden. | Wird ignoriert. | Nichts. |
| `OpenClient.OnClose()` | Der Editor hat sich geschlossen. | Wird ignoriert. | Nichts. |
| `OpenClient.Notify(message, kind)` | Jede Meldung: Ablehnungen, Exporte, Erstattungen, Türen. `kind` ist `'info'`, `'success'` oder `'error'`. | Wird ignoriert. | `DI.Notify` |
| `OpenClient.ShowPrompt(text, entity)` | Der Tasten-Hinweis einer Tür erscheint. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. | Wird ignoriert. | `DI.ShowTextUI` |
| `OpenClient.HidePrompt()` | Der Tasten-Hinweis verschwindet. | Wird ignoriert. | `DI.HideTextUI` |
| `OpenClient.DoorPrompt(door, key)` | Der Text des Hinweises und der Target-Option einer Tür. `door` ist `{ id, label, locked }`, `key` ist die Bezeichnung der Taste (`nil` beim Target). | Der Text. | `[E] Büro: Tür aufschließen`, ohne Taste beim Target. |
| `OpenClient.UseTarget()` | Mit `Config.Doors.interaction = 'auto'`: Target-Option oder Tasten-Hinweis. | `true` für das Target. | Was `Config.Interaction` von di_core sagt (`UseTarget()`): der Tasten-Hinweis, solange di_interact installiert ist, sonst `true`, wenn di_core eine Target-Ressource gefunden hat. |

Beispiel: nicht in Handschellen.

```lua
function OpenClient.CanOpen(mode)
    return not LocalPlayer.state.isCuffed
end
```

## Server-Exports

Alle Exports laufen auf dem Server. Bis Prop Placer bereit ist, gibt jeder `nil`, `false` oder eine leere Liste zurück.

### Zonen

| Export | Rückgabe | Was er macht und prüft |
|--------|----------|------------------------|
| `CreateZone(data)` | Der Schlüssel oder `nil` | Legt eine Zone an oder aktualisiert die Zone mit demselben Schlüssel (ihr Besitzer bleibt). `data` hat die Felder einer [Zone](./decorating.md#zonen). `label`, `origin` und `shape` sind Pflicht. `origin` ist ein `vector4`, ein `vector3` (Blickrichtung 0) oder eine Tabelle `{ x, y, z, h }` (oder `w` für die Blickrichtung). `owner` lässt sich nur bei einer neuen Zone setzen. Bei einer bestehenden Zone fallen die weggelassenen Felder auf ihre Standards zurück: Für einzelne Felder nimm `UpdateZone`. Eine Zone aus `Config.Zones` lässt sich so nicht ändern. |
| `UpdateZone(key, data)` | `true` oder `false` | Ändert einzelne Felder einer Zone, die im Spiel oder von einem Script angelegt wurde. Weggelassene Felder bleiben. `categories = false` leert die Liste (wieder jede Kategorie). `key` und `owner` ändern sich so nicht (dafür gibt es `SetZoneOwner`). Eine Zone aus `Config.Zones` wird nur in der `config.lua` geändert. |
| `RemoveZone(key, keepProps)` | `true` oder `false` | Entfernt eine Zone, auch eine aus `Config.Zones` und eine, die aus `Config.Zones` genommen wurde (nicht geladen). Bearbeiter in der Zone werden hinausgeschickt. `keepProps = true`: Die Props werden ein Team-Projekt `<Label> (zone)` (oder `(zone 2)` und so weiter) mit Weltpositionen. Ihre Türen behalten den Filter `doors` der Zone als Zugriff, oder `{ admin = true }`, wenn er leer war. Sonst entscheidet `Config.Player.zoneRemoved` über Erstattungen. |
| `SetZoneAccess(key, kind, filter)` | `true` oder `false` | `kind` ist `'build'` oder `'doors'`. Der Filter muss gültig sein. Bearbeiter, die nicht mehr einrichten dürfen, werden hinausgeschickt. Ein neuer Filter `doors` erreicht die Hinweise der Türen und ox_doorlock sofort. |
| `SetZoneOwner(key, identifier)` | `true` oder `false` | Der Besitzer, höchstens 80 Zeichen, oder `nil` für keinen. Gab es vorher einen Besitzer, entscheidet `Config.Player.ownerChange`, was mit den Props passiert. Mit `nil` werden die Props des alten Besitzers immer mit Erstattung entfernt. Die Türen in der Zone folgen dem neuen Besitzer sofort, auch in ox_doorlock. |
| `SetZoneOrigin(key, coords, heading)` | `true` oder `false` | Verschiebt die Zone: `coords` ist ein `vector3`, ein `vector4` oder eine Tabelle. `heading` fällt zurück auf `coords.w` oder `coords.h`, dann auf die alte Blickrichtung. Die Props folgen. |
| `SetZoneBucket(key, bucket)` | `true` oder `false` | Der Routing-Bucket (0 bis 2147483647). Bearbeiter in einem anderen Bucket werden mit `msg_session_ended` hinausgeschickt. |
| `GetZone(key)` | Eine Tabelle oder `nil` | `{ key, label, origin, shape, bucket, owner, limits, count, counts, categories, search, prices, refund, build, doors, source, persistent }`. `owner` ist der Identifier, `count` die Zahl der Props, `counts` pro Kategorie. |
| `GetZoneProps(key)` | Eine Liste | Die Props der Zone mit Weltpositionen, jedes mit seinem `owner`. |
| `OpenDecorate(src, key)` | `true` oder `false` | Öffnet den Spielermodus für diese Zone. Prüft, dass der Spieler geladen ist und die Zone einrichten darf (Besitzer oder Filter `build`). Es prüft nicht, wo der Spieler steht, und auch nicht `Open.CanOpen`. |

### Props und Türen

| Export | Rückgabe | Was er macht und prüft |
|--------|----------|------------------------|
| `CreateProp(data, target)` | Ein Prop oder `nil` | Setzt ein Prop in ein Projekt (`target` ist die Nummer des Projekts) oder eine Zone (`target` ist der Schlüssel der Zone). `data`: `model`, `pos` (`vector3` oder Tabelle, Weltposition), optional `rot` (ein Quaternion `{ x, y, z, w }`), `kind` (`'object'` oder `'light'`), `light`, `dims`, `collision`, `frozen`, `invisible`, `lod` (1–5000), `owner` (höchstens 80 Zeichen). Prüft `Config.Models` (mit `allowOnly` muss das Modell auf der Liste oder in einer Kategorie stehen) und `Config.Limits.props`. Das Prop zählt zur ersten Kategorie, die sein Modell hat. Es prüft nicht die Reichweite, die Form der Zone, die Grenzen von Projekt oder Zone oder ein gesperrtes Projekt, und nimmt keine Bezahlung. |
| `RemoveProp(id)` | `true` oder `false` | Entfernt ein Prop und seine Tür. Keine Erstattung. |
| `GetProp(id)` | Ein Prop oder `nil` | Mit seinem `owner`. |
| `SetDoorState(id, locked)` | `true` oder `false` | Schließt eine Tür und ihr Paar ab oder auf. Bei einer Tür von ox_doorlock über ox_doorlock. |
| `IsDoorLocked(id)` | `true`, `false` oder `nil` | `nil`, wenn es die Tür nicht gibt. |
| `GetDoors()` | Eine Liste | Jede Tür, sortiert nach Nummer. |

Ein Prop, wie die Exports es zurückgeben:

| Feld | Bedeutung |
|------|-----------|
| `id` | Die Nummer des Props. |
| `project` | Die Nummer seines Projekts. |
| `kind` | `'object'` oder `'light'`. |
| `model`, `hash` | Der Modellname und sein Hash. |
| `pos`, `rot` | Weltposition und Drehung (ein Quaternion). |
| `dims` | Die Box des Modells, wenn bekannt. |
| `group` | Die Nummer der Gruppe oder `nil`. |
| `collision`, `frozen`, `invisible`, `lod`, `light` | Seine Optionen. |
| `door` | Die Nummer seiner Tür oder `nil`. |
| `rev` | Steigt mit jeder Änderung. |
| `owner` | Der Identifier des Besitzers (`GetProp`, `GetZoneProps`). |

Eine Tür: `{ id, prop, model, pos, pair, label, locked, distance, autoLock, ox }`. `prop` ist `nil` bei einer Tür der Map. `model` ist der Hash des Modells. `ox` ist `true`, wenn die Tür ox_doorlock gehört.

Beispiel:

```lua
local key = exports.di_propplacer:CreateZone({
    key = 'shop_24_7',
    label = '24/7 Strawberry',
    origin = { x = 25.7, y = -1347.3, z = 29.5, h = 270.0 },
    shape = { type = 'box', size = { x = 12.0, y = 10.0, z = 5.0 } },
    build = { jobs = { shop247 = 2 } },
    doors = { jobs = { shop247 = 0 } },
    prices = 'free',
})
```

## Client-Exports

| Export | Rückgabe | Was er macht |
|--------|----------|--------------|
| `IsEditing()` | `true` oder `false` | Ob der Editor offen ist. |
| `CloseEditor()` | - | Schließt den Editor und sagt es dem Server. |

## Events

Lokale Server-Events, für deine eigenen Scripts mit `AddEventHandler`:

| Event | Argumente | Wann |
|-------|-----------|------|
| `di_propplacer:placed` | Eine Liste von Props | Props wurden gesetzt (Menü, Einfügen, Import, Schnappschuss, `CreateProp`). |
| `di_propplacer:changed` | Eine Liste mit einem Prop | Ein Prop wurde im Editor, durch Rückgängig oder aus dem Verlauf verschoben oder geändert. Ein neuer Besitzer der Zone und eine verschobene Zone senden kein Event. |
| `di_propplacer:removed` | Eine Liste von Prop-Nummern | Props wurden entfernt. |
| `di_propplacer:doorState` | `id`, `locked` | Eine Tür wurde ab- oder aufgeschlossen: von einem Spieler, im Tür-Menü, durch automatisches Abschließen, über `SetDoorState` oder von ox_doorlock. Es kommt einmal für jede Tür, deren Zustand sich geändert hat, bei einem Paar also zweimal. |

```lua
AddEventHandler('di_propplacer:doorState', function(id, locked)
    print(('door %d is now %s'):format(id, locked and 'locked' or 'open'))
end)
```

## Die Tabellen

Prop Placer legt diese Tabellen beim ersten Start an. Der Server lädt sie beim Start und hält sie im Speicher, damit er sie nie lesen muss, während sich Spieler bewegen. Ändere sie nur, solange `di_propplacer` gestoppt ist. Solange es läuft, nutze die Exports.

| Tabelle | Was darin steht |
|---------|-----------------|
| `di_propplacer_projects` | Projekte: `id`, `name`, `kind` (`staff` oder `zone`), `zone`, `state` (`draft`, `live`, `exported`), `visible`, `locked`, `bucket`, `created_by`, `updated_at`. |
| `di_propplacer_props` | Props: `id`, `project`, `kind`, `model`, `hash`, `x`, `y`, `z`, `qx`, `qy`, `qz`, `qw`, `dims`, `grp`, `collision`, `frozen`, `invisible`, `lod`, `light`, `room`, `owner`, `paid`, `category`, `ymap`, `rev`, `created_by`, `updated_at`. Props einer Zone speichern ihre Position relativ zum Ursprung der Zone. |
| `di_propplacer_groups` | Gruppen: `id`, `project`, `name`. |
| `di_propplacer_ymaps` | Geschriebene Dateien: `name`, `project`, `entities`, `at`, `loaded`. |
| `di_propplacer_history` | Änderungen: `id`, `project`, `prop`, `action`, `data_before`, `data_after`, `actor`, `actor_name`, `at`. |
| `di_propplacer_snapshots` | Schnappschüsse: `id`, `project`, `name`, `data` (das ganze Projekt als JSON), `props`, `at`. |
| `di_propplacer_doors` | Türen: `id`, `prop`, `model`, `x`, `y`, `z`, `heading`, `pair`, `label`, `access`, `locked`, `auto_lock`, `distance`, `ox_id`. |
| `di_propplacer_hides` | Ausgeblendete Map-Objekte: `id`, `project`, `hash`, `x`, `y`, `z`, `radius`. |
| `di_propplacer_zones` | Zonen: `zone_key`, `label`, `ox`, `oy`, `oz`, `oh`, `shape`, `bucket`, `build`, `doors`, `owner`, `limits`, `categories`, `search`, `prices`, `refund`, `source`, `persistent`. |
| `di_propplacer_categories` | Im Spiel angelegte Kategorien: `id`, `label`, `access`, `price`, `props` (JSON), `sort`, `created_by`, `updated_at`. |
| `di_propplacer_payouts` | Erstattungen, die auf den nächsten Login eines Spielers warten: `id`, `identifier`, `amount`, `account`, `item`, `reason`, `at`. |

### Charakter-Identifier

Für ein Script, das Charaktere löscht: Diese Spalten enthalten einen Charakter-Identifier (den Wert von `DI.GetIdentifier` aus di_core, auf Qbox die citizenid):

| Tabelle | Spalte | Was tun, wenn ein Charakter gelöscht wird |
|---------|--------|-------------------------------------------|
| `di_propplacer_zones` | `owner` | `SetZoneOwner(key, nil)` aufrufen, oder `RemoveZone`. |
| `di_propplacer_props` | `owner` | Die Einrichtung des Spielers in Zonen. Entferne sie mit `RemoveProp` oder lass sie dem Besitzer der Zone. |
| `di_propplacer_props` | `created_by` | Wer das Prop gesetzt hat. Team-Props zählen darüber für `Config.Limits.perPlayer`. |
| `di_propplacer_payouts` | `identifier` | Erstattungen, die auf diesen Charakter warten. Lösch die Zeilen. |
| `di_propplacer_projects` | `created_by` | Wer das Projekt angelegt hat. Nur zur Information. |
| `di_propplacer_categories` | `created_by` | Wer die Kategorie angelegt hat. Nur zur Information. |
| `di_propplacer_history` | `actor` | Wer eine Änderung gemacht hat. Nur zur Information. Alte Zeilen verschwinden nach `Config.History.days`. |

Identifier können auch in JSON-Spalten stecken: in den `identifiers`-Listen der Filter in `di_propplacer_zones.build`, `di_propplacer_zones.doors`, `di_propplacer_doors.access` und `di_propplacer_categories.access`, und in den Props in `di_propplacer_snapshots.data`.
