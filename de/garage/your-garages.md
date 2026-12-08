---
order: 2
---

# Deine Garagen

Garage ersetzt nur das Garagen-Menü. Die Garagen bleiben in dem System, das du schon hast, und die Fahrzeuge bleiben in der Tabelle deines Frameworks.

## Woher sie kommen

`Config.Source = 'auto'` sucht in dieser Reihenfolge und nimmt die erste Quelle, die Garagen hat:

| Quelle | Woher die Garagen gelesen werden |
|--------|----------------------------------|
| `qbx_garages` | das laufende qbx_garages (Qbox), mit jeder Garage, die ein anderes Script dort anmeldet |
| `qb-garages` | die `config.lua` von qb-garages (QBCore) |
| `esx_garage` | die `config.lua` von esx_garage (ESX) |
| `config` | `garages.lua` von di_garage |

Die Serverkonsole nennt die Quelle beim Start. Um eine zu erzwingen, trag sie ein, zum Beispiel `Config.Source = 'config'`. Garage liest die Garagen anderer Scripts nur und ändert deren Dateien nie.

Die Fahrzeuge sind eine eigene Sache. `Config.Storage = 'auto'` arbeitet auf der Tabelle deines Frameworks, egal aus welcher Quelle die Garagen kommen:

| Framework | Tabelle |
|-----------|---------|
| Qbox, QBCore | `player_vehicles` |
| ESX | `owned_vehicles` |
| Standalone | eine eigene Tabelle (`di_garage_vehicles`), angelegt beim ersten Start |

## qbx_garages (Qbox)

Lass qbx_garages laufen. Andere Scripts melden ihre Garagen dort an (qbx_properties macht das für jedes Haus), und Garage nimmt seine Liste von dort, auch während der Server läuft.

Nur sein Menü muss weg. Setze in `qbx_garages/config/client.lua`:

```lua
enableClient = false,
```

Ohne das öffnen sich an jeder Garage beide Menüs. Die Serverkonsole warnt dann bei jedem Start:

```bash
[di_garage] qbx_garages still shows its own menu at every garage. Set enableClient = false in qbx_garages/config/client.lua (see the documentation: Garage, Your garages).
```

