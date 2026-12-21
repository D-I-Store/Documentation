---
order: 4
---

# Zugang und Interaktion

Wer eine Kiste plündern darf, wie Spieler das Plündern starten (Taste oder Target) und was beim Plündern passiert. Zugangsregeln gelten je Kisten-Typ, die Interaktion für alle Kisten.

## Wer plündern darf

Der `access`-Block einer Kiste entscheidet, wer sie plündern darf. Setze ihn in `Config.CrateDefaults` für jede Kiste oder in einer einzelnen Kiste.

```lua
Config.CrateDefaults = {
    access = {
        jobs = nil,                                -- erlaubte Jobs, nil = keine Job-Regel
        onDutyOnly = false,                        -- mit jobs: nur im Dienst
        blacklistJobs = { 'police', 'ambulance' }, -- diese Jobs können nie plündern
        gangs = nil,                               -- nur Qbox
        requiredItem = nil,                        -- ein Item, das der Spieler dabeihaben muss
    },
}
```

- `access = false` lässt jeden plündern.
- Ein Feld, das auf `nil` bleibt, gilt nicht als Regel.
- Der eigene `access` einer Kiste ersetzt den ganzen Standard-Block. Aus dem Standard wird nichts beigemischt, auch nicht `blacklistJobs`.

### Jobs und Ränge

`jobs` akzeptiert drei Formate:

```lua
access = { jobs = 'police' }                    -- ein Job
access = { jobs = { 'police', 'sheriff' } }     -- einer dieser Jobs
access = { jobs = { police = 2, sheriff = 1 } } -- diese Jobs ab diesem Rang
```

Mit `onDutyOnly = true` muss ein Spieler mit erlaubtem Job zusätzlich im Dienst sein.

### Gesperrte Jobs

```lua
access = { blacklistJobs = { 'police', 'ambulance' } }
```

Spieler mit einem dieser Jobs können nie plündern, egal was die anderen Regeln sagen. Standardmäßig sind das `police` und `ambulance`.

### Gangs

```lua
access = { gangs = { 'ballas', 'vagos' } }
access = { gangs = { ballas = 2 } }  -- ab Gang-Rang 2
```

`gangs` nutzt dieselben Formate wie `jobs`. Gangs gibt es nur auf Qbox. ESX hat kein Gang-System, eine Kiste mit Gang-Regel lässt sich auf ESX also nicht plündern.

### Benötigtes Item

```lua
access = {
    blacklistJobs = { 'police', 'ambulance' },
    requiredItem = { name = 'lockpick', remove = true },
}
```

