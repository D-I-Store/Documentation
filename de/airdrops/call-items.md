---
order: 3
---

# Ruf-Items

Ein Ruf-Item ist ein benutzbares Item, das eine Kiste dorthin ruft, wo der Spieler steht, wie eine Signalfackel. Jedes Item kann eines sein, jeweils mit eigenem Kisten-Typ, eigenen Abklingzeiten und Regeln.

## So läuft ein Ruf ab

1. Der Spieler benutzt das Item aus dem Inventar.
2. Der Server prüft Abklingzeiten, das Item, den Zugang, die nötigen Jobs online und den Ort.
3. Der Client prüft, dass der Spieler nicht in einem Interior ist, und spielt die Benutzen-Animation mit einem Fortschrittsbalken ab.
4. Der Server prüft erneut, dass sich der Spieler nicht mehr als 5 Meter bewegt hat und der Ort noch gültig ist, dann nimmt er das Item.
5. Roter Rauch markiert die Stelle. Nach `delay` Sekunden beginnt die Kiste zu fallen, und die Ankündigung geht an jeden Spieler.

Die Benutzung kommt serverseitig aus dem System für benutzbare Items deines Frameworks, ein Client kann sie also nicht fälschen. Schlägt eine Prüfung fehl oder bricht der Spieler den Fortschrittsbalken ab, behält er das Item, und keine Abklingzeit startet.

## Ruf-Item einrichten

### 1. Item im Inventar anlegen

Name, Label und Bild wählst du frei.

ox_inventory, in `ox_inventory/data/items.lua`:

```lua
['airdrop_flare'] = {
    label = 'Airdrop Flare',
    weight = 500,
    stack = true,
    close = true,
    description = 'Calls a supply drop to your position',
},
```

> [!IMPORTANT]
> Gib dem Item in ox_inventory keinen `client`- oder `server`-Block. Die Benutzung muss beim Framework ankommen, wo Airdrops sie registriert.

QBCore, in `qb-core/shared/items.lua` (das Bild kommt nach `qb-inventory/html/images/`):

```lua
airdrop_flare = { name = 'airdrop_flare', label = 'Airdrop Flare', weight = 500, type = 'item', image = 'airdrop_flare.png', unique = false, useable = true, shouldClose = true, description = 'Calls a supply drop to your position' },
```

ESX-Standardinventar, in deiner Datenbank:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES ('airdrop_flare', 'Airdrop Flare', 1, 0, 1);
```

Andere Inventare: Lege das Item so an, wie dein Inventar es dokumentiert, ohne eigene Benutzen-Aktion.

### 2. In Config.CallItems eintragen

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
}
```

Nimm denselben Item-Namen und starte dann `di_airdrop` neu. Etwa 15 Sekunden nach dem Start warnt die Serverkonsole, wenn das Item in deinem Inventar noch nicht existiert: Dann fehlt Schritt 1.

Der Item-Name darf je Framework abweichen:

```lua
Config.CallItems = {
    { item = { esx = 'airdrop_flare', qbox = 'signal_flare', qbcore = 'airdrop_flare' } },
}
```

> [!TIP]
> Lass `Config.CallItems` leer, um Ruf-Items abzuschalten.

## Standardwerte und Überschreibungen