Solange Garage die Liste von qbx_garages nutzt, lässt es qbx_garages das eigene Ein- und Ausparken ablehnen (über die Hooks von qbx_garages). Sonst könnte das Spiel eines Spielers qbx_garages weiter nach einem Fahrzeug fragen, während Garage dasselbe herausbringt, und es gäbe das Fahrzeug zweimal. `Config.Security.lockQbxGarages = false` schaltet das ab, siehe [Konfiguration](./configuration.md#sicherheit).

Was von einer Garage übernommen wird:

| qbx_garages | In Garage |
|-------------|-----------|
| `label` | der Name auf dem Bildschirm und im Hinweis |
| `accessPoints`: `coords` | wo sich die Garage öffnet |
| `accessPoints`: `spawn` | der Parkplatz, auf dem Fahrzeuge herauskommen |
| `accessPoints`: `dropPoint` | wo sie sich vom Fahrersitz aus öffnet (ohne ihn: der Parkplatz) |
| `accessPoints`: `blip` | der Blip (`name`, `sprite`, `color`) |
| `vehicleType` | was die Garage annimmt: `car`, `air`, `sea` oder alles |
| `groups` | nur diese Jobs oder Gangs sehen und öffnen die Garage |
| `shared` | jeder, der die Garage öffnet, parkt jedes Fahrzeug darin aus |
| `type = GarageType.DEPOT` | eine Verwahrstelle: Sie gibt Fahrzeuge nur zurück, gegen Gebühr |
| `states`, `skipGarageCheck` | welche Fahrzeuge die Garage listet |
| `canAccess` | eine zusätzliche Regel pro Spieler |

Die Radien der Zugangspunkte werden nicht genutzt: `Config.Interaction` legt die Reichweiten für jede Garage fest. Die Einstellungen in der `config/server.lua` von qbx_garages (`doorsLocked`, `warpInVehicle`, `calculateImpoundFee`) gehören zu dessen eigenem Menü. Ihre Gegenstücke sind `Config.Spawn` und `Config.Impound` (siehe [Konfiguration](./configuration.md)).

Fahrzeuge werden gespeichert, wie qbx_garages sie speichert: `state`, `garage`, `fuel`, `engine`, `body`, `mods` und `depotprice` in `player_vehicles`. Ein Fahrzeug kommt über `qbx.spawnVehicle` von qbx_core heraus. Es wird also vom Server erzeugt, von der Persistenz von qbx_core gehalten und trägt seine `vehicleid`. Die Schlüssel kommen von qbx_vehiclekeys.

> [!NOTE]
> Ist qbx_garages installiert, aber gestoppt, liest Garage die Garagen aus dessen `config/server.lua` und sagt das in der Konsole. Garagen, die andere Scripts anmelden (Häuser), fehlen dann.

## qb-garages (QBCore)

qb-garages darf nicht laufen: Es hat keinen Schalter für sein eigenes Menü, sonst gibt es jede Garage doppelt. Es muss in deinem `resources`-Ordner bleiben, weil Garage seine `config.lua` von dort liest.

- Die Standard-`server.cfg` von QBCore startet den ganzen Ordner `[qb]` (`ensure [qb]`). Verschiebe `qb-garages` in einen Ordner, der nicht gestartet wird, zum Beispiel `resources/[disabled]/qb-garages`.
- Startest du es mit einer eigenen Zeile, entferne `ensure qb-garages`.

Läuft es trotzdem, warnt die Konsole:

```bash
[di_garage] qb-garages is running too: players see every garage twice. Stop qb-garages (see the documentation: Garage, Your garages).
```

Was aus `Config.Garages` übernommen wird:

| qb-garages | In Garage |
|------------|-----------|
| Schlüssel (`motelgarage`) | die ID der Garage |
| `label` | der Name auf dem Bildschirm und im Hinweis |
| `takeVehicle` | wo sich die Garage öffnet |
| `spawnPoint` | die Parkplätze, auf denen Fahrzeuge herauskommen |
| `putVehicle` | wo sie sich vom Fahrersitz aus öffnet (ohne: der erste Parkplatz) |
| `showBlip`, `blipName`, `blipNumber`, `blipColor` | der Blip |
| `type` | `public`, `job`, `gang`, und `depot` als Verwahrstelle, die Fahrzeuge nur gegen Gebühr zurückgibt |
| `category` | mit `Config.ClassSystem = true`: was die Garage nimmt, nur Boote (Klasse 14), nur Luftfahrzeuge (15, 16), nur Fahrzeuge auf Rädern, oder alles, wenn die Liste sie mischt. Mit `false` (Standard von qb-garages) parkt jedes Fahrzeug in jeder Garage, wie in qb-garages. |
| `job` | der Job (Job-Garage) oder die Gang (Gang-Garage), die sie öffnet |
| `jobType` | Job-Garagen: zusätzlich jeder Job dieses Typs, zum Beispiel `leo` für jeden Polizei-Job |
| `Config.SharedGarages` | `false`: Ein Fahrzeug kommt nur aus der Garage heraus, in der es eingeparkt wurde |
| `Config.AutoRespawn` | `true`: Draußen stehen gelassene Fahrzeuge kommen beim Serverstart zurück in ihre Garage (siehe unten) |

Eine Gang-Garage ohne `job` oder eine Job-Garage ohne `job` und ohne `jobType` steht allen offen. Die Konsole nennt sie beim Start:

```bash
[di_garage] garage "ballas" of qb-garages is a gang garage without a job: everyone opens it
```

Fahrzeuge werden gespeichert, wie qb-garages sie speichert: `state`, `garage`, `fuel`, `engine`, `body`, `mods` und `depotprice` in `player_vehicles`, mit der Bedeutung von QBCore:

| `player_vehicles` | Bedeutet |
|-------------------|----------|
| `state = 0` | draußen |
| `state = 1` | in der Garage, die in `garage` steht |
| `state = 2` | von der Polizei beschlagnahmt. Nur qb-policejob gibt es zurück: Garage listet es nicht. |
| `depotprice` über 0 | in der Verwahrstelle, zu diesem Preis |

**Draußen stehen gelassene Fahrzeuge.** `Config.AutoRespawn` von qb-garages stellt sie zurück, wenn qb-garages startet. Garage macht dasselbe mit `Config.Impound.returnOnStart = 'auto'` (dem Standard), das `AutoRespawn` folgt: Ein draußen stehen gelassenes Fahrzeug kommt kostenlos zurück in die Garage, in der es zuletzt eingeparkt war. Das passiert nur beim Serverstart, solange noch kein Spieler online ist. Ein Neustart von `di_garage` auf einem laufenden Server macht nichts und sagt das in der Konsole. Fahrzeuge, die noch in der Welt stehen, Fahrzeuge in der Verwahrstelle (`depotprice` über 0), beschlagnahmte Fahrzeuge (`state = 2`) und Fahrzeuge ohne Garage bleiben, wo sie sind. Siehe [Die Verwahrstelle](./configuration.md#die-verwahrstelle).

**Ältere Versionen von qb-garages** werden auch gelesen:

| qb-garages | Aufbau |
|------------|--------|
| 2021 | `Garages`, `JobGarages`, `GangGarages` und `Depots`, als `Config.*` oder als globale Variablen. `SharedGarages` teilt Job- und Gang-Garagen, `SharedPublicGarages` öffentliche Garagen. |
| 2022 bis 2023 | `type` und `vehicle` (`car`, `air`, `sea`, `rig`). Eine Garage nimmt immer nur diese Art (`rig` zählt als Autos). |
| seit 2023-10 | `type` und `category`, mit `Config.ClassSystem` |

Garage erzeugt ein Fahrzeug auf dem Server und stellt seinen gespeicherten Zustand mit `QBCore.Functions.SetVehicleProperties` wieder her, wie es qb-garages macht. Beim Einparken liest es den Zustand mit `QBCore.Functions.GetVehicleProperties`. Die Schlüssel kommen von qb-vehiclekeys (dessen Export `GiveKeys`). Läuft qbx_vehiclekeys, wird stattdessen das genutzt.

Was nicht übernommen wird:

- **Hausgaragen von qb-houses.** qb-houses gibt sie im Spiel des Spielers an qb-garages, und Garage liest sie nicht (auch nicht die Tabelle `HouseGarages` alter Versionen).
- **Die Klassen von `Config.ClassSystem`.** Ist es an, unterscheidet Garage nur Autos, Boote und Luftfahrzeuge. Eine Liste wie `rig` zählt als Autos.
- **`Config.Warp`, `Config.FuelResource`, `Config.VisuallyDamageCars`.** Sie gehören zu seinem eigenen Menü. Für das Einsteigen und den Tankinhalt nutze `Config.Spawn` und `Config.FuelSystem` (siehe [Konfiguration](./configuration.md)).

## esx_garage (ESX)

esx_garage darf nicht laufen, sonst gibt es jede Garage doppelt. Es muss in deinem `resources`-Ordner bleiben, weil Garage seine Konfiguration von dort liest.

- Entferne `ensure esx_garage` aus deiner `server.cfg`.
- Wenn es mit einem ganzen Ordner startet (`ensure [esx_addons]`), verschiebe `esx_garage` in einen Ordner, der nicht gestartet wird, zum Beispiel `resources/[disabled]/esx_garage`.

Läuft es trotzdem, warnt die Konsole:

```bash
[di_garage] esx_garage is running too: players see every garage twice. Stop esx_garage (see the documentation: Garage, Your garages).
```

Was übernommen wird:

| esx_garage | In Garage |
|------------|-----------|
| `Config.Garages`: `id`, `label`, `type` | die Garage, ihr Name und ihre Art (`public`, `job`, `gang`) |
| `entryPoint`, `storePoint`, `spawns` | wo sie sich öffnet, wo sie sich vom Fahrersitz aus öffnet, die Parkplätze |
| `blip`, `ped` | der Blip und der Parkwächter |
| `access.jobs`, `access.authorize` | wer die Garage öffnet |
| `Config.Impounds`: `id`, `label`, `getOutPoint`, `spawns`, `blip`, `ped`, `cost` | die Verwahrstellen und ihre Gebühr |
| `Config.Settings.defaultImpoundFee` | die Gebühr einer Verwahrstelle ohne `cost` |
| `Config.Settings.restrictToGarage` | ob ein Fahrzeug nur dort herauskommt, wo es eingeparkt wurde |

Das ältere Format der Konfiguration (`EntryPoint`, `SpawnPoint`, `Sprite`, `Cost`) wird ebenfalls gelesen.

Fahrzeuge liegen in `owned_vehicles`: `stored` und die Eigenschaften in `vehicle`, im eigenen Format von ESX. esx_garage legt die Spalten `parking`, `pound` und `custom_name` an, sobald es einmal gelaufen ist. Garage nutzt sie, wenn es sie gibt: die Garage, in der ein Fahrzeug steht, die Verwahrstelle, in die es gebracht wurde, und den Namen, den der Spieler ihm gegeben hat (er erscheint als Fahrzeugnotiz). Ohne sie ist ein Fahrzeug an keine Garage gebunden und kommt aus jeder Garage heraus. Die Konsole sagt das einmal.

Ein Fahrzeug kommt über `ESX.CreateExtendedVehicle` heraus, ESX kennt es also als Fahrzeug mit Besitzer. `owned_vehicles` hat keine Nummer pro Fahrzeug, deshalb zeigt der Bildschirm auf ESX keine Fahrzeug-ID. Die Spalte `type` entscheidet, ob ein Fahrzeug ein Auto, ein Boot oder ein Luftfahrzeug ist.

Schlüssel-Scripts für esx_garage hören auf das Server-Event `esx_garage:giveKeys`. Garage löst es für jedes Fahrzeug aus, das herauskommt. Für ein anderes Schlüssel-Script siehe `Open.GiveKeys` unter [Anpassung](./customization.md).

## Ohne beides

Garage nutzt seine eigene Liste in der `garages.lua`. Sie enthält öffentliche Garagen in der Stadt, in Sandy Shores und in Paleto Bay, ein Bootshaus, einen Hangar, eine Polizeigarage und drei Verwahrstellen. Das Format steht unter [Konfiguration](./configuration.md#die-eigene-garagenliste).

Auf Qbox, QBCore und ESX liegen die Fahrzeuge trotzdem in der Tabelle des Frameworks. Fahrzeuge aus deinem Autohaus erscheinen also von selbst.

Auf Standalone gibt es kein Autohaus, das Garage kennt. Fahrzeuge kommen auf zwei Wegen in die eigene Tabelle:

- Ein Admin sitzt auf dem Fahrersitz eines Fahrzeugs und tippt `/addvehicle [Server-ID]`. Das Fahrzeug gehört dann diesem Spieler (ohne ID dem Admin).
- Ein anderes Script ruft `exports.di_garage:AddVehicle` auf (siehe [Anpassung](./customization.md#exports)).

Eine Verwahrgebühr wird über di_core genommen. Auf Standalone hat di_core kein eigenes Geld, also binde zuerst deines in dessen `custom/server.lua` an (siehe [Standalone](../di_core/standalone.md)). Ohne das antwortet jede Verwahrstelle mit Gebühr, dass der Spieler nicht zahlen kann. Eine Gebühr von `0` braucht kein Geldsystem.

## Wie das Parken funktioniert

Ein Fahrzeug ist in einem von drei Zuständen: in einer Garage eingeparkt, ausgeparkt oder in der Verwahrstelle.

**Einparken** listet die Fahrzeuge, die an der Garage stehen (innerhalb von `Config.Park.range`) und die du einparken darfst: deine eigenen, und in einer gemeinsamen Garage die aus ihrem Fuhrpark. Das Fahrzeug muss leer sein. Sitzt du darin, steigst du zuerst aus.

**Ausparken** listet die Fahrzeuge in dieser Garage. In einer gemeinsamen Garage ist das jedes Fahrzeug, das darin steht, sonst sind es deine eigenen. Das Fahrzeug kommt auf dem ersten freien Parkplatz heraus.

Eine gemeinsame Garage arbeitet wie in qbx_garages: Ein Fahrzeug gehört zu ihrem Fuhrpark, sobald sein Besitzer es dort einparkt, auch ein privates. Jeder, der die Garage öffnet, kann es dann ausparken und wieder einparken. Es verlässt den Fuhrpark, wenn sein Besitzer es in eine andere Garage einparkt.

**Verwahrstellen** geben Fahrzeuge nur zurück. Sie listen die Fahrzeuge, die verwahrt wurden, und die, die ausgeparkt sind, aber nirgends mehr in der Welt stehen (zum Beispiel nach einem Neustart des Servers). Die Gebühr steht auf der Schaltfläche und wird genommen, bevor das Fahrzeug herauskommt. Kann das Fahrzeug nicht herausgebracht werden, geht die Gebühr zurück.

Eine Garage für Boote oder Luftfahrzeuge nimmt und listet nur diese Art von Fahrzeug. Die Art kommt aus deiner Fahrzeugliste (Qbox: die Fahrzeuge von qbx_core, QBCore: `QBCore.Shared.Vehicles`, ESX: die Spalte `type`). Bei einem Modell, das diese Liste nicht nennt, wird beim Einparken das Fahrzeug selbst angesehen. So ein Fahrzeug kommt aus der Garage heraus, in die es eingeparkt wurde, und zählt überall sonst als Auto.

Der Server prüft jede Anfrage selbst: dass der Spieler die Garage öffnen darf und an ihr steht, dass das Fahrzeug ihm gehört (oder die Garage es teilt), dass es wirklich in dieser Garage ist oder wirklich mit dem richtigen Kennzeichen und Modell an ihr steht, und dass es kein zweites Exemplar davon in der Welt gibt. Ein Fahrzeug in der Welt wird nicht nur an dem Kennzeichen erkannt, das es zeigt und das das Spiel eines Spielers übermalen kann: Garage merkt sich jedes Fahrzeug, das es herausbringt, und liest den Namen, den das Framework seinen Fahrzeugen gibt (`vehicleid` von qbx_core, das Kennzeichen, das ESX auf ein eigenes Fahrzeug schreibt).
