---
order: 4
---

# Photos

The Camera app takes a photo of the game view and puts it into the Gallery. From there players send photos in a chat, post them on Picta and Squawk and use them as profile pictures and Amora photos. A photo is stored as an address: the picture itself lives on an upload service. All settings are in `Config.Photos`.

## How a photo travels

1. The player opens the Camera app (also with the camera button of the lock screen) and taps the shutter. The server checks that uploads are set up, that the Gallery has room and that the player does not shoot too fast.
2. The phone goes down and the player looks through the game's phone camera. The keys show at the bottom right of the screen.
3. The player's game takes the picture with screenshot-basic and sends it to the server, slowly, so a big picture does not hold up the game.
4. The **server** uploads it to the upload service. The key of the service never reaches a player's game.
5. The address the service answers goes into the player's Gallery, and the phone comes back on the Camera app.

The camera needs two things: the resource [screenshot-basic](https://github.com/citizenfx/screenshot-basic), started before the phone, and an upload service. Without one of them, the Camera app tells the player that the camera is not set up yet, and the server console names the reason.

## Fivemanage (the default)

[Fivemanage](https://fivemanage.com) is a third-party file hosting service many FiveM servers use. It is not part of D-I Store: you sign up there yourself, under their terms and prices, and create an API key in their dashboard.

Put the key into your `server.cfg`:

```bash
set di_phone_photo_key "your key"
```

> [!WARNING]
> Use `set`, never `setr`. A `setr` convar is sent to every player's game, and with it your key.

That is all: `Config.Photos.upload` is `'fivemanage'` by default, and its hosts are in the list of allowed hosts. The name of the convar is `Config.Photos.keyConvar`, in case you want another one.

## Your own endpoint

For your own upload service, set `upload = 'custom'` and describe the endpoint:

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

| Field | Meaning |
|-------|---------|
| `url` | The `https://` address that takes the photo. |
| `keyHeader` | The header the key goes into. `''` sends no key. |
| `keyPrefix` | Put before the key, for example `'Bearer '`. |
| `field` | The field of the body that holds the picture. |
| `answer` | Where the address of the picture is in the answer: `'url'` reads `url`, `'data.url'` reads `data.url`. |

The server sends a `POST` with a JSON body:

```json
{ "image": "data:image/jpeg;base64,...", "filename": "photo-1765000000-12.jpg" }
```

It reads the address of the picture from the JSON answer. An answer with a status outside 200 to 299, or without an address at the `answer` path, counts as failed and is printed to the console. The key comes from the same convar as for Fivemanage (`set di_phone_photo_key "..."`).

Add the host your service answers with to `Config.Photos.hosts`, or the photo is refused (see below).

## Your own upload code

When the endpoint does not fit the fields above, replace the upload itself in `server/open/camera.lua`:

| Hook | What it does |
|------|--------------|
| `Open.PhotoUploadReady()` | Whether the camera can upload at all. The Camera app refuses to open otherwise. Return `true`, or `false` and a text key of the locales. |
| `Open.UploadPhoto(src, picture)` | Uploads one photo and returns its `https://` address, or `nil` and a text key. `picture` is the picture as a data address (`'data:image/jpeg;base64,...'`). It runs in a thread of its own, so waiting for an answer is fine. |

The address you return must be on a host of `Config.Photos.hosts`, like every other picture address.

## Which picture addresses are shown

```lua
Config.Photos.hosts = { 'fivemanage.com', 'fmfile.com' }
```

Only `https://` addresses on these hosts, or on a subdomain of them, are stored and shown. This covers every picture address a player sends: photos in messages, posts on Picta and Squawk, profile pictures and Amora photos.

The reason: a picture is loaded by the game of every player who sees it. A server that hosts it sees the address of each of them. An address on a host you do not trust could collect the address of every player who looks at a post.

- The two default hosts are Fivemanage's.
- Add the host of your own upload service or your CDN domain.
- `'*'` lets every `https://` address pass. Only use it when you accept the risk above.

The check runs when an address is stored and again when it is shown. Take a host out of the list, and its pictures stop showing at once. When the upload service answers with a host that is not in the list, the photo is refused and the server console names the host.

## The picture and the camera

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

| Option | Meaning |
|--------|---------|
| `format` | `'jpg'` or `'webp'`. |
| `quality` | 0.3 to 1.0. Lower is smaller. |
| `maxKB` | The largest picture the server takes, in kilobytes as the game sends it (100 to 8000). A full HD picture at 0.85 is usually 300 to 900. A larger one is refused with "This photo is too large to save." |
| `sendRate` | Kilobytes per second the game sends a picture with (50 to 4000). Lower is gentler on the connection, higher is quicker. |
| `cooldown` | Seconds a player waits between two photos (0 to 600). |
| `timeout` | Seconds the upload may take before it counts as failed (5 to 120). |
| `cameraSeconds` | Seconds a player may look through the camera before it closes by itself (15 to 600). |
| `keys` | The keys while the camera is on, as control ids. `176`: Enter or the left mouse button (take). `27`: arrow up or a press on the mouse wheel (front or back camera). `177`: Backspace, Escape or the right mouse button (leave). See the [control list](https://docs.fivem.net/docs/game-references/controls/). |
| `maxPhotos` | How many photos one character keeps in the Gallery (1 to 500). The Camera refuses a new photo when the Gallery is full. |

## Photos from other scripts

A script can put a photo into a character's Gallery, for example a mugshot:

```lua
exports.di_phone:AddPhoto(source, 'https://r2.fivemanage.com/.../photo.jpg')
```

The address must be on a host of `Config.Photos.hosts`. See [Exports](./customization.md#server-exports).
