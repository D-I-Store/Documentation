---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource verschlüsselt ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_hitmarker`). Ein falscher Wert fällt auf seinen Standard zurück, und die Konsole sagt es.

## Allgemein

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` nimmt die Sprache von di_core, oder `'en'` / `'de'`. |
| `Config.Debug` | `false` | Schreibt jeden gezählten Treffer (F8-Konsole) und jede Bestätigung (Server-Konsole) in die Konsole. |
| `Config.Command` | `'hitmarker'` | Der Befehl, der das Einstellungsmenü öffnet. `false`: kein Befehl; öffne das Menü mit dem Export `OpenMenu`. |

## Welche Treffer zählen

Nur Treffer, die der Spieler mit seinem eigenen Ped landet, zählen: kein Rammen mit dem Auto, nicht der eigene Ped, kein Auto, keine Leiche, die schon vor dem Treffer tot war.

```lua
Config.Targets = {
    players = true,
    peds = true,
}
```

| Feld | Standard | Was es macht |
| --- | --- | --- |
| `players` | `true` | Treffer auf andere Spieler zählen. |
| `peds` | `true` | Treffer auf jeden anderen Ped zählen: NPCs und Tiere. |

## Die Schadenszahlen

```lua
Config.Numbers = {
    duration = 600,
    height = 1.0,
    scale = 0.4,
    pop = 0.5,
    rise = 0.15,
    drift = 0.3,
    max = 12,
    maxDamage = 999,
    outline = true,
}
```

| Feld | Standard | Was es macht |
| --- | --- | --- |
| `duration` | `600` | Millisekunden, die eine Zahl zu sehen ist. |
| `height` | `1.0` | Meter über der Hüfte des Getroffenen, wo eine Zahl beginnt: über dem Kopf. |
| `scale` | `0.4` | Die Textgröße einer Zahl. |
| `pop` | `0.5` | Wie viel größer eine Zahl beginnt: `0.5` ist 50 % größer, sie schrumpft beim Verblassen auf ihre Größe. `0`: kein Aufploppen. |
| `rise` | `0.15` | Meter, die eine Zahl beim Verblassen aufsteigt. |
| `drift` | `0.3` | Meter, die eine Zahl höchstens zur Seite driftet, zu einer zufälligen Seite, damit sich die Zahlen schneller Treffer nicht verdecken. `0`: gerade nach oben. |
| `max` | `12` | Zahlen gleichzeitig auf dem Bildschirm (1–32). Eine neue ersetzt die älteste. |
| `maxDamage` | `999` | Die höchste angezeigte Zahl. Eine Zahl ist immer ganz; ein Treffer, dessen Schaden sich als keiner liest, zeigt trotzdem `1`, damit der Spieler sieht, dass er getroffen hat. |
| `outline` | `true` | Ein dunkler Rand um die Zahlen, lesbar vor hellem Himmel wie vor dunkler Wand. |

> [!NOTE]
> Jede Zahl auf dem Bildschirm belegt einen der 32 Zeichenursprünge, die GTA pro Frame erlaubt. Jedes andere Skript, das Text in die Welt zeichnet (Namensschilder, Marker mit Text), teilt sie sich. Lass `max` bei 12 oder weniger.

## Treffer auf ein Ped, das ein anderer Client besitzt

Von einem Ped, das ein anderer Client besitzt, sieht das Spiel des Schützen nur die synchronisierte Gesundheit. Das ist jeder andere Spieler und die NPCs in der Nähe anderer Spieler. Mehrere Treffer kommen dort als einer an (drei Treffer à 24 zeigen 72), ein Kill als die ganze Lebensleiste. Mit der Bestätigung liest der Server, was jeder Treffer wirklich angerichtet hat, und sagt es dem Schützen, damit die Zahl stimmt. Der Sound spielt so oder so sofort.

```lua
Config.Confirm = {
    enabled = true,
    timeout = 1000,
}
```

| Feld | Standard | Was es macht |
| --- | --- | --- |
| `enabled` | `true` | Den Server nach dem Schaden dieser Treffer fragen. `false`: die Zahl zeigt sofort, was das Spiel des Schützen gesehen hat. |
| `timeout` | `1000` | Millisekunden, die die Zahl auf den Server wartet. Kommt keine Antwort rechtzeitig, zeigt sie, was das Spiel des Schützen gesehen hat. `0`: dann zeigt sie nichts. |

