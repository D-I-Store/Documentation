---
order: 1
---

# Konfiguration

Alles wird in `config.lua` eingestellt. Die Datei bleibt bearbeitbar, wenn die Ressource verschlüsselt ist. Eine Änderung braucht einen Neustart der Ressource (`ensure di_weaponmods`).

## Allgemein

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` nimmt die Sprache von di_core, oder `'en'` / `'de'`. |
| `Config.Debug` | `false` | Schreibt in die Server-Konsole, was das Script macht. Auf einem Live-Server aus lassen. |
| `Config.Command.enabled` | `true` | Ein Befehl, der den Editor öffnet, wo der Spieler gerade steht, mit der Waffe in der Hand. `Config.Access` entscheidet trotzdem, wer ihn nutzen darf. |
| `Config.Command.name` | `'weaponmods'` | Der Name des Befehls. |
| `Config.ApplyOnDraw` | `true` | Die Waffe trägt ihre Teile überall, wo der Spieler sie zieht: Das Script setzt sie jedes Mal an, wenn die Waffe in die Hand des Spielers kommt. `false`: Nur der Editor und die Exports setzen Teile an. |
| `Config.Security.cooldown` | `750` | Millisekunden zwischen zwei Änderungen eines Spielers. |

## Zugriff

Wer den Editor überhaupt nutzen darf, an jedem Ort und mit dem Befehl. Überall `nil`: alle.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Access.jobs` | `nil` | Ein Job-Filter: `'police'`, `{ 'police', 'ambulance' }` oder `{ police = 2 }` (Name = niedrigster Rang). |
| `Config.Access.gangs` | `nil` | Ein Gang-Filter in denselben Formen (Qbox). Mit Jobs und Gangs reicht eines von beiden. |
| `Config.Access.ace` | `nil` | Ein Ace-Recht, zum Beispiel `'weaponmods.use'`. Mit Jobs oder Gangs braucht es das Ace zusätzlich. |

```lua
Config.Access = {
    jobs = { 'ammunation' },
    gangs = nil,
    ace = nil,
}
```

## Orte

