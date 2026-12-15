---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource verschlüsselt ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_paintball`).

## Allgemein

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` nimmt die Sprache von di_core, sonst `'en'` / `'de'`. |
| `Config.Debug` | `false` | Schreibt Lobbys, Beitritte und Runden in die Serverkonsole. |
| `Config.LeaveCommand` | `'leavepaintball'` | Der Befehl, mit dem man die Arena verlässt. |

## Punkte

`Config.Points` legt fest, wo Spieler die Lobbyliste öffnen. Jeder Punkt bekommt einen Anbieter, einen Blip und den Tastenhinweis.

```lua
Config.Points = {
    { coords = vec4(-263.63, -2014.17, 30.15, 205.24), radius = 2.0, ped = 'g_m_y_mexgoon_01', blip = { sprite = 432, color = 46, scale = 0.8 } },
}
```

| Feld | Was es macht |
| --- | --- |
| `coords` | Wo der Anbieter steht: x, y, z und Blickrichtung. |
| `radius` | Meter um ihn herum, in denen der Hinweis erscheint. |
| `ped` | Das Model des Anbieters, oder `false` für keinen. |
| `blip` | `{ sprite, color, scale }` oder `false` für keinen. |
| `groups` | Wer hier spielen darf: `nil` für alle, `'police'`, `{ 'police', 'sheriff' }` (jeder Rang) oder `{ police = 2 }` (Job oder Gang, niedrigster Rang). |

`Config.Interaction` legt die Taste fest (`key = 38` ist E, siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/)) und den Buchstaben, den der Hinweis zeigt.

## Lobbys

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `nameLength` | `24` | Zeichen eines Lobbynamens. |
| `passwordLength` | `16` | Zeichen eines Passworts. Ein Passwort ist optional. |
| `minPlayers` | `2` | Die kleinste "Max. Spieler"-Zahl, die ein Ersteller wählen kann. |
| `maxPlayers` | `20` | Die größte. |
| `defaultPlayers` | `10` | Was das Feld zuerst zeigt. |
| `maxLobbies` | `10` | Lobbys, die gleichzeitig auf dem Server offen sein können. |
| `bucketStart` | `7300` | Jede Lobby spielt in einem eigenen Routing Bucket: diese Zahl plus ihr Platz (7301 bis 7310). Wähle einen Bereich, den keine andere Resource nutzt. |
| `createGroups` | `nil` | Wer eine Lobby erstellen darf, in derselben Form wie `groups` eines Punkts. Beitreten darf jeder, der spielen darf. |

## Runden

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `time` | `600` | Sekunden, die eine Runde dauert. |
| `hits` | `1` | Treffer, bis ein Spieler raus ist. Echtes Paintball: ein Treffer und du bist raus. |
| `respawn` | `5` | Sekunden, die ein Spieler raus ist, bevor er wieder an seinem Spawn steht. |
| `protection` | `3` | Sekunden nach einem Spawn, in denen Treffer nicht zählen. |
| `pause` | `10` | Sekunden zwischen zwei Runden. |
| `minPerTeam` | `1` | Eine Runde läuft, sobald jedes Team so viele Spieler hat. Wird ein Team leer, wartet die Runde. |

Ein Treffer zählt, solange eine Runde läuft, mit einer Waffe der Lobby, auf einen Spieler des anderen Teams. Jeder andere Schaden zwischen Spielern in der Arena wird auf dem Server gestoppt.

## Teams

`Config.Teams` enthält die Farbe jedes Teams auf der Punktetafel. Die Namen kommen aus den Texten `team_1` und `team_2` der Sprachdateien (Lila und Grün).

## Waffen

`Config.Ammo` legt die Munition pro Waffe fest (`amount`) und ob das Magazin nie leer wird (`infinite`).

`Config.Weapons` listet die Waffen, aus denen ein Ersteller wählen kann, nach Kategorie. Der Name einer Kategorie kommt aus dem Text `category_<id>` der Sprachdateien oder aus ihrem eigenen `label`.

```lua
Config.Weapons = {
    {
        id = 'pistols',
        weapons = {
            { name = 'WEAPON_PISTOL', label = 'Pistol' },
            { name = 'WEAPON_COMBATPISTOL', label = 'Combat Pistol' },
        },
    },
}
```

`Config.WeaponImages` ist das Bild einer Waffe in der Liste: `'auto'` nimmt die Bilder von ox_inventory, wenn es läuft, eine volle Adresse mit `%s` für den Waffennamen nimmt deine eigenen, `false` zeigt keine.

## Maps

`Config.Maps` enthält die Spielfelder, auf denen eine Lobby gespielt werden kann. Das Script kommt ohne Maps: baue deine eigenen. Eine Map braucht einen Namen und eine Liste von Spawns für jedes Team; eine Map mit einem Fehler wird in der Serverkonsole genannt und weggelassen.

```lua
Config.Maps = {
    {
        label = 'Construction Site',
        area = 'Pillbox Hill',
        image = 'construction.jpg',
        center = vec3(-161.0, -990.0, 29.29),
        radius = 70.0,
        spawns = {
            { vec4(-152.10, -956.80, 29.29, 160.0), vec4(-141.70, -979.40, 29.29, 200.0) },
            { vec4(-170.40, -1007.30, 29.29, 340.0), vec4(-132.60, -1017.20, 27.28, 70.0) },
        },
    },
}
```

| Feld | Was es macht |
| --- | --- |
| `label` | Der Name der Map auf den Lobbykarten. |
| `area` | Die kleine Zeile darunter, z. B. der Stadtteil. |
| `image` | Das Bild der Lobbykarten: eine Datei in `html/images/` (`'construction.jpg'`), eine volle Adresse (`https://...` oder `nui://resource/file.png`) oder `nil` für keines. PNG-, JPG- und WebP-Dateien in `html/images/` werden von selbst geladen. |
| `spawns` | Zwei Listen von Spawns (x, y, z, Blickrichtung): die erste für Team 1, die zweite für Team 2. Ein Spieler spawnt an einem zufälligen Spawn seines Teams. |
| `center`, `radius` | Der Kreis des Spielfelds. Wer ihn verlässt, wird an einen Spawn seines Teams zurückgesetzt. Lass `radius` weg für keine Grenze. |

> [!TIP]
> Stell dich dorthin, wo ein Spawn sein soll, und lies deine Position mit deinem Adminmenü oder einer Koordinaten-Resource ab. Setz die Spawns der beiden Teams an entgegengesetzte Enden des Felds, mit Deckung dazwischen.

## Die Arena

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `noDamage` | `true` | Schaden durch Stürze, Feuer oder Explosionen wird sofort geheilt: beim Paintball zählen nur Treffer. |
| `noVehicles` | `true` | In der Arena kann man in keine Fahrzeuge einsteigen. |

## Texte

Die Texte stehen in `locales/en.lua` und `locales/de.lua`. Die Schlüssel, die mit `ui_` beginnen, sind die Texte des Bildschirms.
