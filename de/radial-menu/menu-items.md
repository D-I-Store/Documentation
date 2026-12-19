---
order: 2
---

# Menü-Einträge

Die Einträge des Menüs sind die Liste `Config.Items` in der `config.lua`. Ein Eintrag ist ein Stück des Rings, im Uhrzeigersinn von oben. Andere Scripts fügen eigene Einträge mit einem Export hinzu.

## Ein Eintrag

```lua
{ id = 'wave', label = 'Winken', icon = 'hand', command = 'e wave' },
```

| Feld | Bedeutung |
|------|-----------|
| `id` | Ein eigener Name, eindeutig in seinem Menü. |
| `label` | Der Text in der Mitte: dein eigener Text, der Name eines Textes in `locales/` oder eine Funktion `function(ctx) ... end`, die eines der beiden zurückgibt. |
| `description` | Eine zweite Zeile unter dem Label, in denselben Formen. Optional. |
| `icon` | Ein kostenloses [Font-Awesome](https://fontawesome.com/search?ic=free&s=solid)-Symbol über seinen Namen, zum Beispiel `'car'` (`'fa-solid fa-car'` geht auch), oder eine Marke als `'fab fa-discord'`. Oder dein eigenes Bild, zum Beispiel `'images/my_icon.png'`. Siehe [Deine eigenen Symbole](./customization.md#deine-eigenen-symbole). |
| `items` | Eine Liste von Einträgen wie diesem: Der Eintrag öffnet ein Untermenü. |

Ein Eintrag ohne Symbol zeigt sein Label im Ring, ebenso ein Eintrag, dessen Symbol nicht lädt.

Eine Funktion als `description` zeigt, wie etwas gerade ist. Sie läuft bei jedem Öffnen des Menüs. Mit der Aktion `hazards` aus [Deine eigenen Aktionen](./customization.md#deine-eigenen-aktionen):

```lua
{ id = 'hazards', label = 'Warnblinker', icon = 'triangle-exclamation', vehicle = 'driver', action = 'hazards',
  description = function(ctx)
      return Entity(ctx.vehicle).state.hazards and 'state_on' or 'state_off'
  end },
```

## Was ein Eintrag tut

Gib einem Eintrag eines dieser Felder:

| Feld | Was läuft |
|------|-----------|
| `event` | Ein Client-Event: `TriggerEvent(event, ...)`. |
| `serverEvent` | Ein Server-Event: `TriggerServerEvent(serverEvent, ...)`. |
| `command` | Ein Befehl, wie im Chat getippt, ohne den Schrägstrich. `{target}` wird zur Server-ID des Spielers im Blick, oder zur Netzwerk-ID bei einem Eintrag für ein Fahrzeug. |
| `export` | Ein Export einer anderen Ressource, geschrieben als `'ressource:Name'`. |
| `action` | Eine Funktion oder der Name einer Funktion in der `client/actions.lua`. Siehe [Deine eigenen Aktionen](./customization.md#deine-eigenen-aktionen). |
| `args` | Eine Liste von Werten für das Event, das Server-Event, den Export oder die Aktion, zum Beispiel `{ 'front', 2 }`. |

```lua
{ id = 'duty', label = 'Dienst an / aus', icon = 'user-clock', serverEvent = 'my_jobs:toggleDuty' },
{ id = 'show', label = 'Ausweis zeigen', icon = 'address-card', export = 'di_idcard:ShowCard' },
{ id = 'stretcher', label = 'Trage', icon = 'bed', event = 'my_ems:stretcher', args = { 'spawn' } },
```

> [!WARNING]
> Ein Menü-Eintrag ist keine Berechtigung. Ein Spieler kann jedes Server-Event auch ohne das Menü auslösen. Das Script, dem das Event gehört, muss den Spieler deshalb selbst prüfen: seinen Job, seinen Abstand, seinen Zustand. Die Bedingungen unten entscheiden nur, was das Menü zeigt.

## Wann ein Eintrag erscheint

Alle Bedingungen sind optional. Ein Eintrag erscheint, wenn jede seiner Bedingungen erfüllt ist.

| Feld | Der Eintrag erscheint |
|------|-----------------------|
| `jobs` | Mit einem dieser Jobs: `'police'`, `{ 'police', 'sheriff' }` oder `{ police = 0, ambulance = 2 }` (Job zu niedrigstem Rang). |
| `minGrade` | Ab diesem Rang, für die ersten beiden Formen von `jobs` und `gangs`. |
| `gangs` | In einer dieser Gangs, in denselben Formen. Gangs gibt es auf Qbox. |
| `onDuty = true` | Nur im Dienst. |
| `vehicle = true` | In einem Fahrzeug. |
| `vehicle = 'driver'` | Als Fahrer eines Fahrzeugs. |
| `vehicle = false` | Zu Fuß. |
| `target = 'player'` | Solange der Spieler einen anderen Spieler in der Nähe ansieht. |
| `target = 'vehicle'` | Solange der Spieler ein Fahrzeug in der Nähe ansieht, das nicht das eigene ist. |
| `resource` | Solange diese Ressource läuft, zum Beispiel `'di_idcard'`. |
| `canShow` | Wenn diese Funktion `true` zurückgibt: `canShow = function(ctx) ... end`. |
| `disabled` | `true` oder eine Funktion, die `true` zurückgibt: Das Stück erscheint ausgegraut und lässt sich nicht wählen. |

Ein Untermenü ohne sichtbaren Eintrag wird ausgeblendet. Gibt es gar keinen Eintrag, öffnet sich das Menü nicht.

Der Spieler bewegt sich weiter, während das Menü offen ist. Deshalb werden die Bedingungen eines Eintrags und der Einträge über ihm in dem Moment noch einmal geprüft, in dem er gewählt wird: Ein Eintrag des Fahrzeug-Menüs tut nichts mehr, sobald der Spieler ausgestiegen ist, und ein Eintrag mit Ziel tut nichts mehr, sobald das Ziel weg ist.

```lua
{
    id = 'police', label = 'Polizei', icon = 'shield-halved', jobs = { 'police' }, onDuty = true,
    items = {
        { id = 'radar', label = 'Radar', icon = 'gauge-high', vehicle = 'driver', event = 'my_police:radar' },
        { id = 'cone', label = 'Pylone aufstellen', icon = 'triangle-exclamation', vehicle = false, command = 'cone' },
    },
},
```

## Einträge für einen Spieler oder ein Fahrzeug

Mit `target` erscheint ein Eintrag nur, solange der Spieler einen Spieler oder ein Fahrzeug in der Nähe ansieht. Wie nah und wie genau, steht in [`Config.Target`](./configuration.md#der-spieler-und-das-fahrzeug-im-blick). Die Einträge eines Untermenüs bekommen das Ziel des Eintrags über ihnen.

Die Mitte nennt das Ziel unter dem Label: `ID 12` für einen Spieler, das Kennzeichen für ein Fahrzeug. Ist nichts markiert, nennt sie nur das Ziel. Ändere diesen Text mit [`OpenClient.TargetLabel`](./customization.md#client-hooks).

Ein Event, ein Server-Event oder ein Export eines solchen Eintrags bekommt die ID im Blick als ersten Wert, vor `args`:

| Ziel | Erster Wert |
|------|-------------|
| `'player'` | Die Server-ID dieses Spielers. |
| `'vehicle'` | Die Netzwerk-ID dieses Fahrzeugs. `0` für ein Fahrzeug, das es nur auf diesem Client gibt. |

```lua
-- police:server:cuff bekommt die Server-ID des Spielers im Blick.
{ id = 'cuff', label = 'Festnehmen', icon = 'handcuffs', target = 'player', jobs = { 'police' },
  onDuty = true, serverEvent = 'police:server:cuff' },

-- /bill 12 für den Spieler mit der Server-ID 12.
{ id = 'bill', label = 'Rechnung', icon = 'file-invoice-dollar', target = 'player', command = 'bill {target}' },
```

Das Server-Event muss die ID prüfen, die es bekommt: dass der Spieler den Job hat und dass die beiden wirklich nebeneinander stehen.

## Der Kontext

Eine Funktion eines Eintrags (`label`, `description`, `action`, `canShow`, `disabled`) bekommt eine Tabelle:

| Feld | Inhalt |
|------|--------|
| `ctx.vehicle` | Das Fahrzeug, in dem der Spieler sitzt, oder `nil`. |
| `ctx.seat` | Sein Sitz darin: `-1` Fahrer, `0` Beifahrer, `1` hinten links, `2` hinten rechts. |
| `ctx.player` | Die Server-ID des Spielers im Blick, oder `nil`. |
| `ctx.playerPed` | Der Ped dieses Spielers. |
| `ctx.targetVehicle` | Das Fahrzeug im Blick, oder `nil`. |
| `ctx.args` | Die `args` des Eintrags. Nur bei `action`. |

```lua
{ id = 'plate', label = 'Kennzeichen lesen', icon = 'magnifying-glass', target = 'vehicle',
  action = function(ctx)
      DI.Notify(GetVehicleNumberPlateText(ctx.targetVehicle))
  end },
```

## Die Einträge, die das Script mitbringt

### Fahrzeug

| Eintrag | Erscheint | Was er tut |
|---------|-----------|------------|
| **Motor an / aus** | Als Fahrer, nicht auf einem Fahrrad | Startet oder stoppt den Motor. Zum Starten braucht es den Schlüssel, siehe [`OpenClient.HasKeys`](./customization.md#client-hooks). Die zweite Zeile sagt **An** oder **Aus**. |
| **Tempomat** | Als Fahrer, nicht auf einem Fahrrad, Boot oder Luftfahrzeug | Hält die Geschwindigkeit, die das Fahrzeug gerade hat, ab etwa 10 km/h vorwärts. Gas geben fährt eine Weile schneller. Bremsen, die Handbremse, ein Unfall, ein ausgehender Motor oder das Verlassen des Sitzes schalten ihn aus. di_hud zeigt seine Leuchte. |
| **Ab- / aufschließen** | In einem Fahrzeug, wenn der Spieler es abschließen darf | Schließt das Fahrzeug ab oder auf, die Lichter blinken und es piept. Wer darf: [`OpenClient.CanLock`](./customization.md#client-hooks). Die zweite Zeile sagt **Abgeschlossen** oder **Offen**. |
| **Warnblinker** | Als Fahrer, nicht auf einem Fahrrad | Schaltet beide Blinker an oder aus. |
| **Türen** | Als Fahrer | Öffnet oder schließt eine Tür, die Motorhaube oder den Kofferraum, angeordnet wie das Fahrzeug von oben. Es erscheinen nur die Türen, die das Fahrzeug hat, jede mit **Offen** oder **Zu**. |
| **Fenster** | Als Fahrer | Fährt ein Fenster herunter oder hoch, das Fahrerfenster oben, dann im Uhrzeigersinn. Es erscheinen nur die Fenster, die das Fahrzeug hat, jedes mit **Oben** oder **Unten**. |
| **Sitze** | In einem Fahrzeug | Setzt den Spieler auf einen anderen Sitz, wenn er frei ist und das Fahrzeug langsam genug fährt ([`Config.SeatChangeSpeed`](./configuration.md#sitz-wechseln)). Es erscheinen nur die Sitze, die das Fahrzeug hat, der eigene Sitz ist ausgegraut. |
| **Extras** | Als Fahrer | Schaltet ein Extra des Fahrzeugs an oder aus, zum Beispiel einen Lichtbalken oder einen Dachträger. Es erscheinen nur die Extras, die das Fahrzeug hat, jedes mit **An** oder **Aus**. Die Schäden am Fahrzeug bleiben, wie sie sind. |

### Am Fahrzeug, zu Fuß

**Fahrzeug** erscheint, solange der Spieler ein Fahrzeug in der Nähe ansieht ([`Config.Target`](./configuration.md#der-spieler-und-das-fahrzeug-im-blick)).

| Eintrag | Erscheint | Was er tut |
|---------|-----------|------------|
| **Ab- / aufschließen** | Wenn der Spieler es abschließen darf | Wie im Fahrzeug, mit dem Funkschlüssel in der Hand. |
| **Kofferraum**, **Motorhaube** | Wenn das Fahrzeug eine hat | Öffnet oder schließt sie. Nicht, solange das Fahrzeug abgeschlossen ist. Die zweite Zeile sagt **Offen** oder **Zu**. |
| **Im Kofferraum verstecken** | Wenn der Kofferraum Platz hat ([`Config.Trunk`](./configuration.md#der-kofferraum)) | Öffnet die Klappe eines offenen Fahrzeugs und legt den Spieler hinein. Drinnen öffnet **Aus dem Kofferraum** oder `E` zuerst die Klappe und bringt ihn dann heraus. |

### Sprache, Emotes und Interaktion

| Eintrag | Erscheint | Was er tut |
|---------|-----------|------------|
| **Sprachreichweite** | Solange `pma-voice` läuft | Schaltet zur nächsten Sprachreichweite, wie seine eigene Taste (`F11`). Die zweite Zeile nennt die Reichweite: **Flüstern**, **Normal** oder **Rufen**. |
| **Emotes** | Zu Fuß, solange scully_emotemenu, rpemotes oder dpemotes läuft | Öffnet das Emote-Menü (`/emotemenu`). |
| **Interaktion** | Für den Spieler im Blick, solange `qbx_police` läuft | Ausrauben, Entführen, Abführen, Fesseln / lösen, Ins Fahrzeug setzen, Aus dem Fahrzeug holen. qbx_police prüft jede Aktion: Ausrauben braucht erhobene Hände oder einen bewusstlosen Spieler, Fesseln braucht Handschellen. |

### Kleidung

Erscheint auf den Freemode-Modellen. Jedes Teil sagt in seiner zweiten Zeile, was ein Klick tut: **Ablegen** oder **Wieder anlegen**. Ein Teil, das der Spieler nicht trägt und das das Menü nicht abgelegt hat, ist ausgegraut.

| Eintrag | Was er ablegt |
|---------|---------------|
| **Hut**, **Brille** | Den Hut oder Helm, die Brille. |
| **Maske** | Die Maske. |
| **Oberteil** | Jacke, Hemd und Unterhemd, bis auf die nackten Arme. |
| **Hose**, **Schuhe** | Die Hose, die Schuhe. |
| **Accessoires** | Ein Untermenü: Ohrringe, Kette oder Schal, Uhr, Armband, Tasche, Weste. |
| **Alles wieder anziehen** | Legt alles wieder an, was das Menü abgelegt hat. |

Die Werte für "nichts" und die Animationen stehen in [`Config.Clothing`](./configuration.md#kleidung).

### Ausweis

| Eintrag | Erscheint | Was er tut |
|---------|-----------|------------|
| **Ausweis zeigen** | Solange `di_idcard` läuft | Zeigt den Ausweis den Leuten neben dem Spieler. |
| **Eigenen Ausweis ansehen** | Solange `di_idcard` läuft | Zeigt den Ausweis nur dem Spieler. |

### Polizei und Rettungsdienst

Die Job-Menüs der Polizei- und Rettungsdienst-Scripts, die ein Server schon nutzt. Jedes erscheint nur, solange sein Script läuft und der Spieler den Job hat (`police` oder `ambulance`) und im Dienst ist. Das Job-Script prüft den Spieler noch einmal: Das Menü bietet nur an. Trage weitere Jobs in `jobs` ein, wenn sie dasselbe Script nutzen, zum Beispiel `{ 'police', 'sheriff' }`.

| Script | Einträge |
|--------|----------|
| `qbx_police` (Qbox) | Fesseln / lösen, Abführen, Ins Fahrzeug setzen, Aus dem Fahrzeug holen, Durchsuchen, Ins Gefängnis, Zustand prüfen (mit qbx_ambulancejob) für den Spieler im Blick. Objekte zu Fuß: Pylone, Absperrung, Straßenschild, Zelt, Flutlicht, Nagelband, Objekt entfernen. Notrufknopf. |
| `esx_policejob` (ESX) | Fesseln / lösen, Abführen, Ins Fahrzeug setzen, Aus dem Fahrzeug holen (für den Spieler im Blick). |
| `qbx_ambulancejob` (Qbox) | Zustand prüfen, Wiederbeleben, Wunden versorgen, Abführen (mit qbx_police) für den Spieler im Blick, Notrufknopf. |
| `esx_ambulancejob` (ESX) | Wiederbeleben, Kleine Wunden versorgen, Schwere Wunden versorgen, Ins Fahrzeug setzen (für den Spieler im Blick). |

- Die Einträge für qbx_police und qbx_ambulancejob lösen die eigenen Client-Events dieser Scripts aus. Diese wirken auf den Spieler, der dem Polizisten oder Sanitäter am nächsten steht, wie in qbx_radialmenu.
- Die Einträge für esx_policejob lösen seine Server-Events mit der Server-ID des Spielers im Blick aus.
- Für esx_ambulancejob läuft die Animation in den [Aktionen `revive` und `heal`](./customization.md#deine-eigenen-aktionen) des Menüs: 13,5 Sekunden Herzdruckmassage oder 10 Sekunden Versorgen im Knien, beides kann der Spieler abbrechen. Danach bekommt sein Server-Event die Server-ID des Spielers im Blick. Vor der Animation braucht der Spieler ein Medikit (Wiederbeleben, schwere Wunden) oder einen Verband (kleine Wunden). esx_ambulancejob nimmt das Item auf dem Server (ab ESX Legacy 1.16).

Entferne einen Eintrag aus `Config.Items`, um ihn aus dem Menü zu nehmen. Die Labels sind Texte in `locales/`.

Am Ende von `Config.Items` stehen Beispiele, die du einschaltest, indem du die zwei Striche vor ihren Zeilen entfernst: der Abschleppdienst und das Taxameter von qbx_towjob und qbx_taxijob sowie der Straßenverkauf von qbx_drugs. Ihre Texte stehen schon in `locales/`.

## Mehr Einträge, als der Ring fasst

Ein Ring fasst `Config.Menu.maxSlots` Stücke, standardmäßig 8. Gibt es mehr Einträge zu zeigen, wird das letzte Stück zu **Mehr** und enthält den Rest. Fasse Einträge, die zusammengehören, in einem Untermenü zusammen, damit der erste Ring kurz bleibt.

## Einträge aus anderen Scripts

Ein anderes Script fügt seine Einträge auf dem Client hinzu:

```lua
exports.di_radialmenu:AddItem({
    id = 'my_garage',
    label = 'Garage',
    icon = 'warehouse',
    event = 'my_garage:open',
})
```

- `AddItem` nimmt einen Eintrag oder eine Liste von Einträgen, mit den Feldern dieser Seite. Es gibt `true` zurück, wenn ein Eintrag hinzugefügt wurde.
- Ein Eintrag mit einer `id`, die dieselbe Ressource schon hinzugefügt hat, ersetzt den alten.
- Hinzugefügte Einträge kommen nach den Einträgen aus `Config.Items`.
- Ein Bild in `icon` wird in der Ressource gesucht, die den Eintrag hinzugefügt hat. Sie muss die Datei in ihrer `fxmanifest.lua` unter `files` aufführen.
- `exports.di_radialmenu:RemoveItem('my_garage')` entfernt ihn wieder. Eine Ressource entfernt nur ihre eigenen Einträge. Stoppt eine Ressource, verschwinden ihre Einträge mit ihr.

Füge die Einträge erneut hinzu, wenn `di_radialmenu` neu startet:

```lua
local function addItems()
    exports.di_radialmenu:AddItem({ id = 'my_garage', label = 'Garage', icon = 'warehouse', event = 'my_garage:open' })
end

AddEventHandler('onClientResourceStart', function(resource)
    if resource == 'di_radialmenu' then addItems() end
end)

if GetResourceState('di_radialmenu') == 'started' then addItems() end
```

Alle Exports stehen unter [Anpassung](./customization.md#exports).
