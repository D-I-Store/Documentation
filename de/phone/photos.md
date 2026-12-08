---
order: 4
---

# Fotos

Die Kamera-App macht ein Foto der Spielansicht und legt es in die Galerie. Von dort schicken Spieler Fotos in einem Chat, posten sie auf Picta und Squawk und nutzen sie als Profilbilder und Amora-Fotos. Ein Foto wird als Adresse gespeichert: Das Bild selbst liegt bei einem Upload-Dienst. Alle Einstellungen stehen in `Config.Photos`.

## Der Weg eines Fotos

1. Der Spieler öffnet die Kamera-App (auch mit dem Kamera-Button des Sperrbildschirms) und tippt auf den Auslöser. Der Server prüft, dass Uploads eingerichtet sind, dass in der Galerie Platz ist und dass der Spieler nicht zu schnell fotografiert.
2. Das Handy geht herunter, und der Spieler schaut durch die Handykamera des Spiels. Die Tasten stehen unten rechts auf dem Bildschirm.
3. Das Spiel des Spielers macht das Bild mit screenshot-basic und schickt es langsam an den Server, damit ein großes Bild das Spiel nicht aufhält.
4. Der **Server** lädt es beim Upload-Dienst hoch. Der Schlüssel des Dienstes erreicht nie das Spiel eines Spielers.
5. Die Adresse, mit der der Dienst antwortet, kommt in die Galerie des Spielers, und das Handy kehrt zur Kamera-App zurück.

