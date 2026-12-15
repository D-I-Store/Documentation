---
order: 3
---

# Teile und Preise

`parts.lua` ist die Liste dessen, was die Werkstätten verkaufen. Jede Zeile ist eine Zeile des Bildschirms:

```lua
Parts = {
    { id = 'spoiler', tab = 'body',        mod = 0,  price = 1500, spot = 'rear' },
    { id = 'engine',  tab = 'performance', mod = 11, price = { 4500, 9000, 15000, 22500 }, names = 'stage', spot = 'engine' },
    { id = 'turbo',   tab = 'performance', mod = 18, kind = 'toggle', price = 15000, spot = 'engine' },
    { id = 'color1',  tab = 'colors',      kind = 'color1', price = 1200, spot = 'paint' },
}
```

Eine Zeile erscheint nur bei einem Fahrzeug, das das Teil hat. Lösche eine Zeile, um ein Teil nicht mehr zu verkaufen, oder verschiebe sie, um die Reihenfolge zu ändern.

| Feld | Bedeutung |
|------|-----------|
| `id` | Der eigene Name der Zeile. Ihr Text ist `part_<id>` in den Sprachdateien. |
| `tab` | Der Tab, auf dem sie steht: `'body'`, `'performance'`, `'wheels'` oder `'colors'`. |
| `mod` | Der Mod-Slot des Spiels, für ein einfaches Teil. |
| `kind` | Eine der eingebauten Arten für alles, was kein einfacher Mod-Slot ist, siehe unten. |
| `price` | Was eine Option kostet, siehe [Preise](#preise). |
| `names` | `'stage'` schreibt "Stufe 2" statt "Style 2". |
| `spot` | Wo das Teil von Hand eingebaut wird, siehe [Einbau von Hand](./mounting.md). |

Eine Zeile mit einem Fehler wird ausgelassen, und die Server-Konsole nennt den Grund.

## Arten

| Art | Die Zeile |
|-----|-----------|
| `'toggle'` | Mit `mod`: an oder aus, wie der Turbo. |
| `'xenon'` | Xenon-Licht, einfach oder in einer von 13 Farben. |
| `'tint'` | Die Scheibentönung. |
| `'wheels'` | Die Felgen: eine Zeile pro Familie, siehe [Felgen](#felgen). |
| `'color1'`, `'color2'` | Der erste und der zweite Lack. |
| `'pearl'` | Der Perleffekt über dem Lack. |
| `'wheel_color'` | Die Farbe der Felgen. |
| `'smoke'` | Der Reifenqualm. |
| `'plate_color'` | Das Aussehen des Kennzeichens. |
| `'livery'` | Die Lackierung des Modells. |

## Preise

- Eine Zahl gilt für jede Option der Zeile: `price = 1500`.
- Eine Liste ist ein Preis pro Stufe: `price = { 4500, 9000 }` ist Stufe 1 und Stufe 2. Der letzte gilt für jede Stufe danach.
- Ein Teil auszubauen kostet `Config.RemovePrice`.

Der Preis, den ein Spieler sieht, ist der Preis, der abgebucht wird. Um ihn pro Spieler zu ändern (ein Rabatt für Mechaniker, ein Aufschlag pro Werkstatt), nutze `Open.GetPrice` in `server/open.lua`, siehe [Anpassung](./customization.md).

## Felgen

Die Felgen sind ein Teil mit einer Zeile pro Familie:

```lua
{ id = 'wheels', tab = 'wheels', kind = 'wheels', price = 2000, spot = 'wheels', families = {
    { id = 'sport',   type = 0 },
    { id = 'offroad', type = 4, price = 2600 },
} },
```

`type` ist der Felgentyp des Spiels, `id` nennt den Text `wheels_<id>` der Sprachdateien. Eine Familie kann einen eigenen `price` haben. Ein Fahrzeug trägt Felgen einer Familie, eine Variante in einer Zeile ersetzt im Warenkorb also die der anderen Zeilen. Eine Familie erscheint nur bei einem Fahrzeug, das Varianten von ihr hat.

## Lacke und Reifenqualm

`Config.Colors` ist die Liste der Lacke für die Farb-Zeilen:

```lua
Config.Colors = {
    { index = 0,  hex = '#0D1116' },
    { index = 27, hex = '#C00E1A' },
}
```

`index` ist die Farbnummer des Spiels, mit der das Fahrzeug lackiert wird, `hex` das Farbfeld auf dem Bildschirm. Der Name eines Lacks ist der Text `color_<index>` der Sprachdateien. Ein Lack ohne Text erscheint als "Farbe" mit seiner Nummer.

`Config.Smoke` ist die Liste der Farben des Reifenqualms:

```lua
Config.Smoke = {
    { label = 'smoke_blue', rgb = { 0, 150, 255 }, hex = '#0096FF' },
}
```

`label` ist ein Text der Sprachdateien oder deine eigenen Worte, `rgb` der Qualm und `hex` das Farbfeld.

Ein Fahrzeug mit einer von Hand gemischten Farbe (ein RGB-Lack eines anderen Scripts) zeigt sie in seiner Zeile als "Aktuell". Ein Lack der Liste ersetzt sie.
