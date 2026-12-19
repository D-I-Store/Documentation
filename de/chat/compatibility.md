---
order: 2
---

# Andere Scripts

`di_chat` ersetzt die Resource `chat` von FiveM. In seiner `fxmanifest.lua` steht `provide 'chat'`: Ein Script, das `chat` als Abhängigkeit braucht, startet damit, und die Exports des Chats von FiveM antworten auch unter dem Namen `chat`: `exports.chat:addMessage(...)` erreicht diese Resource.

Ein Theme für den Chat von FiveM (`chat_theme` in einem Manifest, zum Beispiel `qbx_chat_theme`) hat keine Wirkung: Dieses Fenster hat seinen eigenen Look, eingestellt in `Config.Look`.

## Was vom Chat von FiveM funktioniert

| Aus anderen Scripts | Hier |
|---------------------|------|
| `TriggerEvent('chat:addMessage', message)` und `TriggerClientEvent('chat:addMessage', target, message)` | Zeigt eine Zeile. |
| `exports.chat:addMessage(message)` (Client) und `exports.chat:addMessage(target, message)` (Server) | Zeigt eine Zeile. |
| Das Client-Event `chatMessage` (Autor, Farbe, Text) | Zeigt eine Zeile. |
| `chat:addSuggestion`, `chat:addSuggestions`, `chat:removeSuggestion` und die Exports `addSuggestion` und `removeSuggestion` | Der Befehl steht mit Hilfetext und Argumenten in den Vorschlägen. |
| `chat:clear` | Leert das Fenster dieses Spielers. |
| Das Server-Event `chatMessage` (source, name, text) | Wird für jede Zeile ausgelöst, die ein Spieler schreibt. Ein Handler, der `CancelEvent()` aufruft, stoppt die Zeile. Abschalten mit `Config.Compat.legacyEvent`. |
| `exports.chat:registerMessageHook(hook)` (Server) | Der Hook läuft für jede Zeile. `cancel()` stoppt sie, `updateMessage({ args = { name, text } })` ändert den Text. |

Eine `message` ist ein Text oder eine Tabelle, wie sie der Chat von FiveM nimmt:

```lua
TriggerEvent('chat:addMessage', { color = { 47, 158, 110 }, args = { 'Bank', 'Du hast $250 erhalten' } })
TriggerEvent('chat:addMessage', { args = { 'Der Server startet in 10 Minuten neu' } })
```

Mit zwei Einträgen in `args` ist der erste der Name vorne, in `color`. Mit einem ist die Zeile nur der Text.

### Was anders ist

- **Templates.** Im Chat von FiveM kann ein Script Markup senden (`template`, `chat:addTemplate`). Dieses Fenster rendert nie Markup, ein Script kann also keine Bilder und kein eigenes Layout in den Chat setzen. Gezeigt wird der Text des Templates mit ausgefüllten `{0}`, `{1}`, die Tags fallen weg.
- **Farbcodes.** `^1` und die anderen Konsolen-Codes werden aus einer Nachricht entfernt. Die Farbe eines Namens kommt aus `color`.
- **Modi.** `registerMode` legt keinen Kanal an: Der Chat hat einen. `setRouting` und `setSeObject` eines Message-Hooks haben keine Wirkung. Wer eine Zeile bekommt, bestimmen `Config.Chat.range` und `Open.GetAudience`.
- **Befehle.** Eine Zeile, die mit `/` beginnt, wird als Befehl im Spiel des Spielers ausgeführt, wie im Chat von FiveM. Sie erreicht den Server nie als Chat-Zeile.
- **ESX und esx_rpchat.** `esx_rpchat` bricht das Server-Event `chatMessage` für jede Zeile ab und schickt die Zeile selbst als OOC-Zeile an alle Spieler. Läuft es, erscheint die Zeile eines Spielers nie als Zeile dieses Chats (keine Reichweite, keine Tags). Entweder `Config.Compat.legacyEvent = false` setzen oder `esx_rpchat` stoppen; seine Befehle (`/me`, `/do`, `/twt` und so weiter) funktionieren auch ohne das Event.

