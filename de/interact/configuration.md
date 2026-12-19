---
order: 1
---

# Konfiguration

Alles wird in der `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource escrowed ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_interact`).

## Sprache

```lua
Config.Locale = 'auto'
```

Die Resource hat zwei eigene Texte: den Hinweis, der ohne Text kam ("Interagieren"), und die Abbrechen-Zeile einer Leiste ("[X] Abbrechen"). `'auto'` nimmt `Config.Locale` von di_core, wo di_core läuft, und sonst Englisch. Ein Kürzel wie `'de'` legt die Sprache fest. Für eine eigene Sprache kopierst du `locales/en.lua`, benennst die Datei nach deinem Kürzel und änderst `Locales.en` auf dieses Kürzel.

## Die Progressbar

```lua
Config.Progress = {
    style = 'cloudrp',
    accent = '#09A4FC',
    label = 'auto',
    icon = 'auto',
    bottom = 'auto',
    scale = 1.0,

    cancelKey = 73,
    cancelLabel = 'X',
    cancelHint = true,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `style` | `'cloudrp'` | Der Look, siehe unten. |
| `accent` | `'#09A4FC'` | Die Farbe des Hexagons und der gefüllten Kästchen, als Hex-Farbe. |
| `label` | `'auto'` | Der Text der Leiste ("Hacke"). `'auto'` zeigt ihn in den beiden cloudrp-Looks und lässt ihn in `'cloudpvp'` weg, wie im Original. `true` oder `false` erzwingt es für jeden Look. |
| `icon` | `'auto'` | Das Icon im Hexagon, wenn ein Script keins nennt. `'auto'` ist die Lampe in `'cloudrp'` und die Stoppuhr in `'cloudpvp'`. Oder `'info'`, `'stopwatch'` oder ein eigenes Bild, siehe [Eigenes Icon](#eigenes-icon). |
| `bottom` | `'auto'` | Abstand zum unteren Bildschirmrand in Pixeln eines 1080p-Bildschirms. `'auto'` ist 48 in den cloudrp-Looks und 16 in `'cloudpvp'`. |
| `scale` | `1.0` | Die Größe der Leiste. `1.2` ist ein Fünftel größer. |
| `cancelKey` | `73` | Die [Control-ID](https://docs.fivem.net/docs/game-references/controls/) der Taste, die eine abbrechbare Leiste abbricht. 73 ist X. |
| `cancelLabel` | `'X'` | Der Name dieser Taste in der Abbrechen-Zeile. |
| `cancelHint` | `true` | Zeigt die kleine Zeile "[X] Abbrechen" unter einer abbrechbaren Leiste. |

### Looks

| `style` | Was er zeigt |
|---------|--------------|
| `'cloudrp'` | Das Hexagon mit einem Icon, darunter der Text und zehn Kästchen. Ein Kästchen füllt sich auf einmal, wenn sein Zehntel geschafft ist. |
| `'cloudrp-plain'` | Dasselbe ohne Hexagon: nur der Text und die Kästchen. |
| `'cloudpvp'` | Das Hexagon mit der Stoppuhr, zehn kleine Kästchen, die sich fließend füllen, und die Prozentzahl daneben. |

## Der Tasten-Hinweis

```lua
Config.Prompt = {
    style = 'cloudpvp',
    accent = '#09A4FC',
    icon = 'info',
    bottom = 'auto',
    scale = 1.0,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `style` | `'cloudpvp'` | `'cloudpvp'`: das Hexagon mit Umriss, der Taste darin und dem Text darunter. `'cloudrp'`: das gefüllte Hexagon der cloudrp-Progressbar mit der Taste darin. |
| `accent` | `'#09A4FC'` | Die Farbe des Hexagons, als Hex-Farbe. |
| `icon` | `'info'` | Das Icon eines Hinweises ohne Taste, zum Beispiel "Das brauchst du hier: Axt": `'info'`, `'stopwatch'` oder ein eigenes Bild. |
| `bottom` | `'auto'` | Abstand zum unteren Bildschirmrand in Pixeln eines 1080p-Bildschirms. `'auto'` ist 16. Solange eine Leiste läuft, steht der Hinweis über ihr. |
| `scale` | `1.0` | Die Größe des Hinweises. |

Eine Taste mit bis zu zwei Zeichen (`E`, `F1`) wird groß gezeichnet. Eine längere (`ALT`, `F10`) wird kleiner gezeichnet, damit sie ins Hexagon passt.

## Die Umrandung

Solange ein Tasten-Hinweis zu sehen ist, bekommt das, wozu er gehört, eine farbige Umrandung. So sieht der Spieler, was die Taste benutzt: den Geldautomaten, die Zapfsäule, die Pflanze, die Tür oder das Auto, an das ein Teil kommt.

```lua
Config.Outline = {
    enabled = true,
    color = '#09A4FC',
    style = 'soft',
    vehicles = true,
    objects = true,
    technique = 'unlit',
    models = {
        ['prop_plant_fern_01b'] = 'default',
    },
    testCommand = false,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `enabled` | `true` | `false` schaltet die Umrandung überall aus. |
| `color` | `'#09A4FC'` | Die Farbe der Umrandung: eine Hex-Farbe oder `{ 9, 164, 252 }`. |
| `style` | `'soft'` | `'soft'`: ein leuchtender Rand, der weich ausläuft. `'solid'`: eine scharfe Linie, 2 Pixel breit. |
| `vehicles` | `true` | Fahrzeuge bekommen sie, zum Beispiel das Auto, an das du ein Teil baust, oder ein Labor-Van. |
| `objects` | `true` | Props bekommen sie, zum Beispiel ein Geldautomat, eine Zapfsäule, eine Kiste, eine Pflanze oder eine Tür. |
| `technique` | `'unlit'` | Wie das Spiel die Form zeichnet, der die Umrandung folgt. `'unlit'` ist der Standard des Spiels und passt für normale Props und Fahrzeuge. |
| `models` | der Farn `prop_plant_fern_01b` | Modelle, die eine andere Technik brauchen: `['Modellname'] = 'Technik'`. Siehe [Ein Modell ohne Umrandung](#ein-modell-ohne-umrandung). |
| `testCommand` | `false` | Der Name eines Befehls, der im Spiel Techniken durchprobiert, zum Beispiel `'outlinetest'`. `false`: kein Befehl. |

Jedes D.I-Store-Skript gibt dieses Ding mit seinem Hinweis mit. Ein Hinweis an einer leeren Stelle, an der nichts steht, umrandet nichts. Die Umrandung gehört zum Tasten-Hinweis: mit einem Target (`ox_target`) gibt es keine. Solange di_interact installiert ist, nutzt jedes Script auf `'auto'` den Tasten-Hinweis, siehe [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion).

> [!NOTE]
> Personen bekommen nie eine Umrandung: Die Umrandung von FiveM unterstützt sie nicht, und das Spiel kann abstürzen. Deshalb bleibt ein Verkäufer oder ein Abnehmer ohne.

### Ein Modell ohne Umrandung

Das Spiel findet den Rand, indem es das Ding ein zweites Mal auf einfache Art zeichnet: die Technik. GTAs eigene Pflanzen, Büsche und Bäume nutzen Shader (`trees`, `trees_normal_spec`), die mit `'unlit'` nichts zeichnen, und zeigen deshalb keine Umrandung. Trage so ein Modell in `models` mit einer Technik ein, die funktioniert. `'default'` funktioniert beim Farn `prop_plant_fern_01b`, der in der Liste steht. Probiere sie bei anderen Pflanzen zuerst.

So findest du die Technik eines Modells im Spiel:

1. Setze `testCommand = 'outlinetest'` und starte `di_interact` neu.
2. Stell dich an das Ding, bis sein Tasten-Hinweis zu sehen ist.
3. Gib in der F8-Konsole `outlinetest default` ein. Zeigt sich keine Umrandung, gib `outlinetest` ein: Der Befehl probiert 27 Techniken nacheinander, jede 2,5 Sekunden lang, und zeigt den Namen jeder Technik als Benachrichtigung.
4. Trage das Modell mit der Technik in `models` ein, setze `testCommand` zurück auf `false` und starte `di_interact` neu.

| Befehl | Was er tut |
|--------|------------|
| `outlinetest` | Probiert die Techniken nacheinander an dem Ding, an dem du stehst. |
| `outlinetest <name>` | Behält eine Technik, auch für die nächsten Dinge, an die du gehst. |
| `outlinetest off` | Zurück zur Config. |

Techniken brauchen einen Spiel-Client ab April 2025. Auf einem älteren behält jedes Modell `'unlit'`. Ein Modell mit gemischten Shadern, etwa eine Palme mit Stamm und Blättern, zeigt die Umrandung vielleicht nur an einem Teil.

> [!TIP]
> GTA hat eine einzige Umrandungsfarbe für das ganze Spiel. Zeichnet eine andere Ressource von dir auch Umrandungen, nutzen beide die Farbe, die zuletzt gesetzt wurde.

## Benachrichtigungen

```lua
Config.Notify = {
    bottom = 220,
    max = 5,
    duration = 5000,
    scale = 1.0,
    kindTitle = true,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `bottom` | `220` | Abstand vom unteren Bildschirmrand zur untersten Karte, in Pixeln eines 1080p-Bildschirms. 220 hält die Karten über der Minimap. Neue Karten kommen unten dazu und schieben die älteren nach oben. |
| `max` | `5` | Wie viele Karten gleichzeitig stehen. Kommt eine dazu, geht die älteste. |
| `duration` | `5000` | Wie lange eine Karte steht, in Millisekunden, wenn ein Script keine Zeit nennt. |
| `scale` | `1.0` | Die Größe der Karten. |
| `kindTitle` | `true` | Eine Karte, die ohne Überschrift kommt, bekommt den Namen ihrer Art als Überschrift (Info, Erfolg, Warnung, Fehler; die Texte `notify_inform`, `notify_success`, `notify_warning` und `notify_error` in `locales/`). `false`: nur die Nachricht, in der Zeile der Überschrift. |

Jede Karte hat eine kurze Überschrift und darunter die Nachricht. Die D-I Store Scripts schicken ihren eigenen Namen als Überschrift, zum Beispiel "Garage" oder "Tankstelle": den Text `notify_title` in den `locales/` des jeweiligen Scripts, den du dort ändern kannst.

Die Art einer Benachrichtigung bestimmt die Farbe ihres Hexagons und ihres Rings: Blau für Info, Grün für Erfolg, Gelb für eine Warnung und Rot für einen Fehler.

## Die Ansage

```lua
Config.Announce = {
    top = 131,
    duration = 10000,
    scale = 1.0,
}
```

| Schlüssel | Standard | Bedeutung |
|-----------|----------|-----------|
| `top` | `131` | Abstand vom oberen Bildschirmrand, in Pixeln eines 1080p-Bildschirms. |
| `duration` | `10000` | Wie lange sie steht, in Millisekunden, wenn keine Zeit genannt ist. |
| `scale` | `1.0` | Die Größe der Karte. |

Es steht immer nur eine Ansage. Eine neue ersetzt die, die gerade steht.

## Eigenes Icon

`icon` nimmt statt der beiden mitgelieferten Icons auch ein Bild. Nutze eine Adresse, die das Spiel laden kann:

```lua
Config.Progress.icon = 'nui://my_resource/images/axe.svg'
```

Das Bild wird mit 16 Pixeln im Hexagon gezeichnet. Ein weißes Bild mit durchsichtigem Hintergrund passt am besten. Die Datei muss in der `fxmanifest.lua` ihrer Resource unter `files` stehen.

Ein Script kann auch für eine einzelne Leiste oder einen einzelnen Hinweis ein Icon nennen, siehe [Exports](./exports.md).
