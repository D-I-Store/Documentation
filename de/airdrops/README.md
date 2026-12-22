---
order: 10
icon: i-lucide-package-open
---

# Airdrops

Airdrops (`di_airdrop`) bringt Versorgungskisten per Helikopter: Er fliegt heran, wirft sie ab, und sie kommen am Fallschirm herunter. Wer eine Kiste als Erster fertig plündert, bekommt ihre Belohnungen. Drops startest du per Admin-Befehl, zu zufälligen Zeiten an Orten, die du einträgst, oder mit Items, mit denen deine Spieler eine Kiste rufen.

![Ein Versorgungs-Drop im Anflug](../../airdrops/images/airdrop-cover.webp)

## Funktionen

- Beliebig viele Kisten-Typen, jeder mit eigenen Modellen, Fallhöhe und Fallzeit, Lebensdauer, Plünderdauer, Animation, Zugangsregeln und Belohnungen.
- Auf Wunsch mehrere Boxen pro Drop (`multipleLootboxes`), jede wird einzeln geplündert.
- Geld- und Item-Belohnungen mit Chance und Mengenbereich. Item-Namen können je Framework abweichen. Was nicht ins Inventar passt, bleibt in der Box.
- Ruf-Items: Jedes Item kann einen Drop rufen, mit Abklingzeiten, Job-Voraussetzungen und Platzierungsregeln.
- Ein Helikopter fliegt heran und wirft die Kiste ab, für alle Spieler gleich, mit Modell, Pilot, Tempo und Anflug in der Config.
- Admin-Befehle und automatische Drops zu zufälligen Zeiten in einem Intervall, auf Wunsch nur in einem Zeitfenster des Tages, an den Orten, die du einträgst. Der Timer bleibt über Server-Neustarts erhalten.
- Zugangsregeln: erlaubte Jobs (mit Mindestrang und Dienst), gesperrte Jobs, Gangs und ein benötigtes Item.
- Plündern per Taste oder per Target (ox_target).
- Karten-Blip mit Gebietskreis, roter Rauch an der gelandeten Kiste und eine serverweite Ankündigung mit Straßenname.
- Der Server misst bei jedem Plündern die Zeit und prüft jede Sekunde, ob der Spieler lebt, zu Fuß ist und an der Box steht.
- Wer später beitritt, sieht den Helikopter und eine fallende Kiste an ihrer aktuellen Position und gelandete Kisten sofort.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D.I-Store, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- Nur für die Target-Interaktion: ox_target.

## Installation

1. Lege die Ressource in deinen Ordner `resources`. Behalte den Ordnernamen `di_airdrop`: Exporte und Events nutzen ihn.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_airdrop
```

3. Starte deinen Server neu.

Benachrichtigungen, Fortschrittsbalken und Hinweis folgen `Config.UI` in di_core, wie bei jedem D.I-Store Script. Die Sprache folgt `Config.Locale` in di_core, außer du legst für den Airdrop eine eigene fest (siehe [Anpassung](./customization.md#sprachen)).

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`.

## Schnellstart

Betritt deinen Server als Admin und führe aus:

```bash
/airdrop
```

Ein Helikopter fliegt mit einer Kiste vom Typ `default` heran, und ein Blip markiert deine Position auf der Karte. Nach 40 Sekunden ist er über dir und wirft die Kiste ab. Nach weiteren 30 Sekunden landet sie, und roter Rauch steigt auf. Geh hin und drücke `E`, um sie zu plündern.

Der zweite mitgelieferte Kisten-Typ, mit 10 Sekunden Verzögerung, bevor der Helikopter startet:

```bash
/airdrop military 10
```

Alle Kisten wieder entfernen:

```bash
/clearairdrops
```

> [!TIP]
> Die Befehle funktionieren für Spieler mit dem Ace `command.airdrop` und für di_core-Admins. Unter [Befehle](./commands.md) findest du die Berechtigungen und das Spawnen aus der Serverkonsole.

## Seiten

- [Konfiguration](./configuration.md): allgemeine Optionen, Standardwerte der Kisten und jede Kisten-Option.
- [Belohnungen](./rewards.md): Belohnungstabellen, Geld und Items, Chancen und mehrere Boxen pro Drop.
- [Ruf-Items](./call-items.md): Items, die eine Kiste zum Spieler rufen.
- [Zugang und Interaktion](./access-and-interaction.md): wer plündern darf, Taste oder Target, Animation und Plünderdauer.
- [Befehle](./commands.md): Admin-Befehle und automatische Drops.
- [Anpassung](./customization.md): Sprachen, die offenen Hook-Dateien, Exporte und Events.
