---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Resource verschlüsselt ist. Eine Änderung braucht einen Neustart der Resource (`ensure di_gangwar`).

## Allgemein

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` nimmt die Sprache von di_core, oder `'en'` / `'de'`. |
| `Config.Debug` | `false` | Schreibt Angriffe, Kämpfer, Kills und Flaggen in die Serverkonsole. |

## Gangs

`Config.Gangs` listet die Gangs, die um Gebiete kämpfen. Der Schlüssel ist die ID der Gang: das Script speichert sie in der Datenbank, und die Admin-Befehle nutzen sie. Das Script kommt ohne Gangs.

```lua
Config.Gangs = {
    vipers = {
        label = 'Vipers',
        color = '#3FBF6A',
        blipColor = 2,
        gang = 'vipers',               -- Qbox
        job = 'vipers',                -- ESX
        ace = 'gangwar.vipers',        -- Standalone
        attackAce = 'gangwar.vipers.attack',
    },
}
```

| Feld | Was es macht |
| --- | --- |
| `label` | Der Name, den alle in den Ansagen, im Menü und auf der Punktetafel lesen. |
| `color` | Die Hex-Farbe der Gang auf der Punktetafel und auf den Flaggenringen. |
| `blipColor` | Die [Blip-Farbe](https://docs.fivem.net/docs/game-references/blips/#blip-colors) ihrer Gebiete. |
| `gang` | Der Name der Framework-Gang. Qbox hat Gangs. |
| `job` | Ein Jobname. ESX hat keine Gangs: eine Gang ist dort ein Job. |
| `ace` | Ein Ace für Standalone, z. B. `add_ace group.vipers gangwar.vipers allow`. |
| `attackAce` | Nur mit `ace`: das Ace, das ein Mitglied für einen Angriff braucht. Ohne darf jedes Mitglied angreifen. |

Ein Spieler gehört zur ersten Gang, deren `gang`, `job` oder `ace` passt. Lass weg, was du nicht nutzt. `Config.AttackGrade` (Standard `2`) ist der niedrigste Rang der Gang oder des Jobs, der einen Angriff starten darf.

## Einen Angriff starten

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.MinDefendersOnline` | `3` | Mitglieder der haltenden Gang, die online sein müssen. Niemand greift eine leere Gang an. |
| `Config.MinAttackers` | `3` | Mitglieder der angreifenden Gang, die am NPC stehen müssen. |
| `Config.AttackRadius` | `30.0` | Meter um den NPC, in denen sie zählen. |
| `Config.UnownedMinPoints` | `30` | Punkte, die die Angreifer für ein freies Gebiet brauchen. Mit weniger bleibt es frei. |

Ein Mitglied startet einen Angriff am NPC des Gebiets mit **Angreifen**. Die Prüfungen laufen in dieser Reihenfolge, und jede Ablehnung hat ihre eigene Meldung: Mitglied einer Gang, der Rang, kein Krieg um dieses Gebiet, keine Abklingzeit, nicht das eigene Gebiet, die eigene Gang in keinem anderen Krieg, die Halter in keinem anderen Krieg, genug Halter online, genug Angreifer am NPC. Mit `Open.CanAttack` kannst du danach eine eigene Regel ergänzen.

