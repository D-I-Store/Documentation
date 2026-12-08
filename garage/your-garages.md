---
order: 2
---

# Your garages

Garage only replaces the garage menu. The garages stay in the system you already have, and the vehicles stay in your framework's table.

## Where they come from

`Config.Source = 'auto'` looks in this order and takes the first source that has garages:

| Source | Where the garages are read from |
|--------|---------------------------------|
| `qbx_garages` | the running qbx_garages (Qbox), with every garage another script registers there |
| `qb-garages` | the `config.lua` of qb-garages (QBCore) |
| `esx_garage` | the `config.lua` of esx_garage (ESX) |
| `config` | `garages.lua` of di_garage |

The server console names the source on start. To force one, set it, for example `Config.Source = 'config'`. Garage only reads the garages of other scripts and never changes their files.

The vehicles are a separate matter. `Config.Storage = 'auto'` works on the table of your framework, whichever source the garages come from:

| Framework | Table |
|-----------|-------|
| Qbox, QBCore | `player_vehicles` |
| ESX | `owned_vehicles` |
| Standalone | its own table (`di_garage_vehicles`), created on the first start |

## qbx_garages (Qbox)

Keep qbx_garages running. Other scripts register their garages there (qbx_properties does it for every house), and Garage takes its list from it, also while the server runs.

Only its menu has to go. In `qbx_garages/config/client.lua`, set:

```lua
enableClient = false,
```

Without that, both menus open at every garage. The server console then warns on every start:

```bash
[di_garage] qbx_garages still shows its own menu at every garage. Set enableClient = false in qbx_garages/config/client.lua (see the documentation: Garage, Your garages).
```

