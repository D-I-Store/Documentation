---
order: 2
---

# Konfiguration

Alle Einstellungen von ID Card stehen in der `config.lua`.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Ausweis. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt in die F8- und die Serverkonsole, was das Script tut. |

## Das Aussehen des Ausweises

```lua
Config.Look = {
    accent = '#5597D0',
    seal = 'default',
    position = 'center',
    margin = 48,
    scale = 1.0,
    signature = true,
    barcode = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Farbe des Ausweis-Kopfes und der Lizenzen, die der Spieler hat. |
| `seal` | Das Emblem oben rechts, gezeigt mit 83 x 83 Pixeln: `'default'` (das Stern-Siegel), `false` (keins) oder dein eigenes Bild, zum Beispiel `'images/my_seal.png'`. Siehe [Dein eigenes Siegel](./customization.md#dein-eigenes-siegel). |
| `position` | Wo der Ausweis erscheint: `'center'`, `'top'`, `'bottom'`, `'left'`, `'right'`, `'top-left'`, `'top-right'`, `'bottom-left'` oder `'bottom-right'`. |
| `margin` | Pixel zwischen Ausweis und Bildschirmrand. Gilt nicht bei `'center'`. |
| `scale` | Größe des Ausweises. `1.0` sind 420 x 264 Pixel. Werte von `0.5` bis `3.0`. |
| `signature` | Der handgeschriebene Name unten. `false` blendet ihn aus. |
| `barcode` | Der Barcode neben der Unterschrift. `false` blendet ihn aus. |

Die zwei Zeilen im Kopf des Ausweises ("Government of Los Santos" und "Personalausweis") sind Texte. Ändere sie in `locales/`, siehe [Sprachen](./customization.md#sprachen).

## Die Zeilen des Ausweises

```lua
Config.Card = {
    fields = {
        nationality = true,
        birthdate = true,
        gender = true,
        job = true,
        licenses = true,
    },
    extra = 'auto',
    nationality = false,
    dateFormat = 'auto',
    hiddenJobs = {},
}
```

| Option | Bedeutung |
|--------|-----------|
| `fields` | `false` blendet eine Zeile aus. Vor- und Nachname stehen immer auf dem Ausweis. |
| `extra` | Die Zeile oben rechts. `'auto'` zeigt auf Qbox und QBCore die Citizen ID, auf ESX die Größe und auf Standalone nichts. `'id'` (die Ausweisnummer), `'height'` (ESX) oder `'phone'` (Qbox und QBCore) legen eine davon fest. `false` blendet die Zeile aus. |
| `nationality` | Text, der als Herkunft erscheint, wenn der Charakter keine hat, zum Beispiel `'San Andreas'`. `false` zeigt `-`. Qbox und QBCore führen die Herkunft im Charakter. Auf ESX und Standalone nimmt die Karte die Herkunft, die der Character Creator (`di_charcreator`) gespeichert hat, wenn das Script läuft. |
| `dateFormat` | Wie das Geburtsdatum geschrieben wird. `'auto'` zeigt es so, wie das Framework es speichert. Ein Muster aus `DD`, `MM` und `YYYY`, zum Beispiel `'DD.MM.YYYY'`, schreibt Daten um, die als `YYYY-MM-DD` gespeichert sind (Qbox und QBCore). |
| `hiddenJobs` | Jobs, die nicht auf dem Ausweis stehen. Die Zeile zeigt für sie `-`, zum Beispiel `{ 'unemployed' }`. |

Mit `extra = 'id'` zeigt der Ausweis auf ESX oder Standalone eine 8-stellige Nummer, die aus dem Identifier des Spielers gebildet wird. Derselbe Charakter bekommt immer dieselbe Nummer, und der Identifier lässt sich daraus nicht zurücklesen.

> [!TIP]
> Für eine eigene Zeile, etwa ein Visum-Level oder einen Rang, nutze den Hook `Open.BuildCard`. Siehe [Anpassung](./customization.md#server-hooks).

## Lizenzen

```lua
Config.Licenses = {
    { icon = 'motorcycle', names = { 'drive_bike', 'motorcycle', 'bike' } },
    { icon = 'car',        names = { 'drive', 'driver', 'car' } },
    { icon = 'taxi',       names = { 'taxi' } },
    { icon = 'truck',      names = { 'drive_truck', 'truck', 'cdl' } },
    { icon = 'boat',       names = { 'boat', 'drive_boat' } },
    { icon = 'weapon',     names = { 'weapon' } },
    { icon = 'helicopter', names = { 'helicopter', 'heli', 'aircraft' } },
    { icon = 'plane',      names = { 'plane', 'pilot', 'aircraft' } },
}
```

Jede Zeile ist ein Feld auf dem Ausweis, in dieser Reihenfolge, höchstens acht. Ein Feld leuchtet in der Akzentfarbe, wenn der Spieler eine der Lizenzen aus `names` hat.

| Feld | Bedeutung |
|------|-----------|
| `icon` | Das Bild im Feld: `'motorcycle'`, `'car'`, `'taxi'`, `'truck'`, `'boat'`, `'weapon'`, `'helicopter'` oder `'plane'`. |
| `names` | Die Lizenz-Namen deines Servers, die das Feld leuchten lassen. |

Woher die Namen kommen:

- **Qbox und QBCore:** die Metadaten `licences` des Spielers, zum Beispiel `driver` und `weapon`. Die Lizenz `business` von QBCore hat kein Feld.
- **ESX:** esx_license, zum Beispiel `drive`, `drive_bike`, `drive_truck` und `weapon`. Ohne esx_license liest das Script die Tabelle `user_licenses` über oxmysql.
- **Standalone:** keine Lizenzen. Gib deine eigenen im Hook `Open.GetLicenses` zurück.

Entferne eine Zeile, um ihr Feld wegzulassen. `Config.Card.fields.licenses = false` blendet alle aus.

## Das Foto

```lua
Config.Photo = {
    mode = 'headshot',
    hires = true,
    timeout = 2000,
}
```

| Option | Bedeutung |
|--------|-----------|
| `mode` | `'headshot'` zeigt das Porträt, das das Spiel vom Charakter macht. `'none'` zeigt eine graue Silhouette. |
| `hires` | `true` fragt das Spiel zuerst nach seinem scharfen Porträt (128 x 128 px, mehr gibt das Spiel nicht her) und nimmt das kleine, wenn das nicht rechtzeitig fertig ist. `false` nimmt immer das kleine. |
| `timeout` | Millisekunden, die auf das Porträt gewartet wird. Dauert es länger, bleibt die Silhouette. |

Das Porträt entsteht auf dem Bildschirm des Spielers, der den Ausweis ansieht, von dem Charakter, der neben ihm steht. Für Fotos aus einem Mugshot-Script siehe den Hook `OpenClient.GetPhoto` unter [Anpassung](./customization.md#client-hooks).

## Befehle und Tasten

```lua
Config.Commands = {
    show = 'showid',
    view = 'idcard',
}

