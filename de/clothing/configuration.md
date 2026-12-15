---
order: 2
---

# Konfiguration

Die Einstellungen von Kleidung & Tattoos stehen in `config.lua`, die Läden in `shops.lua`.

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Bildschirm. `'auto'` nimmt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jeden Kauf, jede fehlerhafte Anfrage und den genutzten Speicher in die Serverkonsole. |
| `Config.Appearance` | `'auto'` | Wo ein gekauftes Aussehen gespeichert wird, siehe [Wo ein Aussehen gespeichert wird](#wo-ein-aussehen-gespeichert-wird). |
| `Config.Payment` | `{ 'cash', 'bank' }` | Die Konten, von denen ein Einkaufswagen bezahlt wird, in dieser Reihenfolge. Das erste mit genug Geld zahlt. |
| `Config.CloseAfterBuy` | `false` | Der Bildschirm schließt nach einem Kauf. `false` lässt ihn offen. |

## Der Bildschirm

`Config.Look`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `clothing` | `'#F8B304'` | Die Farbe des Kleidungsladens: die offene Kategorie, die gewählte Zeile und die Buttons. |
| `tattoo` | `'#A55FFF'` | Die Farbe des Tattoostudios. |
| `currency` | `'$'` | Steht vor jedem Preis. |
| `thousands` | `' '` | Zwischen den Tausendern: `' '` ergibt 3 565, `','` ergibt 3,565, `'.'` ergibt 3.565. |
| `scale` | `1.0` | `1.0` ist die Größe des Designs auf einem 1080p-Bildschirm. Sie wächst mit der Auflösung. |
| `animate` | `true` | Einkaufswagen und Kasten gleiten herein. `false` schaltet die Bewegung ab. |
| `veil` | `true` | Die dunklen Seiten über dem Spiel. `false` zeigt nur die Felder. |
| `cartRows` | `5` | Zeilen, die der Einkaufswagen zeigt, bevor er scrollt. |

## Die Läden

`shops.lua` enthält die Läden. Das Script bringt 14 Kleidungsläden und 6 Tattoostudios an den Stellen des Spiels mit:

```lua
Shops = {
    textile_city = { kind = 'clothing', coords = vec3(425.59, -806.29, 29.49), logo = 'binco.png' },
    tattoo_vinewood = { kind = 'tattoo', coords = vec3(324.12, 180.06, 103.59), logo = 'tattoo' },
}
```

| Feld | Bedeutung |
|------|-----------|
| `kind` | `'clothing'` für einen Kleidungsladen, `'tattoo'` für ein Tattoostudio. |
| `coords` | Wo man zum Einkaufen steht. |
| `radius` | Meter darum, in denen der Hinweis erscheint. Standard `2.0`. |
| `label` | Der Name auf der Karte. Standard: der Text `blip_clothing` oder `blip_tattoo`. |
| `title` | Die große Zeile des Bildschirms. Standard: der Text `title_clothing` oder `title_tattoo`. |
| `subtitle` | Die kleine Zeile darunter. |
| `logo` | Das Bild neben dem Titel: eine Datei aus `html/logos/`, eine volle Adresse (`https://...` oder `nui://resource/datei.png`), `'tattoo'` für das gezeichnete Logo des Tattoostudios oder `false` für keins. |
| `groups` | Wer hier einkaufen darf: weglassen für alle, `'police'`, `{ 'police', 'sheriff' }` (jeder Rang) oder `{ police = 2 }` (Job oder Gang mit niedrigstem Rang). |
| `payment` | Die Konten, die dieser Laden nimmt, in dieser Reihenfolge. Standard: `Config.Payment`. |
| `blip` | `false` für keinen Blip, oder `{ sprite, color, scale, name }`, um `Config.Blip` zu ändern. |

Einen Laden fügst du hinzu, indem du einen Block kopierst und ihm eine eigene ID gibst (Buchstaben, Ziffern und `_`). Ein Laden mit einem Fehler wird weggelassen, und die Serverkonsole sagt, warum.

Eine Umkleide, die nur die Polizei nutzt, ohne Blip:

```lua
mrpd_locker = {
    kind = 'clothing',
    coords = vec3(461.45, -998.05, 30.69),
    title = 'Umkleide',
    logo = false,
    groups = { police = 0 },
    blip = false,
},
```

> [!NOTE]
> Prüfe die Stellen der Läden auf deiner Karte, bevor du live gehst: Interiors aus Mapping-Paketen verschieben sie. `html/logos/binco.png` ist das Logo der Kleidungsläden. Lege dein eigenes Bild in `html/logos/` und nenne es in `logo`, oder setze `logo = false`.

### Blips und der Hinweis

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Blip.enabled` | `true` | Zeigt einen Blip pro Laden. |
| `Config.Blip.clothing` | `{ sprite = 73, color = 47, scale = 0.7 }` | Der Blip eines Kleidungsladens. |
| `Config.Blip.tattoo` | `{ sprite = 75, color = 27, scale = 0.7 }` | Der Blip eines Tattoostudios. |
| `Config.Blip.shortRange` | `true` | Der Blip erscheint nur, wenn der Laden auf der Karte nah ist. |
| `Config.Interaction.key` | `38` | Control-ID der Taste, `38` ist E. |
| `Config.Interaction.keyLabel` | `'E'` | Der Tastenname im Hinweis. |

## Preise der Kleidung

Jedes Stück einer Kategorie kostet den Preis aus `Config.Categories`:

```lua
Config.Categories = {
    hat = { price = 120 },
    jacket = { price = 320 },
    shoes = { price = 160 },
}
```

Die Kategorien sind `hat`, `glasses`, `mask`, `earrings`, `jacket`, `shirt`, `vest`, `bag`, `necktie`, `bracelet`, `gloves`, `watch`, `pants` und `shoes`. Einen Hut, eine Brille, Ohrringe, eine Uhr oder ein Armband abzulegen (die Zeile "Keine") kostet nichts.

### Kleidungslinien

Eine Kategorie listet die Kleidungslinien, die das Spiel für das Modell hat: das Grundspiel, jedes DLC und jedes Paket, das dein Server streamt. `Config.Lines` benennt eine Linie, ändert ihren Preis oder blendet sie aus. Der Schlüssel ist der Name der Linie ohne den Teil des Modells: `mp_m_freemode_01_mp_m_luxe_01` und `mp_f_freemode_01_mp_f_luxe_01` sind beide `luxe_01`. Das Grundspiel ist `base`.

```lua
Config.Lines = {
    base = { factor = 0.8 },                       -- die ersten Kleider des Spiels, 20 % günstiger
    luxe_01 = { label = 'Luxus', factor = 2.5 },   -- eigener Name, zweieinhalbfacher Preis
    my_police_pack = { hidden = true },            -- in keinem Laden zu kaufen
}
```

| Feld | Bedeutung |
|------|-----------|
| `label` | Der Name in der Liste. Standard: der Name der Linie, lesbar gemacht ("Luxe 01"). Das Grundspiel ist der Text `line_base`. |
| `factor` | Die Preise ihrer Kategorie mal diesen Wert. Standard `1.0`. |
| `hidden` | `true`, und die Linie wird nicht verkauft. |

> [!TIP]
> Setze `Config.Debug = true` und öffne einen Kleidungsladen: die Serverkonsole listet den Schlüssel jeder Linie, die das Modell hat, einmal pro Serverstart.

## Tattoos

`Config.Tattoos`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `max` | `50` | Tattoos, die ein Charakter haben kann, höchstens `100`. |
| `prices` | Kopf `600`, Oberkörper `450`, Arme `350`, Beine `300` | Was ein Tattoo kostet, pro Körperstelle: `head`, `torso`, `leftArm`, `rightArm`, `leftLeg`, `rightLeg`. |
| `removePrice` | `250` | Was das Entfernen eines Tattoos kostet. |
| `packs` | die Pakete des Spiels | Die Namen der Tattoo-Pakete. Ein Tattoo heißt "Paket Nummer" ("Beach 3"). Ein Paket ohne Namen bekommt den Namen seiner Collection, lesbar gemacht. |
| `undress` | Oberteil, Shirt, Arme, Hose und Schuhe | Was der Charakter trägt, solange das Tattoostudio offen ist, damit die Haut zu sehen ist: `[Komponente] = { drawable, texture }` je `male` und `female`. `false` lässt die Kleidung an. |

Die Tattoos kommen aus `data/tattoos.json`, derselben Liste, die der Char Creator nutzt. Tattoos, die ein Charakter von woanders hat (ein anderes Script, ein eigenes Paket), bleiben an und können hier nicht entfernt werden.

## Wo ein Aussehen gespeichert wird

`Config.Appearance` legt fest, wo gekaufte Kleidung und Tattoos gespeichert werden, damit sie nach dem nächsten Einloggen noch da sind:

| Wert | Wo |
|------|----|
| `'auto'` | Das erste aus der Liste unten, das auf deinem Server läuft. |
| `'di_charcreator'` | Über den [Char Creator](../char-creator/README.md) ab 1.1.0 (seine Exports `GetLook` und `SaveLook`). Der Char Creator speichert das Aussehen dort, wo sein eigenes `Config.Appearance` es sagt. |
| `'illenium'` | Der Datensatz von illenium-appearance: `playerskins` auf Qbox, `users.skin` auf ESX. Ein Haar-Fade und die Deckkraft der Tattoos bleiben, wie sie sind. |
| `'esx_skin'` | Der ESX-Skin, über esx_skin. Tattoos haben in einem ESX-Skin keinen Platz: dieses Script speichert sie selbst und setzt sie nach dem Einloggen. |
| `'own'` | Dieses Script speichert Kleidung und Tattoos selbst (pro Charakter) und setzt sie nach dem Einloggen. |
| `'custom'` | Dein eigener Speicher, über `Open.LoadTattoos`, `Open.SaveClothing` und `Open.SaveTattoos` in `server/open.lua`. |

Das Geld wird zuerst genommen. Kann das Aussehen nicht gespeichert werden, bekommt der Spieler es zurück und eine Nachricht sagt es. Klappt selbst das nicht (der Spieler ist weg), nennt die Serverkonsole Spieler und Betrag.

## Die Ansicht

`Config.Camera`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `fov` | `40.0` | Das Sichtfeld. |
| `ease` | `500` | Millisekunden, die die Ansicht von einer Körperstelle zur nächsten braucht. |
| `hideRadar` | `true` | Die Minimap ist ausgeblendet, solange der Bildschirm offen ist. |

## Prüfungen des Servers

`Config.Security` enthält die Grenzen der Prüfungen des Servers: die Toleranz am Radius eines Ladens, das Anfragenbudget pro Spieler, wie viele fehlerhafte Anfragen hingenommen werden, bevor ein Spieler eine Weile ignoriert wird, und wie viele Kleidungslinien und Styles der Server von einem Spiel annimmt. Ändere sie nur, wenn du weißt, warum.