## Der Krieg

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.PrepareTime` | `120` | Sekunden zwischen der Ansage und dem Kampf. |
| `Config.Duration` | `1500` | Sekunden, die der Kampf dauert (25 Minuten). |
| `Config.Cooldown` | `43200` | Sekunden nach einem Krieg, bevor das Gebiet wieder angegriffen werden darf (12 Stunden). |
| `Config.FlagTick` | `3` | Alle so viele Sekunden geht jede Flagge an die Seite mit mehr Kämpfern darauf. Gleich viele: niemand. |
| `Config.Points.kill` | `3` | Punkte für einen Kill der anderen Seite in der Zone. Ein Kill außerhalb der Zone oder an der eigenen Gang bringt nichts. |
| `Config.Points.flag` | `1` | Punkte pro Flagge und Tick für die Seite, die sie hält. |
| `Config.Respawn.inside` | `120` | Sekunden, bis ein in der Zone getöteter Kämpfer wieder am Spawn seiner Seite steht. |
| `Config.Respawn.outside` | `60` | Dasselbe für einen Kämpfer, der außerhalb der Zone getötet wurde. |
| `Config.KillMemory` | `10` | Sekunden, die ein Treffer für einen Kill zählt, wenn das Spiel den Täter nicht selbst nennt. |
| `Config.Armour` | `100` | Rüstung eines Kämpfers beim Eintritt in den Kampf und nach jedem Respawn. Die Gesundheit ist immer voll. |

Am Ende gewinnt die Seite mit mehr Punkten. Bei Gleichstand bleibt das Gebiet bei den Haltern. Halter und Abklingzeit werden in der Datenbank gespeichert und überstehen einen Neustart. Ein Neustart der Resource mitten im Krieg beendet ihn ohne Sieger.

### Wer kämpft

Während der Kampf läuft, kämpft jedes Mitglied der beiden Gangs mit, das in die Zone kommt. Ein Kämpfer bleibt es, bis der Krieg endet, auch außerhalb der Zone, eine Verfolgung beendet es also nicht. Mitglieder kommen nur lebend dazu, und `Open.CanFight` kann jemanden draußen halten.

### Waffen

`Config.Weapons` listet die Waffen, die jeder Kämpfer geliehen bekommt, als Waffennamen. Ein Gebiet kann mit `weapons` eigene festlegen. `Config.Ammo` setzt die Schuss pro Waffe (`amount`) und ob das Magazin nie leer wird (`infinite`).

```lua
Config.Weapons = { 'WEAPON_PISTOL50', 'WEAPON_SMG', 'WEAPON_CARBINERIFLE' }
```

## Anzeigen

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.NeutralBlipColor` | `39` | Die Blip-Farbe eines Gebiets, das niemandem gehört (grau). |
| `Config.Flags.blip` | `{ sprite = 38, scale = 0.7 }` | Die Flaggen-Blips, während der Kampf läuft. |
| `Config.Flags.marker` | `{ type = 1, alpha = 90, distance = 120.0 }` | Der Ring am Boden an einer Flagge: sein [Markertyp](https://docs.fivem.net/docs/game-references/markers/), seine Deckkraft und wie weit er zu sehen ist. |

Flaggen-Blips und Ringe nehmen die Farbe der Seite an, die die Flagge hält, weiß, solange es niemand tut. Die Punktetafel von [HUD](../hud/README.md) zeigt die Angreifer links und die Halter rechts.

## Der NPC

`Config.Interaction` setzt die Taste (`key = 38` ist E, siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/)), den Buchstaben im Hinweis und den `radius` um den NPC, in dem der Hinweis erscheint.

Das Menü des NPC hat **Angreifen**, **Fahrzeug ausparken** und **Schließen**. Die Pfeiltasten bewegen, Enter wählt, Esc oder Rücktaste gehen zurück; die Maus geht auch.

## Kriegsfahrzeuge

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.VehicleCooldown` | `15` | Sekunden, bevor derselbe Spieler das nächste Fahrzeug ausparken darf. |
| `Config.VehiclePlate` | `'GANGWAR'` | Das Kennzeichen jedes Kriegsfahrzeugs (höchstens 8 Zeichen). |

Mitglieder beider Gangs parken ab der Ansage Fahrzeuge am NPC aus. Der Server stellt das Fahrzeug an einen freien Platz ihrer Seite und setzt den Spieler hinein. Jedes Fahrzeug eines Krieges wird entfernt, wenn der Krieg endet.

## Admin-Befehle

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Commands.start` | `'gwstart'` | `/gwstart <Gebiet> <Gang>` kündigt einen Angriff dieser Gang an. |
| `Config.Commands.stop` | `'gwstop'` | `/gwstop <Gebiet>` beendet den Krieg ohne Sieger. |
| `Config.Commands.owner` | `'gwowner'` | `/gwowner <Gebiet> <Gang oder none>` setzt den Halter. |
| `Config.Commands.cooldown` | `'gwcooldown'` | `/gwcooldown <Gebiet>` gibt das Gebiet sofort wieder zum Angriff frei. |

