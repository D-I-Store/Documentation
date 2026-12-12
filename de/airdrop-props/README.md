---
order: 30
icon: i-lucide-package
---

# Airdrop Props

Airdrop Props (`di_airdrop_props`) ist ein Paket mit Props für Versorgungsabwürfe: eine Kiste am Fallschirm für den Fall, dieselbe Kiste für den Boden und ein Signal. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Was es ist | Bounding Box |
| --- | --- | --- |
| `di_airdrop_crate_chute` | Die Versorgungskiste, die an ihrem Fallschirm hängt, für den Fall. | 7,1 x 4,2 x 6,5 m |
| `di_airdrop_crate` | Dieselbe Kiste ohne Fallschirm, für den Boden. | 2,4 x 2,4 x 1,9 m |
| `di_supply_signal` | Ein kleines Signal für die Hand, zum Beispiel für ein Item, das einen Drop ruft. | 0,08 x 0,08 x 0,18 m |

Jedes Modell hat sein eigenes Textur-Dictionary: `di_airdrop_crate_chute_txd`, `di_airdrop_crate_txd` und `di_supply_signal_txd`.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_airdrop_props`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_airdrop_props
```

## Mit dem Airdrops-Script

[Airdrops](../airdrops/README.md) nimmt ein Modell für den Fall und eines für den Boden. Trage sie in seiner `config.lua` ein, unter `Config.CrateDefaults` oder in einem einzelnen Kisten-Typ:

```lua
models = {
    falling = 'di_airdrop_crate_chute',
    landed = 'di_airdrop_crate',
    parachute = false,
},
```

> [!IMPORTANT]
> Lass `parachute = false` stehen. Das fallende Modell hat seinen Fallschirm schon eingebaut, mit dem Fallschirm des Spiels wäre ein zweiter zu sehen.

Mehr zu den Modellen einer Kiste: [Konfiguration: models](../airdrops/configuration.md#models).

## In anderen Scripts und Map-Editoren

Jedes Script und jeder Map-Editor findet die Modelle unter ihren Namen, sobald die Ressource läuft. Spawne eines wie jedes andere Prop:

```lua
local model = `di_airdrop_crate`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local crate = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(crate)
```