Die Orte, an denen sich der Editor öffnet, zum Beispiel ein Waffenschmied oder eine Werkbank. Standardmäßig gibt es keine, und der Befehl öffnet den Editor. Stell dich im Spiel an den Ort und nimm die Koordinaten deines Charakters dort.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Interaction` | `'auto'` | `'auto'`: wie [`Config.Interaction` von di_core](../di_core/configuration.md#interaktion) es sagt. Standard: der Tasten-Hinweis, solange di_interact installiert ist, sonst das Target von di_core (ox_target), wenn eines läuft. `'target'`: nur das Target (der Tasten-Hinweis, wenn kein Target läuft). `'key'`: immer der Tasten-Hinweis. |
| `Config.Key` | `{ control = 38, label = 'E' }` | Die Taste des Hinweises und der Buchstabe darin. |
| `Config.TargetIcon` | `'fa-solid fa-gun'` | Das Symbol der Target-Option (Font Awesome). |
| `Config.Distance.interact` | `2.0` | Wie nah der Tasten-Hinweis und das Target erscheinen, in Metern. |
| `Config.Distance.use` | `5.0` | Wie weit vom Ort entfernt der Editor offen bleibt. Der Server prüft es bei jeder Änderung. |
| `Config.Distance.spawn` | `60.0` | Der Ped oder das Prop eines Orts wird gesetzt, solange der Spieler so nah ist. |

Jeder Eintrag von `Config.Locations`:

| Feld | Was es macht |
| --- | --- |
| `id` | Ein eigener Name (Buchstaben, Ziffern, `_` und `-`). |
| `label` | Der Name im Hinweis und am Blip. |
| `coords` | `vec4(x, y, z, heading)` des Orts. |
| `ped` | `{ model = 's_m_y_ammucity_01' }`: eine Person, die dort steht (nur solange ein Spieler nah ist, eingefroren und unverwundbar). `false`: keine. |
| `prop` | `{ model = 'gr_prop_gr_bench_04b' }`: ein Objekt statt einer Person. `false`: keines. |
| `blip` | `{ sprite = 110, color = 1, scale = 0.7, label = nil }`: eine Kartenmarkierung (`label` `nil`: das Label des Orts). `false`: keine. |
| `jobs`, `gangs`, `ace` | Optional, dieselben Filter wie `Config.Access`, nur für diesen Ort. Spieler, die sie nicht erfüllen, sehen den Ort nicht. |

```lua
Config.Locations = {
    {
        id = 'pillbox',
        label = 'Gunsmith',
        coords = vec4(16.05, -1112.13, 29.80, 340.0),
        ped = { model = 's_m_y_ammucity_01' },
        prop = false,
        blip = { sprite = 110, color = 1, scale = 0.7 },
    },
}
```

Damit sich der Editor nur an Orten öffnet, setze `Config.Command.enabled = false`.

## Preise

Was eine Änderung kostet. Nur was ein Spieler hinzufügt, kostet: Ein Teil abnehmen ist kostenlos, ebenso ein Teil, das die Waffe schon trägt. Mit allen Preisen auf `0` ist der Editor kostenlos.

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.Prices.account` | `'bank'` | Das Konto von di_core, von dem das Geld kommt: `'cash'`, `'bank'` oder `'black'`. |
| `Config.Prices.currency` | `'$'` | Das Zeichen in den Meldungen (`'$'`, `'€'`, ...; `''` für keines). |
| `Config.Prices.attachment` | `500` | Jeder angesetzte Aufsatz: ein Schalldämpfer, ein Visier, eine Spezialmunition und so weiter. |
| `Config.Prices.variant` | `2500` | Eine Variante des Spiels: ein Tarnmuster oder eine Luxus-Ausführung. |
| `Config.Prices.skin` | `5000` | Ein Skin aus `Config.Skins`. |
| `Config.Prices.tint` | `250` | Eine neue Farbe. Zurück zur ersten Farbe ist kostenlos. |
| `Config.Prices.components` | `{}` | Preise einzelner Teile nach ihrem Spielnamen, statt der oben. |

```lua
Config.Prices.components = {
    COMPONENT_AT_AR_SUPP = 2500,
    COMPONENT_AT_SCOPE_LARGE = 4000,
}
```

