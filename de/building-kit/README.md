---
order: 54
icon: i-lucide-blocks
---

# Building Kit

Building Kit (`di_build_kit`) ist ein modularer Bausatz in einer Ressource: die Stufen Holz, Stein und Metall mit je 18 Teilen und die Einrichtung für die Basis, zusammen 62 Modelle. Die Ressource streamt die Modelle und hat keinen eigenen Code. Mit dem Building-Script (`di_building`) bauen Spieler alles davon über das Radialmenü.

## Das Raster

- Die drei Stufen teilen sich ein 3-m-Raster, deshalb lassen sie sich in einer Basis mischen.
- Ein Fundament ist 1 m hoch, Wände stehen darauf, ein Boden liegt auf einer 3-m-Wand, und die Teile schließen aneinander an, wenn du sie 3 m auseinander setzt.
- Die Einrichtung steht auf den Fundamenten und Böden.
- Jede Stufe und die Einrichtung haben ein eigenes Textur-Dictionary (`di_wood_txd`, `di_stone_txd`, `di_metal_txd`, `di_build_base_txd`). Ein Spiel lädt also nur die Texturen der Teile in seiner Nähe.

## Modelle

### Holz

Die Holzstufe: 18 Teile im Survival-Stil für Basen, Camps und Arenen. Wände zeigen mit den Brettern nach vorne (-Y), der Rahmen ist auf der Rückseite zu sehen.

| Modell | Größe | Was es ist |
| --- | --- | --- |
| `di_wood_foundation` | 3,00 x 3,00 x 1,00 m | gestapelte Stämme mit einem Bretterdeck, Ursprung am Boden |
| `di_wood_foundation_triangle` | Seite 3,00 m, 1,00 m hoch | dasselbe als gleichseitiges Dreieck |
| `di_wood_floor` | 3,00 x 3,00 x 0,20 m | Bretter auf Balken, Ursprung an der Oberseite des Decks |
| `di_wood_floor_triangle` | Seite 3,00 m | der Dreiecksboden |
| `di_wood_floor_hatch` | 3,00 x 3,00 m | ein Boden mit einer Öffnung von 1,20 x 1,20 m |
| `di_wood_hatch` | 1,20 x 1,20 m | die Klappe für diese Öffnung, Ursprung am Scharnier |
| `di_wood_wall` | 3,00 x 0,16 x 3,00 m | die Wand in voller Höhe |
| `di_wood_wall_half` | 3,00 x 0,16 x 1,50 m | halbe Höhe, auch als Geländer |
| `di_wood_wall_window` | 3,00 x 0,16 x 3,00 m | mit einer Fensteröffnung von 1,20 x 1,00 m |
| `di_wood_wall_embrasure` | 3,00 x 0,16 x 3,00 m | mit einer Schießscharte von 1,10 x 0,18 m auf Schulterhöhe |
| `di_wood_wall_door` | 3,00 x 0,16 x 3,00 m | mit einem Durchgang von 1,20 x 2,30 m |
| `di_wood_door` | 1,16 x 2,27 m | eine Brettertür für den Durchgang, Ursprung am Scharnier |
| `di_wood_shutter` | 1,18 x 0,98 m | ein Fensterladen für das Fenster, Ursprung am Scharnier |
| `di_wood_stairs` | 3,00 x 3,00 x 3,00 m | eine U-Treppe mit Podest, ein Stockwerk hoch |
| `di_wood_roof` | 3,00 x 3,00 m, 1,50 m Anstieg | ein Pultdach auf Sparren |
| `di_wood_wall_gable` | 3,00 x 0,16 x 1,50 m | die schräge Seitenwand unter dem Dach |
| `di_wood_barricade` | 1,80 x 0,72 x 1,04 m | Bretter an zwei schrägen Pfosten, schnelle Deckung |
| `di_wood_palisade` | 3,00 x 0,53 x 4,00 m | angespitzte Stämme an zwei Querstämmen |

Jedes Brett ist ein eigenes Brett, etwas schief und an den Rahmen genagelt, damit die Teile handgebaut aussehen. Die Kollision ist ein Satz aus Boxen und konvexen Formen pro Modell: Fenster, Schießscharte, Durchgang und Luke bleiben frei zum Durchschießen, Durchgehen und Durchklettern, Treppe und Dach haben Rampen. Detailstufen bis 50, 120 und 250 m. Alle Teile teilen sich ein Textur-Dictionary, `di_wood_txd`.

### Stein

Die Steinstufe: 18 Teile für Basen, Festungen und Arenen. Steinwände sind 0,30 m dick und mittig auf der Rasterlinie, eine Wand sitzt also auf der Kante zwischen zwei Fundamenten. Wände zeigen nach vorne (-Y), die Schießscharte weitet sich nach +Y, nach innen.