Die Kamera braucht zwei Dinge: die Ressource [screenshot-basic](https://github.com/citizenfx/screenshot-basic), vor dem Handy gestartet, und einen Upload-Dienst. Fehlt eines davon, sagt die Kamera-App dem Spieler, dass die Kamera noch nicht eingerichtet ist, und die Server-Konsole nennt den Grund.

## Fivemanage (der Standard)

[Fivemanage](https://fivemanage.com) ist ein Dateihosting-Dienst eines Drittanbieters, den viele FiveM-Server nutzen. Er gehört nicht zu D-I Store: Du meldest dich dort selbst an, zu deren Bedingungen und Preisen, und legst in deren Dashboard einen API-Schlüssel an.

Trag den Schlüssel in deine `server.cfg` ein:

```bash
set di_phone_photo_key "dein Schlüssel"
```

> [!WARNING]
> Benutze `set`, niemals `setr`. Eine `setr`-Convar wird an das Spiel jedes Spielers geschickt, und mit ihr dein Schlüssel.

Das ist alles: `Config.Photos.upload` ist standardmäßig `'fivemanage'`, und seine Hosts stehen in der Liste der erlaubten Hosts. Der Name der Convar ist `Config.Photos.keyConvar`, falls du einen anderen möchtest.

## Dein eigener Endpunkt

Für deinen eigenen Upload-Dienst setzt du `upload = 'custom'` und beschreibst den Endpunkt:

```lua
Config.Photos.upload = 'custom'
Config.Photos.custom = {
    url = 'https://upload.your.site/photos',
    keyHeader = 'Authorization',
    keyPrefix = 'Bearer ',
    field = 'image',
    answer = 'data.url',
}
Config.Photos.hosts = { 'cdn.your.site' }
```

| Feld | Bedeutung |
|------|-----------|
| `url` | Die `https://`-Adresse, die das Foto annimmt. |
| `keyHeader` | Der Header, in den der Schlüssel kommt. `''` schickt keinen Schlüssel. |
| `keyPrefix` | Steht vor dem Schlüssel, zum Beispiel `'Bearer '`. |
| `field` | Das Feld im Body, das das Bild enthält. |
| `answer` | Wo die Adresse des Bildes in der Antwort steht: `'url'` liest `url`, `'data.url'` liest `data.url`. |

Der Server schickt ein `POST` mit einem JSON-Body:

```json
{ "image": "data:image/jpeg;base64,...", "filename": "photo-1765000000-12.jpg" }
```

Er liest die Adresse des Bildes aus der JSON-Antwort. Eine Antwort mit einem Status außerhalb von 200 bis 299 oder ohne Adresse am Pfad `answer` gilt als fehlgeschlagen und wird in der Konsole ausgegeben. Der Schlüssel kommt aus derselben Convar wie bei Fivemanage (`set di_phone_photo_key "..."`).

Trag den Host, mit dem dein Dienst antwortet, in `Config.Photos.hosts` ein, sonst wird das Foto abgelehnt (siehe unten).

## Dein eigener Upload-Code

Passt der Endpunkt nicht zu den Feldern oben, ersetzt du den Upload selbst in `server/open/camera.lua`:

| Hook | Was er macht |
|------|--------------|
| `Open.PhotoUploadReady()` | Ob die Kamera überhaupt hochladen kann. Sonst lehnt die Kamera-App das Öffnen ab. Gib `true` zurück, oder `false` und einen Textschlüssel aus den Locales. |
| `Open.UploadPhoto(src, picture)` | Lädt ein Foto hoch und gibt seine `https://`-Adresse zurück, oder `nil` und einen Textschlüssel. `picture` ist das Bild als Datenadresse (`'data:image/jpeg;base64,...'`). Er läuft in einem eigenen Thread, auf eine Antwort zu warten ist also in Ordnung. |

Die Adresse, die du zurückgibst, muss wie jede andere Bildadresse auf einem Host aus `Config.Photos.hosts` liegen.

## Welche Bildadressen angezeigt werden

```lua
Config.Photos.hosts = { 'fivemanage.com', 'fmfile.com' }
```

Nur `https://`-Adressen auf diesen Hosts, oder auf einer Subdomain davon, werden gespeichert und angezeigt. Das gilt für jede Bildadresse, die ein Spieler schickt: Fotos in Nachrichten, Beiträge auf Picta und Squawk, Profilbilder und Amora-Fotos.

Der Grund: Ein Bild wird vom Spiel jedes Spielers geladen, der es sieht. Ein Server, der es bereitstellt, sieht die Adresse jedes Einzelnen. Eine Adresse auf einem Host, dem du nicht vertraust, könnte die Adresse jedes Spielers sammeln, der sich einen Beitrag ansieht.

- Die zwei Standard-Hosts gehören Fivemanage.
- Füge den Host deines eigenen Upload-Dienstes oder deine CDN-Domain hinzu.
- `'*'` lässt jede `https://`-Adresse durch. Nutze es nur, wenn du das Risiko oben in Kauf nimmst.

Die Prüfung läuft, wenn eine Adresse gespeichert wird, und noch einmal, wenn sie angezeigt wird. Nimmst du einen Host aus der Liste, erscheinen seine Bilder sofort nicht mehr. Antwortet der Upload-Dienst mit einem Host, der nicht in der Liste steht, wird das Foto abgelehnt, und die Server-Konsole nennt den Host.

## Das Bild und die Kamera

```lua
Config.Photos = {
    format = 'jpg',
    quality = 0.85,
    maxKB = 1500,
    sendRate = 400,
    cooldown = 5,
    timeout = 30,
    cameraSeconds = 120,
    keys = { take = 176, flip = 27, leave = 177 },
    maxPhotos = 100,
}
```

| Option | Bedeutung |
|--------|-----------|
| `format` | `'jpg'` oder `'webp'`. |
| `quality` | 0.3 bis 1.0. Niedriger ist kleiner. |
| `maxKB` | Das größte Bild, das der Server annimmt, in Kilobyte, so wie das Spiel es schickt (100 bis 8000). Ein Full-HD-Bild bei 0.85 hat meist 300 bis 900. Ein größeres wird mit „Dieses Foto ist zu groß zum Speichern.“ abgelehnt. |
| `sendRate` | Kilobyte pro Sekunde, mit denen das Spiel ein Bild schickt (50 bis 4000). Niedriger schont die Verbindung, höher ist schneller. |
| `cooldown` | Sekunden, die ein Spieler zwischen zwei Fotos wartet (0 bis 600). |
| `timeout` | Sekunden, die der Upload dauern darf, bevor er als fehlgeschlagen gilt (5 bis 120). |
| `cameraSeconds` | Sekunden, die ein Spieler durch die Kamera schauen darf, bevor sie sich von selbst schließt (15 bis 600). |
| `keys` | Die Tasten, solange die Kamera an ist, als Control-IDs. `176`: Enter oder die linke Maustaste (Foto). `27`: Pfeil nach oben oder ein Druck auf das Mausrad (vordere oder hintere Kamera). `177`: Rücktaste, Escape oder die rechte Maustaste (verlassen). Siehe die [Liste der Controls](https://docs.fivem.net/docs/game-references/controls/). |
| `maxPhotos` | Wie viele Fotos ein Charakter in der Galerie behält (1 bis 500). Die Kamera lehnt ein neues Foto ab, wenn die Galerie voll ist. |

## Fotos aus anderen Scripts

Ein Script kann ein Foto in die Galerie eines Charakters legen, zum Beispiel ein Polizeifoto:

```lua
exports.di_phone:AddPhoto(source, 'https://r2.fivemanage.com/.../photo.jpg')
```

Die Adresse muss auf einem Host aus `Config.Photos.hosts` liegen. Siehe [Exports](./customization.md#server-exports).
