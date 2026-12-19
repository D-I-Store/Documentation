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
    key = 'X',
    hold = true,
    openDelay = 0,
    inVehicle = 'vehicle',
    maxSlots = 8,
    keys = true,
    command = false,
    replaceOxRadial = true,
}
```

| Option | Bedeutung |
|--------|-----------|
| `key` | Die Standardtaste. Jeder Spieler kann seine eigene festlegen, unter **Einstellungen > Tastenbelegung > FiveM**. [Tastennamen](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/). `''` setzt keine Standardtaste. |
| `hold` | `true`: Taste halten, auf eine Aktion zeigen und loslassen löst sie aus. Loslassen auf einem Eintrag mit Untermenü öffnet das Untermenü, und es bleibt für einen Klick offen. Loslassen in der Mitte oder auf nichts schließt das Menü. `false`: Die Taste öffnet und schließt das Menü, ein Eintrag braucht einen Klick. |
| `openDelay` | Millisekunden. Mit `hold` öffnet sich ein Untermenü, wenn die Maus so lange auf seinem Eintrag steht, während die Taste noch gehalten wird. `0` (Standard) schaltet das aus. |
| `inVehicle` | Die id eines Eintrags in `Config.Items`. Im Fahrzeug zeigt das Menü nur dessen Untermenü, direkt oben: mit `'vehicle'` Motor, Tempomat, Abschließen, Warnblinker, Türen, Fenster, Sitze und Extras. `false` zeigt das ganze Menü wie zu Fuß. |
| `maxSlots` | So viele Stücke hat ein Ring höchstens, von 3 bis 12. Bei mehr Einträgen ist das letzte Stück **Mehr**. |
| `keys` | `true`: Die Pfeiltasten bewegen die Markierung und Enter löst den Eintrag aus. Das Spiel und deine anderen Scripts bekommen diese Tasten ebenfalls, während das Menü offen ist. Setze also `false`, wenn eines davon auf sie reagiert. |
| `command` | Ein Chat-Befehl, der das Menü ebenfalls öffnet und schließt, zum Beispiel `'radial'`. `false` für keinen. |
| `replaceOxRadial` | `true` schaltet das eigene Radialmenü von ox_lib (Taste `Z`, auf einer deutschen Tastatur `Y`) aus, solange Radial Menu läuft. So haben Spieler ein einziges Radialmenü. Was andere Scripts in das Radialmenü von ox_lib legen, ist dann nicht mehr erreichbar: qbx_garages (einparken, Garage öffnen), illenium-appearance (Umkleiden) und scully_emotemenu tun das. Stoppe auch qbx_radialmenu in deiner `server.cfg`: Die Konsole warnt, solange es läuft. `false` behält beide Menüs. |

> [!WARNING]
> Lege das Menü nicht auf Escape, die Rücktaste, Enter oder eine Pfeiltaste. Das Menü nutzt diese Tasten selbst, eine solche Taste würde also zurückgehen oder einen Eintrag auslösen, statt das Menü zu schließen.

> [!NOTE]
> Eine Taste, die ein Spieler schon festgelegt hat, bleibt, wenn du `key` änderst. FiveM speichert die Belegung pro Spieler. Die neue Standardtaste erreicht nur Spieler, die das Script noch nie gestartet haben.

> [!NOTE]
> Das Menü öffnet sich nicht, solange ein Fortschrittsbalken von ox_lib oder di_interact läuft: ox_lib bricht seine Balken mit `X` ab, der Taste des Menüs. Auch scully_emotemenu bricht ein Emote mit `X` ab. Gib die Taste mit `setr scully_emotemenu:emoteCancelKey ""` frei, bevor scully_emotemenu startet, oder gib dem Menü eine andere Taste.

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
| `accent` | Die Farbe des Stücks, auf das die Maus zeigt. Jede CSS-Farbe, zum Beispiel `'#09A4FC'` oder `'rgb(9, 164, 252)'`. Eine Farbe, die das Menü nicht versteht (`'09A4FC'` ohne `#`), ergibt den Standard. |
| `scale` | Die Größe des Menüs, von `0.5` bis `2.0`. `1.0` sind 664 x 664 Pixel auf einem 1080p-Bildschirm. Das Menü passt sich dem Bildschirm von selbst an und wird nie höher als der Bildschirm. |
| `dim` | `true` dunkelt das Spiel hinter dem Menü ab. |

## Der Spieler und das Fahrzeug im Blick

Einträge mit `target` erscheinen nur, solange der Spieler einen Spieler oder ein Fahrzeug in der Nähe ansieht.