Der Server antwortet nur Spielern, die ihre Schadenszahlen an haben. Ein Treffer, den eine andere Resource abgebrochen hat, bevor di_hitmarker ihn sah (ein Anticheat, der einen Treffer verwirft), wird nie bestätigt: starte di_hitmarker nach deinem Anticheat. Mit einem `timeout` über `0` zeigt so ein Treffer nach Ablauf trotzdem die eigene Lesart des Schützen; stelle `0` ein, um nur bestätigte Zahlen zu zeigen. Um Treffer an bestimmten Orten stumm zu halten, nutze den Hook `Open.CanConfirm` (siehe [Anpassung](./customization.md#server-hooks)).

## Sounds

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Volume` | `0.1` | Wie laut jeder Treffer-Sound spielt, `0.0` bis `1.0`, im Spiel und in der Vorschau des Menüs. |
| `Config.Sounds` | drei Sounds | Die Sounds, die ein Spieler für einen Treffer und für einen Kopftreffer wählen kann. |
| `Config.ArmourCrackSound` | `'armorbreak.wav'` | Der Sound des Treffers, der die Rüstung des Getroffenen bricht. Er hängt am Treffer-Sound-Schalter des Spielers. `false`: dieser Treffer spielt den Treffer-Sound. |

```lua
Config.Sounds = {
    { id = 'classic', label = 'Classic', file = 'hitmarker.webm' },
    { id = 'popSoft', label = 'Pop Soft', file = 'hit-pop-soft.wav' },
    { id = 'popDrop', label = 'Pop Drop', file = 'hit-pop-drop.wav' },
}
```

| Feld | Was es macht |
| --- | --- |
| `id` | Ein kurzer, eindeutiger Name. Die Einstellungen des Spielers speichern ihn; `Config.Defaults` nutzt ihn. |
| `label` | Der Name im Menü. |
| `file` | Die Datei in `html/sounds/`: eine `.wav`, `.ogg`, `.mp3` oder `.webm`, ein einfacher Dateiname. |

Wie du einen eigenen Sound hinzufügst, steht auf der Seite [Anpassung](./customization.md#eigene-sounds).

## Schriftarten

Die Schriftarten, die ein Spieler für die Zahlen wählen kann: die eigenen Textschriften von GTA.

```lua
Config.Fonts = {
    { id = 4, label = 'Chalet Comprime' },
    { id = 0, label = 'Chalet London' },
    { id = 1, label = 'House Script' },
    { id = 2, label = 'Monospace' },
    { id = 7, label = 'Pricedown' },
}
```

| Feld | Was es macht |
| --- | --- |
| `id` | Die Schrift-ID des Spiels. |
| `label` | Der Name im Menü. |

## Farben

Die Farben, die ein Spieler für jede Trefferart wählen kann. Im Menü gibt es keine freie Farbeingabe: Spieler wählen aus dieser Palette.

```lua
Config.Colors = {
    { hex = '#ffffff', label = 'color_white' },
    { hex = '#ff3232', label = 'color_red' },
    { hex = '#ff8c1a', label = 'color_orange' },
    { hex = '#ffe14d', label = 'color_yellow' },
    { hex = '#42ff48', label = 'color_green' },
    { hex = '#00e5ff', label = 'color_cyan' },
    { hex = '#3461ff', label = 'color_blue' },
    { hex = '#c04dff', label = 'color_purple' },
}
```

| Feld | Was es macht |
| --- | --- |
| `hex` | Die Farbe als `#rrggbb`. |
| `label` | Der Name im Menü: ein Text der Locales (`color_red`, für jede Sprache übersetzt) oder dein eigener Text (`'Pink'`). |

Ein Spieler behält eine Farbe, die du später aus der Palette nimmst; das Menü zeigt ihren Hex-Code, bis er eine andere wählt.

## Einstellungen eines neuen Spielers

Womit ein Spieler beginnt und was **Auf Standard zurücksetzen** im Menü zurückholt. Die eigenen Einstellungen jedes Spielers werden auf seinem PC gespeichert (ein Resource-KVP), pro Server.

```lua
Config.Defaults = {
    numbers = true,
    hitSound = true,
    hitSoundId = 'popSoft',
    headshotSound = true,
    headshotSoundId = 'popDrop',
    font = 4,
    colors = {
        health = '#42ff48',
        armor = '#3461ff',
        headshot = '#ff3232',
    },
}
```

| Feld | Standard | Was es macht |
| --- | --- | --- |
| `numbers` | `true` | Schadenszahlen über dem Getroffenen. |
| `hitSound` | `true` | Ein Sound für jeden Treffer und der Rüstungsbruch-Sound. |
| `hitSoundId` | `'popSoft'` | Der Treffer-Sound: eine `id` aus `Config.Sounds`. |
| `headshotSound` | `true` | Ein eigener Sound für einen Kopftreffer. Aus: ein Kopftreffer spielt den Treffer-Sound. |
| `headshotSoundId` | `'popDrop'` | Der Kopftreffer-Sound: eine `id` aus `Config.Sounds`. |
| `font` | `4` | Eine `id` aus `Config.Fonts`. |
| `colors.health` | `'#42ff48'` | Ein Treffer aufs Leben. |
| `colors.armor` | `'#3461ff'` | Ein Treffer auf jemanden, der danach noch Rüstung trägt. |
| `colors.headshot` | `'#ff3232'` | Ein Treffer auf den Kopf. Er geht vor der Rüstungsfarbe. |

Eine Änderung von `Config.Defaults` erreicht jeden Spieler, der noch nie eine Einstellung geändert hat. Ein Spieler, der irgendeine Einstellung geändert hat, hat alle gespeichert und behält sie, bis er **Auf Standard zurücksetzen** wählt.

## Texte

Jeder Text steht in `locales/en.lua` und `locales/de.lua`. Ändere sie dort; beide Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist.
