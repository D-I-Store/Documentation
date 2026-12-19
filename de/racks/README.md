---
order: 47
icon: i-lucide-server
---

# Server & Crypto Racks

Server & Crypto Racks (`di_racks`) sind Props für Serverräume und Crypto-Farmen: ein gefüllter Serverschrank, ein offener GPU-Mining-Rahmen und drei Stahlregale mit ASIC-Minern, Mini-PCs und kleinen KI-Computern. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Was es ist | Bounding Box |
| --- | --- | --- |
| `di_serverrack` | ein 42-HE-Serverschrank, vorne offen: zwei Switches mit Patchkabeln, Kabelführungen, Server, Blenden und Kabelbündel | 0,60 x 1,00 x 2,00 m |
| `di_cryptorack` | ein offener Mining-Rahmen mit sechzehn Grafikkarten auf zwei Ebenen, Risern, zwei Netzteilen und einem Board | 0,76 x 0,56 x 1,05 m |
| `di_cryptorack_asic` | ein Stahlregal mit zwölf ASIC-Minern, ihren Netzwerk- und Stromkabeln und einer Steckdosenleiste | 1,00 x 0,47 x 1,62 m |
| `di_shelf_minipc` | dasselbe Stahlregal mit 96 kleinen Aluminium-Desktop-PCs in Stapeln, einem Switch obendrauf und Netzwerkkabeln | 1,00 x 0,46 x 1,66 m |
| `di_shelf_aibox` | dasselbe Stahlregal mit 80 kleinen KI-Desktop-PCs hinter Metallschaum-Fronten, einem Switch obendrauf und Netzwerkkabeln | 1,00 x 0,46 x 1,66 m |

- Jedes Modell hat Kollision, drei Detailstufen (bis 25, 60 und 120 m) und leuchtende LEDs: Statuslichter an Servern, Switches, Minern und PCs und blaue Lüfterringe an den Grafikkarten.
- Die Texturen stecken in den Modellen, es gibt kein zusätzliches Textur-Dictionary. Auf den Props sind keine Markennamen oder Logos.
- Der Ursprung jedes Modells liegt auf dem Boden in der Mitte. Die Vorderseite zeigt in Richtung Heading minus 180 Grad: Ein Spieler, der vor einem Prop steht, schaut in Richtung seines Headings.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_racks`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_racks
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_cryptorack`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local rack = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(rack, heading)
FreezeEntityPosition(rack, true)
SetModelAsNoLongerNeeded(model)
```

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
