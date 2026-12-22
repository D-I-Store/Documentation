---
order: 2
---

# Konfiguration

Die Einstellungen von Tuning stehen in `config.lua`, die Werkstätten in `shops.lua` und die Teile in `parts.lua` (siehe [Teile und Preise](./parts.md)).

## Allgemeine Optionen

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Locale` | `'auto'` | Sprache der Texte, im Spiel und auf dem Bildschirm. `'auto'` nutzt `Config.Locale` von di_core. |
| `Config.Debug` | `false` | Schreibt jeden Kauf und jede fehlerhafte Anfrage in die Server-Konsole. |
| `Config.Storage` | `'auto'` | Wohin das Tuning eines Fahrzeugs geschrieben wird, siehe [Wo das Tuning gespeichert wird](#wo-das-tuning-gespeichert-wird). |
| `Config.Payment` | `{ 'bank', 'cash' }` | Die Konten, von denen ein Warenkorb bezahlt wird, in dieser Reihenfolge. Das erste mit genug Geld zahlt. |
| `Config.RemovePrice` | `0` | Was das Ausbauen eines Teils kostet (das "Keine" einer Zeile und das X auf dem fünften Tab). |
| `Config.CloseAfterBuy` | `false` | Ohne den Einbau von Hand: Der Bildschirm schließt sich nach einem Kauf. `false` lässt ihn offen und zeigt das Fahrzeug mit den neuen Teilen. |

## Der Bildschirm

`Config.Look`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `accent` | `'#5022D3'` | Der offene Tab, die gewählte Zeile und die Schaltflächen. |
| `highlight` | `'#8ED336'` | Der Preis eines Teils und das Teil, das das Fahrzeug schon hat. |
| `currency` | `'$'` | Steht vor jedem Preis. |
| `thousands` | `' '` | Zwischen den Tausendern: `' '` ergibt 3 565, `','` ergibt 3,565, `'.'` ergibt 3.565. |
| `scale` | `1.0` | `1.0` ist die Größe des Designs auf einem 1080p-Bildschirm. Sie wächst mit der Auflösung. |
| `animate` | `true` | Der Warenkorb und das Teile-Feld gleiten herein. `false` schaltet die Bewegung ab. |
| `veil` | `true` | Die dunklen Seiten über dem Spiel. `false` zeigt nur die Panels. |
| `cartRows` | `8` | Teile, die der Warenkorb zeigt, bevor er scrollt. |
| `modNames` | `false` | `true` zeigt die Namen des Spiels für die Varianten, wo ein Modell sie hat ("Carbon Spoiler"). `false` schreibt bei jedem Fahrzeug "Style 1", "Style 2". |

## Die Werkstätten

`shops.lua` enthält die Werkstätten. Das Script kommt mit den vier Los Santos Customs und Beeker's Garage in Paleto Bay:

```lua
Shops = {
    burton = {
        label = 'Los Santos Customs',
        coords = vec3(-337.39, -136.92, 38.57),
        radius = 6.0,
        logo = 'customs.png',
    },
}
```

| Feld | Bedeutung |
|------|-----------|
| `coords` | Die Mitte der Halle. |
| `radius` | Meter darum, in denen der Bildschirm öffnet. Standard `6.0`. |
| `label` | Der Name auf der Karte. Ohne Angabe der Text "Tuning". |
| `title` | Die große Zeile des Bildschirms. Standard: der Text `title` der Sprachdatei. |
| `subtitle` | Die kleine Zeile darunter. Standard: der Text `subtitle`. |
| `logo` | Das Bild neben dem Titel: eine Datei aus `html/logos/`, eine volle Adresse (`https://...` oder `nui://resource/file.png`) oder `false` für keines. |
| `groups` | Wer hier tunen darf: weglassen für alle, `'mechanic'`, `{ 'mechanic', 'bennys' }` (jeder Rang) oder `{ mechanic = 2 }` (Job oder Gang mit dem niedrigsten Rang). |
| `payment` | Die Konten, die diese Werkstatt nimmt, in dieser Reihenfolge. Standard: `Config.Payment`. |
| `blip` | `false` für keinen Blip, oder `{ sprite, color, scale, name }`, um `Config.Blip` zu ändern. |

Eine Werkstatt ergänzt du, indem du einen Block kopierst und ihm eine eigene ID gibst (Buchstaben, Ziffern und `_`). Eine Werkstatt mit einem Fehler wird ausgelassen, und die Server-Konsole nennt den Grund.

Eine Werkstatt nur für ihre Mechaniker, bar bezahlt:

```lua
bennys = {
    label = "Benny's Original Motor Works",
    coords = vec3(-211.55, -1324.55, 30.89),
    radius = 6.0,
    logo = false,
    groups = { mechanic = 0 },
    payment = { 'cash' },
},
```