`Config.CallItemDefaults` enthält die Einstellungen, mit denen jedes Ruf-Item startet. Jeder Eintrag in `Config.CallItems` nennt nur, was abweicht, nach denselben Regeln wie bei Kisten (siehe [Konfiguration](./configuration.md#standardwerte-und-überschreibungen)):

- Ein weggelassener Wert nutzt den Standard.
- `false` schaltet eine Funktion ab, zum Beispiel `use = false` oder `signal = false`.
- Tabellen werden Schlüssel für Schlüssel zusammengeführt: `use = { duration = 5 }` behält die Standard-Animation.
- `access` und `requireJobsOnline` ersetzen den Standard als Ganzes.

## Optionen für Ruf-Items

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `item` | (Pflicht) | Item-Name oder ein Name je Framework. |
| `crate` | `'default'` | Kisten-Typ aus `Config.Crates`. Ein unbekannter Typ erzeugt eine Warnung, und das Item wird nicht registriert. |
| `delay` | `30` | Sekunden von der Benutzung, bis die Kiste zu fallen beginnt. |
| `consume` | `true` | Entfernt bei der Benutzung ein Item. `false` = der Spieler behält es. |
| `cooldown` | `10 * 60` | Sekunden, bis derselbe Spieler mit diesem Item wieder rufen kann. `0` = keine. |
| `globalCooldown` | `0` | Sekunden, bis irgendjemand mit diesem Item wieder rufen kann. `0` = keine. |
| `access` | siehe unten | Wer das Item benutzen darf. `false` = jeder. |
| `requireJobsOnline` | `false` | Spieler mit bestimmten Jobs, die online sein müssen, zum Beispiel `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `outdoorsOnly` | `true` | Lehnt den Ruf in Gebäuden und Interiors ab. |
| `minDistance` | `150.0` | Meter Abstand zu jedem anderen Drop. `0` = keine Grenze. |
| `use` | siehe unten | Was der Spieler beim Benutzen tut. `false` = sofort, ohne Animation. |
| `signal` | `true` | Roter Rauch an der Stelle, bis die Kiste landet. |

### access

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `access.jobs` | `nil` | Erlaubte Jobs. `nil` = keine Job-Regel. |
| `access.onDutyOnly` | `false` | Mit `jobs`: nur Spieler im Dienst. |
| `access.blacklistJobs` | `{ 'police', 'ambulance' }` | Jobs, die das Item nie benutzen können. |
| `access.gangs` | `nil` | Erlaubte Gangs (nur Qbox und QBCore). |

Die Formate sind dieselben wie bei Kisten, siehe [Zugang und Interaktion](./access-and-interaction.md#wer-plündern-darf). `requiredItem` gilt nicht für Ruf-Items.

### use

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `use.duration` | `3` | Sekunden des Fortschrittsbalkens. `0` = sofort. |
| `use.animation` | `{ dict = 'anim@mp_fireworks', clip = 'place_firework_3_box', flag = 0 }` | Animation während des Fortschrittsbalkens. `false` = keine. |
| `use.canCancel` | `true` | Der Spieler kann die Benutzung abbrechen. |

Solange der Fortschrittsbalken läuft, sind Bewegung, Fahrzeugsteuerung und Kampf gesperrt.

### signal

Das Signal nutzt den Rauch-Effekt aus `Config.Flare` und brennt, bis die Kiste landet (die Verzögerung plus die Fallzeit der Kiste). Es gibt kein Signal, wenn `delay` auf `0` steht oder `Config.Flare.enabled` auf `false`.

## Abklingzeiten

- **`cooldown`** gilt pro Spieler. Es folgt dem Identifier des Spielers, nicht der Server-ID, ein Reconnect setzt es also nicht zurück.
- **`globalCooldown`** gilt für alle. Nach einem Ruf kann niemand dieses Item benutzen, bis es abgelaufen ist.
- Beide zählen pro Ruf-Item. Zwei verschiedene Ruf-Items haben getrennte Abklingzeiten.
- Beide liegen nur im Arbeitsspeicher. Ein Neustart von `di_airdrop` oder des Servers setzt sie zurück.

Der Spieler sieht die restlichen Sekunden, zum Beispiel `Du kannst erst in 420 Sekunden wieder einen Airdrop rufen.`

## Reservierung

Sobald ein Spieler ein Ruf-Item benutzt, reserviert der Server die Abklingzeiten und die Stelle:

- Die persönliche und die globale Abklingzeit zählen ab diesem Moment, ein zweiter Spieler kann also nicht gleichzeitig rufen.
- Die Stelle zählt für `minDistance` als belegte Drop-Position, zwei Spieler können also nicht nebeneinander rufen.

Schlägt der Ruf fehl oder wird er abgebrochen, wird die Reservierung aufgehoben, und die Abklingzeiten stehen wieder wie vorher. Das Item gibt es zurück, wenn der Drop nicht gespawnt werden kann (zum Beispiel weil `Config.MaxActive` erreicht ist).

## Voraussetzungen und Ablehnungen

| Prüfung | Wenn sie fehlschlägt |
|---------|----------------------|
| Globale Abklingzeit | `Gerade wurde schon ein Airdrop gerufen. Versuch es in %s Sekunden erneut.` |
| Persönliche Abklingzeit | `Du kannst erst in %s Sekunden wieder einen Airdrop rufen.` |
| `access` | `Du darfst keinen Airdrop rufen.` |
| `requireJobsOnline` | `Es sind nicht genug Polizisten im Dienst, um einen Airdrop zu rufen.` |
| In einem Fahrzeug | `Aus einem Fahrzeug heraus kannst du keinen Airdrop rufen.` |
| `minDistance` | `Zu nah an einem anderen Airdrop.` |
| `outdoorsOnly` | `Du brauchst freien Himmel, um einen Airdrop zu rufen.` |
| Während der Benutzung bewegt | `Plündern fehlgeschlagen: Bleib bei der Kiste und versuch es erneut.` |
| `Config.MaxActive` erreicht | `Es sind schon zu viele Airdrops aktiv.` |

`%s` wird durch die restlichen Sekunden ersetzt. Bei Erfolg sieht der Spieler `Airdrop angefordert. Er kommt in %s Sekunden.`, wobei die Zahl der `delay` ist.

## Beispiele

Eine Fackel, die jeden Standardwert nutzt:

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
}
```

Ein selteneres Item für die Military-Kiste mit strengeren Regeln:

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
    {
        item = 'military_signal',
        crate = 'military',
        delay = 60,
        cooldown = 30 * 60,
        globalCooldown = 15 * 60,
        requireJobsOnline = { jobs = { 'police' }, count = 2, onDutyOnly = true },
        minDistance = 300.0,
        use = { duration = 5 },
    },
}
```

Ein wiederverwendbares Funkgerät, das nur Polizisten im Dienst benutzen dürfen, sofort und ohne Rauch:

```lua
Config.CallItems = {
    {
        item = 'supply_radio',
        consume = false,
        cooldown = 60 * 60,
        access = { jobs = { 'police' }, onDutyOnly = true },
        use = false,
        signal = false,
    },
}
```

Weil `access` den Standard-Block als Ganzes ersetzt, gilt die Standard-`blacklistJobs` (in der `police` steht) nicht für das Funkgerät.