| Modell | Größe | Was es ist |
| --- | --- | --- |
| `di_stone_foundation` | 3,00 x 3,00 x 1,00 m | Bruchstein unter einer Steinplatten-Oberseite, die Seiten reichen 1 m in den Boden für Hänge |
| `di_stone_foundation_triangle` | Seite 3,00 m, 1,00 m hoch | dasselbe als gleichseitiges Dreieck |
| `di_stone_floor` | 3,00 x 3,00 x 0,20 m | eine Steinplatte, Ursprung an ihrer Oberseite |
| `di_stone_floor_triangle` | Seite 3,00 m | die Dreiecksplatte |
| `di_stone_floor_hatch` | 3,00 x 3,00 m | eine Platte mit einer Öffnung von 1,20 x 1,20 m |
| `di_stone_hatch` | 1,20 x 1,20 m | eine eisenbeschlagene Klappe für diese Öffnung, Ursprung am Scharnier |
| `di_stone_wall` | 3,00 x 0,30 x 3,00 m | Quadermauerwerk auf einem Bruchsteinsockel mit Abdeckung |
| `di_stone_wall_half` | 3,00 x 0,30 x 1,50 m | halbe Höhe, auch als Brüstung |
| `di_stone_wall_window` | 3,00 x 0,30 x 3,00 m | mit einem Fenster von 1,20 x 1,00 m, Fensterbank und Sturz |
| `di_stone_wall_embrasure` | 3,00 x 0,30 x 3,00 m | mit einer Schießscharte von 1,10 x 0,18 m, die sich nach innen weitet |
| `di_stone_wall_door` | 3,00 x 0,30 x 3,00 m | mit einem Durchgang von 1,20 x 2,30 m und einem Sturz |
| `di_stone_wall_gable` | 3,00 x 0,30 x 1,50 m | die schräge Seitenwand unter dem Dach |
| `di_stone_door` | 1,18 x 2,28 m | eisenbeschlagene Bretter mit einem Ringgriff, Ursprung am Scharnier |
| `di_stone_shutter` | 1,18 x 0,98 m | ein eisenbeschlagener Fensterladen, Ursprung am Scharnier |
| `di_stone_stairs` | 3,00 x 3,00 x 3,00 m | eine massive U-Treppe mit Podest, ein Stockwerk hoch |
| `di_stone_roof` | 3,00 x 3,00 m, 1,50 m Anstieg | ein Schieferdach auf einer Platte, rundum überstehend |
| `di_stone_battlement` | 3,00 x 0,30 x 1,50 m | eine Brüstung mit Zinnen, für Turmspitzen |
| `di_stone_cover` | 1,80 x 0,50 x 1,10 m | eine niedrige Bruchsteinmauer zum Ducken |

Jede Steinfläche ist nach ihrer Lage gemappt, deshalb läuft das Mauerwerk über die Teile einer Wand weiter. Die Kollision ist ein Satz aus Boxen und konvexen Formen pro Modell: Fenster, Schießscharte, Durchgang und Luke bleiben frei zum Durchschießen, Durchgehen und Durchklettern, Treppe und Dach haben schräge Kollision. Detailstufen bis 60, 150 und 300 m. Alle Teile teilen sich ein Textur-Dictionary, `di_stone_txd`.

### Metall

Die Metallstufe: 18 Teile aus Stahl für Basen, Bunker und Arenen. Metallwände sind 0,20 m tief und mittig auf der Rasterlinie, wie die Steinwände. Wände zeigen nach vorne (-Y), die Haube der Schießscharte sitzt auf dieser Seite.

