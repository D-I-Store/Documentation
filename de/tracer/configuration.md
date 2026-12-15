---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource verschlüsselt ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_tracer`).

## Allgemein

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` übernimmt die Sprache von di_core, sonst `'en'` / `'de'`. |

## Spieler-Einstellungen

Jeder Spieler hat zwei Einstellungen: Tracer an oder aus und ihre Farbe. Er ändert sie im Menü; sie werden auf seinem eigenen PC gespeichert (im Client-Speicher der Resource) und bleiben über Neustarts erhalten. Ein neuer Spieler startet mit `Config.Defaults`.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Defaults.enabled` | `true` | Ob die Tracer eines neuen Spielers an sind. |
| `Config.Defaults.color` | `'#ffe14d'` | Die Farbe, mit der ein neuer Spieler startet (Gelb). Sie muss in `Config.Colors` stehen; sonst gilt die erste Farbe der Liste, und die Serverkonsole meldet das. |

Ein Spieler, dessen gespeicherte Farbe du aus `Config.Colors` entfernst, bekommt wieder die Standardfarbe.

## Farben

`Config.Colors` ist die Palette, aus der ein Spieler wählt, in dieser Reihenfolge. Es gibt keine freie Farbeingabe, also bleibt jeder Tracer auf deinem Server in Farben, die du ausgesucht hast.

```lua
Config.Colors = {
    { id = 'white', color = '#ffffff' },
    { id = 'red', color = '#ff3232' },
    { id = 'orange', color = '#ff8c1a' },
    { id = 'yellow', color = '#ffe14d' },
    { id = 'green', color = '#42ff48' },
    { id = 'cyan', color = '#00e5ff' },
    { id = 'blue', color = '#3461ff' },
    { id = 'purple', color = '#c04dff' },
    { id = 'pink', color = '#ff4dc4', label = 'Pink' },
}
```

| Feld | Was es macht |
| --- | --- |
| `id` | Ein kurzer eindeutiger Name. Das Menü zeigt den Locale-Text `color_<id>` (`color_yellow` ist "Yellow" / "Gelb"). |
| `color` | Die Hex-Farbe der Linie, `#rrggbb`. |
| `label` | Optional: ein fester Name statt des Locale-Textes, praktisch für eine Farbe, die du hinzufügst. Für beide Sprachen trägst du stattdessen `color_<id>` in `locales/en.lua` und `locales/de.lua` ein. |

Eine Farbe ohne gültigen Hex-Wert wird weggelassen, und die Serverkonsole nennt sie.

## Befehl und Taste

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Command` | `'tracer'` | Der Befehl, der das Einstellungsmenü öffnet. `false`: kein Befehl, z. B. wenn nur dein eigenes Menü es über den Export `OpenMenu` öffnet. |
| `Config.Key` | `nil` | Eine Taste für dasselbe Menü, z. B. `'F7'`. Jeder Spieler kann sie in den Tastenbelegungen des Spiels ändern (Einstellungen, Tastenbelegung, FiveM). `nil`: keine Taste. |

> [!NOTE]
> FiveM speichert eine Tastenbelegung für jeden Spieler, sobald sie zum ersten Mal registriert wird. Eine spätere Änderung von `Config.Key` erreicht nur Spieler, die sie noch nicht belegt haben.

## Die Linien

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Tracer.fadeTime` | `500` | Millisekunden, bis eine Linie ausgeblendet ist. |
| `Config.Tracer.maxLines` | `64` | Höchstens so viele Linien gleichzeitig auf dem Bildschirm. Eine weitere verdrängt die älteste. |
| `Config.Tracer.alpha` | `255` | Deckkraft einer frischen Linie, `0` bis `255`. Von hier blendet sie aus. |
| `Config.Tracer.width` | `0.008` | Breite des Bandes in Metern: ein paar Pixel nahe der Mündung, in der Ferne dünner. `0`: kein Band, nur die Linie von einem Pixel. |
| `Config.Tracer.line` | `true` | Eine Linie von einem Pixel unter dem Band, damit eine Linie in der Ferne, wo das Band dünner als ein Pixel ist, nie verschwindet. |
| `Config.Tracer.impactFrames` | `3` | Frames, die eine Kugel auf ihren Einschlag wartet, bevor die Linie stattdessen den Zielpunkt nimmt. |
| `Config.Tracer.aimRange` | `300.0` | Meter, die das Zielen reicht, wenn eine Kugel keinen Einschlag meldet und das Zielen nichts trifft. |

### Wie eine Linie ihr Ende findet

