---
order: 46
icon: i-lucide-hammer
---

# Workbench

Workbench (`di_workbench`) ist eine Büchsenmacher-Werkbank als ein Prop: Waffen an der Lochwand, Werkzeug, Munition, ein Werkzeugkasten und ein Werkzeugschrank. Die Ressource streamt das Modell und hat keinen eigenen Code.

## Modell

| | |
| --- | --- |
| Modellname | `di_workbench_a` |
| Größe | 1,92 x 0,79 x 2,12 m, Ursprung auf dem Boden in der Mitte der Werkbank |
| Detailstufen | hoch bis 25 m, mittel bis 60 m, niedrig bis 120 m |
| Kollision | Tisch, Rückwand, Dach, Werkzeugkasten, Pistolenkoffer und Schraubstock |
| Texturen | alle im Modell, kein zusätzliches Textur-Dictionary |

Die Vorderseite der Werkbank zeigt in Richtung Heading minus 180 Grad: Ein Spieler, der am Tisch steht, schaut in Richtung des Headings des Props.

### Was auf der Werkbank liegt

- Lochwand: ein Karabiner, eine Pump-Schrotflinte und eine Pistole an Haken, zwei Schraubenschlüssel, eine Zange, ein Hammer und zwei Schraubendreher.
- Wandregal: zwei Munitionsschachteln.
- Tisch: ein Schraubstock, ein Pistolenkoffer, zwei Patronenschachteln, eine Pistole mit Magazin und zwei Schalldämpfer auf einer Matte, zwei Sprühdosen, ein Lappen, ein Hammer und ein Werkzeugkasten.
- Unter dem Tisch: ein Werkzeugschrank, drei Munitionskisten und eine offene Patronenschachtel.

Die Waffen, Werkzeuge und Schachteln sind Modelle des Spiels. Sie gehören zum Modell und lassen sich nicht von der Werkbank nehmen.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_workbench`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die das Modell nutzen:

```bash
ensure di_workbench
```

## Das Modell nutzen

Spawne es wie jedes andere Prop, unter dem Namen `di_workbench_a`:

```lua
local model = `di_workbench_a`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local bench = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(bench, heading)
FreezeEntityPosition(bench, true)
SetModelAsNoLongerNeeded(model)
```

[Crafting](../crafting/README.md) nimmt jedes Modell als Werkbank. Trag dieses im `prop` der Station ein:

```lua
prop = { model = 'di_workbench_a' },
```

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden das Modell unter seinem Namen, sobald die Ressource läuft.