Die Befehle sind für Admins von di_core (`IsAdmin`) und die Serverkonsole. Siehe [Anpassung](./customization.md#admin-befehle).

## Gebiete

`Config.Territories` enthält die Gebiete. Das Script kommt ohne Gebiete: baue deine eigenen. Ein Gebiet mit einem Fehler wird in der Serverkonsole genannt und weggelassen.

```lua
Config.Territories = {
    {
        id = 'docks',
        label = 'Docks',
        blip = { sprite = 543, scale = 0.9 },
        zone = {
            center = vec3(1000.0, -3000.0, 5.9),
            radius = 90.0,
        },
        spawns = {
            attacker = vec4(940.0, -2960.0, 5.9, 225.0),
            defender = vec4(1060.0, -3040.0, 5.9, 45.0),
        },
        flags = {
            { coords = vec3(1000.0, -3000.0, 5.9), radius = 6.0 },
            { coords = vec3(970.0, -3030.0, 5.9), radius = 5.0 },
            { coords = vec3(1030.0, -2970.0, 5.9), radius = 5.0 },
        },
        npc = { model = 'g_m_y_lost_01', coords = vec4(880.0, -2950.0, 5.9, 90.0) },
        vehicles = {
            max = 4,
            models = {
                { model = 'baller', label = 'Baller' },
                { model = 'sanchez', label = 'Sanchez', type = 'bike' },
            },
            spawns = {
                attacker = { vec4(875.0, -2940.0, 5.9, 90.0), vec4(875.0, -2934.0, 5.9, 90.0) },
                defender = { vec4(875.0, -2965.0, 5.9, 90.0), vec4(875.0, -2971.0, 5.9, 90.0) },
            },
        },
        owner = nil,
    },
}
```

| Feld | Was es macht |
| --- | --- |
| `id` | Ein kurzer, eindeutiger Name aus Buchstaben, Ziffern, `_` oder `-`. Er wird in der Datenbank gespeichert und von den Admin-Befehlen genutzt. |
| `label` | Der Name, den alle lesen. |
| `blip` | `{ sprite, scale }` in der Mitte der Zone, in der `blipColor` der haltenden Gang. |
| `zone` | `center` und `radius` für einen Kreis. Für jede andere Form füge `poly` hinzu, eine Liste von mindestens drei `vec2`-Ecken; `center` setzt dann den Blip. |
| `spawns` | `attacker` und `defender`: wo jede Seite nach einem Tod wieder auftaucht. Ein `vec4` oder eine Liste davon. |
| `flags` | Bis zu drei Flaggen, jede `{ coords, radius }`. Ein Kämpfer steht innerhalb des Radius auf der Flagge. |
| `npc` | `{ model, coords }`: wo Mitglieder einen Angriff starten und Fahrzeuge ausparken. Stell ihn außerhalb der Zone auf. |
| `weapons` | Die Waffen des Krieges hier. Lass es weg für `Config.Weapons`. |
| `vehicles` | `max` Fahrzeuge pro Seite gleichzeitig, `models` (`{ model, label, type }`, `type` ist `'automobile'`, wenn du es weglässt, oder `'bike'`, `'heli'`, `'boat'` ...) und `spawns` pro Seite. |
| `owner` | Die Gang, die es beim allerersten Start hält. Danach entscheidet die Datenbank. |

> [!TIP]
> Stell dich dorthin, wo ein Spawn oder eine Flagge hin soll, und lies deine Position mit deinem Adminmenü oder einer Koordinaten-Resource ab. Setz die beiden Spawns an gegenüberliegende Enden der Zone und den NPC etwas außerhalb, wo beide Gangs ihn erreichen.

## Texte

Die Texte stehen in `locales/en.lua` und `locales/de.lua`. Die Schlüssel mit `ui_` am Anfang sind die Texte des Menüs.