| Feld | Bedeutung |
|------|-----------|
| `name` | Item, das der Spieler dabeihaben muss. Ein Name je Framework ist möglich, siehe [Belohnungen](./rewards.md#item-namen-je-framework). |
| `count` | Wie viele der Spieler braucht. Standard `1`. |
| `remove` | `true` entfernt das Item (`count` Stück) einmal pro Box, beim ersten Plündern, das etwas auszahlt. Wer es abgegeben hat, holt den Rest dieser Box ohne ein zweites. Alle anderen müssen es weiter dabeihaben, es wird aber nicht noch einmal genommen. Bei `false` oder ohne Angabe behält der Spieler es. |

Ohne das Item sieht der Spieler `Dafür brauchst du: Lockpick`, mit dem Item-Label aus deinem Inventar.

### Jobs online

Kisten haben keine Regel für Spieler online. Sollen vor einem Drop Polizisten oder andere Jobs online sein, nutze `requireJobsOnline` bei einem [Ruf-Item](./call-items.md#optionen-für-ruf-items) oder `requireJobs` für [automatische Drops](./commands.md#automatische-drops).

### Eigene Regeln

Für alles, was die Optionen oben nicht abdecken, ergänze eine Prüfung in `Open.CanCollect` in `server/open.lua`. Sie läuft nach jeder eingebauten Prüfung. Siehe [Anpassung](./customization.md#server-hooks).

## Taste oder Target

`Config.Interaction.method` legt fest, wie Spieler das Plündern starten.

### Taste

```lua
Config.Interaction = {
    method = 'key',
    key = 38,         -- Control-ID, 38 = E
    keyLabel = 'E',   -- im Hinweis und im Fortschrittsbalken angezeigt
    cancelWithKey = true,
    radius = 2.5,
}
```

Innerhalb von `radius` Metern um eine gelandete Box sieht der Spieler den Hinweis `[E] Airdrop plündern` und drückt die Taste zum Plündern. Im Fahrzeug erscheint der Hinweis nicht. Sind mehrere Boxen nah, gilt die nächste.

Erneutes Drücken der Taste, während der Fortschrittsbalken läuft, bricht das Plündern ab, und der Balken zeigt `[E] abbrechen`. Direkt nach einem Plündern wartet die Taste eine halbe Sekunde, damit der Druck zum Abbrechen nicht das nächste Plündern startet. `cancelWithKey = false` schaltet das ab. Eine Kiste mit `collect.canCancel = false` lässt sich auch mit der Taste nicht abbrechen. Mit `method = 'target'` funktioniert das Abbrechen genauso.

`key` ist eine FiveM-Control-ID, siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). Wenn du sie änderst, passe `keyLabel` an.

### Target

```lua
Config.Interaction = {
    method = 'target',
    radius = 2.5,
    targetIcon = 'fa-solid fa-parachute-box',
}
```

Jede gelandete Box bekommt eine Target-Option `Airdrop plündern` mit dem Icon `targetIcon`, nutzbar innerhalb von `radius` Metern. di_core wählt die Target-Ressource (dort `Config.Target`: ox_target).

> [!NOTE]
> Das Aussehen von Hinweis, Fortschrittsbalken und Benachrichtigungen kommt aus `Config.UI` in di_core, für jedes D.I-Store Script gleich. Um es nur für den Airdrop zu ändern, bearbeite `client/open.lua` (siehe [Anpassung](./customization.md#client-hooks)).

## Plündern

### Plünderdauer und Animation

Der `collect`-Block einer Kiste legt das Plündern fest:

```lua
Config.CrateDefaults = {
    collect = {
        duration = 20,
        animation = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 },
        canCancel = true,
        disable = { move = true, car = true, combat = true },
    },
}
```

| Option | Bedeutung |
|--------|-----------|
| `duration` | Sekunden Plündern, pro Box. |
| `animation` | `{ dict, clip, flag }` oder `{ scenario = 'WORLD_HUMAN_...' }` für ein Szenario. `false` = keine Animation. |
| `canCancel` | Der Spieler kann mit der Interaktionstaste (siehe [Taste](#taste)) oder der Abbrechen-Taste des Fortschrittsbalkens abbrechen. |
| `disable` | Steuerung, die beim Plündern gesperrt ist. |

Die eigene `animation` einer Kiste ersetzt die Standard-Animation als Ganzes. Ein Szenario für eine einzelne Kiste:

```lua
Config.Crates = {
    military = {
        collect = { duration = 30, animation = { scenario = 'PROP_HUMAN_BUM_BIN' } },
    },
}
```

### Ablauf beim Plündern

1. Die Box muss gelandet sein. Vorher lehnt der Server mit `Die Kiste ist noch nicht gelandet.` ab.
2. Der Server prüft den Spieler: am Leben, nicht im Fahrzeug, an der Box und erlaubt durch `access`, `requiredItem` und `Open.CanCollect`.
3. Der Fortschrittsbalken `Plündere <label> ...` läuft `collect.duration` Sekunden. Der Server startet seine eigene Uhr.
4. Jede Sekunde (`Config.Security.checkInterval`) prüft der Server, ob der Spieler noch in Reichweite der Box ist und (mit den Standardwerten von `Config.Security`) lebt und zu Fuß ist. Wenn nicht, wird das Plündern abgebrochen.
5. Endet der Fortschrittsbalken, prüft der Server, ob das Plündern so lange gedauert hat, wie es soll, prüft den Spieler erneut und zahlt die Belohnungen aus.

Das Plündern endet auch, wenn der Spieler stirbt, in ein Fahrzeug steigt oder die Box verschwindet.

### Mehrere Spieler an einer Box

Mehrere Spieler können dieselbe Box gleichzeitig plündern. Wer zuerst fertig ist, bekommt die Belohnungen. Die anderen werden gestoppt und sehen `<label> wurde geplündert.` Spieler im Umkreis von 30 Metern um die Box bekommen dieselbe Meldung.

### Tod und Fahrzeuge

Mit `Config.Security.blockWhenDead = true` können tote oder am Boden liegende Spieler nicht plündern. Die Prüfung nutzt die Ped-Gesundheit, die Todes-Metadaten von Qbox und die State Bags `isDead` oder `dead`, die viele Death-Scripts setzen. Nutzt dein Death-Script etwas anderes, ergänze es in `Open.IsDead` in `server/open.lua`.

Mit `Config.Security.blockInVehicle = true` können Spieler nicht aus einem Fahrzeug plündern.
