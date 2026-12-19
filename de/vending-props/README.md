---
order: 48
icon: i-lucide-cup-soda
---

# Vending Machines

Vending Machines (`di_vending_props`) sind Verkaufsautomaten als Props in drei Arten: Snacks und Getränke, Elektronik und Crypto. Jede Art gibt es befüllt und ausverkauft. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Was es ist |
| --- | --- |
| `di_vending_snacks` | MUNCHBOX: Chips, Schokoriegel, Dosen und Flaschen hinter Spiralen |
| `di_vending_snacks_empty` | derselbe Automat, ausverkauft: leere Spiralen und Fächer, auf dem Bildschirm steht SOLD OUT |
| `di_vending_electronics` | ZAP!: verpackte Handys, Powerbanks, Ohrhörer, Ladegeräte, USB-Sticks und Prepaid-Karten |
| `di_vending_electronics_empty` | derselbe Automat, ausverkauft |
| `di_vending_crypto` | HASHBOX: Hardware-Wallets, USB-Miner, Stahl-Backups, Sicherheitsschlüssel und Coin-Gutscheine |
| `di_vending_crypto_empty` | derselbe Automat, ausverkauft |

- Alle sechs messen 1,02 x 0,83 x 1,90 m. Jeder hat eine Glasfront, einen leuchtenden Touchscreen, ein leuchtendes Markenschild, einen Kartenleser, Münz- und Scheinschlitze, eine Ausgabeklappe, Kollision und drei Detailstufen (bis 25, 60 und 120 m).
- Jede Art hat ein Textur-Dictionary (`di_vending_snacks_txd`, `di_vending_electronics_txd`, `di_vending_crypto_txd`), das sich der befüllte und der ausverkaufte Automat teilen. Der Wechsel von einem zum anderen lädt also keine neuen Texturen.
- MUNCHBOX, ZAP!, HASHBOX und alle Produkte in den Fächern sind erfunden: Auf den Props sind keine echten Markennamen oder Logos.
- Der Ursprung jedes Modells liegt auf dem Boden in der Mitte. Die Vorderseite zeigt in Richtung Heading minus 180 Grad: Ein Spieler, der vor einem Automaten steht, schaut in Richtung seines Headings.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_vending_props`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_vending_props
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_vending_snacks`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local machine = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(machine, heading)
FreezeEntityPosition(machine, true)
SetModelAsNoLongerNeeded(model)
```

Um einen Automaten als ausverkauft zu zeigen, lösche ihn und spawne das `_empty`-Modell an derselben Stelle mit demselben Heading.

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
