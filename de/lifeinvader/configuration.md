---
order: 2
---

# Konfiguration

Alle Einstellungen von Lifeinvader stehen in der `config.lua`.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt in die F8- und die Serverkonsole, was das Script tut. |

## Das Aussehen des Bildschirms

```lua
Config.Look = {
    name = 'Life',
    nameSuffix = 'invader',
    accent = '#F42728',
    highlight = '#8ED336',
    logo = 'default',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `name` | Der fette Teil des Namens im Kopf des Bildschirms. |
| `nameSuffix` | Der leichte Teil daneben. Beide zusammen benennen die Anzeigen in Benachrichtigungen und auf dem Blip. |
| `accent` | Farbe des Logos und des aktiven Schalters. |
| `highlight` | Farbe des Währungszeichens und des Wortes "Angebot" in der Liste. |
| `logo` | Das Logo im Kopf, gezeigt mit 40 x 40 Pixeln: `'default'` (das Megafon), `false` (keins) oder dein eigenes Bild, zum Beispiel `'images/my_logo.png'`. Siehe [Dein eigener Name und dein eigenes Logo](./customization.md#dein-eigener-name-und-dein-eigenes-logo). |
| `currency` | Steht vor jedem Betrag. |
| `numberLocale` | Tausendertrennzeichen, einer von zwei Werten: `'en-US'` schreibt 1,000 und `'de-DE'` schreibt 1.000. |
| `scale` | Größe des Bildschirms. `1.0` sind 284 Pixel Breite auf einem 1080p-Bildschirm, und der Bildschirm wächst mit der Auflösung. Werte von `0.5` bis `3.0`. |

Die Zeile unter dem Namen ("Schalte deine Anzeige!") ist ein Text. Ändere ihn in `locales/`, siehe [Sprachen](./customization.md#sprachen).

## Anzeigen, Preise und Wartezeiten

```lua
Config.Ads = {
    minLength = 10,
    maxLength = 150,
    pricePerChar = 5,
    minPrice = 50,
    cooldown = 300,
    globalCooldown = 5,
    lifetime = 60,
    maxActive = 30,
    ownerCanRemove = true,
    closeAfterPost = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `minLength` | Zeichen, die eine Anzeige mindestens braucht. |
| `maxLength` | Zeichen, die eine Anzeige höchstens haben darf, bis zu `500`. |
| `pricePerChar` | Preis eines Zeichens. |
| `minPrice` | Weniger kostet eine Anzeige nie. |
| `cooldown` | Sekunden, bevor derselbe Spieler seine nächste Anzeige aufgeben darf. Alle Charaktere eines Spielers teilen sich die Wartezeit, und sie übersteht ein erneutes Verbinden. |
| `globalCooldown` | Sekunden zwischen zwei Anzeigen des ganzen Servers, damit sich Benachrichtigungen nie stapeln. `0` schaltet das ab. |
| `lifetime` | Minuten, die eine Anzeige in der Liste bleibt, bis zu `10080` (eine Woche). |
| `maxActive` | Anzeigen, die gleichzeitig in der Liste stehen, bis zu `500`. Eine neue Anzeige schiebt die älteste hinaus, auch wenn deren Zeit noch nicht abgelaufen ist. Setze den Wert hoch genug für dein `lifetime` und `globalCooldown`. |
| `ownerCanRemove` | Spieler dürfen ihre eigenen Anzeigen aus der Liste nehmen. Geld gibt es dafür nicht zurück. |
| `closeAfterPost` | `true` schließt den Bildschirm, nachdem eine Anzeige aufgegeben wurde. `false` zeigt die Liste. |

Der Preis ist die Zahl der Zeichen mal `pricePerChar`, abgerundet, und mindestens `minPrice`. Eine Anzeige mit 40 Zeichen kostet mit den Standardwerten $200. Mit `pricePerChar = 0` und `minPrice = 0` sind Anzeigen kostenlos.

Der Server zählt die Zeichen, nachdem er den Text bereinigt hat. Der Bildschirm zählt genauso, der Preis, den ein Spieler sieht, ist also der Preis, den er zahlt. Jeder Spieler liest eine Anzeige, deshalb bleibt nur reiner Text:

- Zeilenumbrüche werden zu einem Leerzeichen, mehrere Leerzeichen zu einem.
- Unsichtbare Zeichen werden entfernt, und ein Buchstabe behält höchstens zwei übereinander gestapelte Zeichen.
- `<`, `>`, `~`, `^`, `[`, `]`, `\` und der Backtick werden entfernt, ebenso `#` am Anfang des Textes. Das sind die Auszeichnungen von Benachrichtigungs-Scripts, des Spieltexts und des Chats. Ohne das könnte eine Anzeige auf dem Bildschirm jedes Spielers ein Bild von einem beliebigen Server laden.

> [!NOTE]
> Die Anzeigen liegen im Speicher des Servers. Ein Neustart der Ressource oder des Servers leert die Liste und die Wartezeiten.

## Bezahlung

```lua
Config.Payment = { 'cash', 'bank' }
```

Die Konten, von denen eine Anzeige bezahlt wird, in dieser Reihenfolge versucht. Das erste mit genug Geld zahlt, der Spieler wählt nicht. `{ 'bank' }` erlaubt nur das Bankkonto, `{ 'cash' }` nur Bargeld.

Die Kontonamen sind die von di_core, siehe [Konfiguration von di_core](../di_core/configuration.md). Um anders zu bezahlen, zum Beispiel von einem Firmenkonto, ändere die Hooks `Open.Charge` und `Open.Refund`. Siehe [Anpassung](./customization.md#server-hooks).

## Der Kontakt einer Anzeige

```lua
Config.Contact = {
    mode = 'auto',
}
```

| `mode` | Was eine Anzeige zeigt |
|--------|------------------------|
| `'auto'` | Die Telefonnummer des Charakters, wenn es eine gibt, sonst den Namen des Charakters. |
| `'phone'` | Nur die Telefonnummer. Anzeigen von Spielern ohne Nummer zeigen keinen Kontakt. |
| `'name'` | Den Namen des Charakters. |
| `false` | Keinen Kontakt. |

Der Server legt den Kontakt fest. Ein Spieler kann keine andere Nummer eintippen, und der Bildschirm zeigt den Kontakt als gesperrtes Feld.

Die Telefonnummer kommt aus dem Hook `Open.GetPhoneNumber` in der `server/open.lua`. Standardmäßig liest er die Nummer aus den Charakterdaten des Frameworks. Qbox und QBCore speichern eine für jeden Charakter (`charinfo.phone`). ESX speichert keine: Der Standard findet nur dann eine Nummer, wenn ein Handy-Script nach Art von esx_phone `phoneNumber` am Spieler setzt. Für jedes andere Handy-Script änderst du den Hook, zum Beispiel:

```lua
function Open.GetPhoneNumber(src, player)
    return exports['lb-phone']:GetEquippedPhoneNumber(src)
end
```

## Der Wortfilter

```lua
Config.Filter = {
    words = {},
    action = 'refuse',
}
```

| Option | Bedeutung |
|--------|-----------|
| `words` | Wörter, die keine Anzeige enthalten darf, zum Beispiel `{ 'discord', 'teamspeak' }`. Groß- und Kleinschreibung spielt für a bis z keine Rolle. Ein Wort wird auch in einem längeren gefunden: `'bad'` trifft `'badly'`. Der Filter findet kein Wort, das mit ähnlich aussehenden Buchstaben oder mit Punkten zwischen den Buchstaben geschrieben ist. |
| `action` | `'refuse'` nimmt die Anzeige nicht an und sagt dem Spieler, warum. `'censor'` ersetzt das Wort durch Sterne und nimmt die Anzeige an. |

Für deine eigene Prüfung des Textes nutzt du den Hook `Open.CanPost`.

## Die Ankündigung

```lua
Config.Broadcast = {
    enabled = true,
    duration = 10000,
    toAuthor = false,
    muteCommand = 'adsmute',
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | Jeder Spieler mit geladenem Charakter erfährt von einer neuen Anzeige. `false` kündigt nichts an: Anzeigen stehen nur in der Liste. |
| `duration` | Millisekunden, die die Benachrichtigung bleibt. |
| `toAuthor` | `true` schickt die Ankündigung auch an den Spieler, der die Anzeige aufgegeben hat. Er bekommt immer eine Benachrichtigung, die sagt, was er bezahlt hat. |
| `muteCommand` | Ein Befehl, mit dem ein Spieler die Ankündigungen für sich selbst aus- und wieder einschaltet. Die Wahl bleibt auf seinem Computer gespeichert. `false` legt keinen Befehl an. |

Die Benachrichtigung hat den Namen aus `Config.Look` und die Art als Titel ("Lifeinvader: Angebot") und den Text mit dem Kontakt als Nachricht. Für eine Chat-Nachricht oder eine Handy-Benachrichtigung änderst du den Hook `OpenClient.Announce`. Siehe [Anpassung](./customization.md#client-hooks).

## Die Anzeigenbüros

```lua
Config.Offices = {
    { coords = vec4(-1047.9, -233.0, 39.0, 318.0), ped = 'a_f_y_business_02', scenario = 'WORLD_HUMAN_CLIPBOARD' },
}
```

Jede Zeile ist ein Büro. Füge so viele hinzu, wie du willst.

| Feld | Bedeutung |
|------|-----------|
| `coords` | Wo der Mitarbeiter steht: x, y, z und Blickrichtung, so wie dein Koordinaten-Tool sie für einen stehenden Spieler zeigt. |
| `ped` | Das Modell des Mitarbeiters. `false` stellt niemanden hin. |
| `scenario` | Was der Mitarbeiter tut, siehe die [Liste der Szenarien](https://github.com/DioneB/gtav-scenarios). `false` lässt ihn einfach stehen. |
| `blip` | `false` blendet dieses Büro auf der Karte aus. |
| `name` | Der Name des Blips. Ohne ihn der Name aus `Config.Look`. |

Das Standard-Büro ist die Lobby des Lifeinvader-Gebäudes in Rockford Hills. Die Lobby ist ein Kartenteil, den [bob74_ipl](https://github.com/Bob74/bob74_ipl) lädt. Ohne es setzt du `coords` auf einen Platz vor dem Gebäude.

```lua
Config.Office = {
    range = 3.0,
    targetRadius = 1.0,
    blip = { enabled = true, sprite = 475, color = 1, scale = 0.8, shortRange = true },
    spawnDistance = 60.0,
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter um den Punkt des Büros, in denen sich der Bildschirm öffnet. Wer weggeht, schließt ihn. Der Server misst denselben Abstand bei jeder Anzeige. |
| `targetRadius` | Target-Modus: Meter um den Punkt, auf den der Spieler zielt. Die Reichweite bleibt `range`. |
| `blip` | Der Blip jedes Büros. `enabled = false` zeigt keinen. Siehe die [Liste der Blips](https://docs.fivem.net/docs/game-references/blips/). |
| `spawnDistance` | Meter. Ein Mitarbeiter erscheint, wenn ein Spieler so nah kommt, und wird weiter weg wieder entfernt. |

## Interaktion

```lua
Config.Interaction = {
    method = 'key',
    key = 38,
    keyLabel = 'E',
    icon = 'fa-solid fa-bullhorn',
}
```

| Option | Bedeutung |
|--------|-----------|
| `method` | `'key'` zeigt am Büro einen Prompt und öffnet den Bildschirm mit einer Taste. `'target'` nutzt ox_target oder qb-target. Läuft keins von beiden, nimmt das Script die Taste. |
| `key` | Control-ID der Taste. `38` ist E. Siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | Die Taste, wie der Prompt sie zeigt. |
| `icon` | Target-Modus: das Icon der Option. |

Der Bildschirm öffnet sich nicht in einem Fahrzeug, weder am Büro noch mit dem Befehl, und er schließt sich, wenn der Spieler in eines einsteigt. Er öffnet sich nicht, solange der Spieler tot oder am Boden ist. Nur die Team-Liste öffnet sich in einem Fahrzeug.

## Der Befehl der Spieler

```lua
Config.Command = {
    name = 'ads',
    anywhere = 'list',
    key = '',
}
```

| Option | Bedeutung |
|--------|-----------|
| `name` | Der Chat-Befehl. Am Büro tut er dasselbe wie die Taste. `false` registriert keinen Befehl. |
| `anywhere` | Was sich abseits eines Büros öffnet: `'list'` zeigt nur die Liste der laufenden Anzeigen, `'post'` öffnet den ganzen Bildschirm, Anzeigen lassen sich dann von überall aufgeben, `false` öffnet nichts. Der Export `OpenAds` folgt dieser Einstellung ebenfalls. |
| `key` | Standardtaste des Befehls, zum Beispiel `'F7'`. `''` legt keine fest. Jeder Spieler kann unter **Einstellungen > Tastenbelegung > FiveM** seine eigene setzen. |

> [!NOTE]
> FiveM merkt sich eine Tastenbelegung pro Spieler. Ein geänderter Standard erreicht nur Spieler, die die Tastenbelegung des Befehls noch nicht benutzt haben.

## Team

```lua
Config.Staff = {
    command = 'adsadmin',
    ace = 'command.adsadmin',
}
```

| Option | Bedeutung |
|--------|-----------|
| `command` | Der Team-Befehl. `false` registriert keinen. |
| `ace` | Spieler mit diesem Ace dürfen ihn nutzen. Die Admins von di_core dürfen es ebenfalls (`Config.AdminAce` und `Config.AdminGroups` von di_core). |

| Befehl | Was er tut |
|--------|------------|
| `/adsadmin` | Im Spiel: öffnet die Liste mit Autor und Server-ID jeder Anzeige und einem Entfernen-Knopf an jeder. In der Serverkonsole: schreibt die Liste mit den Identifiern. |
| `/adsadmin remove <id>` | Nimmt eine Anzeige aus der Liste. Die Liste der Konsole zeigt die IDs. |
| `/adsadmin clear` | Nimmt jede Anzeige aus der Liste. |

So gibst du einer Gruppe das Recht in deiner `server.cfg`:

```bash
add_ace group.moderator command.adsadmin allow
```

## Sicherheit

```lua
Config.Security = {
    rangeTolerance = 1.5,
    burst = 3,
    perSecond = 0.5,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Bedeutung |
|--------|-----------|
| `rangeTolerance` | Meter, die der Server über `Config.Office.range` hinaus erlaubt, weil die synchronisierte Position etwas nachhängt. |
| `burst` | Anfragen, die ein Spieler auf einmal senden darf. |
| `perSecond` | Anfragen, die pro Sekunde nachgefüllt werden. |
| `invalidLimit` | Fehlerhafte Anfragen innerhalb von `invalidWindow`, bevor die Anfragen des Spielers ignoriert werden. |
| `invalidWindow` | Sekunden. Die Länge dieses Fensters und der Sperre. |

Die Standardwerte passen für normales Spielen. Ändere sie nur, wenn du weißt, warum.
