---
order: 3
---

# Konfiguration

Jede Einstellung steht in `config.lua`, die auch bei verschlüsselter Ressource bearbeitbar bleibt. Starte `di_inventory` nach einer Änderung neu.

Einige Einstellungen gibt es auch als Convars von ox_inventory (`inventory:keys`, `inventory:imagepath`, `inventory:slots`, ...). Ein Wert, den du in `config.lua` setzt, hat Vorrang. `'auto'` (oder kein Wert) liest die Convar und danach den Standard von ox_inventory. Ein Server, der von ox_inventory kommt, behält so seine Einstellungen, ohne `config.lua` anzufassen.

## Allgemein

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'en'` | Sprache aller Texte: `'en'` oder `'de'`. |
| `Config.Framework` | `'auto'` | Folgt di_core (Qbox, QBCore, ESX oder ohne Framework). Die Wahl von di_core gilt immer. |
| `Config.Identifier` | `'license'` | Nur ohne Framework: der Identifier-Typ, unter dem das Inventar eines Spielers gespeichert wird (`'license'`, `'fivem'`, ...). Ein Spieler ohne diesen Identifier spielt mit einem Inventar, das nie gespeichert wird. |

## Taschen

```lua
Config.Pockets = { slots = 'auto', weight = 'auto', columns = 6 }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `slots` | `'auto'` | Zahl der Taschen-Slots. `'auto'`: die Convar `inventory:slots` auf Qbox und ESX (sonst 50), 40 auf QBCore, 50 ohne Framework. |
| `weight` | `'auto'` | Höchstgewicht in Gramm. `'auto'`: die Convar `inventory:weight` auf Qbox und ESX, 120000 auf QBCore, sonst 30000. |
| `columns` | `6` | Slots pro Reihe im Fenster. |

## Rucksack

```lua
Config.Backpack = { slotOffset = 1000, addOverflow = true, columns = 6 }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `slotOffset` | `1000` | Scripts sehen die Slots des getragenen Rucksacks als `slotOffset + n` (1001, 1002, ...). |
| `addOverflow` | `true` | Items, die nicht in die Taschen passen, kommen in den Rucksack. |
| `columns` | `6` | Slots pro Reihe im Fenster. |

## Ausrüstung

Die drei Ausrüstungs-Slots: Rucksack, Langwaffe und Weste.

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Equipment.enabled` | `true` | Zeigt die Ausrüstungs-Slots. |
| `backpackProp` | `true` | Zeigt den getragenen Rucksack auf dem Rücken. |
| `weaponOnBack` | `true` | Zeigt die Waffe aus dem Langwaffen-Slot auf dem Rücken, solange sie nicht gezogen ist. |
| `weaponKey` | `'6'` | Die Taste, die die Waffe im Langwaffen-Slot zieht oder wegsteckt. |
| `vest.enabled` | `true` | Westen geben Panzerung und ihr Aussehen. |
| `vest.brokenKeep` | `false` | `true`: Eine Weste mit Panzerung 0 bleibt (kaputt), statt entfernt zu werden. |
| `vest.drawable` | `{ male = { 9, 0, 0 }, female = { 9, 0, 0 } }` | Das Westen-Teil (Kleidungs-Komponente 9) pro Ped: Drawable, Textur, Palette. |
| `backpackModel` | `p_michael_backpack_s` an Bone `24818` | Das Rucksack-Prop mit Bone, `offset` und `rotation`. `backpack.prop` eines Items ersetzt das Modell. |
| `weaponBack` | Bone `24818` | Bone, `offset` und `rotation` der Langwaffe auf dem Rücken. |

## Kleidung

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Clothing.enabled` | `true` | Zeigt den Kleidungsbereich, in dem Spieler Kleidung aus- und wieder anziehen. |

## Tasten

```lua
Config.Keys = { open = 'auto', second = 'auto', hotbar = 'auto', reload = 'R' }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `open` | `'auto'` | Öffnet das Inventar. `'auto'`: die erste Taste der Convar `inventory:keys` (`F2`), `TAB` auf QBCore. |
| `second` | `'auto'` | Öffnet Kofferraum, Handschuhfach oder einen Stash. `'auto'`: die zweite Taste von `inventory:keys` (`K`). Keine auf QBCore. |
| `hotbar` | `'auto'` | Zeigt die Hotbar. `'auto'`: die dritte Taste von `inventory:keys` (`TAB`), `Z` auf QBCore. |
| `reload` | `'R'` | Lädt die gezogene Waffe nach. |

Das sind Standardwerte: Jeder Spieler kann die Tasten unter **Einstellungen > Tastenbelegung > FiveM** ändern.