```lua
Config.Target = {
    player = { range = 2.5, angle = 14.0 },
    vehicle = { range = 6.0, angle = 22.0 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `range` | Meter zwischen dem Spieler und dem Ziel. Bei einem Fahrzeug muss seine Mitte, seine Front oder sein Heck so nah sein. 2,5 m für einen Spieler ist die Reichweite der üblichen Polizei- und Rettungsdienst-Scripts. |
| `angle` | Grad zwischen der Blickrichtung und dem Ziel. Das Fadenkreuz muss nicht genau darauf liegen: Ein höherer Wert verzeiht mehr. |

"Im Blick" heißt: Das Ziel ist sichtbar, und keine Wand und kein Objekt steht zwischen den beiden. Sind mehrere Ziele im Blick, zählt das, das der Blickrichtung am nächsten liegt. Ein Fahrzeug versperrt den Blick nicht, Einträge für einen Spieler funktionieren also auch aus einem Auto heraus.

Solange nichts markiert ist, nennt die Mitte den Spieler im Blick (`ID 12`), sonst das Fahrzeug im Blick (sein Kennzeichen). Ändere diesen Text mit [`OpenClient.TargetLabel`](./customization.md#client-hooks).

## Der Kofferraum

Der Eintrag **Im Kofferraum verstecken** legt den Spieler in den Kofferraum des Fahrzeugs im Blick. Das Fahrzeug darf nicht abgeschlossen sein, und im Kofferraum darf noch niemand liegen. Der Spieler fährt mit und ist versteckt, solange die Klappe zu ist. Drinnen öffnet `E` die Klappe (nicht, solange das Fahrzeug abgeschlossen ist). Ist sie offen, bringt `E` den Spieler hinter das Fahrzeug, nur solange es steht.

```lua
Config.Trunk = {
    classes = {
        [0] = { forward = 0.6, up = 0.0 },     -- compacts
        [1] = { forward = 0.5, up = 0.0 },     -- sedans
        [2] = { forward = 1.3, up = 0.25 },    -- SUVs
        -- ...
    },
    noModels = { 'adder', 'zentorno', ... },
}
```

| Option | Bedeutung |
|--------|-----------|
| `classes` | Die [Fahrzeugklassen](https://docs.fivem.net/natives/?_0x29439776AAA00A62), in die eine Person passt, und wo sie liegt: `forward` in Metern vom Heck nach vorne, `up` von der Mitte nach oben. Eine fehlende Klasse hat keinen Platz: Motorräder, Fahrräder, Boote, Hubschrauber, Flugzeuge und Züge. |
| `noModels` | Modelle mit dem Motor hinten. Die Klappe dort deckt den Motor ab, keinen Kofferraum. |

## Sitz wechseln

```lua
Config.SeatChangeSpeed = 20
```

So schnell darf ein Fahrzeug höchstens fahren (km/h), während der Spieler mit dem Menü den Sitz wechselt. Ist es schneller, bleibt der Sitz, wie er ist, und der Spieler bekommt eine Meldung. So verlässt kein Fahrer bei voller Fahrt das Steuer. `false` für keine Grenze.

## Kleidung

```lua
Config.Clothing = {
    animations = true,
    male = { top = 15, undershirt = 15, arms = 15, pants = 61, shoes = 34 },
    female = { top = 15, undershirt = 15, arms = 15, pants = 15, shoes = 35 },
}
```

| Option | Bedeutung |
|--------|-----------|
| `animations` | `true` spielt eine kurze Animation, während sich der Spieler umzieht, zu Fuß. |
| `male`, `female` | Die Werte für "nichts" auf den beiden Freemode-Modellen: nacktes Oberteil, Unterhemd und Arme, nackte Beine, nackte Füße. Das sind die Werte des Spiels. Ändere sie nur für ein Kleidungspaket, das andere nutzt. |

Die Kleidungs-Einträge funktionieren auf den beiden Freemode-Modellen, den Spielermodellen von Qbox, ESX und den meisten Servern. Auf jedem anderen Ped erscheint das Menü **Kleidung** nicht. Was der Spieler ablegt, merkt sich das Menü und legt genau das wieder an, mit seiner Farbe. Zieht sich der Spieler zwischendurch anders um (ein Kleidungsladen, ein Outfit), vergisst das Menü, was es sich gemerkt hat.

## Während das Menü offen ist

- Der Spieler läuft und fährt weiter. Die Maus bewegt den Cursor und nicht die Kamera, und sie lenkt weder ein Auto noch ein Flugzeug oder ein U-Boot.
- Schießen, Zielen, Schlagen und das Waffenrad sind aus, weil das Menü die Maus selbst nutzt. Escape schließt das Menü und öffnet nicht das Pausenmenü.
- Der Chat (T und Y) öffnet sich nicht: Was ein Spieler dort tippt, käme auch beim Spiel an.
- Das Menü nimmt nur wenige Tasten: Escape, die Rücktaste und, mit `keys`, die Pfeiltasten und Enter. Jede andere Taste funktioniert wie immer, zum Beispiel die Schnellleiste deines Inventars.
- Das Menü öffnet sich nicht, solange der Spieler tot, bewusstlos oder gefesselt ist, solange ein anderer Bildschirm den Cursor hat (der Chat, ein Inventar) oder solange das Pausenmenü offen ist. Es schließt sich, wenn eines davon eintritt, während es offen ist, und wenn die Prüfung selbst fehlschlägt (zum Beispiel, weil di_core neu startet). Die Prüfung für bewusstlose und gefesselte Spieler ist [`OpenClient.CanOpen`](./customization.md#client-hooks): Ergänze dort dein eigenes Death- oder Fessel-Script, falls es nicht abgedeckt ist.
