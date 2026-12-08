---
order: 1
---

# Konfiguration

Alle Einstellungen von Compass & Ping stehen in `config.lua`: Kompass, Ping-Regeln, Ping-Arten, Aussehen und Sicherheit. Wer einen Ping sieht, hat eine eigene Seite: [Wer einen Ping sieht](./sharing.md).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte. `'auto'` nutzt `Config.Locale` aus di_core. Ein fester Code gilt nur für den Kompass. Siehe [Anpassung](./customization.md#sprachen). |
| `Config.Debug` | `false` | Schreibt in die F8- und die Serverkonsole, was das Script tut, zum Beispiel warum ein Ping abgelehnt wurde. |

## Kompass

```lua
Config.Compass = {
    enabled = true,
    top = 16,
    scale = 1.0,
    showPings = true,
    pingEdge = 85,
    edgeAlpha = 153,
    hideWhen = {
        nuiFocus = true,
        hudHidden = false,
        radarHidden = false,
        onFoot = false,
        inVehicle = false,
        dead = false,
    },
    requiredItem = nil,
    toggleCommand = 'compass',
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` schaltet den Kompass aus. Pings funktionieren weiter. |
| `top` | Pixel vom oberen Bildschirmrand. |
| `scale` | `1.0` ist die Design-Größe (642 x 72 Pixel) bei jeder Auflösung. Nimm `1.5` oder `2.0` auf 4K-Bildschirmen. |
| `showPings` | Zeigt jeden Ping auf dem Kompass in seiner Richtung, mit seiner Entfernung. |
| `pingEdge` | Ein Ping, der weiter als so viele Grad zur Seite liegt, wartet am näheren Rand des Kompasses. So ist seine Richtung immer sichtbar. |
| `edgeAlpha` | Deckkraft eines Pings am Rand, `0` bis `255`. |
| `hideWhen` | Wann der Kompass ausgeblendet wird. `true` = ausgeblendet. Siehe unten. |
| `requiredItem` | Item, das der Spieler bei sich tragen muss, um den Kompass zu sehen, zum Beispiel `'compass'`. `nil` = immer. Pro Framework: `{ esx = 'compass', qbox = 'compass', qbcore = 'compass', default = 'compass' }`. Siehe unten. |
| `toggleCommand` | Befehl, mit dem Spieler ihren eigenen Kompass aus- und einblenden. Die Wahl wird auf ihrem PC gespeichert. `false` = kein Befehl. |

Der Kompass erscheint nie über dem Pausenmenü des Spiels und nur, solange der Charakter des Spielers geladen ist.

| `hideWhen` | Blendet den Kompass aus, solange |
|------------|----------------------------------|
| `nuiFocus` | eine UI den Mauszeiger hat: Handy, Inventar, Menüs. |
| `hudHidden` | das HUD des Spiels mit `DisplayHud(false)` ausgeblendet ist. |
| `radarHidden` | die Minimap ausgeblendet ist. |
| `onFoot` | der Spieler zu Fuß ist. |
| `inVehicle` | der Spieler in einem Fahrzeug sitzt. |
| `dead` | der Spieler tot oder am Boden ist. |

> [!WARNING]
> Manche HUD-Scripts blenden das HUD des Spiels dauerhaft aus. Mit `hudHidden = true` würde der Kompass dann nie erscheinen, deshalb ist es standardmäßig aus.

### Das benötigte Item

In einer Tabelle pro Framework nutzt ein Framework, das nicht aufgeführt ist (zum Beispiel Standalone), den Schlüssel `default`. Ohne `default` brauchen Spieler auf diesem Framework kein Item.

```lua
requiredItem = { esx = 'compass', qbox = 'compass', qbcore = 'compass', default = 'compass' },
```

Die Item-Prüfung braucht ein Inventar, das di_core unterstützt. Ohne Inventar erscheint der Kompass ohne das Item, und die F8-Konsole gibt eine Warnung aus.

## Pings

```lua
Config.Ping = {
    enabled = true,
    command = 'di_ping',
    defaultMapper = 'MOUSE_BUTTON',
    defaultKey = 'MOUSE_MIDDLE',
    maxRange = 500.0,
    rangeMargin = 25.0,
    maxLive = 3,
    cooldown = 300,
    rateLimit = 6,
    rateWindow = 10,
    removeScreenRadius = 0.015,
    removeRadius = 4.0,
    mateRadius = 2.5,
    enemyPings = true,
    allowInVehicle = true,
    allowWhileDead = false,
    ownerName = 'character',
    maxDrawn = 12,
}
```

| Option | Bedeutung |
|--------|-----------|
| `enabled` | `false` schaltet Pings aus. Der Kompass funktioniert weiter. |
| `command` | Interner Name der Tastenbelegung. Ändere ihn nur, wenn eine andere Ressource denselben Namen nutzt. |
| `defaultMapper`, `defaultKey` | Die Standardtaste, in den [Input-Mapper-Namen](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/) von FiveM. Für die Taste `G`: `'keyboard'` und `'G'`. |
| `maxRange` | Wie weit vom Spieler entfernt ein Ping gesetzt werden darf, in Metern. |
| `rangeMargin` | Zusätzliche Meter, die der Server akzeptiert, weil sich der Spieler bewegt haben kann, während der Ping unterwegs war. |
| `maxLive` | Aktive Pings pro Spieler. Ein weiterer ersetzt den ältesten. |
| `cooldown` | Millisekunden zwischen zwei Pings eines Spielers. |
| `rateLimit`, `rateWindow` | Höchstens `rateLimit` Pings pro Spieler in `rateWindow` Sekunden, zusätzlich zur Abklingzeit. Jeder Ping spielt einen Ton für alle, die ihn sehen. Das Limit verhindert Ton-Spam. Ein Spieler am Limit bekommt einen kurzen Hinweis. `0` = kein Limit. |
| `removeScreenRadius` | Drückst du die Taste, während eine deiner eigenen Rauten so nah am Fadenkreuz ist, verschwindet dieser Ping, durch Wände und auf jede Entfernung. Ein Anteil der Bildschirmbreite, wie die Größe der Raute in `Config.Look.icon`. `0` = aus. |
| `removeRadius` | Sonst gilt: Drückst du die Taste höchstens so viele Meter von einem eigenen Ping derselben Art entfernt, verschwindet er, statt dass ein neuer gesetzt wird. |
| `mateRadius` | Ein Gegner-Ping so nah an einem Teammitglied, das ihn sieht, wird zum Orts-Ping. Spieler, die den Ping nur über `radius` oder `everyone` sehen und so nah stehen, bekommen ihn nicht. Siehe [Wer einen Ping sieht](./sharing.md#teammitglieder-und-fremde). |
| `enemyPings` | `false` macht jeden Ping zum Orts-Ping. |
| `allowInVehicle` | Spieler dürfen aus einem Fahrzeug pingen. Der Ping geht durch ihr eigenes Fahrzeug hindurch. |
| `allowWhileDead` | Spieler dürfen pingen, während sie tot oder am Boden sind. |
| `ownerName` | Der Name unter dem Ping eines anderen: `'character'` (der Charaktername aus deinem Framework) oder `'player'` (der FiveM-Name). Nur Teammitglieder sehen ihn, siehe [Wer einen Ping sieht](./sharing.md#teammitglieder-und-fremde). |
| `maxDrawn` | Wie viele Pings höchstens in der Welt gezeichnet werden, die nächsten zuerst. Kompass und Karte zeigen alle. Das Spiel erlaubt pro Frame 32 Punkte für Zeichnungen, die an der Welt hängen, geteilt mit jedem Script, das Text in der Welt zeichnet. Bleib also deutlich unter 32. Ein Ping außerhalb des Bildschirms braucht keinen. |

> [!NOTE]
> Die Taste in `config.lua` ist nur der Standard. Sobald ein Spieler einmal beigetreten ist, behält FiveM seine eigene Taste aus **Einstellungen > Tastenbelegung > FiveM**.

Ein Ping auf einem anderen Spieler zu Fuß ist ein Gegner-Ping. Ein Spieler im Fahrzeug, ein Ped, der kein Spieler ist, der Boden, eine Wand oder ein Fahrzeug ergeben einen Orts-Ping. So verrät ein Gegner-Ping nie, wer hinter getönten Scheiben sitzt.

## Ping-Arten

Jeder Ping hat eine Art aus `Config.Kinds`: seine Farbe, wie lange er bleibt, seinen Ton und seinen Blip.

```lua
Config.Kinds = {
    location = {
        color = { 52, 97, 255 },
        duration = 20,
        sound = { name = 'WAYPOINT_SET', set = 'HUD_FRONTEND_DEFAULT_SOUNDSET' },
        blip = { sprite = 1, color = 3, scale = 0.85 },
    },
    enemy = {
        color = { 229, 57, 53 },
        duration = 10,
        sound = { name = '5_SEC_WARNING', set = 'HUD_MINI_GAME_SOUNDSET' },
        blip = { sprite = 1, color = 1, scale = 0.85 },
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `color` | Rot, Grün und Blau der Raute in der Welt und auf dem Kompass. |
| `duration` | Sekunden, die der Ping bleibt. |
| `sound` | Einer der Töne des Spiels, Name und Set ([Liste](https://github.com/DurtyFree/gta-v-data-dumps/blob/master/soundNames.json)). `false` = stumm. |
| `blip` | Sprite, Farbe und Größe des Blips auf der Karte ([Blips](https://docs.fivem.net/docs/game-references/blips/)). `false` = kein Blip. |

Ein Gegner-Ping bleibt kürzer, weil er markiert, wo der Gegner stand. Er folgt ihm nie.

## Aussehen

`Config.Look` legt fest, wie ein Ping aussieht. Die Standardwerte entsprechen dem Design. Ändere sie nur für einen anderen Stil.

| Option | Bedeutung |
|--------|-----------|
| `icon.size`, `icon.border`, `icon.rim` | Größe der Raute, ihres weißen Rahmens und ihres dunklen Rands, als Anteil der Bildschirmbreite. |
| `icon.borderAlpha`, `icon.rimAlpha`, `icon.pulseAlpha` | Deckkraft des Rahmens, des Rands und des Pulses beim Erscheinen. |
| `label.size`, `label.font`, `label.ownerColor` | Größe und Schrift der Entfernung unter der Raute und die Farbe des Absendernamens. |
| `timing` | Wie ein Ping kommt und geht: `popMs` und `popScale` (die Raute erscheint aus einer größeren Größe), `pulseMs` und `pulseScale` (ein Umriss breitet sich von ihr aus), `fadeMs` (sie blendet in ihren letzten Momenten aus). |
| `light` | Das weiche Licht an der Stelle: `enabled`, `maxDistance` vom Spieler, `range` und `intensity`. |
| `compassDiamond`, `compassRimAlpha` | Größe eines Pings auf dem Kompass in Pixeln und die Deckkraft seines dunklen Rands. |
| `blipFlashMs` | Wie lange der Blip blinkt, wenn der Ping erscheint. |

## Sicherheit

```lua
Config.Security = {
    burst = 4,
    perSecond = 4,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Jeder Spieler hat ein Anfragebudget für das Setzen von Pings und eines für das Entfernen: `burst` Anfragen auf einmal, aufgefüllt mit `perSecond` pro Sekunde. Wer mehr als `invalidLimit` fehlerhafte Anfragen in `invalidWindow` Sekunden schickt, wird so lange ignoriert, und die Serverkonsole nennt ihn. Ein unveränderter Client schickt nie eine fehlerhafte Anfrage.

Der Server lehnt einen Ping außerdem ab, solange `Config.Ping.enabled` auf `false` steht, und von einem Spieler, der tot ist (außer mit `allowWhileDead`), keinen Charakter geladen hat, zu weit von der Stelle entfernt ist, innerhalb der Abklingzeit pingt oder über `rateLimit` liegt.
