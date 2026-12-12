---
order: 31
icon: i-lucide-shopping-bag
---

# Lootbags

Lootbags (`di_lootbags`) ist ein Paket mit sieben Beutetaschen als Props, für fallen gelassene Beute, Belohnungen oder Deko. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

`di_lootbag_01`, `di_lootbag_02`, `di_lootbag_03`, `di_lootbag_04`, `di_lootbag_05`, `di_lootbag_06`, `di_lootbag_07`

- Jede Tasche hat eine Bounding Box von 0,53 x 0,74 x 0,30 m.
- Der Ursprung jeder Tasche liegt an ihrer Unterseite, deshalb liegt sie auf dem Boden, wo ein Script sie platziert.
- Alle sieben teilen sich ein Textur-Dictionary, `di_lootbag_txd`.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_lootbags`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_lootbags
```

## Ein Modell nutzen

Spawne eine Tasche wie jedes andere Prop:

```lua
local model = `di_lootbag_01`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local bag = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
PlaceObjectOnGroundProperly(bag)
```

Ein Script, das einen Modellnamen in seiner Config nimmt, nimmt auch eine Tasche, zum Beispiel [Airdrops](../airdrops/configuration.md#models) für die Kiste am Boden. Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
