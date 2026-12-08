---
order: 2
---

# Konfiguration

Alle Einstellungen des Tablets stehen in `config.lua`: wie es geöffnet wird, die Abteilungen und ihre Apps, die Ränge, das Strafgesetzbuch, die Lizenzen, die Fahndungsfotos und die Grenzen. Jede Option hat dort auch einen Kommentar.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache des Tablets. `'auto'` folgt `Config.Locale` von di_core, oder nenne eine Datei aus `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Schreibt in die Konsole, was das Script macht, und das Standard-`Open.Log` schreibt jede Aktion. Lass es auf einem Live-Server aus. |
| `Config.RequireDuty` | `true` | Ein Mitglied muss im Dienst sein, um das Tablet zu benutzen. `false`: im und außer Dienst gleich. |
| `Config.Currency` | `'$'` | Steht vor jedem Betrag, wie in `$ 1,500`. |

## Das Tablet öffnen

```lua
Config.Open = {
    item = 'tablet',
    command = 'tablet',
    key = false,
    animation = true,
    prop = {
        model = 'prop_cs_tablet',
        dict = 'amb@code_human_in_bus_passenger_idles@female@tablet@base',
        name = 'base',
        bone = 60309,
        offset = vec3(0.03, 0.002, -0.0),
        rotation = vec3(10.0, 160.0, 0.0),
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `item` | Das Item, das ein Mitglied braucht und benutzt, um das Tablet zu öffnen. `false`: kein Item nötig. Siehe [Items](./items.md). |
| `command` | Der Befehl, der das Tablet öffnet und schließt. `false`: kein Befehl. |
| `key` | Die Standardtaste, zum Beispiel `'F6'`. `false`: keine Taste, bis der Spieler eine festlegt. Spieler können so oder so unter **Einstellungen > Tastenbelegung > FiveM** eine Taste belegen. |
| `animation` | Der Charakter hält ein Tablet in den Händen, solange es offen ist. |
| `prop` | Das Objekt in den Händen und die Animation: `model`, das Animations-`dict` und `name`, der Knochen `bone`, an dem es sitzt (60309 ist die linke Hand), sein `offset` und seine `rotation`. |

> [!NOTE]
> FiveM merkt sich eine Tastenbelegung pro Spieler. Eine geänderte Standardtaste erreicht nur Spieler, die die Tastenbelegung des Tablets noch nicht benutzt haben.

## Abteilungen

```lua
Config.Departments = {
    { job = 'police', label = 'Los Santos Police Department', logo = 'police',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'fib', label = 'Federal Investigation Bureau', logo = 'federal',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'army', label = 'San Andreas Army', logo = 'army',
      apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
    { job = 'ambulance', label = 'Los Santos Medical Center', logo = 'medic',
      apps = { 'dispatch', 'employees' } },
    { job = 'mechanic', label = 'Los Santos Customs', logo = 'mechanic',
      apps = { 'dispatch', 'employees' } },
    { job = 'dmv', label = 'Department of Motor Vehicles', logo = 'dmv',
      apps = { 'dispatch', 'employees' } },
}
```

Jede Zeile ist eine Abteilung. Nur Spieler, deren Job in dieser Liste steht, können das Tablet öffnen.

| Feld | Bedeutung |
|------|-----------|
| `job` | Der Jobname. Ändere ihn auf den Namen, den dein Server nutzt. |
| `label` | Der Name oben links (bis zu 60 Zeichen). Ohne ihn der Name des Jobs aus dem Framework. |
| `logo` | Das Wappen: ein eingebautes oder die `https`-Adresse eines eigenen Bildes. |
| `apps` | Die Apps der Seitenleiste, in ihrer Reihenfolge. Ohne das Feld bekommt die Abteilung alle sechs. |
| `grades` | Optional: andere Mindestränge für diese Abteilung als `Config.Grades`, siehe [Ränge](#ränge). |

### Apps

| App | Bedeutung |
|-----|-----------|
| `'persons'` | Personen, ihre Akten, Anklagepunkte, Status, Lizenzen, Bemerkungen und Fahndungsfotos. |
| `'vehicles'` | Fahrzeuge und ihr Status. |
| `'wanted'` | Die gesuchten Personen und Fahrzeuge. |
| `'laws'` | Das Strafgesetzbuch. |
| `'dispatch'` | Die Notrufe der Notruf-App von di_phone (die Leitstelle). |
| `'employees'` | Die Mitglieder der Abteilung, online und offline. |

Ohne `'persons'` kann eine Abteilung keine der Polizei-Aktionen: keine Anklagepunkte, keinen Status (weder von Personen noch von Fahrzeugen), keine Lizenzen, keine Bemerkungen, keine Fahndungsfotos. Die anderen Apps funktionieren auch allein:

| App | Was die Abteilung allein damit kann |
|-----|-------------------------------------|
| `'vehicles'` | Fahrzeuge suchen, ihre Profile und die Einträge ihres Verlaufs öffnen. Ein Fahrzeug zur Fahndung ausschreiben braucht zusätzlich `'persons'`. |
| `'wanted'` | Die Fahndungsliste sehen. Ein Klick auf eine Zeile öffnet das Profil nur mit `'persons'` (Personen) oder `'vehicles'` (Fahrzeuge). |
| `'laws'` | Das Strafgesetzbuch lesen. |
| `'dispatch'`, `'employees'` | Alles, was diese Apps können. |

Der Server prüft die App jeder Anfrage: Eine Abteilung ohne die App wird abgelehnt, egal was ihre Seite schickt.

`'dispatch'` erscheint nur, solange di_phone läuft und der Spieler Mitglied in mindestens einem seiner Notruf-Dienste ist (`Config.Dispatch.services` in der `config.lua` von di_phone, entschieden von `Open.IsDispatchMember` in di_phone). Die Standard-Dienste von di_phone decken die Jobs der Standard-Abteilungen ab. Für eine Abteilung, die du hinzufügst, legst du in di_phone auch einen Dienst mit ihrem Job an. Eine Abteilung, deren einzige App `'dispatch'` ist, kann das Tablet nicht öffnen, solange diese App nicht erscheint: Das Mitglied bekommt dann eine Meldung statt eines leeren Tablets.

### Wappen

Die eingebauten Wappen sind `'police'`, `'federal'`, `'army'`, `'sheriff'`, `'state'`, `'justice'`, `'medic'`, `'fire'`, `'mechanic'` und `'dmv'`. Es sind unsere eigenen Zeichnungen, nicht die Siegel echter Behörden. Ein unbekannter Name zeigt das Wappen `'police'`.

Ein eigenes Bild geht auch: eine `https`-Adresse mit bis zu 512 Zeichen, rund angezeigt.

```lua
{ job = 'sheriff', label = 'Blaine County Sheriff', logo = 'https://your.site/sheriff.png',
  apps = { 'persons', 'vehicles', 'wanted', 'laws', 'dispatch', 'employees' } },
```

### Beispiel: ein Sheriff mit strengeren Rängen

```lua
{ job = 'sheriff', label = 'Blaine County Sheriff', logo = 'sheriff',
  apps = { 'persons', 'vehicles', 'wanted', 'laws', 'employees' },
  grades = { editCharges = 3, closeFile = 3, licenses = 3 } },
```

## Ränge

```lua
Config.Grades = {
    open = 0,
    search = 0,
    charges = 0,
    status = 0,
    editCharges = 2,
    closeFile = 2,
    licenses = 2,
    photo = 0,
    remark = 0,
}
```

Der niedrigste Job-Rang, der die jeweilige Sache darf. `0` heißt jeder Rang der Abteilung. Das Feld `grades` einer Abteilung überschreibt einzelne Einträge für diese Abteilung; was es weglässt, kommt von hier.

| Schlüssel | Was er erlaubt |
|-----------|----------------|
| `open` | Das Tablet überhaupt öffnen. Jede Anfrage braucht ihn. |
| `search` | Personen, Fahrzeuge, Akten und die Fahndungsliste ansehen. |
| `charges` | Anklagepunkte zur offenen Akte einer Person hinzufügen. |
| `status` | Eine Person oder ein Fahrzeug zur Fahndung ausschreiben oder die Fahndung aufheben. |
| `editCharges` | Einen Anklagepunkt wieder aus einer offenen Akte nehmen. |
| `closeFile` | Eine offene Akte schließen. |
| `licenses` | Lizenzen entziehen. |
| `photo` | Ein Fahndungsfoto einer Person machen, die neben dem Beamten steht. |
| `remark` | Die Bemerkung (eine freie Notiz der Beamten) zu einer Person schreiben. |

Ein Schlüssel auf `false`, oder einer, der in beiden Listen fehlt, heißt: niemand darf es. Das Tablet blendet die Buttons aus, die ein Rang nicht benutzen darf, und der Server lehnt die Anfrage ohnehin ab. Leitstelle und Mitarbeiter brauchen nur `open`. Welcher Schlüssel welchen Button schützt: [Die Apps](./apps.md#ränge).

## Grenzen

```lua
Config.Limits = {
    title = 40,
    reason = 500,
    search = 2,
    remark = 1000,
}
```

| Option | Bereich | Bedeutung |
|--------|---------|-----------|
| `title` | 1 bis 100 | Der längste Titel eines Status, in Zeichen. |
| `reason` | 0 bis 2000 | Der längste Grund eines Status. |
| `search` | 1 bis 10 | Die wenigsten Zeichen, die eine Suche braucht. Eine Suche nach einer `#ID` braucht kein Minimum. |
| `remark` | 0 bis 5000 | Die längste Bemerkung zu einer Person. |

Ein Wert außerhalb seines Bereichs fällt auf den Standard zurück.

## Nachrichten an die Person

```lua
Config.NotifyTarget = {
    charges = true,
    licenses = true,
}
```

Eine Person, die online ist, bekommt eine kurze Nachricht, wenn gegen sie Anklagepunkte erfasst werden ("Polizei: Gegen dich wurden 2 Anklagepunkt(e) erfasst. Geldstrafe: $ 1,900, Haft: 10 Min.") oder ihr eine Lizenz entzogen wird. Die Nachricht läuft über `OpenClient.Notify` in `client/open.lua`. `false` schaltet eine davon ab.

## Das Strafgesetzbuch

```lua
Config.Categories = {
    { id = 'traffic', label = 'Traffic' },
    { id = 'property', label = 'Property' },
    { id = 'violence', label = 'Violence' },
    { id = 'drugs', label = 'Drugs and weapons' },
    { id = 'order', label = 'Public order' },
}

Config.Laws = {
    { id = 't101', category = 'traffic', label = '§ 101 Speeding', fine = 500, jail = 0 },
    { id = 't102', category = 'traffic', label = '§ 102 Running a red light', fine = 400, jail = 0 },
    -- ... insgesamt 26 Gesetze
}
```

Die Kategorien sind die Reiter der Gesetze-App und des Anklage-Panels, in ihrer Reihenfolge. Eine Kategorie braucht eine eigene `id` (bis zu 40 Zeichen) und ein `label`. Die Namen der Kategorien und Gesetze stehen direkt in der `config.lua`, nicht in den Sprachdateien: Schreib sie in der Sprache deines Servers.

Jedes Gesetz:

| Feld | Bedeutung |
|------|-----------|
| `id` | Ein eigener Name: Buchstaben, Ziffern, `_` und `-`, bis zu 40 Zeichen. Akten speichern ihn, gib ihn also später keinem anderen Gesetz. |
| `category` | Die `id` einer Zeile aus `Config.Categories`. |
| `label` | Der Text, den die Beamten sehen, bis zu 120 Zeichen. |
| `fine` | Die Geldstrafe, ein ganzer Betrag (0 bis 100.000.000). |
| `jail` | Die Haftzeit in Minuten, eine ganze Zahl (0 bis 100.000). |

Eine Zeile mit fehlender oder doppelter `id`, unbekannter Kategorie oder einer Strafe oder Haftzeit, die keine ganze Zahl ist, wird weggelassen, und die Server-Konsole nennt sie beim Start.

Ein Anklagepunkt kopiert beim Vergeben den Namen, die Strafe und die Haftzeit seines Gesetzes. Ein späteres Ändern des Gesetzes ändert alte Akten nie. Nimmst du ein Gesetz aus der Liste, bleibt es in den Akten, die es enthalten, lässt sich aber nicht mehr vergeben.

Für dein eigenes Strafgesetzbuch ersetzt du beide Listen. Eine Kategorie und ein paar Gesetze reichen:

```lua
Config.Categories = {
    { id = 'misdemeanor', label = 'Vergehen' },
    { id = 'felony', label = 'Verbrechen' },
}

Config.Laws = {
    { id = 'm1', category = 'misdemeanor', label = 'StGB 1.01 Unerlaubtes Überqueren der Straße', fine = 150, jail = 0 },
    { id = 'm2', category = 'misdemeanor', label = 'StGB 1.02 Öffentliche Trunkenheit', fine = 500, jail = 5 },
    { id = 'f1', category = 'felony', label = 'StGB 2.01 Bankraub', fine = 20000, jail = 120 },
}
```

> [!IMPORTANT]
> Das Tablet verhängt selbst keine Strafen und keine Haft. Es hält die Anklagepunkte fest. Gib sie in `Open.OnCharges` an dein Rechnungs- oder Gefängnis-Script weiter, siehe [Anpassung](./customization.md#strafen-und-haft).

Alle Abteilungen mit der Personen-App teilen sich ein Strafgesetzbuch.

## Lizenzen

```lua
Config.Licenses = {
    { key = 'car', icon = 'car', qbox = 'driver', qbcore = 'driver', esx = 'drive' },
    { key = 'truck', icon = 'truck', qbox = false, qbcore = false, esx = 'drive_truck' },
    { key = 'bike', icon = 'bike', qbox = false, qbcore = false, esx = 'drive_bike' },
    { key = 'boat', icon = 'boat', qbox = false, qbcore = false, esx = false },
    { key = 'heli', icon = 'heli', qbox = false, qbcore = false, esx = false },
    { key = 'plane', icon = 'plane', qbox = false, qbcore = false, esx = false },
    { key = 'weapon', icon = 'weapon', qbox = 'weapon', qbcore = 'weapon', esx = 'weapon' },
}
```

Die Lizenz-Kacheln einer Person, in ihrer Reihenfolge. Jede Kachel:

| Feld | Bedeutung |
|------|-----------|
| `key` | Der eigene Name der Kachel: Buchstaben, Ziffern und `_`, bis zu 30 Zeichen. |
| `icon` | `'car'`, `'truck'`, `'bike'`, `'boat'`, `'heli'`, `'plane'`, `'weapon'`, `'taxi'`, `'hunting'` oder `'business'`. |
| `label` | Optional: der Text unter der Kachel. Ohne ihn kommt der Text aus den Sprachdateien (`msg_license_<key>`) und folgt so der Sprache. |
| `qbox` | Der Name in `metadata.licences` von Qbox, oder `false`: Qbox hat keine solche Lizenz. |
| `qbcore` | Der Name in `metadata.licences` von QBCore, oder `false`. Weggelassen: derselbe wie bei `qbox`. |
| `esx` | Der `type` in der Tabelle `user_licenses` von ESX (esx_license), oder `false`. |

Wo die Lizenzen liegen:

| Framework | Wo |
|-----------|----|
| Qbox, QBCore | `metadata.licences` des Charakters. Über di_core, solange er online ist, sonst in der Tabelle `players`. |
| ESX | Die Tabelle `user_licenses` von esx_license, online oder nicht. |
| Standalone | Die eigene Tabelle `di_tablet_licenses` des Tablets, unter dem Schlüssel der Kachel. Fülle sie mit dem Export `SetLicense`, siehe [Anpassung](./customization.md#server-exports). |

Eine Kachel, für die das Framework keine Lizenz hat, wird immer als nicht vorhanden gezeigt. Das Tablet entzieht Lizenzen nur: Sie zu vergeben ist die Arbeit deines Lizenz- oder Fahrschul-Scripts. Um sie von woanders zu lesen, ändere `Open.GetLicenses` und `Open.RemoveLicenses` in `server/open/licenses.lua`.

Beispiel: ein Jagdschein, den Qbox unter `hunting` führt. Ohne `qbcore` nutzt QBCore denselben Namen.

```lua
{ key = 'hunting', icon = 'hunting', qbox = 'hunting', esx = 'hunting' },
```

QBCore kennt außerdem eine Lizenz `business`. Sie hat standardmäßig keine Kachel. So zeigst du sie:

```lua
{ key = 'business', icon = 'business', qbox = false, qbcore = 'business', esx = false },
```

## Fahndungsfotos

Ein Beamter macht ein Foto einer Person, die neben ihm steht. Der Server lädt es hoch, der Schlüssel des Upload-Dienstes erreicht also nie das Spiel eines Spielers. Fahndungsfotos brauchen die Ressource [screenshot-basic](https://github.com/citizenfx/screenshot-basic).

```lua
Config.Photos = {
    enabled = true,
    distance = 4.0,
    timeout = 30,
    cooldown = 10,

    upload = 'fivemanage',
    keyConvar = 'di_tablet_photo_key',
    fallbackConvar = 'di_phone_photo_key',
    custom = {
        url = '',
        keyHeader = 'Authorization',
        keyPrefix = '',
        field = 'image',
        answer = 'url',
    },
    hosts = { 'fivemanage.com', 'fmfile.com' },
    uploadTimeout = 30,

    format = 'jpg',
    quality = 0.85,
    maxKB = 1500,
    sendRate = 400,
    cameraDistance = 0.9,
    cameraFov = 35.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false`: gar keine Fahndungsfotos. |
| `distance` | Wie nah (Meter) die Person beim Beamten stehen muss, gemessen auf dem Server (1 bis 30). |
| `timeout` | Sekunden, die das Spiel des Beamten hat, um das Bild zu machen und zu senden, nachdem der Server zugestimmt hat (5 bis 300). |
| `cooldown` | Sekunden, die ein Beamter zwischen zwei Fotos wartet (0 bis 600). |
| `upload` | Wohin die Fotos gehen: `'fivemanage'`, `'custom'` (dein eigener Endpunkt) oder `false` (keine Fotos). |
| `keyConvar` | Die Server-Convar mit dem Schlüssel des Upload-Dienstes. |
| `fallbackConvar` | Die Convar, die gelesen wird, wenn `keyConvar` leer ist: der Schlüssel von di_phone, ein Schlüssel reicht also für beide. |
| `custom` | Dein eigener Endpunkt, siehe unten. |
| `hosts` | Die Hosts, von denen eine Bildadresse kommen darf, siehe unten. |
| `uploadTimeout` | Sekunden, die der Upload dauern darf, bevor er als fehlgeschlagen gilt (5 bis 120). |
| `format`, `quality` | `'jpg'` oder `'webp'`, und die Qualität von `0.3` bis `1.0` (niedriger ist kleiner). |
| `maxKB` | Das größte Bild, das der Server annimmt, in Kilobyte, so wie das Spiel es sendet (100 bis 8000). |
| `sendRate` | Kilobyte pro Sekunde, mit denen das Spiel ein Bild sendet (50 bis 4000). |
| `cameraDistance`, `cameraFov` | Die Kamera: Meter vor dem Gesicht und das Sichtfeld. |

Die Beamten sehen den Kamera-Button nur, solange Fahndungsfotos an sind, screenshot-basic läuft und der Upload eingerichtet ist (`Open.PhotoUploadReady`).

### Der Schlüssel

Trage den Schlüssel deines Upload-Dienstes mit `set` in die `server.cfg` ein:

```bash
set di_tablet_photo_key "dein Schlüssel"
```

> [!WARNING]
> Nutze für den Schlüssel nie `setr`. `setr` schickt den Wert an das Spiel jedes Spielers.

Ist `di_tablet_photo_key` leer, nimmt das Tablet `di_phone_photo_key`, den Schlüssel des [Handys](../phone/photos.md). Ein Server, der beide nutzt, braucht einen Fivemanage-Schlüssel.

### Dein eigener Endpunkt

Mit `upload = 'custom'` schickt der Server ein `POST` an `custom.url` (eine `https`-Adresse) mit einem JSON-Body:

```json
{ "image": "data:image/jpeg;base64,...", "filename": "mugshot-1765190000-12.jpg" }
```

| Option | Bedeutung |
|--------|-----------|
| `url` | Die `https`-Adresse, die das Foto annimmt. |
| `keyHeader` | Der Header, in den der Schlüssel kommt. `''`: Es wird kein Schlüssel gesendet. |
| `keyPrefix` | Steht vor dem Schlüssel, zum Beispiel `'Bearer '`. |
| `field` | Das Feld des Bodys, das das Bild enthält. |
| `answer` | Wo die Adresse des Bildes in der JSON-Antwort steht: `'url'` liest `answer.url`, `'data.url'` liest `answer.data.url`. |

Für jeden anderen Upload ersetzt du `Open.UploadPhoto` in `server/open/photo.lua`, siehe [Anpassung](./customization.md#upload-der-fahndungsfotos).

### Hosts

Nur `https`-Adressen auf einem Host aus `hosts` oder einer Subdomain davon, ohne Port, werden gespeichert und angezeigt. Die beiden Standard-Hosts gehören zu Fivemanage. Füge den Host deines eigenen Dienstes hinzu, wenn du einen nutzt. `'*'` lässt jede `https`-Adresse durch.

> [!NOTE]
> Eine Adresse auf einem anderen Host könnte die IP-Adresse jedes Beamten mitschreiben, der sich das Bild ansieht. Halte die Liste kurz.

## Sicherheit

```lua
Config.Security = {
    perSecond = 8,
    burst = 30,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

Die Seite schickt eine Anfrage pro Aktion, und der Server beantwortet jede davon. Ein Spieler darf `burst` Anfragen auf einmal schicken, aufgefüllt um `perSecond`. Darüber antwortet das Tablet "Nicht so schnell."

Ein Spieler, der innerhalb von `invalidWindow` Sekunden mehr als `invalidLimit` fehlerhafte Anfragen schickt, wird so lange ignoriert, und die Server-Konsole nennt ihn. Fehlerhaft heißt: eine Anfrage, die die Seite des Tablets nie schickt, eine unbekannte Anfrage, eine falsche Art von Wert, eine Lizenz-Kachel, die es nicht gibt. Ablehnungen im normalen Gebrauch zählen nicht (ein Rang, der es nicht darf, eine Person, die nicht online ist).

Bei jeder Anfrage prüft der Server außerdem, dass der Spieler einen geladenen Charakter hat, zu einer Abteilung gehört, im Dienst ist, den Rang hat, das Tablet hält (`Open.HasTablet`), nicht tot oder am Boden ist (`Open.IsDead`), `Open.CanUse` besteht und dass die Abteilung die App hat, zu der die Anfrage gehört. Ein Beamter kann nie seine eigene Akte, seinen Status, seine Lizenzen, seine Bemerkung oder sein Fahndungsfoto ändern.

## Datenbank

Das Tablet legt seine Tabellen beim ersten Start an. Alle beginnen mit `di_tablet_`: `di_tablet_profiles`, `di_tablet_records` und `di_tablet_charges`, auf Standalone außerdem `di_tablet_people` und `di_tablet_licenses`. Es gibt keine SQL-Datei zum Importieren. Was jede Tabelle enthält: [Die Tabellen](./customization.md#die-tabellen).

Wenn eine Tabelle nicht angelegt werden kann, sagt die Konsole das, und das Tablet bleibt aus.
