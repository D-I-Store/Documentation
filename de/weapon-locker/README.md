---
order: 51
icon: i-lucide-lock
---

# Weapon Locker

Weapon Locker (`di_weapon_locker`) ist ein Waffenschrank aus Stahl, 1,00 x 0,50 x 1,85 m, in drei Modellen: geschlossen, offen mit Langwaffen und offen mit Ausrüstung. Die Ressource streamt die Modelle und hat keinen eigenen Code.

## Modelle

| Modell | Zeigt |
| --- | --- |
| `di_weapon_locker` | Türen zu, Vorhängeschloss-Überfall, Schild "WEAPONS STORAGE" |
| `di_weapon_locker_open` | beide Türen offen, Carbine Rifle, Assault Rifle, Special Carbine und Pump Shotgun stehen im Gestell, drei Munitionskisten auf dem Regal |
| `di_weapon_locker_gear` | beide Türen offen, zwei Schutzwesten (oliv und schwarz) an Haken, drei Helme auf dem Regal, drei Munitionskisten am Boden |

- Die offenen Türen ragen etwa 0,45 m vor den Schrank und 0,2 m zu jeder Seite.
- Jedes Modell hat Kollision um den Schrankkörper und drei Detailstufen (bis 30, 80 und 150 m). In der fernsten fehlen die Waffen, Westen und Helme.
- Der Schrank nutzt das Textur-Dictionary `di_weapon_locker_txd`. Die Waffen, Westen und Helme sind Modelle des Spiels mit ihren Texturen, in die Props eingebaut.
- Die Türen zeigen in Richtung Heading minus 180 Grad: Ein Spieler, der vor dem Schrank steht, schaut in Richtung seines Headings.

## Voraussetzungen

Keine. Die Ressource hat keinen Code und braucht deshalb weder di_core noch ein Framework.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_weapon_locker`.
2. Starte sie in deiner `server.cfg`, vor den Scripts, die die Modelle nutzen:

```bash
ensure di_weapon_locker
```

## Die Modelle nutzen

Spawne sie wie jedes andere Prop, über ihre Namen:

```lua
local model = `di_weapon_locker`
RequestModel(model)
while not HasModelLoaded(model) do Wait(0) end
local locker = CreateObject(model, coords.x, coords.y, coords.z, false, false, false)
SetEntityHeading(locker, heading)
FreezeEntityPosition(locker, true)
SetModelAsNoLongerNeeded(model)
```

Um den Schrank zu öffnen, lösche das geschlossene Modell und spawne `di_weapon_locker_open` oder `di_weapon_locker_gear` an derselben Stelle mit demselben Heading.

Map-Editoren wie CodeWalker oder der [Prop Placer](../prop-placer/README.md) finden die Modelle unter ihren Namen, sobald die Ressource läuft.
