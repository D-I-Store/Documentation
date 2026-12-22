---
order: 1
---

# Konfiguration

Alle Einstellungen von Airdrops stehen in der `config.lua`. Diese Seite behandelt die allgemeinen Optionen, die Kisten-Typen mit ihren Standardwerten, den Helikopter sowie die Einstellungen für Sicherheit und Darstellung.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte. `'auto'` nutzt `Config.Locale` aus di_core. Ein fester Code (`'en'`, `'de'` oder deine eigene Datei) gilt nur für den Airdrop. Siehe [Anpassung](./customization.md#sprachen). |
| `Config.Debug` | `false` | Gibt zusätzliche Details in der Serverkonsole aus, zum Beispiel warum ein automatischer Drop übersprungen wurde. |
| `Config.MaxActive` | `3` | So viele Drops dürfen gleichzeitig existieren, einschließlich Drops, die noch auf ihre Verzögerung warten. Ein Spawn über dem Limit wird abgelehnt. |

## Kisten-Typen

Jeder Drop nutzt einen Kisten-Typ aus `Config.Crates`. Der Schlüssel eines Eintrags ist überall sonst sein Name: in `/airdrop <type>`, in `Config.AutoSpawn.crates`, im `crate` eines Ruf-Items und in `exports.di_airdrop:Spawn`. Lege so viele Typen an, wie du willst.

Das Script bringt zwei Typen mit:

- `default`: das Label `Airdrop` und eine gemischte Belohnungstabelle.
- `military`: ein höherer und längerer Fall, eine längere Lebensdauer, 30 Sekunden Plündern und mehr Geld.

Gekürzt auf die ersten Belohnungen:

```lua
Config.Crates = {
    default = {
        label = 'Airdrop',
        rewards = {
            { type = 'money', account = 'cash', min = 500, max = 1500, chance = 1.0 },
            { type = 'item', name = { default = 'water' }, min = 2, max = 4, chance = 1.0 },
        },
    },

    military = {
        label = 'Military Drop',
        fall = { height = 250.0, duration = 45 },
        lifetime = 15 * 60,
        collect = { duration = 30 },
        rewards = {
            { type = 'money', account = 'cash', min = 2500, max = 5000, chance = 1.0 },
        },
    },
}
```

> [!NOTE]
> Befehle und automatische Drops greifen auf den Typ `default` zurück, wenn kein Typ angegeben ist. Behalte eine Kiste namens `default` in deiner Konfiguration.

## Standardwerte und Überschreibungen

`Config.CrateDefaults` enthält die Einstellungen, mit denen jeder Kisten-Typ startet. Eine Kiste in `Config.Crates` nennt nur, was abweicht.

Die Regeln beim Zusammenführen:

- **Ein gesetzter Wert gewinnt.** `lifetime = 15 * 60` ersetzt die Standard-Lebensdauer.
- **Ein weggelassener Wert nutzt den Standard.**
- **`false` schaltet eine Funktion ab**, nur für diese Kiste, zum Beispiel `access = false` (jeder darf plündern) oder `models = { parachute = false }` (kein Fallschirm).
- **Tabellen werden Schlüssel für Schlüssel zusammengeführt.** `fall = { duration = 45 }` behält die Standard-`fall.height`. `collect = { duration = 30 }` behält die Standardwerte für Animation, Abbrechen und gesperrte Steuerung.
- **Listen ersetzen die Standardliste.** Die `rewards` einer Kiste ersetzen die Standard-Belohnungen, sie kommen nicht dazu.
- **`access` und `animation` ersetzen den Standard immer als Ganzes** (ebenso `requireJobsOnline` bei Ruf-Items), weil sich gemischte Regeln widersprechen können. Eine Kiste mit `access = { jobs = { 'police' } }` übernimmt die Standard-`blacklistJobs = { 'police', 'ambulance' }` nicht.

> [!IMPORTANT]
> `models`, `fall` und `collect` brauchen immer Werte. Setze sie nicht auf `false`. Für eine Kiste ohne Fall nutze `fall = { duration = 0 }`.

Beispiel: eine Kiste, die an drei Stellen von den Standardwerten abweicht.

```lua
Config.Crates = {
    rare = {
        label = 'Rare Drop',
        lifetime = false,                         -- bleibt, bis sie geplündert oder entfernt wird
        multipleLootboxes = { enabled = true },   -- Anzahl und Radius aus den Standardwerten
        access = false,                           -- jeder darf plündern, auch police und ambulance
        rewards = {
            { type = 'money', account = 'black', min = 10000, max = 20000, chance = 1.0 },
        },
    },
}
```

## Kisten-Optionen

Setze jede Option in `Config.CrateDefaults` (für alle Kisten) oder in einer einzelnen Kiste.

### label

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `label` | `nil` | Name in der Ankündigung, im Blip, im Fortschrittsbalken und in Benachrichtigungen. `nil` nutzt den Schlüssel der Kiste. |

### models

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `models.falling` | `'xm3_prop_xm3_box_wood03a'` | Prop, solange die Kiste fällt. |
| `models.landed` | `'xm3_prop_xm3_box_wood03a'` | Prop am Boden. |
| `models.parachute` | `'p_cargo_chute_s'` | Fallschirm an der fallenden Kiste. `false` = kein Fallschirm. |
| `models.parachuteOffset` | `vec3(0.0, 0.0, 0.1)` | Position des Fallschirms relativ zur Kiste. Erhöhe den letzten Wert, wenn der Fallschirm in der Kiste steckt. |

Die Standardwerte sind GTA-Props. Jedes gestreamte Modell funktioniert. [Airdrop Props](../airdrop-props/README.md) ist ein fertiges Kistenpaar für den Fall und den Boden.

> [!IMPORTANT]
> Die Holzkiste ist ein DLC-Prop und braucht einen aktuellen Game Build (`sv_enforceGameBuild` in deiner `server.cfg`). Auf einem älteren Build setzt du `models.falling` und `models.landed` auf `'prop_drop_armscrate_01b'`. Lässt sich ein Modell nicht laden, gibt der Client eine Warnung aus: Ohne fallendes Modell überspringt die Kiste den Fall, ohne gelandetes Modell lässt sich die Box an ihrer Stelle trotzdem plündern.

### helicopter

Ein Helikopter fliegt in `fall.height` über dem Ziel heran, wirft die Kiste ab, sobald er genau darüber ist, und fliegt weiter. Danach fällt die Kiste am Fallschirm. Alle Spieler sehen denselben Flug an derselben Stelle. Der Helikopter ist nicht vernetzt, man kann ihn also weder abschießen noch einsteigen.

| Option | Standard | Bedeutung |
|--------|---------|---------|
| `helicopter.model` | `'cargobob'` | Modell des Helikopters. `false` = kein Helikopter: Die Kiste fällt sofort vom Himmel. `helicopter = false` bewirkt dasselbe. |
| `helicopter.pilot` | `'s_m_m_pilot_02'` | Pilot auf dem Sitz. `false` = kein Pilot. |
| `helicopter.speed` | `30.0` | Meter pro Sekunde. |
| `helicopter.distance` | `1200.0` | Meter, aus denen er heranfliegt und wieder wegfliegt. |

Der Flug dauert `distance / speed` Sekunden, bevor der Fall beginnt, mit den Standardwerten 40 Sekunden. Der Server rechnet ihn mit ein: Plündern vor der Landung wird abgelehnt, und die Lebensdauer beginnt mit der Landung.

Der Helikopter kommt aus einer zufälligen Richtung oder aus dem `heading` des Ortes eines automatischen Drops (siehe [Befehle](./commands.md#orte)). Er fliegt eine gerade Linie und weicht dem Gelände nicht aus. Gib einem Ort also ein `heading`, wo der Weg über Hügel oder hohe Gebäude führt, oder erhöhe `fall.height`.

### fall

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `fall.height` | `200.0` | Meter über dem Ziel, in denen die Kiste startet. Der Helikopter fliegt in dieser Höhe. |
| `fall.duration` | `30` | Sekunden, die der Fall dauert. `0` = die Kiste landet sofort. |

Vor Ablauf der Fallzeit lehnt der Server jedes Plündern ab.

### lifetime

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `lifetime` | `10 * 60` | Sekunden nach der Landung, bis eine ungeplünderte Kiste verschwindet. `false` = sie bleibt, bis sie geplündert oder entfernt wird. |

### multipleLootboxes

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `multipleLootboxes.enabled` | `false` | Mehrere Boxen pro Drop. |
| `multipleLootboxes.count` | `3` | Boxen pro Drop. |
| `multipleLootboxes.radius` | `5.0` | Meter um das Ziel, in denen die Boxen landen. |

Wie Belohnungen bei mehreren Boxen funktionieren, steht unter [Belohnungen](./rewards.md#mehrere-boxen-pro-drop).

### collect

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `collect.duration` | `20` | Sekunden Plündern, pro Box. |
| `collect.animation` | `{ dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 }` | Animation während des Fortschrittsbalkens. `{ dict, clip, flag }` oder `{ scenario = 'WORLD_HUMAN_...' }`. `false` = keine. |
| `collect.canCancel` | `true` | Der Spieler kann mit der Interaktionstaste oder der Abbrechen-Taste des Fortschrittsbalkens abbrechen. |
| `collect.disable` | `{ move = true, car = true, combat = true }` | Steuerung, die beim Plündern gesperrt ist. |

Den ganzen Ablauf beim Plündern findest du unter [Zugang und Interaktion](./access-and-interaction.md#plündern).

### access

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `access` | siehe unten | Wer plündern darf. `false` = jeder. |
| `access.jobs` | `nil` | Erlaubte Jobs. `nil` = keine Job-Regel. |
| `access.onDutyOnly` | `false` | Mit `jobs`: nur Spieler im Dienst. |
| `access.blacklistJobs` | `{ 'police', 'ambulance' }` | Jobs, die nie plündern können. |
| `access.gangs` | `nil` | Erlaubte Gangs (nur Qbox). |
| `access.requiredItem` | `nil` | Ein Item, das der Spieler dabeihaben muss, zum Beispiel `{ name = 'lockpick', remove = false }`. |

Formate und Beispiele: [Zugang und Interaktion](./access-and-interaction.md#wer-plündern-darf).

### rewards

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `rewards` | `{}` | Die Belohnungstabelle. Siehe [Belohnungen](./rewards.md). |

## Interaktion

`Config.Interaction` legt fest, wie Spieler das Plündern starten. Details: [Zugang und Interaktion](./access-and-interaction.md#taste-oder-target).

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `method` | `'key'` | `'key'` (Taste nahe der Kiste drücken) oder `'target'` (ox_target über di_core). |
| `key` | `38` | Control-ID der Taste, `38` ist `E`. Siehe die [FiveM-Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | `'E'` | Tastenname im Hinweis und im Fortschrittsbalken. |
| `cancelWithKey` | `true` | Erneutes Drücken der Taste bricht das Plündern ab (wo `collect.canCancel` der Kiste es erlaubt). |
| `radius` | `2.5` | Meter um die Kiste, in denen der Hinweis oder die Target-Option erscheint. |
| `targetIcon` | `'fa-solid fa-parachute-box'` | Icon der Target-Option. |

## Sicherheit

`Config.Security` enthält die Server-Prüfungen gegen Cheater. Ändere sie nur, wenn du weißt, warum.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `rangeXY` | `8.0` | Horizontale Meter um die Box, in denen ein Plündern akzeptiert wird. |
| `heightSlack` | `10.0` | Meter unter der Box und über der Fallhöhe, die noch akzeptiert werden. |
| `channelSlack` | `1000` | Millisekunden, die ein Plündern kürzer sein darf als seine Dauer (Netzwerk-Latenz). |
| `channelLate` | `10000` | Millisekunden, die ein Plündern länger sein darf als seine Dauer (Laden der Animation, Lag). |
| `blockInVehicle` | `true` | Kein Plündern aus einem Fahrzeug. |
| `blockWhenDead` | `true` | Kein Plündern, wenn der Spieler tot oder im Last Stand ist. |
| `checkInterval` | `1000` | Millisekunden zwischen den Server-Prüfungen, ob ein Spieler beim Plündern an der Box bleibt. |

## Blip

`Config.Blip` legt die Markierung auf der Karte fest. Jeder Drop bekommt einen Blip an seiner Zielposition.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `enabled` | `true` | Blip anzeigen. |
| `sprite` | `94` | Sprite des Blips. |
| `color` | `1` | Farbe des Blips. |
| `scale` | `0.9` | Größe des Blips. |
| `shortRange` | `false` | `true` zeigt den Blip nur, wenn der Spieler in der Nähe ist. |
| `radius` | `75.0` | Meter des Gebietskreises um den Drop. `0` = kein Kreis. |
| `radiusColor` | `1` | Farbe des Gebietskreises. |
| `radiusAlpha` | `90` | Deckkraft des Gebietskreises. |

## Rauch

`Config.Flare` legt den roten Rauch an jeder gelandeten Box fest. Ruf-Items nutzen denselben Effekt für ihr Signal.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `enabled` | `true` | Rauch anzeigen. `false` schaltet auch den Signalrauch der Ruf-Items ab. |
| `asset` | `'core'` | Partikel-Asset. |
| `effect` | `'exp_grd_flare'` | Partikel-Effekt. |
| `scale` | `1.0` | Größe des Effekts. |

## Ankündigung

`Config.Announce` schickt eine Nachricht an jeden Spieler, wenn der Helikopter startet, ohne Helikopter, wenn die Kiste zu fallen beginnt.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `enabled` | `true` | Ankündigung senden. |
| `showStreet` | `true` | Straßenname des Landeplatzes anhängen. |
| `type` | `'inform'` | Typ der Benachrichtigung. |
| `duration` | `10000` | Millisekunden, die die Benachrichtigung sichtbar bleibt. |

Mit einer Verzögerung (durch den Befehl, einen automatischen Drop oder ein Ruf-Item) kommt die Ankündigung, wenn der Helikopter nach der Verzögerung startet, nicht wenn der Drop angefordert wird.

## Weitere Abschnitte

- `Config.AutoSpawn` und `Config.Commands`: siehe [Befehle](./commands.md).
- `Config.CallItemDefaults` und `Config.CallItems`: siehe [Ruf-Items](./call-items.md).