Config.Keys = {
    show = '',
    view = '',
}
```

| Option | Bedeutung |
|--------|-----------|
| `Config.Commands.show` | Chat-Befehl, der den Ausweis den Leuten neben dem Spieler zeigt. `false` schaltet den Befehl und seine Taste ab. |
| `Config.Commands.view` | Chat-Befehl, der den Ausweis nur dem Spieler selbst zeigt. `false` schaltet den Befehl und seine Taste ab. |
| `Config.Keys` | Standardtaste pro Befehl, zum Beispiel `'F6'`. `''` legt keine fest. Eine Taste braucht ihren Befehl. Jeder Spieler kann seine eigene unter **Einstellungen > Tastenbelegung > FiveM** festlegen. |

> [!NOTE]
> FiveM merkt sich eine Tastenbelegung pro Spieler. Eine geänderte Standardtaste erreicht nur Spieler, die die Tastenbelegung des Befehls noch nie benutzt haben.

## Wer den Ausweis sieht

```lua
Config.Show = {
    range = 3.0,
    who = 'nearby',
    maxViewers = 6,
    self = true,
    duration = 8000,
    closeKey = 194,
    cooldown = 3000,
    perViewer = 12000,
    notify = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter. Spieler in diesem Abstand sehen den Ausweis. Der Server misst den Abstand. |
| `who` | `'nearby'` zeigt den Ausweis allen in Reichweite. `'nearest'` zeigt ihn nur dem nächsten Spieler. |
| `maxViewers` | Bei `'nearby'`: die nächsten Spieler bis zu dieser Zahl. |
| `self` | Der Spieler sieht seinen eigenen Ausweis, während er ihn zeigt. |
| `duration` | Millisekunden, die der Ausweis auf dem Bildschirm bleibt. |
| `closeKey` | Control-ID der Taste, die den Ausweis früher wegsteckt. `194` ist die Rücktaste. `false` legt keine fest. Siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). |
| `cooldown` | Millisekunden zwischen zwei Ausweisen desselben Spielers. |
| `perViewer` | Millisekunden, bevor dieselbe Person den Ausweis desselben Spielers erneut sieht. Niemand kann jemandem seinen Ausweis ohne Pause ins Gesicht halten. Halte den Wert über `duration`. `0` schaltet es ab. |
| `notify` | Sagt dem Spieler, wie viele Leute den Ausweis sehen, oder dass niemand nah genug steht. |