1. Im Frame, in dem eine Kugel fliegt, liest das Script die Mündung der Waffe (die rechte Hand bei einer Waffe ohne Mündungsknochen), den letzten Einschlag, den das Spiel kennt, und die Blickrichtung der Kamera.
2. In den nächsten Frames wartet es, bis das Spiel einen neuen Einschlag meldet. Ein neuer gehört zu dieser Kugel: die Linie führt von der Mündung dorthin.
3. Ohne neuen Einschlag nach `impactFrames` Frames (ein Schuss in den Himmel oder einer, den das Spiel nicht meldet) führt die Linie zum ersten Hindernis in Zielrichtung: Karte, Fahrzeug, Person, Objekt oder Baum. Ist nichts im Weg, endet sie `aimRange` Meter weit draußen.
4. Wartet eine Kugel noch, wenn die nächste fliegt (Automatikwaffen), nimmt sie sofort ihren Zielpunkt. So bekommt jede Kugel ihre Linie.

Eine Schrotladung zeichnet eine Linie, zu dem Einschlag, den das Spiel für sie meldet.

## Waffen

`Config.Weapons` legt fest, welche Waffen Tracer zeichnen: die Waffen der genannten Gruppen, ohne die ausgeschlossenen, plus die hinzugefügten. Nahkampfwaffen, Wurfwaffen, der Benzinkanister und der Feuerlöscher gehören zu keiner der Gruppen und zeichnen nie eine Linie.

```lua
Config.Weapons = {
    groups = { 'GROUP_PISTOL', 'GROUP_SMG', 'GROUP_RIFLE', 'GROUP_MG', 'GROUP_SHOTGUN', 'GROUP_SNIPER', 'GROUP_HEAVY' },
    exclude = { 'WEAPON_STUNGUN', 'WEAPON_STUNGUN_MP', 'WEAPON_FLAREGUN', 'WEAPON_RPG', ... },
    include = { 'WEAPON_MYADDONGUN' },
}
```

| Feld | Was es macht |
| --- | --- |
| `groups` | Die Waffengruppen, die Tracer zeichnen: `GROUP_PISTOL`, `GROUP_SMG`, `GROUP_RIFLE`, `GROUP_MG`, `GROUP_SHOTGUN`, `GROUP_SNIPER`, `GROUP_HEAVY`. Entferne eine Gruppe, um alle ihre Waffen auszuschließen. |
| `exclude` | Einzelne Waffen dieser Gruppen, die keine Linie zeichnen. Standardmäßig die Taser, die Leuchtpistole und die Werfer (RPG, Zielsuchwerfer, Granatwerfer, Kompaktwerfer, Feuerwerkswerfer, EMP-Werfer), deren Geschoss man ohnehin fliegen sieht. |
| `include` | Waffen außerhalb dieser Gruppen, die auch Linien zeichnen, z. B. eine Add-on-Waffe mit eigener Gruppe. |

Fahrzeugwaffen (die Kanone eines Panzers, die Bordkanonen eines Jets) zeichnen keine Linie.

## Zugriff

`Config.Access` legt fest, wer Tracer nutzen darf. Mit `enabled = false` (Standard) dürfen alle.

```lua
Config.Access = {
    enabled = true,
    jobs = { police = 0, sheriff = 2 },
    gangs = nil,
    ace = 'tracer.use',
    admins = true,
}
```

| Feld | Was es macht |
| --- | --- |
| `enabled` | `true`: nur Spieler, auf die eine der Regeln unten passt, dürfen Tracer nutzen. |
| `jobs` | Ein Jobname, eine Liste von Namen oder `{ name = niedrigster Rang }`, wie überall in di_core. |
| `gangs` | Dasselbe für Gangs. Qbox hat Gangs, ESX nicht. |
| `ace` | Ein Ace, z. B. `add_ace group.vip tracer.use allow` in deiner `server.cfg`. |
| `admins` | `true`: alle, die di_core als Admin zählt (`Config.AdminAce` und `Config.AdminGroups` von di_core). |

Ein Spieler braucht eine der Regeln; lass weg, was du nicht nutzt. Der Server prüft sie, wenn der Spieler lädt, wenn sich sein Job oder seine Gang ändert und jedes Mal, wenn er das Menü öffnet. Ein Spieler ohne Zugriff zeichnet keine Tracer, und `/tracer` sagt ihm, dass er keine Tracer nutzen kann. `Open.CanUse` kann die Antwort ändern (siehe [Anpassung](./customization.md#server-hooks)).

Ein Spectate-Tool, das mit dem Export `Follow` einem anderen Spieler folgt, zeigt dessen Tracer unabhängig vom Zugriff.

## Texte

Die Texte stehen in `locales/en.lua` und `locales/de.lua`: das Menü (`ui_*`), die Farbnamen (`color_<id>`), die Hilfe zum Befehl, der Name der Tastenbelegung und die Meldung für einen Spieler ohne Zugriff.