> [!NOTE]
> `html/logos/customs.png` ist das Logo der vier Los Santos Customs. Lege dein eigenes Bild in `html/logos/` und nenne es in `logo`, oder setze `logo = false`.

### Blips und der Hinweis

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `Config.Blip.enabled` | `true` | Zeigt einen Blip pro Werkstatt. |
| `Config.Blip.sprite`, `color`, `scale` | `72`, `27`, `0.75` | Das Aussehen des Blips. |
| `Config.Blip.shortRange` | `true` | Der Blip ist nur zu sehen, wenn die Werkstatt auf der Karte in der Nähe ist. |
| `Config.Interaction.key` | `38` | Control-ID der Taste, `38` ist E. |
| `Config.Interaction.keyLabel` | `'E'` | Der Tastenname im Hinweis. |
| `Config.Interaction.maxSpeed` | `2.0` | km/h. Das Fahrzeug muss stehen, damit der Hinweis erscheint. |

## Die Fahrzeuge

`Config.Vehicles`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `allowed` | `'any'` | `'any'` nimmt jedes Fahrzeug, `'registered'` nur Fahrzeuge deiner Fahrzeugtabelle, `'own'` nur Fahrzeuge, die der Person am Steuer gehören. |
| `blockedClasses` | `{ 13, 14, 15, 16, 21 }` | Fahrzeugklassen, die keine Werkstatt nimmt: Fahrräder, Boote, Helikopter, Flugzeuge und Züge. |
| `blockedModels` | `{}` | Spawn-Namen, die keine Werkstatt nimmt, zum Beispiel `{ 'police', 'ambulance' }`. |

## Wo das Tuning gespeichert wird

`Config.Storage` legt fest, wohin ein bezahltes Teil geschrieben wird, damit es nach dem Einparken noch am Fahrzeug ist:

| Wert | Wohin |
|------|-------|
| `'auto'` | Die eigene Tabelle von Garage, wenn di_garage sie nutzt, sonst die Tabelle deines Frameworks, sonst nichts. |
| `'qbox'` | `player_vehicles`, die Spalte `mods`. |
| `'esx'` | `owned_vehicles`, die Spalte `vehicle`. |
| `'di_garage'` | Die eigene Tabelle von [Garage](../garage/README.md) (di_garage ohne Framework oder mit dessen `Config.Storage = 'own'`). |
| `'custom'` | Deine eigene Tabelle, über `Open.FindVehicle` und `Open.SaveVehicle` in `server/open.lua`. |
| `'none'` | Es wird nichts geschrieben. Die Teile sind am Fahrzeug, bis es entfernt wird. |

Ein Fahrzeug, das in keiner Tabelle steht (ein Mietwagen, ein Dienstfahrzeug), wird trotzdem getunt, wenn `allowed` es zulässt. Seine Teile sind dran, bis es entfernt wird. Das gilt auch für ein Fahrzeug mit dem Kennzeichen eines anderen Modells: Das gespeicherte Fahrzeug mit diesem Kennzeichen ändert sich nicht.

Im gespeicherten Zustand eines Fahrzeugs wird nur geändert, was gekauft wurde. Alles andere darin (Tank, Schäden, Extras) bleibt, wie dein Garagen-Script es geschrieben hat.

Ohne den Einbau von Hand werden die Teile direkt nach dem Bezahlen in die Tabelle von Qbox oder ESX geschrieben. Schlägt das fehl, wird der Kauf über `Open.Refund` zurückgebucht, und der Spieler liest, dass das Tuning nicht gespeichert werden konnte. Die Server-Konsole nennt es, ebenso Geld, das nicht zurückgegeben werden kann.

## Die Ansicht

`Config.Camera`:

| Option | Standard | Bedeutung |
|--------|----------|-----------|
| `fov` | `45.0` | Das Sichtfeld. |
| `ease` | `700` | Millisekunden, die die Ansicht vom Sitz zum Fahrzeug und zurück braucht. |
| `rotate` | `true` | Ziehen über dem freien Teil des Bildschirms dreht die Ansicht. |
| `zoom` | `true` | Das Mausrad bewegt die Ansicht näher heran und weiter weg. |
| `follow` | `true` | Eine gewählte Zeile dreht die Ansicht zu diesem Teil. |
| `hideRadar` | `true` | Die Minimap ist ausgeblendet, solange der Bildschirm offen ist. |
| `horn` | `true` | Eine gewählte Hupe ertönt einmal. |

## Prüfungen des Servers

`Config.Security` enthält die Grenzen der Server-Prüfungen: die Toleranz auf den Radius einer Werkstatt, das Anfrage-Budget pro Spieler, wie viele fehlerhafte Anfragen angenommen werden, bevor ein Spieler eine Weile ignoriert wird, und den Anteil der Zeit eines Schritts, der vergangen sein muss, bevor der Server ihn zählt. Ändere sie nur, wenn du weißt, warum.