While Garage uses the list of qbx_garages, it tells qbx_garages to refuse its own park in and park out (through qbx_garages' hooks). Otherwise a player's game could still ask qbx_garages for a vehicle while Garage brings the same one out, and it would exist twice. `Config.Security.lockQbxGarages = false` turns that off, see [Configuration](./configuration.md#security).

What carries over from a garage:

| qbx_garages | In Garage |
|-------------|-----------|
| `label` | the name on the screen and the prompt |
| `accessPoints`: `coords` | where the garage opens |
| `accessPoints`: `spawn` | the parking spot vehicles come out on |
| `accessPoints`: `dropPoint` | where it opens from the driver's seat (without one: the parking spot) |
| `accessPoints`: `blip` | the blip (`name`, `sprite`, `color`) |
| `vehicleType` | what the garage takes: `car`, `air`, `sea` or everything |
| `groups` | only these jobs or gangs see and open the garage |
| `shared` | everyone who opens the garage takes out every vehicle in it |
| `type = GarageType.DEPOT` | an impound: it only gives vehicles back, for a fee |
| `states`, `skipGarageCheck` | which vehicles the garage lists |
| `canAccess` | an extra rule per player |

The radii of the access points are not used: `Config.Interaction` sets the ranges for every garage. The settings in qbx_garages' `config/server.lua` (`doorsLocked`, `warpInVehicle`, `calculateImpoundFee`) belong to its own menu. Their counterparts are `Config.Spawn` and `Config.Impound` (see [Configuration](./configuration.md)).

Vehicles are stored as qbx_garages stores them: `state`, `garage`, `fuel`, `engine`, `body`, `mods` and `depotprice` in `player_vehicles`. A vehicle comes out through `qbx.spawnVehicle` of qbx_core, so it is created by the server, kept by qbx_core's persistence and carries its `vehicleid`. The keys come from qbx_vehiclekeys.

> [!NOTE]
> If qbx_garages is installed but stopped, Garage reads the garages from its `config/server.lua` and says so in the console. Garages other scripts register (houses) are missing then.

## qb-garages (QBCore)

qb-garages must not run: it has no switch for its own menu, so every garage would be there twice. It must stay in your `resources` folder, because Garage reads its `config.lua` from there.

- The default QBCore `server.cfg` starts the whole `[qb]` folder (`ensure [qb]`). Move `qb-garages` into a folder that is not started, for example `resources/[disabled]/qb-garages`.
- If you start it with its own line, remove `ensure qb-garages`.

If it still runs, the console warns:

```bash
[di_garage] qb-garages is running too: players see every garage twice. Stop qb-garages (see the documentation: Garage, Your garages).
```

What carries over from `Config.Garages`:

| qb-garages | In Garage |
|------------|-----------|
| key (`motelgarage`) | the garage's id |
| `label` | the name on the screen and the prompt |
| `takeVehicle` | where the garage opens |
| `spawnPoint` | the parking spots vehicles come out on |
| `putVehicle` | where it opens from the driver's seat (without one: the first parking spot) |
| `showBlip`, `blipName`, `blipNumber`, `blipColor` | the blip |
| `type` | `public`, `job`, `gang`, and `depot` as an impound that only gives vehicles back, for a fee |
| `category` | with `Config.ClassSystem = true`: what the garage takes, only boats (class 14), only aircraft (15, 16), only vehicles on wheels, or everything when the list mixes them. With `false` (qb-garages' default) every vehicle parks in every garage, as in qb-garages. |
| `job` | the job (job garage) or the gang (gang garage) that opens it |
| `jobType` | job garages: also every job of this type, for example `leo` for every police job |
| `Config.SharedGarages` | `false`: a vehicle only comes out of the garage it was parked in |
| `Config.AutoRespawn` | `true`: vehicles left outside go back to their garage when the server starts (see below) |

A gang garage without `job`, or a job garage with neither `job` nor `jobType`, is open to everyone. The console names it on start:

```bash
[di_garage] garage "ballas" of qb-garages is a gang garage without a job: everyone opens it
```

Vehicles are stored as qb-garages stores them: `state`, `garage`, `fuel`, `engine`, `body`, `mods` and `depotprice` in `player_vehicles`, with QBCore's meaning:

| `player_vehicles` | Means |
|-------------------|-------|
| `state = 0` | out |
| `state = 1` | in the garage named in `garage` |
| `state = 2` | seized by the police. Only qb-policejob gives it back: Garage does not list it. |
| `depotprice` above 0 | at the impound, for that price |

**Vehicles left outside.** qb-garages' `Config.AutoRespawn` puts them back when qb-garages starts. Garage does the same with `Config.Impound.returnOnStart = 'auto'` (the default), which follows `AutoRespawn`: a vehicle left outside goes back to the garage it was last parked in, for free. This only happens when the server starts and no player is online yet. A restart of `di_garage` on a running server does nothing and says so in the console. Vehicles that still stand in the world, vehicles at the impound (`depotprice` above 0), seized vehicles (`state = 2`) and vehicles without a garage stay where they are. See [The impound](./configuration.md#the-impound).

**Older qb-garages versions** are read too:

| qb-garages | Layout |
|------------|--------|
| 2021 | `Garages`, `JobGarages`, `GangGarages` and `Depots`, as `Config.*` or as globals. `SharedGarages` shares job and gang garages, `SharedPublicGarages` public garages. |
| 2022 to 2023 | `type` and `vehicle` (`car`, `air`, `sea`, `rig`). A garage always takes only that kind (`rig` counts as cars). |
| since 2023-10 | `type` and `category`, with `Config.ClassSystem` |

Garage creates a vehicle on the server and puts its stored state back with `QBCore.Functions.SetVehicleProperties`, as qb-garages does. Park in reads the state with `QBCore.Functions.GetVehicleProperties`. The keys come from qb-vehiclekeys (its `GiveKeys` export). qbx_vehiclekeys is used instead when it runs.

What is not carried over:

- **House garages of qb-houses.** qb-houses hands them to qb-garages in the player's game, and Garage does not read them (nor the `HouseGarages` table of old versions).
- **The classes of `Config.ClassSystem`.** With it on, Garage only tells cars, boats and aircraft apart. A list such as `rig` counts as cars.
- **`Config.Warp`, `Config.FuelResource`, `Config.VisuallyDamageCars`.** They belong to its own menu. For warping and fuel, use `Config.Spawn` and `Config.FuelSystem` (see [Configuration](./configuration.md)).

## esx_garage (ESX)

esx_garage must not run, or every garage is there twice. It must stay in your `resources` folder, because Garage reads its config from there.

- Remove `ensure esx_garage` from your `server.cfg`.
- If it starts with a whole folder (`ensure [esx_addons]`), move `esx_garage` into a folder that is not started, for example `resources/[disabled]/esx_garage`.

If it still runs, the console warns:

```bash
[di_garage] esx_garage is running too: players see every garage twice. Stop esx_garage (see the documentation: Garage, Your garages).
```

What carries over:

| esx_garage | In Garage |
|------------|-----------|
| `Config.Garages`: `id`, `label`, `type` | the garage, its name and its kind (`public`, `job`, `gang`) |
| `entryPoint`, `storePoint`, `spawns` | where it opens, where it opens from the driver's seat, the parking spots |
| `blip`, `ped` | the blip and the attendant |
| `access.jobs`, `access.authorize` | who opens the garage |
| `Config.Impounds`: `id`, `label`, `getOutPoint`, `spawns`, `blip`, `ped`, `cost` | the impounds and their fee |
| `Config.Settings.defaultImpoundFee` | the fee of an impound without `cost` |
| `Config.Settings.restrictToGarage` | whether a vehicle only comes out where it was parked |

The older config format (`EntryPoint`, `SpawnPoint`, `Sprite`, `Cost`) is read as well.

Vehicles are stored in `owned_vehicles`: `stored` and the properties in `vehicle`, in ESX's own format. esx_garage adds the columns `parking`, `pound` and `custom_name` when it has run once. Garage uses them when they are there: the garage a vehicle is in, the impound it was taken to, and the name the player gave it (shown as the vehicle note). Without them a vehicle is not tied to a garage and comes out of every garage. The console says so once.

A vehicle comes out through `ESX.CreateExtendedVehicle`, so ESX knows it as an owned vehicle. `owned_vehicles` has no number per vehicle, so the screen shows no vehicle ID on ESX. The `type` column decides whether a vehicle is a car, a boat or an aircraft.

Key scripts for esx_garage listen to the server event `esx_garage:giveKeys`. Garage triggers it for every vehicle that comes out. For another key script, see `Open.GiveKeys` in [Customization](./customization.md).

## Without either

Garage uses its own list in `garages.lua`. It ships with public garages in the city, Sandy Shores and Paleto Bay, a boathouse, a hangar, a police garage and three impounds. The format is described in [Configuration](./configuration.md#the-own-garage-list).

On Qbox, QBCore and ESX the vehicles still live in the framework's table, so vehicles from your vehicle shop show up by themselves.

On standalone there is no vehicle shop that Garage knows. Vehicles get into its own table in two ways:

- An admin sits in the driver's seat of a vehicle and types `/addvehicle [server id]`. The vehicle then belongs to that player (or to the admin, without an id).
- Another script calls `exports.di_garage:AddVehicle` (see [Customization](./customization.md#exports)).

An impound fee is taken through di_core. On standalone di_core has no money of its own, so connect yours in its `custom/server.lua` first (see [Standalone](../di_core/standalone.md)). Without that every impound with a fee answers that the player cannot pay. A fee of `0` needs no money system.

## How parking works

A vehicle is in one of three states: parked in a garage, out, or at the impound.

**Park in** lists the vehicles that stand at the garage (within `Config.Park.range`) and that you may park: your own, and in a shared garage the ones that belong to its fleet. The vehicle has to be empty. If you sit in it, you get out first.

**Park out** lists the vehicles in this garage. In a shared garage that is every vehicle parked in it, otherwise your own. The vehicle comes out on the first free parking spot.

A shared garage works as in qbx_garages: a vehicle belongs to its fleet from the moment its owner parks it in there, private vehicles included. Everyone who opens the garage can then take it out and park it back in. It leaves the fleet when its owner parks it into another garage.

**Impounds** only give vehicles back. They list the vehicles that were impounded, and the ones that are out but no longer stand anywhere in the world (after a server restart, for example). The fee is on the button and is taken before the vehicle comes out. If the vehicle cannot be brought out, the fee goes back.

A garage for boats or aircraft only takes and lists that kind of vehicle. The kind comes from your vehicle list (Qbox: the shared vehicles of qbx_core, QBCore: `QBCore.Shared.Vehicles`, ESX: the `type` column). For a model that list does not name, the vehicle itself is looked at when it is parked in. Such a vehicle comes out of the garage it was parked into, and counts as a car everywhere else.

The server checks every request on its own: that the player may open the garage and stands at it, that the vehicle is theirs (or the garage shares it), that it really is in this garage or really stands at it with the right plate and model, and that no second copy of it exists in the world. A vehicle in the world is not only known by the plate it shows, which a player's game can repaint: Garage notes every vehicle it brings out, and reads the name the framework gives its vehicles (qbx_core's `vehicleid`, the plate ESX writes on an owned vehicle).
