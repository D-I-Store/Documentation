---
order: 50
icon: i-lucide-box
---

# Military Crates

Military Crates (`di_military_crates`) sind drei olivgrüne Militärkisten aus Holz, jede geschlossen und offen. Sie passen zur [Military Airdrop Pallet](../airdrop-v2/README.md) und taugen als Lootkisten: Spawne das geschlossene Modell und tausche es gegen das `_open`-Modell, wenn ein Spieler sie plündert. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Größe (B x T x H) | Offen zeigt sie |
| --- | --- | --- |
| `di_milcrate_rifle` / `di_milcrate_rifle_open` | 1,15 x 0,45 x 0,42 m | Gewehre in einer Schaumstoffeinlage |
| `di_milcrate_supply` / `di_milcrate_supply_open` | 0,85 x 0,60 x 0,55 m | Rationen und Sanitätskits |
| `di_milcrate_ammo` / `di_milcrate_ammo_open` | 0,62 x 0,40 x 0,30 m | vier Munitionskisten |

- Bei einer offenen Kiste ist der Deckel nach hinten geklappt, deshalb ist sie etwa doppelt so hoch wie die geschlossene.
- Jedes Modell hat Kollision um den Kistenkörper und drei Detailstufen (bis 25, 60 und 120 m).
- Alle sechs teilen sich ein Textur-Dictionary, `di_milcrates_txd`: Der Wechsel von geschlossen zu offen lädt keine neuen Texturen.
- Auf den Props sind keine echten Markennamen, Flaggen oder Abzeichen.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_military_crates`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_military_crates
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_milcrate_supply`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local crate = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(crate, heading)
FreezeEntityPosition(crate, true)
SetModelAsNoLongerNeeded(model)
```

Um eine Kiste zu öffnen, lösche sie und spawne ihr `_open`-Modell an derselben Stelle mit demselben Heading.

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