## Exports

Server:

| Export | Rückgabe |
|--------|----------|
| `SystemMessage(text, target?)` | `true`, wenn gesendet. Eine Zeile mit `Server:` davor, an einen Spieler oder, ohne `target`, an alle. |
| `Clear()` | Nichts. Leert das Fenster jedes Spielers und schreibt eine Server-Zeile. |
| `Mute(source, minutes?)` | `true`, wenn stummgeschaltet. Ohne Minuten bis zum Neustart der Resource. |
| `Unmute(source)` | `true`, wenn eine Stummschaltung aufgehoben wurde. |
| `IsMuted(source)` | `true`, solange der Spieler stummgeschaltet ist. |

```lua
exports.di_chat:SystemMessage('Der Server startet in 5 Minuten neu')
exports.di_chat:SystemMessage('Willkommen zurück', source)
```

Client:

| Export | Rückgabe |
|--------|----------|
| `IsOpen()` | `true`, solange die Eingabe offen ist. |
| `Open()` | Nichts. Öffnet die Eingabe, wenn nichts anderes den Cursor hat. |
| `Close()` | Nichts. Schließt die Eingabe. |
| `Clear()` | Nichts. Leert das Fenster dieses Spielers. |
| `AddLine(text)` | Nichts. Eine Zeile mit `Server:` davor, die nur dieser Spieler sieht. |

## Hooks

Zwei Dateien bleiben bearbeitbar, wenn die Resource escrowed ist.

`server/open.lua`:

| Hook | Aufgerufen |
|------|------------|
| `Open.CanSend(src, text)` | Bevor eine Zeile gezeigt wird, nach den eingebauten Prüfungen. Gib `false` zurück, um sie abzulehnen, und als zweiten Wert einen Text, der dem Spieler den Grund nennt. |
| `Open.GetTags(src, tags)` | Für die Namensfarbe und die Abzeichen einer Zeile. `tags` ist, was `Config.Tags` ergeben hat. Gib eine andere Liste zurück, um sie zu ändern. |
| `Open.GetAudience(src, recipients)` | Für die Empfänger einer Zeile. `recipients` ist die Liste der Server-IDs, die `Config.Chat` gewählt hat. Gib eine andere Liste zurück, um sie zu ändern. |
| `Open.OnMessage(src, name, text, recipients)` | Nachdem eine Zeile gezeigt wurde: der Ort für dein eigenes Log oder einen Discord-Webhook. |

Ein Wortfilter:

```lua
function Open.CanSend(src, text)
    if text:lower():find('badword', 1, true) then
        return false, 'Achte auf deine Wortwahl.'
    end
    return true
end
```

Eine Farbe oder ein Abzeichen aus deinem eigenen Script:

```lua
function Open.GetTags(src, tags)
    tags[#tags + 1] = { label = 'Lvl ' .. exports['my_levels']:Get(src), color = '#3461FF' }
    return tags
end
```

`client/open.lua`:

| Hook | Aufgerufen |
|------|------------|
| `OpenClient.CanOpen()` | Bevor die Eingabe aufgeht. Gib `false` zurück, um sie zu lassen, zum Beispiel in Handschellen. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Die Eingabe ging auf oder zu, zum Beispiel um solange einen Teil deines HUD auszublenden. |

## Sicherheit

- Der Server bestimmt den Namen, seine Farbe, die Empfänger einer Zeile und wer stummgeschaltet ist. Ein Spiel-Client sendet nur den Text.
- Jede Zeile wird auf dem Server gesäubert und als Text gezeigt. Markup in einer Zeile, einem Namen oder einer Nachricht eines anderen Scripts wird nie gerendert.
- Tempolimit und Stummschaltung prüft der Server.
- Die Konsolen-Zeile setzt den Text in Anführungszeichen und bricht Farbcodes, eine Zeile kann sich also nicht als anderer Log-Eintrag ausgeben.
