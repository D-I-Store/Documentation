---
order: 2
---

# Konfiguration

Alle Einstellungen des Handys stehen in `config.lua`: wie ein Spieler es herausholt, wie es aussieht, die Nummern, die Apps auf dem Home-Bildschirm, die Töne und die Einstellungen jeder App. Jede Option hat dort auch einen Kommentar.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache des Handys. `'auto'` folgt `Config.Locale` von di_core, oder nenne eine Datei aus `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Schreibt in die Konsole, was das Script tut. Lass es auf einem Live-Server aus. |

## Das Handy herausholen

```lua
Config.Open = {
    item = 'phone',
    key = 'F1',
    command = 'phone',
    walk = true,
    animation = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `item` | Das Item, das ein Spieler braucht. `false`: Jeder Spieler hat ein Handy, ohne Item. Das Item holt das Handy heraus und steckt es weg. Siehe [Das Handy-Item](./replacing.md#das-handy-item). |
| `key` | Die Taste, die das Handy herausholt und wegsteckt. Spieler ändern sie unter **Einstellungen > Tastenbelegung > FiveM**. `false`: keine Taste. |
| `command` | Der Befehl, der dasselbe tut. `false`: kein Befehl. |
| `walk` | Spieler können laufen und fahren, solange das Handy draußen ist. Die Maus gehört dem Handy: kein Umsehen, kein Schießen. Solange sie in ein Feld tippen, gehen die Tasten in den Text. `false`: Der Spieler steht still, solange das Handy draußen ist. |
| `animation` | Der Charakter hält ein Handy in der Hand, solange es draußen ist, und während eines Anrufs am Ohr. |

Solange der Spieler tot oder am Boden ist, kommt das Handy nicht heraus, und ein offenes wird weggesteckt. Siehe `Open.IsDead` und `OpenClient.IsDead` unter [Anpassung](./customization.md).

> [!NOTE]
> FiveM merkt sich die Tastenbelegung pro Spieler. Eine geänderte Standardtaste erreicht nur Spieler, die die Taste des Handys noch nie benutzt haben.

## Das Aussehen

```lua
Config.Look = {
    frame = true,
    scale = 1.0,
    offset = { x = 1.5, y = 1.5 },
    lockScreen = true,
    clock = 'game',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Bedeutung |
|--------|-----------|
| `frame` | Zeichnet das Gehäuse des Handys um den Bildschirm. `false`: nur der Bildschirm mit runden Ecken. |
| `scale` | Größe des Handys, von `0.5` bis `1.5`. `1.0` nimmt etwas mehr als die Hälfte der Bildschirmhöhe ein. |
| `offset` | Wo das Handy sitzt: sein Abstand zur Ecke unten rechts, in Prozent der Bildschirmbreite (`x`) und -höhe (`y`), von `0` bis `40`. Erhöhe ihn, wenn dein HUD in dieser Ecke sitzt. |
| `lockScreen` | Das Handy öffnet auf dem Sperrbildschirm. `false`: direkt der Home-Bildschirm. Ein Anruf, der klingelt oder läuft, überspringt den Sperrbildschirm immer. |
| `clock` | `'game'` zeigt die Uhrzeit der Spielwelt, `'real'` die eigene Uhr des Spielers. |
| `currency` | Steht vor jedem Betrag. |
| `numberLocale` | Wie Zahlen geschrieben werden: `'en-US'` ergibt `1,250`, `'de-DE'` ergibt `1.250`. |

## Nummern

```lua
Config.Number = {
    prefix = '555',
    digits = 4,
    format = '###-####',
    fromFramework = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `prefix` | Die Ziffern, mit denen jede Nummer beginnt. |
| `digits` | Wie viele zufällige Ziffern folgen (1 bis 12). Mit den Standardwerten gibt es 10.000 Nummern. Ist keine mehr frei, meldet es die Konsole: Erhöhe `digits`. |
| `format` | Wie eine Nummer angezeigt wird: Jedes `#` nimmt eine Ziffer auf, das Präfix zuerst. Eine Nummer mit einer anderen Zahl an Ziffern erscheint als ihre Ziffern. |
| `fromFramework` | Nur Qbox und QBCore: Das Handy nutzt die Nummer, die das Framework dem Charakter gegeben hat (`charinfo.phone`), statt eine zu erzeugen. |

Jeder Charakter behält seine Nummer. Ein Spieler kann eine Nummer in jeder Form eingeben: `555-0142`, `555 0142` und `5550142` sind dieselbe Nummer. Wie Nummern entstehen und wie du die Nummern deines alten Handys behältst: [Nummern](./replacing.md#nummern).

## Die Apps auf dem Home-Bildschirm

```lua
Config.Apps = {
    'notes', 'messages', 'settings', 'phone',
    'contacts', 'bank', 'lifeinvader', 'dispatch',
    'faction', 'radio', 'overview', 'export',
    'camera', 'gallery', 'picta', 'squawk',
    'amora', 'shade',
}

Config.Dock = { 'phone', 'contacts', 'messages', 'settings' }
```

`Config.Apps` ist der Home-Bildschirm in seiner Reihenfolge, vier pro Reihe. Nimm eine Zeile heraus, um eine App zu entfernen. `Config.Dock` enthält die vier Apps der Leiste unten.

Eine eigene App ist eine Zeile mit einer `id`, einem `label` (bis zu 20 Zeichen) und der Adresse ihres Symbols:

```lua
Config.Apps = {
    'notes', 'messages', 'settings', 'phone',
    { id = 'taxi', label = 'Taxi', icon = 'https://your.site/taxi.png' },
}
```

Was sie beim Antippen tut, schreibst du in `OpenClient.OpenCustomApp`, siehe [Eigene Apps](./customization.md#eigene-apps).

## Hintergründe und Töne

```lua
Config.Wallpapers = { 'lock-default', 'home-default' }

Config.Ringtones = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'pulse', label = 'Pulse' },
    { id = 'retro', label = 'Retro' },
    { id = 'bells', label = 'Bells' },
}

Config.NotificationSounds = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'drop', label = 'Drop' },
    { id = 'ping', label = 'Ping' },
    { id = 'note', label = 'Note' },
}
```

Die Bilder und Töne, die ein Spieler in den Einstellungen wählen kann. `'lock-default'` und `'home-default'` sind eingebaut, die Töne oben ebenfalls: Die Seite spielt sie als Noten, ohne Sounddateien. Der erste Klingelton und der erste Benachrichtigungston sind die, mit denen ein neues Handy beginnt.

Ein eigenes Bild oder ein eigener Ton ist eine Zeile mit einer Adresse:

```lua
Config.Wallpapers = {
    'lock-default', 'home-default',
    { id = 'beach', src = 'https://your.site/beach.webp' },
}

Config.Ringtones = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'siren', label = 'Sirene', src = 'https://your.site/siren.ogg' },
}
```

## Anrufe

```lua
Config.Calls = {
    ringSeconds = 30,
    firstChannel = 20000,
    history = 50,
}
```

| Option | Bedeutung |
|--------|-----------|
| `ringSeconds` | Sekunden, die ein Anruf klingelt, bevor er als verpasst gilt (5 bis 120). |
| `firstChannel` | Der Voice-Kanal des ersten Anrufs. Jeder Anruf nimmt den nächsten. Wähle einen Bereich, den kein anderes Script deines Servers nutzt. |
| `history` | Anrufe, die ein Charakter in der Liste der letzten Anrufe behält (1 bis 500). Ältere werden gelöscht. |

Die Sprache eines Anrufs läuft über pma-voice. Für ein anderes Voice-Script änderst du `OpenClient.SetCallChannel`, siehe [Client-Hooks](./customization.md#client-hooks).

## Kontakte

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Contacts.max` | `200` | Kontakte, die ein Charakter speichern kann (1 bis 1000). |
| `Config.Contacts.firstName`, `lastName`, `faction`, `email` | `24`, `24`, `32`, `48` | Die längste Eingabe jedes Feldes in Zeichen. Die Felder des Handys nehmen nicht mehr: Du kannst die Werte senken, ein höherer Wert zählt als dieses Maximum. |

## Nachrichten

```lua
Config.Messages = {
    maxLength = 500,
    cooldown = 1000,
    chats = 100,
    history = 200,
    keepDays = 30,
    refuseUnknown = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `maxLength` | Die längste Nachricht in Zeichen (1 bis 500). |
| `cooldown` | Millisekunden, die ein Spieler zwischen zwei Nachrichten wartet, gegen Spam. `0`: keine Wartezeit. |
| `chats` | Chats, die die Liste zeigt, die neuesten zuerst. |
| `history` | Nachrichten, die ein Chat zeigt, die neuesten. |
| `keepDays` | Tage, die eine Nachricht aufbewahrt wird, bevor sie gelöscht wird. `0`: für immer. |
| `refuseUnknown` | Eine Nachricht an eine Nummer, die kein Charakter hat. `false`: Sie wird gespeichert und erscheint als gesendet, aber niemand bekommt sie. `true`: Sie wird mit „Diese Nummer gibt es nicht.“ abgelehnt. |

Für Nummern von Diensten (eine Taxinummer, die antwortet) siehe `Open.OnMessage` unter [Anpassung](./customization.md#nachrichten).

## Notizen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Notes.titleMax` | `60` | Der längste Titel in Zeichen. Die App lässt höchstens 60 eintippen. |
| `Config.Notes.textMax` | `2000` | Der längste Text in Zeichen. Die App lässt höchstens 2000 eintippen. |
| `Config.Notes.maxNotes` | `100` | Notizen, die ein Charakter behalten darf (1 bis 500). |

Höhere Werte, als die App annimmt, ändern nichts. Niedrigere lehnen längere Notizen beim Speichern ab.

## Bank

```lua
Config.Bank = {
    minTransfer = 1,
    maxTransfer = 1000000,
    transfers = 5,
    window = 60,
    offline = true,
    history = 50,
}
```

Das Konto ist das Bankgeld des Charakters im Framework.

| Option | Bedeutung |
|--------|-----------|
| `minTransfer`, `maxTransfer` | Der kleinste und der größte Betrag einer Überweisung. |
| `transfers`, `window` | Wie viele Überweisungen ein Spieler innerhalb von `window` Sekunden versuchen darf. Jeder Versuch zählt, auch einer an einen Namen, den niemand hat. |
| `offline` | Geld kann an Charaktere gehen, die nicht online sind. Es landet in der Datenbank auf ihrem Konto. `false`: nur an Spieler, die online sind. |
| `history` | Wie viele Transaktionen die App zeigt (1 bis 200), die neuesten zuerst. Das Handy behält so viele eigene pro Charakter und löscht ältere. |

> [!NOTE]
> Standalone hat kein eigenes Geld. Binde dein Geldsystem in `custom/server.lua` von di_core an (siehe [Standalone](../di_core/standalone.md)). Überweisungen an Charaktere, die offline sind, brauchen ein Framework: Auf Standalone bekommen nur Spieler Geld, die online sind.

## LifeInvader

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.LifeInvader.refresh` | `10` | Sekunden zwischen zwei Abfragen der Anzeigen (2 bis 300). Eine offene App bekommt neue Anzeigen und verliert beendete innerhalb dieser Zeit. |
| `Config.LifeInvader.shown` | `100` | Wie viele Anzeigen die App höchstens zeigt (1 bis 500), die neuesten zuerst. |

Die App zeigt die Anzeigen von di_lifeinvader. Eine Anzeige aufgeben geht dort. Für ein anderes Anzeigen-Script änderst du `Open.GetLifeInvaderAds`, siehe [Anpassung](./customization.md#lifeinvader).

## Export

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Export.items` | `{}` | Die Waren, die die App zeigt, in dieser Reihenfolge. Jede Zeile: `item` (der Name des Items), `price` (eine ganze Zahl) und optional `label` (sonst das Label des Inventars), `description` (die zweite Zeile) und `image` (eine Adresse mit `https://` oder `nui://`, sonst das Bild des Inventars). |
| `Config.Export.imagePath` | `'auto'` | Item-Bilder: `'%s'` ist der Item-Name, zum Beispiel `'nui://my_inventory/html/images/%s.png'`. `'auto'` nimmt die Bilder des Inventars über di_core. Das Standardinventar von ESX hat keine: Die App zeigt dann eine Kiste. |

```lua
Config.Export = {
    items = {
        { item = 'goldbar', price = 500, description = 'Port of Los Santos' },
    },
    imagePath = 'auto',
}
```

Die Liste ist im Auslieferungszustand leer. Ein Export-Script mit wechselnden Preisen gibt sie über `Open.GetExportPrices` an die App, siehe [Anpassung](./customization.md#export).

## Notruf

```lua
Config.Dispatch = {
    services = {
        { id = 'police', name = 'Los Santos\nPolice Department', image = 'police', jobs = { 'police' }, duty = true },
        { id = 'fib', name = 'Federal Investigation\nBureau', image = 'fib', jobs = { 'fib' }, duty = true },
        { id = 'medical', name = 'Central Los Santos\nMedical Center', image = 'medical', jobs = { 'ambulance' }, duty = true },
        { id = 'dmv', name = 'Department of Motor Vehicles', image = 'dmv', jobs = { 'dmv' }, duty = false },
        { id = 'mechanic', name = 'Los Santos\nCustoms', image = '', jobs = { 'mechanic' }, duty = true },
        { id = 'army', name = 'San Andreas\nArmy', image = '', jobs = { 'army' }, duty = true },
    },
    textLimit = 500,
    cooldown = 30,
    maxOpen = 3,
    keepMinutes = 180,
    maxCalls = 100,
    notifyMembers = true,
    notifySender = true,
}
```

Jede Zeile von `services` ist ein Dienst, an den ein Notruf gehen kann, in der Reihenfolge, in der die App sie zeigt:

| Feld | Bedeutung |
|------|-----------|
| `id` | Ein eigener Schlüssel (Buchstaben, Ziffern, `_`), genutzt in Anfragen und im Export `SendDispatch`. |
| `name` | Der Name, den die App zeigt. Ein `\n` bestimmt, wo er umbricht. |
| `image` | Ein eingebautes Siegel (`'police'`, `'fib'`, `'medical'`, `'dmv'`), die Adresse eines eigenen Bildes (`'https://your.site/sheriff.png'`) oder `''` für die Anfangsbuchstaben des Namens. |
| `jobs` | Die Jobs, deren Spieler Mitglieder sind: `'police'`, `{ 'police', 'sheriff' }` oder `{ police = 0, sheriff = 2 }` für einen Mindestrang pro Job. Eine Zeile ohne `jobs` hat keine Mitglieder: Spieler können nur Notrufe an sie schicken. |
| `duty` | `true`: Mitglieder müssen im Dienst sein, um Notrufe zu sehen und zu bearbeiten. |

| Option | Bedeutung |
|--------|-----------|
| `textLimit` | Der längste Text eines Notrufs in Zeichen (20 bis 1000). |
| `cooldown` | Sekunden, die ein Spieler zwischen zwei eigenen Notrufen wartet (0 bis 3600). |
| `maxOpen` | Wie viele eigene Notrufe ein Spieler gleichzeitig offen oder in Bearbeitung haben darf (1 bis 20). |
| `keepMinutes` | Minuten, die ein Notruf in den Listen bleibt, egal in welchem Zustand (10 bis 1440). |
| `maxCalls` | Die meisten Notrufe, die ein Dienst behält (10 bis 500). Darüber gehen zuerst die ältesten erledigten, dann die ältesten der anderen. |
| `notifyMembers` | Mitglieder eines Dienstes bekommen ein Banner, wenn ein Notruf eingeht. |
| `notifySender` | Wer einen Notruf geschickt hat, bekommt ein Banner, wenn er angenommen und wenn er erledigt ist. |

> [!NOTE]
> Die Notrufe liegen nur im Speicher des Servers. Ein Neustart der Ressource löscht sie. Für eine Aufzeichnung leitest du sie mit `Open.OnDispatchCall` an dein MDT oder ein Log weiter, siehe [Anpassung](./customization.md#notruf).

Wer als Mitglied zählt, änderst du in `Open.IsDispatchMember`, zum Beispiel für Gangs oder dein eigenes Dienstsystem.

## Fraktion

```lua
Config.Faction = {
    source = 'job',
    none = { 'unemployed', 'none' },
    dismissJob = 'unemployed',
    dismissJobGrade = 0,
    dismissGang = 'none',
    maxPayday = 5000,
    maxMembers = 200,
    images = {},
}
```

| Option | Bedeutung |
|--------|-----------|
| `source` | Was die App zeigt: `'job'`, oder `'gang'` für die Gang. Gangs gibt es auf Qbox und QBCore: ESX und Standalone zeigen den Job. |
| `none` | Jobs und Gangs, die als keine Fraktion zählen: Die App zeigt dann „Keine Fraktion“. |
| `dismissJob`, `dismissJobGrade` | Wohin ein entlassenes Mitglied geht: dieser Job auf diesem Rang. |
| `dismissGang` | Für Gangs: die Gang, in die ein entlassenes Mitglied geht. |
| `maxPayday` | Das höchste Gehalt, das ein Verwalter für ein Mitglied setzen darf (0 bis 999.999.999). |
| `maxMembers` | Wie viele Mitglieder die Liste höchstens zeigt (1 bis 1000): Mitglieder, die online sind, zuerst, dann nach Rang. |
| `images` | Ein Bild für den Kopf der App pro Job oder Gang, als Adresse: `images = { police = 'https://your.site/police.webp' }`. Ein Job ohne Zeile zeigt das eingebaute Bild. |

> [!IMPORTANT]
> Das Handy speichert das Gehalt und zahlt selbst nichts. Dein Gehalts-Script liest es mit `exports.di_phone:GetFactionPayday(source)`, siehe [Exports](./customization.md#server-exports).

## Funk

```lua
Config.Radio = {
    min = 1.0,
    max = 999.9,
    decimals = 1,
    restricted = {
        { from = 1.0, to = 10.9, jobs = { 'police', 'ambulance' } },
    },
    favourites = 10,
    item = false,
    leaveOnDeath = true,
    leaveWithoutPhone = true,
    checkSeconds = 2,
    voiceActivation = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `min`, `max` | Die niedrigste und die höchste Frequenz in MHz. Das Feld der App fasst 8 Zeichen, `9999.999` ist also das Höchste. |
| `decimals` | Wie viele Nachkommastellen eine Frequenz haben darf (0 bis 3). |
| `restricted` | Frequenzen, die für bestimmte Jobs (oder auf Qbox und QBCore Gangs) reserviert sind. Siehe unten. |
| `favourites` | Wie viele Lieblingsfrequenzen ein Spieler behalten darf (1 bis 50). |
| `item` | Ein Item, das ein Spieler neben dem Handy für den Funk braucht, zum Beispiel `'radio'`. `false`: Das Handy ist das Funkgerät. |
| `leaveOnDeath` | Nimmt den Spieler aus seiner Frequenz, wenn er stirbt oder am Boden ist. |
| `leaveWithoutPhone` | Nimmt den Spieler aus seiner Frequenz, wenn er kein Handy mehr hat. |
| `checkSeconds` | Wie oft (1 bis 30 Sekunden) der Server die Spieler auf einer Frequenz auf die Regeln oben, das Item und die reservierten Bereiche prüft. |
| `voiceActivation` | pma-voice kennt beim Funk nur Push-to-Talk, deshalb lehnt die App Sprachaktivierung ab. `true` erlaubt sie, wenn dein Voice-Script das kann (`OpenClient.SetRadioMode`). |

Eine Zeile von `restricted` reserviert jede Frequenz von `from` bis `to` für die Mitglieder dieser Zeile. `jobs` und `gangs` nehmen einen Namen, eine Liste von Namen oder Namen mit Mindestrang (`{ police = 2 }`). `duty = true`: Mitglieder der Jobs nur im Dienst. Eine Frequenz in mehreren Zeilen steht den Mitgliedern jeder dieser Zeilen offen. Der Server prüft es beim Beitreten und nimmt Spieler heraus, wenn sie den Job verlieren.

```lua
Config.Radio.restricted = {
    { from = 1.0, to = 10.9, jobs = { 'police', 'ambulance' }, duty = true },
    { from = 11.0, to = 11.9, gangs = { ballas = 0 } },
}
```

Die reservierten Frequenzen sind auch in pma-voice selbst geschützt, damit ein verändertes Spiel sie nicht am Handy vorbei betreten kann (`Open.GuardRadioChannels`).

## Übersicht

```lua
Config.Overview = {
    maxEntries = 100,
    maxHolders = 50,
    tenantSlots = 5,
    garageSlots = 2,
    pictures = {},
}
```

| Option | Bedeutung |
|--------|-----------|
| `maxEntries` | Die meisten Einträge, die jede Liste zeigt (1 bis 250). |
| `maxHolders` | Die meisten Personen, die die Schlüssel-Seite für ein Fahrzeug, ein Haus oder eine Lagerhalle zeigt (1 bis 100). |
| `tenantSlots`, `garageSlots` | qbx_properties, qb-houses und esx_property kennen keine Grenze für Bewohner oder Garagenplätze. Ein Haus zeigt diese Zahlen als Platz („2/5“ Bewohner, „1/2“ Fahrzeuge). Ein Haus mit mehr zeigt seine eigene Zahl. Ein Haus ohne Garage zeigt 0/0. |
| `pictures` | Ein eigenes Bild pro Liste, auf ihrer Karte und oben auf ihrer Seite, als Adresse (`https://` oder `nui://`): `pictures = { vehicles = 'https://your.site/car.webp' }`. |

Woher die Listen kommen, steht unter [Die Apps](./apps.md#übersicht) und [Anpassung](./customization.md#übersicht).

## Fotos

Die Kamera, der Upload-Dienst und die Bildadressen: siehe [Fotos](./photos.md).

## Picta

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `nameMax` | `30` | Der längste Anzeigename (3 bis 40 Zeichen). |
| `bioMax` | `150` | Die längste Bio (0 bis 300). |
| `captionMax` | `300` | Die längste Bildunterschrift eines Beitrags (0 bis 1000). |
| `commentMax` | `200` | Der längste Kommentar (1 bis 500). |
| `postsPerMinute`, `commentsPerMinute` | `2`, `6` | Wie viele Beiträge und Kommentare ein Charakter pro Minute schreiben darf. |
| `pageSize` | `10` | Beiträge, die der Feed auf einmal lädt (3 bis 30). Beim Scrollen lädt er die nächsten. Listen von Personen und die Aktivität laden doppelt so viele. |
| `commentsPage` | `30` | Kommentare, die unter einem Beitrag auf einmal laden (5 bis 100). |
| `keepPosts` | `300` | Wie viele Beiträge ein Profil behält (10 bis 5000). Ein neuer Beitrag darüber entfernt den ältesten. |
| `keepActivity` | `100` | Wie viele Aktivitätseinträge (Likes, Kommentare, neue Follower) ein Profil behält (10 bis 1000). |
| `maxComments` | `500` | Wie viele Kommentare ein Beitrag höchstens annimmt (10 bis 5000). |

Alle Optionen stehen in `Config.Picta`. Die App stoppt das Tippen bei denselben Längen, ein längerer Text wird abgelehnt.

## Squawk

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `textMax` | `280` | Der längste Beitrag in Zeichen (1 bis 1000). |
| `lines` | `10` | Wie viele Zeilenumbrüche ein Beitrag haben darf. |
| `nameMax` | `30` | Der längste Anzeigename (1 bis 40). |
| `bioMax` | `160` | Die längste Bio (0 bis 300). |
| `postsPerMinute` | `3` | Beiträge und Antworten, die ein Profil pro Minute senden darf (1 bis 60). |
| `pageSize` | `20` | Beiträge, die eine Liste auf einmal lädt (5 bis 50). |
| `keepDays` | `30` | Tage, die ein Beitrag bleibt. `0` behält sie für immer. Ältere Beiträge gehen mit ihren Likes und Mitteilungen. |
| `mentionsMax` | `5` | Wie viele @Handles eines Beitrags davon erfahren (0 bis 20). |
| `banners` | `{ 'reply', 'mention', 'follow' }` | Die Mitteilungen, die auch ein Banner auf dem Handy zeigen: `'reply'`, `'mention'`, `'follow'`, `'like'`, `'repost'`. Jede Mitteilung erscheint so oder so im Reiter Aktivität der App. |
| `reserved` | `{ 'admin', 'staff', 'support', 'squawk', 'police', 'government' }` | Handles, die nur das Team nehmen darf. |

Alle Optionen stehen in `Config.Squawk`.

## Amora

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `minAge`, `maxAge` | `18`, `99` | Das jüngste und das älteste Alter eines Profils. |
| `maxPhotos` | `6` | Fotos eines Profils, aus der Galerie des Spielers (1 bis 6). |
| `bioLength` | `300` | Der längste Text „Über mich“ in Zeichen (0 bis 500). |
| `batch` | `20` | Profile, die der Stapel auf einmal lädt (5 bis 50). Die zuletzt aktiven zuerst. |
| `likesPerDay` | `100` | Likes, die ein Spieler innerhalb von 24 Stunden vergeben darf. `0`: keine Grenze. |
| `passDays` | `7` | Tage, nach denen ein weggewischtes Profil wieder erscheint. `0`: nie wieder. |
| `swipeCooldown` | `250` | Millisekunden, die ein Spieler zwischen zwei Wischern wartet, gegen automatisches Wischen. `0`: keine Wartezeit. |
| `messageLength`, `messageCooldown` | `500`, `1000` | Die längste Chatnachricht in Zeichen (1 bis 500) und die Millisekunden zwischen zweien. |
| `history`, `matches` | `200`, `100` | Nachrichten, die ein Chat zeigt (die neuesten), und Matches, die die Liste zeigt (die neuesten zuerst). |
| `keepDays` | `60` | Tage, die eine Chatnachricht bleibt. `0`: bis das Match endet. |
| `reportsPerDay` | `10` | Meldungen, die ein Spieler innerhalb von 24 Stunden senden darf. |
| `reportsToHide` | `5` | Meldungen verschiedener Spieler, die ein Profil verbergen, bis das Team sie verwirft. `0`: Meldungen verbergen nie. |

Alle Optionen stehen in `Config.Amora`.

## Shade

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `item` | `false` | Das Item, das ein Spieler für Shade braucht (ein Wegwerfhandy, eine besondere SIM). `false`: kein Item. |
| `hours` | `24` | Stunden, die eine Nachricht bleibt, bevor sie endgültig gelöscht wird (1 bis 720). |
| `maxRooms` | `10` | Räume, in denen ein Spieler gleichzeitig sein kann (1 bis 30). |
| `maxMembers` | `50` | Mitglieder, die ein Raum aufnimmt (2 bis 500). |
| `messageLength`, `cooldown` | `300`, `1500` | Die längste Nachricht in Zeichen (1 bis 500) und die Millisekunden zwischen zweien. |
| `history` | `100` | Nachrichten, die ein Raum zeigt, die neuesten. |
| `joinAttempts` | `8` | Falsche Codes, die ein Spieler innerhalb von zehn Minuten eingeben darf, bevor er mit dem Beitreten warten muss. |
| `banners` | `true` | Ein Banner für neue Nachrichten, höchstens eines pro Raum und Minute. Das Banner zeigt nie den Text. |
| `words` | 30 Wörter | Die Wörter, aus denen Aliase entstehen, je ein Wort, mindestens fünf. Eine Zahl von 10 bis 99 folgt („Raven 47“). |

Alle Optionen stehen in `Config.Shade`. Für andere Regeln als ein Item (Jobs, Orte, Uhrzeiten) änderst du `Open.CanUseShade`, siehe [Anpassung](./customization.md#soziale-apps).

## Sicherheit

```lua
Config.Security = {
    perSecond = 8,
    burst = 30,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

Die Seite sendet eine Anfrage pro Aktion, und der Server beantwortet jede. Ein Spieler darf `burst` Anfragen auf einmal senden, aufgefüllt um `perSecond`. Darüber antwortet das Handy „Nicht so schnell.“

Wer mehr als `invalidLimit` fehlerhafte Anfragen innerhalb von `invalidWindow` Sekunden sendet, wird so lange ignoriert, und die Server-Konsole nennt ihn. Fehlerhaft heißt eine Anfrage, die die Seite des Handys nie sendet: eine unbekannte Anfrage, ein Wert der falschen Art, die ID von etwas, das nicht dem Spieler gehört. Ablehnungen im normalen Gebrauch zählen nicht (eine volle Galerie, ein Name, den niemand hat, eine Wartezeit).

Der Server prüft außerdem bei jeder Anfrage, dass der Spieler einen geladenen Charakter hat, ein Handy hat (`Open.HasPhone`), nicht tot oder am Boden ist (`Open.IsDead`) und `Open.CanUse` besteht.

## Datenbank

Das Handy legt seine Tabellen beim ersten Start an. Alle beginnen mit `di_phone_`: `di_phone_phones` enthält Nummer und Einstellungen jedes Charakters, die anderen Tabellen gehören zu je einer App (`di_phone_messages`, `di_phone_contacts`, `di_phone_picta_posts`, ...). Es gibt keine SQL-Datei zu importieren.

Kann eine Tabelle nicht angelegt werden, meldet es die Konsole, und das Handy bleibt aus.
