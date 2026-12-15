---
order: 33
icon: i-lucide-message-square
---

# Chat

Chat (`di_chat`) ist das Chat-Fenster deines Servers im Cloud-Look. Spieler schreiben mit den Leuten in ihrer Nähe, sehen farbige Namen und bekommen Vorschläge, während sie einen Befehl tippen. Es ersetzt den eigenen Chat von FiveM, deshalb erscheinen die Nachrichten und Befehlsvorschläge deiner anderen Scripts darin.

## Funktionen

- Ein Fenster oben links. Es blendet ein paar Sekunden nach der letzten Zeile aus und kommt mit der nächsten zurück oder wenn die Eingabe aufgeht. Eine neue Zeile gleitet herein.
- Lokales Gespräch: Eine Zeile erreicht die Spieler im Umkreis von 50 Metern im selben Routing Bucket. Du stellst die Reichweite ein, oder `0` für alle.
- Eine Zeile liest sich `Name (#id): Text`. Deine Regeln färben den Namen: Admins, eine Ace, ein Job (auch nur im Dienst) oder eine Gang. Zeilen des Servers beginnen mit `Server:` in der Akzentfarbe. Schräge Abzeichen vor dem Namen lassen sich einschalten.
- Eine Taste öffnet die Eingabe (Standard `T`, Spieler belegen sie neu). Enter sendet, Escape schließt, die Pfeiltasten gehen durch die Zeilen, die der Spieler gesendet hat.
- Eine Zeile, die mit `/` beginnt, ist ein Befehl. Während des Tippens listet die Eingabe die passenden Befehle mit Argumenten und Hilfetext auf. Tab, Enter oder ein Klick übernimmt einen, und die Syntax steht unter der Eingabe, das gerade getippte Argument in Weiß.
- Die Liste enthält, was deine Scripts beschrieben haben (`chat:addSuggestion`, Befehle von ox_lib), die Server-Befehle, die die Aces des Spielers erlauben, und die Befehle des Spiel-Clients.
- Team-Befehle: `/clearchat`, `/mute <id> [minuten]` und `/unmute <id>`, für Admins von di_core.
- Nachrichten anderer Scripts, die für den Chat von FiveM geschrieben sind (`chat:addMessage`, `exports.chat:addMessage`), erscheinen als Zeilen.
- Der Server bestimmt den Namen, seine Farbe, wer eine Zeile bekommt und wer schreiben darf. Ein Tempolimit stoppt Spam. Text wird auf dem Server gesäubert und als Text gezeigt, nie als Markup.
- Englisch und Deutsch sind dabei. Du kannst deine eigene Sprache ergänzen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose D.I-Store Bridge, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_chat`: Die Exports und Events nutzen ihn.
2. Entferne `ensure chat` aus deiner `server.cfg`. Der eigene Chat von FiveM darf nicht neben diesem laufen.
3. Starte sie nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_chat
```

4. Starte deinen Server neu.

Ein Script, das `exports.chat` schon beim Start aufruft (zum Beispiel ein Chat-Theme), muss nach `di_chat` starten. Am einfachsten: Setze `ensure di_chat` direkt hinter `ensure di_core`, vor deine anderen Scripts.

> [!WARNING]
> Läuft die Resource `chat` von FiveM weiter, sind beide Fenster zu sehen und die Chat-Taste öffnet beide. Die Server-Konsole meldet das beim Start von `di_chat`.

Benachrichtigungen (eine Ablehnung, die Antwort auf einen Team-Befehl) folgen `Config.UI` von di_core, wie bei jedem D.I-Store Script. Die Sprache folgt `Config.Locale` von di_core, solange du für den Chat keine eigene setzt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource escrowed ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`.

## Schnellstart

Verbinde dich mit deinem Server und lade einen Charakter.

1. Drück `T`. Die Eingabe öffnet sich oben links.
2. Schreib eine Zeile und drück Enter. Sie erscheint im Fenster mit dem Namen deines Charakters davor. Spieler im Umkreis von 50 Metern sehen sie auch.
3. Drück `T` und tippe `/`. Die Befehle, die du ausführen darfst, werden aufgelistet. Tippe weiter, wähle mit den Pfeiltasten einen aus und drück Tab.
4. Als Admin tippst du `/clearchat`: Das Fenster jedes Spielers wird geleert.

> [!TIP]
> Spieler ändern die Taste unter **Einstellungen > Tastenbelegung > FiveM**. Die Taste in der `config.lua` ist nur der Standard für Spieler, die keine eigene gewählt haben.

## Seiten

- [Konfiguration](./configuration.md): Reichweite, Namen, Abzeichen, Team-Befehle, Vorschläge und der Look.
- [Andere Scripts](./compatibility.md): was vom Chat von FiveM funktioniert, Exports und die offenen Hook-Dateien.
