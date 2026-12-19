---
order: 49
icon: i-lucide-package-open
---

# Military Airdrop Pallet

Military Airdrop Pallet (`di_airdrop_v2`) ist ein militärischer Airdrop als Props: eine Holzpalette mit olivgrünen Versorgungskisten und Munitionskisten, festgezurrt mit Spanngurten. Es gibt sie am Fallschirm für den Fall, am Boden und geöffnet. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Was es ist | Bounding Box |
| --- | --- | --- |
| `di_airdrop_v2_chute` | die verzurrte Palette unter einem runden oliv-beigen Fallschirm, für den Fall | 6,01 x 6,01 x 7,83 m |
| `di_airdrop_v2` | dieselbe Palette am Boden, noch verzurrt | 1,60 x 1,21 x 1,06 m |
| `di_airdrop_v2_open` | der geöffnete Drop: Gurte durchgeschnitten, die zwei oberen Kisten offen mit Waffen und Vorräten darin, ein paar Kisten herausgenommen, die Deckel neben der Palette | 2,47 x 2,57 x 1,06 m |

- Jedes Modell hat Kollision um die Palette und ihre Ladung (nicht um den Fallschirm) und drei Detailstufen. Das Fallschirm-Modell bleibt bis 400 m sichtbar, die Bodenmodelle bis 200 m.
- Alle drei Modelle teilen sich ein Textur-Dictionary, `di_airdrop_v2_txd`: Wenn ein Drop landet und geöffnet wird, tauscht das Spiel das Modell, behält aber die schon geladenen Texturen.
- Auf den Props sind keine echten Flaggen, Abzeichen oder Markennamen.
- Der Ursprung jedes Modells liegt auf dem Boden in der Mitte der Palette, beim Fallschirm-Modell ist das die Unterseite der Palette. Die Vorderseite mit den Ratschen und den "SUPPLY DROP"-Schriftzügen zeigt in Richtung Heading minus 180 Grad.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_airdrop_v2`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_airdrop_v2
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_airdrop_v2_chute`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local drop = CreateObject(model, coords.x, coords.y, coords.z + 150.0, false, false, false)
SetEntityHeading(drop, heading)
```

Ein typischer Drop lässt `di_airdrop_v2_chute` langsam zu Boden sinken, löscht es dann und spawnt `di_airdrop_v2` an derselben Stelle mit demselben Heading. Wenn ein Spieler den Drop öffnet, tausche es gegen `di_airdrop_v2_open`. Ein Script, das Modellnamen in seiner Config nimmt, nimmt auch diese, zum Beispiel [Airdrops](../airdrops/configuration.md#models).

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