Nur Spieler im selben Routing Bucket (in derselben Instanz) sehen den Ausweis.

## Die Animation

```lua
Config.Animation = {
    enabled = true,
    dict = 'mp_common',
    clip = 'givetake1_a',
    duration = 1500,
}
```

Der Spieler hält den Ausweis beim Zeigen kurz hin. Die Animation bewegt nur den Oberkörper, der Spieler kann also weitergehen. In Fahrzeugen entfällt sie. `enabled = false` spielt nichts ab.

## Der Ausweis als Item

```lua
Config.Item = {
    name = false,
    action = 'show',
    required = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `name` | Der Name des Items, zum Beispiel `'id_card'`. Wer das Item benutzt, löst aus, was `action` sagt. `false` nutzt kein Item. |
| `action` | `'show'` zeigt den Ausweis den Leuten neben dem Spieler. `'view'` zeigt ihn nur dem Spieler selbst. |
| `required` | `true` lehnt jeden Ausweis ab, solange der Spieler das Item nicht bei sich trägt. Das gilt auch für die Befehle, Tasten und Exports. |

Das Item muss in deinem Inventar existieren. Ein Eintrag für die `data/items.lua` von ox_inventory:

```lua
['id_card'] = {
    label = 'Personalausweis',
    weight = 10,
    stack = false,
    close = true,
    description = 'Dein Personalausweis.',
},
```

Auf QBCore gibt es das Item `id_card` schon, und die Starter-Items von qb-core geben jedem neuen Charakter eines. Beim Benutzen schreibt qb-inventory außerdem seinen eigenen Ausweis in den Chat der Spieler in der Nähe. Damit nur dieser Ausweis erscheint, gib `name` ein eigenes Item, oder entferne den Zweig für `id_card` im Event `qb-inventory:server:useItem` in `qb-inventory/server/main.lua`.

Der Ausweis zeigt immer den Spieler, der ihn benutzt. Ein Item, das einem anderen Spieler abgenommen wurde, zeigt den eigenen Ausweis des neuen Besitzers.

## Sicherheit

```lua
Config.Security = {
    burst = 3,
    perSecond = 0.5,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `burst` | Anfragen, die ein Spieler auf einmal senden darf. |
| `perSecond` | Anfragen, die pro Sekunde nachgefüllt werden. |
| `invalidLimit` | Fehlerhafte Anfragen innerhalb von `invalidWindow`, bevor die Anfragen des Spielers ignoriert werden. |
| `invalidWindow` | Sekunden. Die Länge dieses Fensters und der Sperre. |

Die Standardwerte passen für normales Spielen. Ändere sie nur, wenn du weißt, warum.
