---
order: 1
---

# Konfiguration

Alles wird in der `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource escrowed ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_chat`).

## Sprache und Taste

```lua
Config.Locale = 'auto'
Config.Debug = false
Config.Key = 'T'
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `Config.Locale` | `'auto'` | `'auto'` nimmt `Config.Locale` von di_core. Oder ein festes Kürzel: `'en'`, `'de'` oder deine eigene Datei in `locales/`. |
| `Config.Debug` | `false` | Schreibt Debug-Zeilen in die Konsole. |
| `Config.Key` | `'T'` | Die Taste, die die Eingabe öffnet. Sie ist nur der Standard: Spieler ändern sie unter **Einstellungen > Tastenbelegung > FiveM**. |

Für eine eigene Sprache kopierst du `locales/en.lua`, benennst die Datei nach deinem Kürzel und änderst `Locales.en` auf dieses Kürzel.

## Was Spieler schreiben

```lua
Config.Chat = {
    range = 50.0,
    sameBucket = true,

    maxLength = 200,
    history = 100,
    fadeAfter = 10,

    name = 'character',
    showId = true,
    requireCharacter = true,

    burst = 4,
    perSecond = 1.0,

    log = true,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `range` | `50.0` | Wie weit eine Zeile reicht, in Metern. `0` schickt sie an alle. |
| `sameBucket` | `true` | Nur Spieler im selben Routing Bucket (Instanz) bekommen eine Zeile. |
| `maxLength` | `200` | Zeichen einer Zeile. Eine längere Zeile wird abgeschnitten. |
| `history` | `100` | Zeilen, die das Fenster behält. Ältere sind weg. |
| `fadeAfter` | `10` | Sekunden, die das geschlossene Fenster nach der letzten Zeile bleibt. `0`: Es bleibt. |
| `name` | `'character'` | Der Name vor einer Zeile: `'character'` (der Name des Charakters über di_core) oder `'account'` (der FiveM-Name). |
| `showId` | `true` | Zeigt die Server-ID hinter dem Namen: `(#12)`. |
| `requireCharacter` | `true` | Ein Spieler ohne geladenen Charakter kann nicht schreiben. Befehle gehen trotzdem. |
| `burst`, `perSecond` | `4`, `1.0` | Das Tempolimit: Ein Spieler darf `burst` Zeilen auf einmal senden, danach kommen `perSecond` pro Sekunde zurück. |
| `log` | `true` | Schreibt jede Zeile als `[Chat] Name (id): "Text"` in die Server-Konsole. |

Jede Zeile wird auf dem Server gesäubert: Mehrere Leerzeichen werden zu einem, Steuer-, Nullbreiten- und Richtungszeichen fallen weg, und ein Buchstabe behält höchstens drei kombinierende Zeichen. Das Fenster zeigt eine Zeile als Text und nie als Markup.

## Namensfarben und Abzeichen

```lua
Config.Tags = {
    { label = 'Admin', color = '#E5484D', admin = true },
    -- { label = 'Police', color = '#3461FF', job = { police = 0 }, onDuty = true },
    -- { label = 'VIP', color = '#D8AD5A', ace = 'di_chat.vip' },
}
Config.MaxTags = 2
```

Die Liste wird von oben geprüft, und der erste passende Eintrag färbt den Namen des Spielers. Mit `Config.Look.badges = true` stehen die Labels zusätzlich als schräge Abzeichen vor dem Namen, höchstens `Config.MaxTags`. Jeder Eintrag hat ein `label`, eine `color` und eine Regel:

| Regel | Für wen sie passt |
|-------|-------------------|
| `admin = true` | Admins von di_core (`Config.AdminAce`, auf ESX auch `Config.AdminGroups`). |
| `ace = 'di_chat.vip'` | Spieler mit dieser Ace, zum Beispiel `add_ace group.vip di_chat.vip allow`. |
| `job = { police = 0 }` | Spieler mit diesem Job ab diesem Rang. Mit `onDuty = true` nur im Dienst. |
| `gang = { ballas = 0 }` | Spieler in dieser Gang ab diesem Rang (Qbox). |

Für eine Farbe oder ein Abzeichen aus deinem eigenen Script, zum Beispiel ein Level, nutzt du `Open.GetTags` in `server/open.lua` (siehe [Andere Scripts](./compatibility.md#hooks)).

## Team-Befehle

```lua
Config.Commands = {
    clear = 'clearchat',
    mute = 'mute',
    unmute = 'unmute',
}
```

| Befehl | Was er tut |
|--------|------------|
| `/clearchat` | Leert das Fenster jedes Spielers und schreibt eine Server-Zeile. |
| `/mute <id> [minuten]` | Der Spieler kann nicht schreiben. Ohne Minuten gilt es, bis die Resource neu startet. |
| `/unmute <id>` | Hebt die Stummschaltung auf. |

Admins von di_core und die Server-Konsole dürfen sie ausführen. Ändere einen Namen, oder setze einen Eintrag auf `false`, um den Befehl abzuschalten. Eine Stummschaltung liegt im Speicher und hängt an der Lizenz des Spielers: Ein Neuverbinden behält sie, ein Neustart der Resource hebt sie auf.

## Vorschläge

```lua
Config.Suggestions = {
    enabled = true,
    registered = true,
    hide = { '^_', '^%+', '^%-', '^sv_', '^onesync' },
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `enabled` | `true` | Zeigt die Liste unter der Eingabe, während ein Befehl getippt wird. |
| `registered` | `true` | Listet auch Befehle, die kein Script beschrieben hat: jeden Server-Befehl, den die Aces des Spielers erlauben, und jeden Befehl des Spiel-Clients. Mit `false` erscheinen nur beschriebene Befehle. |
| `hide` | siehe oben | Befehle, die nie gelistet werden, als [Lua-Muster](https://www.lua.org/manual/5.4/manual.html#6.4.1) gegen den Namen. |

Ein Befehl ist "beschrieben", wenn ein Script `chat:addSuggestion` für ihn aufgerufen hat, wie es `lib.addCommand` von ox_lib und beide Frameworks tun. Sein Hilfetext und seine Argumente stehen dann in der Liste.

## Nachrichten anderer Scripts

```lua
Config.Compat = {
    messages = true,
    legacyEvent = true,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `messages` | `true` | Zeigt, was andere Scripts an den Chat von FiveM senden. `false` verwirft diese Nachrichten. |
| `legacyEvent` | `true` | Löst für jede Zeile das alte Server-Event `chatMessage` aus, wie es der Chat von FiveM tat. Ein Script, das es abbricht, stoppt die Zeile. |

Unter [Andere Scripts](./compatibility.md) steht, was genau funktioniert.

## Der Look

```lua
Config.Look = {
    accent = '#09A4FC',
    left = 24,
    top = 42,
    width = 494,
    height = 169,
    badges = false,
    scale = 1.0,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `accent` | `'#09A4FC'` | `Server:` vor Zeilen des Servers, der gewählte Vorschlag, der Knopf "Zur neuesten Nachricht" und die Taste Tab. |
| `left`, `top` | `24`, `42` | Abstand von links und von oben, in Pixeln eines 1080p-Bildschirms. |
| `width` | `494` | Die Breite des Fensters. |
| `height` | `169` | Die Höhe der Zeilenliste. 169 zeigt sechs Zeilen. |
| `badges` | `false` | `true` zeigt die Labels aus `Config.Tags` als schräge Abzeichen vor dem Namen. |
| `scale` | `1.0` | Die Größe des ganzen Fensters. |

Jede Größe richtet sich nach der Höhe des Spielfensters, der Chat sieht also bei jeder Auflösung gleich aus.