## Hotbar

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Hotbar.slots` | `5` | Wie viele Taschen-Slots die Hotbar zeigt (Tasten `1` bis `5`). |
| `Config.Hotbar.showSeconds` | `2` | Wie viele Sekunden die Hotbar sichtbar bleibt. |

## Geben

```lua
Config.Give = { distance = 3.0, showNames = false, marker = { ... } }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `distance` | `3.0` | Die größte Entfernung in Metern zu dem Spieler, dem du etwas gibst. |
| `showNames` | `false` | Zeigt Charakternamen in der Spielerliste. |
| `marker` | Typ `2`, blau | Der Marker über dem Spieler, auf den die Liste zeigt: `type`, `scale`, `colour` (r, g, b, Alpha), `rotation`, `bob`, `rotate`, `faceCamera` und `height` in Metern. |

## Ablagen

```lua
Config.Drops = { model = 'auto', lifetime = 1800, slots = 50, maxWeight = 1000000, perPlayer = 50, stream = { near = 60, far = 70 }, marker = { ... } }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `model` | `'auto'` | Das Prop einer Ablage. `'auto'`: auf Qbox und ESX die Convar `inventory:dropmodel`, wenn `inventory:dropprops` auf `true` steht (sonst kein Prop), auf QBCore eine Sporttasche. |
| `lifetime` | `1800` | Sekunden, bis eine Ablage verschwindet. `0`: bis zum Neustart. Ablagen enden immer mit einem Neustart. |
| `slots` | `50` | Slots einer Ablage. |
| `maxWeight` | `1000000` | Höchstgewicht einer Ablage in Gramm. |
| `perPlayer` | `50` | Wie viele eigene Ablagen ein Spieler gleichzeitig auf dem Boden haben darf. Eine Ablage darüber hinaus wird abgelehnt, und das Item bleibt beim Spieler. `0`: keine Grenze. Ablagen anderer Scripts zählen nicht. |
| `stream.near` / `stream.far` | `60` / `70` | Ablage-Props erscheinen innerhalb von `near` Metern und verschwinden jenseits von `far`. |
| `marker` | Typ `2`, blau | Der Marker über einer Ablage: `type`, `scale`, `colour`, `rotation`, `bob`, `rotate`, `faceCamera` und `range`, die Entfernung in Metern, ab der er gezeichnet wird. |

## Animationen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Animations.give` | `mp_common` / `givetake1_a`, 1500 ms, Flag 50 | Ein Item an einen anderen Spieler geben. |
| `Config.Animations.trunk` | `amb@prop_human_bum_bin@idle_b` / `idle_d`, Schleife, Flag 49 | Einen offenen Kofferraum durchsuchen. |

Jede hat `dict`, `clip`, `duration` in ms (`-1` läuft in Schleife) und `flag`.

## Reichweite

```lua
Config.Reach = { trunk = 2.5, drop = 2.5, closeExtra = 1.5, trunkFacing = 72 }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `trunk` | `2.5` | Wie nah in Metern der Spieler an einem Kofferraum sein muss, um ihn zu öffnen. |
| `drop` | `2.5` | Wie nah an einer Ablage. |
| `closeExtra` | `1.5` | Meter zusätzlich, bevor ein offenes Fenster schließt, weil der Spieler weggegangen ist. |
| `trunkFacing` | `72` | Der größte Winkel in Grad zwischen Spieler und Kofferraum. |

## Fahrzeuge

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Vehicles.source` | `'auto'` | Woher die Größen von Kofferraum und Handschuhfach kommen. `'auto'`: die Größen deines alten Inventars. `'ox'`: `data/vehicles.lua` von ox_inventory. `'qb'`: die Größen pro Fahrzeugklasse von qb-inventory. `'own'`: die Größen von `di_inventory`. |
| `keepUnowned` | `false` | Behält den Kofferraum eines Fahrzeugs ohne Besitzer im Speicher, nachdem der letzte Spieler ihn geschlossen hat. |
| `gloveboxSeatRestriction` | `'auto'` | `true`: Nur Fahrer und Beifahrer öffnen das Handschuhfach. `'auto'`: die Convar `inventory:gloveboxseatrestriction`. |

Ohne Framework hängt die Größe eines Kofferraums von der Fahrzeugklasse ab, höchstens 60 Slots und 500 kg. Leere Kofferraum-Zeilen werden gelöscht.

## Waffen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Weapons.owner` | `'auto'` | Wer sich um Waffen kümmert. `'auto'`: `di_inventory`, oder auf QBCore qb-weapons, solange es läuft. `'inventory'` oder `'qb-weapons'` legt die Wahl fest. |
| `autoReload` | `false` | Lädt von selbst nach, wenn das Magazin leer ist. |
| `disableWheel` | `true` | Schaltet das Waffenrad von GTA ab. |
| `mismatch` | `'auto'` | Nimmt Waffen weg, die nicht vom Inventar kommen. `'auto'`: die Convar `inventory:weaponmismatch`, sonst an. Setz es auf `false`, wenn andere Scripts Waffen direkt geben. |
| `ignore` | `'auto'` | Waffennamen, die die Prüfung oben nie entfernt, als Liste. `'auto'`: die Convar `inventory:ignoreweapons`, sonst keine. |