| Modell | Größe | Was es ist |
| --- | --- | --- |
| `di_metal_foundation` | 3,00 x 3,00 x 1,00 m | gegossener Beton unter einem Riffelblech, die Seiten reichen 1 m in den Boden für Hänge |
| `di_metal_foundation_triangle` | Seite 3,00 m, 1,00 m hoch | dasselbe als gleichseitiges Dreieck |
| `di_metal_floor` | 3,00 x 3,00 x 0,20 m | Riffelblech auf Stahlträgern, Ursprung an seiner Oberseite |
| `di_metal_floor_triangle` | Seite 3,00 m | der Dreiecksboden |
| `di_metal_floor_hatch` | 3,00 x 3,00 m | ein Boden mit einer gelb markierten Öffnung von 1,20 x 1,20 m |
| `di_metal_hatch` | 1,20 x 1,20 m | eine Stahlklappe für diese Öffnung, Ursprung am Scharnier |
| `di_metal_wall` | 3,00 x 0,20 x 3,00 m | genietete Stahlplatten in einem Stahlrahmen mit Rippen |
| `di_metal_wall_half` | 3,00 x 0,20 x 1,50 m | halbe Höhe |
| `di_metal_wall_window` | 3,00 x 0,20 x 3,00 m | mit einem Fenster von 1,20 x 1,00 m hinter Stahlstäben |
| `di_metal_wall_embrasure` | 3,00 x 0,20 x 3,00 m | mit einer Schießscharte von 1,10 x 0,18 m unter einer Stahlhaube |
| `di_metal_wall_door` | 3,00 x 0,20 x 3,00 m | mit einem Durchgang von 1,20 x 2,30 m |
| `di_metal_wall_gable` | 3,00 x 0,20 x 1,50 m | die schräge Seitenwand unter dem Dach |
| `di_metal_door` | 1,18 x 2,28 m | eine Stahltür mit Sichtschlitz und Hebel, Ursprung am Scharnier |
| `di_metal_shutter` | 1,18 x 0,98 m | ein Stahlladen mit Schießscharte, Ursprung am Scharnier |
| `di_metal_stairs` | 3,00 x 3,00 x 3,00 m | eine offene U-Treppe aus Stahl mit Podest und Handläufen, ein Stockwerk hoch |
| `di_metal_roof` | 3,00 x 3,00 m, 1,50 m Anstieg | Wellblech auf Pfetten, rundum überstehend |
| `di_metal_railing` | 3,00 x 0,10 x 1,05 m | ein Geländer für Bodenkanten und Podeste |
| `di_metal_shield` | 1,60 x 0,70 x 1,25 m | ein schräger Stahl-Schutzschild mit Sichtschlitz |

Platten, Böden, Dach und Beton sind nach ihrer Lage gemappt, deshalb läuft die Oberfläche über die Teile einer Wand weiter. Die Kollision ist ein Satz aus Boxen und konvexen Formen pro Modell: Fenster, Schießscharte, Durchgang und Luke bleiben frei zum Durchschießen, Durchgehen und Durchklettern, Treppe und Dach haben schräge Kollision. Detailstufen bis 60, 150 und 300 m. Alle Teile teilen sich ein Textur-Dictionary, `di_metal_txd`.

### Einrichtung für die Basis

Acht Props im Survival-Stil, um eine Basis einzurichten, gemacht für die Fundamente und Böden der Stufen Holz, Stein und Metall. Jedes Modell hat seinen Ursprung auf dem Boden in seiner Mitte und zeigt nach vorne (-Y). Mit dem Building-Script (`di_building`) funktionieren sie: Kisten und der Tresor lagern Items, Schlafsack und Bett sind Respawn-Punkte, der Funkschrank beansprucht das Land um sich herum, und das Tastenfeld sperrt eine Tür mit einem Code.

| Modell | Größe | Was es ist |
| --- | --- | --- |
| `di_base_box_small` | 0,80 x 0,50 x 0,50 m | Bretterkiste mit Eisenecken und Griffen an den Enden |
| `di_base_box_large` | 1,30 x 0,70 x 0,70 m | Brettertruhe mit Eisenbändern über dem Deckel und einem Überfall |
| `di_base_box_metal` | 1,10 x 0,60 x 0,65 m | lackierte Stahltruhe mit Eckschutz und Klappgriffen |
| `di_base_safe` | 0,75 x 0,65 x 1,45 m | graphitgrauer Waffentresor mit Drehrad und Speichengriff, auf einem Sockel |
| `di_base_sleeping_bag` | 0,80 x 2,00 x 0,10 m | gesteppter Schlafsack, flach liegend, Kopfende hinten |
| `di_base_bed` | 0,95 x 2,05 x 0,85 m | Holzbett mit Matratze, Wolldecke, Kissen und Kopfteil |
| `di_base_claim` | 0,94 x 0,59 x 2,60 m | Feldfunk-Schrank mit Anzeigen und einem Kartenbildschirm, einer gelben Rundumleuchte und einer Stabantenne |
| `di_base_codelock` | 0,10 x 0,035 x 0,15 m | Tastenfeld für Türen, sein Ursprung ist die Mitte seiner Rückseite, die auf der Tür liegt |

Die Kollision ist eine Box pro Modell (die Antenne bleibt draußen). Detailstufen bis 25, 60 und 120 m. Alle Modelle teilen sich ein Textur-Dictionary, `di_build_base_txd`.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_build_kit`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_build_kit
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_wood_foundation`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local piece = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(piece, heading)
FreezeEntityPosition(piece, true)
SetModelAsNoLongerNeeded(model)
```

- Um eine Tür, einen Laden oder eine Luke zu öffnen, drehe sie um ihren Ursprung (das Scharnier), zum Beispiel mit `SetEntityRotation`.
- Um das Tastenfeld an eine Tür zu setzen, häng es mit `AttachEntityToEntity` an die Vorderseite der Tür, nahe ihrer freien Kante auf etwa 1,1 m.

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
