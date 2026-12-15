---
order: 37
icon: i-lucide-crosshair
---

# Paintball

Paintball (`di_paintball`) bringt Team-Paintball im Look von Cloud Roleplay auf deinen Server. Spieler gehen zum Paintball-Anbieter, öffnen die Lobbyliste und treten einem Spiel bei oder erstellen ihr eigenes. Jede Lobby spielt in einer eigenen Welt, ein Match stört also den Rest des Servers nie.

## Funktionen

- **Lobbyliste:** jede offene Lobby mit dem Bild ihrer Map, den Spielern und dem Limit, einem Schloss bei einem Passwort und einer Karte zum Erstellen einer eigenen.
- **Eigene Lobbys:** ein Spieler wählt einen Namen, ein optionales Passwort, die Höchstzahl an Spielern, die Map und die Waffen nach Kategorie. Die Lobby schließt sich von selbst, wenn der letzte Spieler geht.
- **Beitreten mit Passwort:** eine gesperrte Lobby fragt in einem kleinen Fenster nach ihrem Passwort.
- **Zwei Teams:** Spieler kommen in das kleinere Team. Jedes Team hat eigene Spawns auf der Map.
- **Echtes Paintball:** ein Treffer und du bist raus (oder so viele Treffer, wie du einstellst). Treffer verletzen nie: der Server zählt sie, es stirbt also niemand und kein Todesbildschirm geht auf. Ein Treffer auf das eigene Team bewirkt nichts.
- **Raus und wieder rein:** wer raus ist, kann nicht schießen, der Bildschirm wird dunkel, und nach ein paar Sekunden steht der Spieler wieder an einem Spawn seines Teams, kurz vor Treffern geschützt.
- **Runden:** eine Runde beginnt, sobald beide Teams Spieler haben, läuft eine eingestellte Zeit und endet mit dem Siegerteam für alle in der Lobby. Nach einer kurzen Pause folgt die nächste Runde.
- **Punktetafel:** der Spielstand und die Restzeit stehen auf der Punktetafel von [HUD](../hud/README.md), wenn es läuft, die Rundenmeldungen als Ansage von [Interact](../interact/README.md), wenn es läuft.
- **Spielfeldgrenze:** wer aus dem Kreis der Map läuft, wird an einen Spawn seines Teams zurückgesetzt.
- **Leihwaffen:** die Waffen der Lobby kommen mit der Arena und gehen mit ihr. Mit ox_inventory bleiben die Inventarwaffen in der Zeit unberührt.
- **Zurück, wo du warst:** `/leavepaintball` bringt den Spieler dorthin zurück, wo er stand, in seine Welt. Wer den Server in der Arena verlässt, wird beim nächsten Login dorthin zurückgesetzt.
- Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md) und ox_lib
- Qbox, ESX oder Standalone, mit OneSync (Routing Buckets)
- Optional: [HUD](../hud/README.md) für die Punktetafel, [Interact](../interact/README.md) für die Rundenansagen, ox_inventory für Waffenbilder

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_paintball`.
2. Starte sie nach ox_lib und di_core in deiner `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_paintball
```

3. Trage deine Maps in `Config.Maps` ein (siehe [Konfiguration](./configuration.md#maps)).
4. Starte deinen Server neu.

> [!NOTE]
> Das Script kommt ohne Maps. Bis du eine einträgst, können Spieler die Lobbyliste öffnen, aber niemand kann eine Lobby erstellen, und die Serverkonsole sagt das einmal beim Start.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Trage eine Map mit Spawns für beide Teams in `Config.Maps` ein.
2. Geh zum Paintball-Anbieter (der Blip auf der Karte) und drücke **E**.
3. Klicke auf **Lobby erstellen**, gib der Arena einen Namen, wähle die Map und die Waffen und klicke auf **Erstellen**.
4. Ein zweiter Spieler tritt der Lobby bei: die Runde beginnt.
5. Mit `/leavepaintball` geht es zurück.

## Seiten

- [Konfiguration](./configuration.md): Punkte, Lobbys, Runden, Teams, Waffen und wie du eine Map baust.
- [Anpassung](./customization.md): die offenen Hooks, Belohnungen für eine Runde, die Exports.
