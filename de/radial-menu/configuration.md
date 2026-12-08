---
order: 3
---

# Konfiguration

Alle Einstellungen von Radial Menu stehen in der `config.lua`. Die Liste der Einträge hat eine eigene Seite: [Menü-Einträge](./menu-items.md).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt in die F8-Konsole, was das Script tut. |

## Das Menü

```lua
Config.Menu = {
    key = 'F1',
    hold = true,
    tapTime = 250,
    maxSlots = 8,
    keys = true,
    command = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `key` | Die Standardtaste. Jeder Spieler kann seine eigene festlegen, unter **Einstellungen > Tastenbelegung > FiveM**. [Tastennamen](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/). `''` setzt keine Standardtaste. |
| `hold` | `true`: Taste halten, auf einen Eintrag zeigen und loslassen, um ihn auszulösen. Ein kurzes Antippen lässt das Menü für einen Klick offen. `false`: Die Taste öffnet und schließt das Menü, ein Eintrag braucht einen Klick. |
| `tapTime` | Millisekunden. Wird die Taste früher losgelassen, während die Maus auf keinem Eintrag steht, war es ein Antippen: Das Menü bleibt offen. Wird sie später auf keinem Eintrag losgelassen, schließt sich das Menü. |
| `maxSlots` | So viele Stücke hat ein Ring höchstens, von 3 bis 12. Bei mehr Einträgen ist das letzte Stück **Mehr**. |
| `keys` | `true`: Die Pfeiltasten bewegen die Markierung und Enter löst den Eintrag aus. Das Spiel und deine anderen Scripts bekommen diese Tasten ebenfalls, während das Menü offen ist. Setze also `false`, wenn eines davon auf sie reagiert. |
| `command` | Ein Chat-Befehl, der das Menü ebenfalls öffnet und schließt, zum Beispiel `'radial'`. `false` für keinen. |

> [!WARNING]
> Lege das Menü nicht auf Escape, die Rücktaste, Enter oder eine Pfeiltaste. Das Menü nutzt diese Tasten selbst, eine solche Taste würde also zurückgehen oder einen Eintrag auslösen, statt das Menü zu schließen.

> [!NOTE]
> Eine Taste, die ein Spieler schon festgelegt hat, bleibt, wenn du `key` änderst. FiveM speichert die Belegung pro Spieler. Die neue Standardtaste erreicht nur Spieler, die das Script noch nie gestartet haben.

## Das Aussehen

```lua
Config.Look = {
    accent = '#09A4FC',
    scale = 1.0,
    dim = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `accent` | Die Farbe des Stücks, auf das die Maus zeigt. Jede CSS-Farbe. |
| `scale` | Die Größe des Menüs, von `0.5` bis `2.0`. `1.0` sind 664 x 664 Pixel auf einem 1080p-Bildschirm. Das Menü passt sich dem Bildschirm von selbst an. |
| `dim` | `true` dunkelt das Spiel hinter dem Menü ab. |

## Der Spieler und das Fahrzeug im Blick

Einträge mit `target` erscheinen nur, solange der Spieler einen Spieler oder ein Fahrzeug in der Nähe ansieht.

```lua
Config.Target = {
    player = { range = 3.0, angle = 14.0 },
    vehicle = { range = 6.0, angle = 22.0 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter zwischen dem Spieler und dem Ziel. Bei einem Fahrzeug muss seine Mitte, seine Front oder sein Heck so nah sein. |
| `angle` | Grad zwischen der Blickrichtung und dem Ziel. Das Fadenkreuz muss nicht genau darauf liegen: Ein höherer Wert verzeiht mehr. |

"Im Blick" heißt: Das Ziel ist sichtbar, und keine Wand und kein Objekt steht zwischen den beiden. Sind mehrere Ziele im Blick, zählt das, das der Blickrichtung am nächsten liegt. Ein Fahrzeug versperrt den Blick nicht, Einträge für einen Spieler funktionieren also auch aus einem Auto heraus.

## Während das Menü offen ist

- Der Spieler läuft und fährt weiter. Die Maus bewegt den Cursor und nicht die Kamera.
- Schießen, Zielen, Schlagen und das Waffenrad sind aus, weil das Menü die Maus selbst nutzt. Escape schließt das Menü und öffnet nicht das Pausenmenü.
- Das Menü nimmt nur wenige Tasten: Escape, die Rücktaste und, mit `keys`, die Pfeiltasten und Enter. Jede andere Taste funktioniert wie immer, zum Beispiel die Schnellleiste deines Inventars.
- Das Menü öffnet sich nicht, solange der Spieler tot, bewusstlos oder gefesselt ist, solange ein anderer Bildschirm den Cursor hat (der Chat, ein Inventar) oder solange das Pausenmenü offen ist. Es schließt sich, wenn eines davon eintritt, während es offen ist. Die Prüfung für bewusstlose und gefesselte Spieler ist [`OpenClient.CanOpen`](./customization.md#client-hooks): Ergänze dort dein eigenes Death- oder Fessel-Script, falls es nicht abgedeckt ist.