Preise nach Job, Rabatte oder ein eigener Preis: `Open.Price` (siehe [Anpassung](./customization.md#server-hooks)).

## Bilder

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.ImagePath` | `'auto'` | Wo der Editor die Bilder der Teile findet. `'auto'`: die Bilder deines Inventars, wie di_core sie findet (di_inventory, ox_inventory, qs-inventory). Oder ein eigener Pfad mit `%s` für den Namen des Bilds, zum Beispiel `'nui://my_inventory/html/images/%s.png'`. |
| `Config.Images` | die Aufsatz-Items der gängigen Inventare | Das Bild jeder Art von Teil: ein Item-Name deines Inventars, oder `false` für keines. Ein Teil ohne Bild zeigt das Symbol seines Slots. |

Die Arten in `Config.Images`: `suppressor`, `compensator`, `muzzle_flat`, `muzzle_tactical`, `muzzle_fat`, `muzzle_precision`, `muzzle_heavy`, `muzzle_slanted`, `muzzle_split`, `muzzle_squared`, `muzzle_bell`, `barrel`, `flashlight`, `grip`, `scope`, `scope_small`, `scope_medium`, `scope_large`, `scope_advanced`, `scope_holo`, `scope_nightvision`, `scope_thermal`, `scope_mounted`, `rail_cover`, `magazine`, `magazine_extended`, `magazine_drum`, `ammo` und die Tarnmuster `camo_digital`, `camo_brushstroke`, `camo_woodland`, `camo_skull`, `camo_sessanta`, `camo_perseus`, `camo_leopard`, `camo_zebra`, `camo_geometric`, `camo_boom`, `camo_patriotic`.

## Waffen

| Option | Standard | Was sie macht |
| --- | --- | --- |
| `Config.WeaponNames` | `{}` | Der Name einer Waffe im Kopf des Editors. Das Script fragt zuerst dein Inventar nach dem Label des Items. Eine Waffe, für die es keines findet, bekommt ihren Spielnamen in Worten (`WEAPON_COMBATPDW`: "Combatpdw"). Namen hier gewinnen. |
| `Config.Weapons` | `{}` | Eigene Waffen (Addon-Waffen) und ihre Aufsätze, nach den Spielnamen, zusätzlich zu denen aus `shared/weapons.lua`. |

`shared/weapons.lua` enthält die 47 Waffen des Spiels, die Aufsätze nehmen, jede mit ihren Teilen. Die Datei bleibt bearbeitbar: Entferne dort ein Teil, und niemand kann es mehr ansetzen.

Ein Slot in `Config.Weapons` ist einer von `'clip'` (ein Magazin, oder eine Spezialmunition, wenn der Name auf `_CLIP_TRACER`, `_CLIP_INCENDIARY`, `_CLIP_ARMORPIERCING`, `_CLIP_FMJ`, `_CLIP_HOLLOWPOINT` oder `_CLIP_EXPLOSIVE` endet), `'suppressor'`, `'muzzle'`, `'barrel'`, `'flashlight'`, `'scope'` oder `'grip'`.

```lua
Config.WeaponNames = {
    WEAPON_COMBATPDW = 'Combat PDW',
}

Config.Weapons = {
    WEAPON_MYRIFLE = {
        { 'COMPONENT_MYRIFLE_CLIP_02', 'clip' },
        { 'COMPONENT_AT_AR_SUPP', 'suppressor' },
        { 'COMPONENT_AT_SCOPE_MEDIUM', 'scope' },
    },
}
```

## Skins

Eigene Skins: Addon-Komponenten einer Waffe (eine Lackierung oder ein eigenes Modell), gezeigt unter *Skin* im Tab *Anpassen*. Ohne welche bleibt die Karte *Skin* abgedunkelt. Ein Skin ersetzt eine Variante des Spiels, und eine Variante ersetzt einen Skin.

| Feld | Was es macht |
| --- | --- |
| `component` | Der Spielname der Komponente. |
| `label` | Der Name im Editor. |
| `image` | Ein Item-Name deines Inventars für das Bild, oder `nil`. |
| `swatch` | Farben für die Kachel statt eines Bilds: `{ '#e7c66b', '#9b7a2b' }`. |
| `model` | `true`, wenn der Skin ein eigenes Waffenmodell ist (wie die Luxus-Ausführungen des Spiels). Für eine Lackierung weglassen (wie die Tarnmuster des Spiels). |
| `jobs`, `gangs`, `ace` | Optional, dieselben Filter wie `Config.Access`. Spieler, die sie nicht erfüllen, sehen den Skin gesperrt. |

```lua
Config.Skins = {
    WEAPON_PISTOL = {
        { component = 'COMPONENT_PISTOL_MYSKIN', label = 'Dragon', swatch = { '#c0392b', '#1e1e1e' } },
        { component = 'COMPONENT_PISTOL_POLICE', label = 'Police', jobs = 'police' },
    },
}
```

Die Komponente muss aus einer eigenen Ressource kommen (eine Weapon-Component-Meta und ihre Dateien). Der Editor zeigt und speichert sie nur.

## Texte

Alle Texte stehen in `locales/en.lua` und `locales/de.lua`: die Meldungen, die Namen der Teile, Varianten und Farben und der Bildschirm des Editors (die Schlüssel, die mit `ui_` beginnen). Behalte jedes `%s` und das `{count}` und `{total}` von `ui_equipped_count`.