> [!IMPORTANT]
> Ist `mismatch` an (der Standard), wird eine Waffe, die ein anderes Script mit `GiveWeaponToPed` gibt, wieder weggenommen. Gib Waffen als Items, trag sie in `ignore` ein oder schalte `mismatch` ab.

## Speichern

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Save.interval` | `30` | Geänderte Inventare werden alle so viele Sekunden geschrieben (mindestens 5), außerdem wenn ein Spieler geht oder der Server stoppt. |

## Sicherheit

```lua
Config.Security = { actionsPerSecond = 20, range = { vehicle = 6.0, stash = 10.0, drop = 5.0, player = 3.0, shop = 10.0 } }
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `actionsPerSecond` | `20` | Die meisten Anfragen, die ein Spieler pro Sekunde schicken darf. Der Rest dieser Sekunde wird abgelehnt und geloggt. |
| `range` | siehe oben | Die größte Entfernung in Metern, aus der der Server einem Spieler ein Inventar erlaubt, pro Art. |

Ein Spieler in einem anderen Routing-Bucket als das Inventar ist immer zu weit weg.

## Bilder, Geld, Hinweise und Tooltip

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.ImagePath` | `'auto'` | Woher die Item-Bilder kommen, siehe [Items](./items.md#bilder). Ein eigener Ordner oder eine eigene Adresse ersetzt die automatische Wahl. Ein Bild aus dem Netz in `metadata.imageurl` muss von einem Host aus der Convar `inventory:validhosts` kommen. |
| `Config.Currency.symbol` | `'$'` | Das Währungszeichen in Shops. |
| `Config.Currency.position` | `'before'` | `'before'` oder `'after'`, vor oder nach dem Betrag. |
| `Config.Currency.separator` | `'.'` | Das Trennzeichen zwischen Tausendern (50.000). |
| `Config.Notify.items` | `true` | Die kleinen Hinweise, wenn Items dazukommen, wegfallen oder benutzt werden. |
| `Config.Notify.seconds` | `3` | Wie lange ein Hinweis bleibt. |
| `Config.Tooltip.details` | `false` | `false`: Der Item-Tooltip zeigt nur den Namen des Items. `true`: Nach kurzem Hovern wird er größer und zeigt auch Beschreibung, Gewicht, Zustand, Seriennummer, Munition, Aufsätze, eingetragenen Besitzer und Shop-Preis. Eine Werkbank listet die Zutaten ihrer Rezepte in beiden Fällen auf. |

## Öffnen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Open.inVehicle` | `true` | Die Öffnen-Taste funktioniert auch im Fahrzeug. |
| `Config.Open.blur` | `false` | Macht das Spiel hinter dem Fenster unscharf. |

## Admin

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Admin.ace` | `'group.admin'` | Das Ace, das die Admin-Befehle brauchen. Admins von di_core dürfen sie auch. |

## Alte Scripts

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Compat.qbLegacyStashOpen` | `false` | Erlaubt dem alten Client-Event von qb-inventory, einen Stash über seinen Namen zu öffnen. Jeder Client könnte dieses Event schicken und jeden Stash öffnen, deshalb ist es aus. Schalte es nur für ein altes Script an, das es braucht. |
| `Config.Compat.dumpsterModels` | `nil` | Qbox und ESX: die Müllcontainer-Modelle, die Spieler durchsuchen dürfen. `nil` behält die eingebaute Liste (`prop_dumpster_01a`, `prop_dumpster_02a`, `prop_dumpster_02b`, `prop_dumpster_3a`, `prop_dumpster_4a`, `prop_dumpster_4b`). Eine Liste von Modellnamen ersetzt sie. |

## Von ESX umstellen

```lua
Config.Convert = {
    esxComponents = {
        suppressor = 'at_suppressor_light',
        clip_extended = { WEAPON_PISTOL = 'at_clip_extended_pistol' },
    },
}
```

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Convert.esxComponents` | `{}` (leer) | Macht aus den Aufsatz-Namen von ESX Komponenten-Items, wenn ein ESX-Inventar umgewandelt wird. Ein Name zeigt auf ein Item für jede Waffe (ein Text) oder auf eine Tabelle mit einem Item pro Waffe. `esxexport` macht aus den Items wieder die ESX-Namen. |

Ein Name, der nicht in der Zuordnung steht oder auf ein Item zeigt, das kein Komponenten-Item ist, bleibt beiseitegelegt an der Waffe (`metadata.esxComponents`) und geht unverändert an ESX zurück. Ordne jedes Item pro Waffe nur einmal zu: Zeigen zwei ESX-Namen auf dasselbe Item, schreibt `esxexport` nur einen davon zurück. Siehe [Inventar wechseln](./switching.md#vom-eigenen-inventar-von-esx).
