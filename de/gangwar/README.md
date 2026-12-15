---
order: 38
icon: i-lucide-swords
---

# Gangkrieg

Gangkrieg (`di_gangwar`) lässt die Gangs deines Servers um Gebiete kämpfen. Eine Gang greift ein Gebiet an dessen NPC an, der ganze Server erfährt davon, und nach einer kurzen Vorbereitung kämpfen beide Gangs eine eingestellte Zeit lang in der Zone. Kills und gehaltene Flaggen bringen Punkte; die Seite mit mehr Punkten hält das Gebiet danach, und sein Blip zeigt für alle die Farbe der Gang.

## Funktionen

- **Gebiete:** jedes mit einer Zone (ein Kreis oder eine beliebige Form), bis zu drei Flaggen, einem Spawn pro Seite, einem NPC außerhalb der Zone, eigenen Waffen und Kriegsfahrzeugen. Ein Blip in der Farbe der haltenden Gang, grau, solange es niemandem gehört.
- **Faire Angriffe:** ein Angriff startet nur, wenn das Mitglied den Rang dafür hat, das Gebiet weder in der Abklingzeit noch schon angegriffen ist, keine der beiden Gangs woanders kämpft, genug Halter online sind und genug Angreifer am NPC stehen. Jede Ablehnung sagt, warum.
- **Ansagen:** der Angriff, der Beginn des Kampfes und das Ergebnis erreichen alle als Ansage von [Interact](../interact/README.md), wenn es läuft, sonst als Benachrichtigung.
- **Der Kampf:** Mitglieder beider Gangs, die in die Zone kommen, kämpfen mit voller Gesundheit und Rüstung und den Waffen des Krieges mit. Ihre eigenen Waffen warten, bis der Krieg vorbei ist.
- **Punkte:** ein Kill der anderen Seite in der Zone und jeder Flaggen-Tick für die Seite mit mehr Kämpfern auf der Flagge. Der Server beurteilt jeden Kill selbst: ein Client sagt nur, dass sein Spieler gestorben ist.
- **Respawn:** ein gefallener Kämpfer steht nach einer eingestellten Zeit wieder am Spawn seiner Seite, länger, wenn er in der Zone gefallen ist. Ein Countdown läuft so lange.
- **Punktetafel:** beide Gangs in ihren Farben, die Punkte und die Restzeit auf der Punktetafel von [HUD](../hud/README.md), für Kämpfer und für alle in der Zone.
- **Flaggen:** Blips und Ringe am Boden in der Farbe der Seite, die sie hält.
- **Kriegsfahrzeuge:** Mitglieder wählen am NPC ein Fahrzeug, bestätigen es, und es steht am Platz ihrer Seite. Eine Obergrenze pro Seite; jedes Fahrzeug verschwindet, wenn der Krieg endet.
- **Freie Gebiete:** jede Gang darf eins einnehmen; zum Sieg braucht sie eine eingestellte Zahl an Punkten.
- **Gespeichert:** Halter und Abklingzeit jedes Gebiets bleiben über Neustarts in der Datenbank.
- **Admin-Befehle:** einen Krieg starten, einen ohne Sieger beenden, den Halter setzen, die Abklingzeit löschen.
- Qbox-Gangs, ESX-Jobs oder ein Ace bei Standalone. Englisch und Deutsch enthalten.

## Voraussetzungen

- [di_core](../di_core/README.md), ox_lib und oxmysql
- Qbox, ESX oder Standalone, mit OneSync
- Optional: [HUD](../hud/README.md) für die Punktetafel, [Interact](../interact/README.md) für die Ansagen und den Respawn-Countdown

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_gangwar`.
2. Starte sie nach ox_lib, oxmysql und di_core in deiner `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_gangwar
```

3. Trage deine Gangs in `Config.Gangs` und deine Gebiete in `Config.Territories` ein (siehe [Konfiguration](./configuration.md#gebiete)).
4. Starte deinen Server neu. Die Tabelle `di_gangwar_territories` wird von selbst angelegt; `install.sql` enthält sie für einen Datenbanknutzer, der keine Tabellen anlegen darf.

> [!NOTE]
> Das Script kommt ohne Gangs und Gebiete. Bis du welche einträgst, kann niemand einen Krieg starten, und die Serverkonsole sagt das einmal beim Start.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `server/open.lua`.

## Schnellstart

1. Trage zwei Gangs in `Config.Gangs` und ein Gebiet in `Config.Territories` ein.
2. Gib dem Gebiet mit `/gwowner <Gebiet> <Gang>` einen Halter.
3. Geh mit Mitgliedern der anderen Gang zum NPC des Gebiets und drücke **E**.
4. Wähle **Angreifen**. Nach der Vorbereitungszeit beginnt der Kampf: geh in die Zone.
5. Probier es zuerst allein mit `/gwstart <Gebiet> <Gang>`, das die Prüfungen der Spieler überspringt.

## Seiten

- [Konfiguration](./configuration.md): Gangs, die Regeln für einen Angriff, der Krieg, Punkte, Respawns, Waffen und wie du ein Gebiet baust.
- [Anpassung](./customization.md): die offenen Hooks, Belohnungen für einen Krieg, Admin-Befehle und die Exports.
