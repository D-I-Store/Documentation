---
order: 20
icon: i-lucide-sprout
---

# Drug Plants

Mit Drug Plants (`di_drugplants`) bauen deine Spieler überall auf der Karte Pflanzen an. Ein Samen aus dem Inventar wird mit einer Vorschau gepflanzt, die grün wird, wo eine Pflanze stehen darf. Die Pflanze wächst nach der Uhr, braucht Wasser, verträgt Dünger, und eine kleine Karte an der Pflanze zeigt, wie es ihr geht. Nach der Ernte gibt es Verpackungsrezepte und Abnehmer. Die Sorten sind eine Liste in der Config: Das Script ist nicht an eine Pflanzenart gebunden.

## Funktionen

- Sorten als Liste: jede mit ihrem Samen, ihrem Ernte-Item samt Menge, einem Modell pro Stufe (so viele Stufen, wie du willst), ihrer Wachstumszeit, der Zeit, die ihr Wasser reicht, und der Angabe, ob sie nachwächst. Fünf Sorten auf spieleigenen Modellen sind eingerichtet.
- Pflanzen mit einer Vorschau, die dem Blick folgt: grün, wo die Pflanze stehen darf, rot, wo nicht, mit dem Grund. Regeln für den Boden (nur Erde oder überall), erlaubte und verbotene Gebiete, den Abstand zwischen Pflanzen, Pflanzen pro Spieler und einen optionalen Topf.
- Wachstum nach der Uhr: Auf dem Server läuft kein Takt. Ein Neustart kostet nichts, und Hunderte Pflanzen kosten nichts. Eine Pflanze ohne Wasser pausiert und kann daran eingehen, wenn du das einschaltest.
- Qualität von 0 bis 100 %: wie gut die Pflanze gegossen wurde. Sie verändert die Ernte, und mit ox_inventory kann sie auf dem Item stehen.
- Die Pflanzenkarte: Sorte, Stufe, Wachstum, Wasser, Qualität, Dünger, Restzeit und die Schaltflächen zum Gießen, Düngen, Ernten und Ausgraben. Öffnet sich mit einem Tasten-Hinweis oder ox_target / qb-target.
- Wer ernten darf: der Besitzer, der Job oder die Gang des Besitzers, oder jeder. Polizei-Jobs vernichten Pflanzen, mit einem Hook für Beweise und einem für einen Dispatch-Alarm.
- Pflanzen gibt es nur in den Spielen in ihrer Nähe, als lokale Objekte. Der Server führt die Liste und nennt jedem Spiel die Pflanzen in seiner Umgebung, mehr nicht.
- Nach der Ernte: Verpackungsrezepte an Orten, die du festlegst, oder mit einem Tisch-Item, und eine kleine Liste von Abnehmern mit einer Preisspanne pro Item. Beides lässt sich abschalten, mit Hooks für dein eigenes Verkaufs-Script.
- Der Server entscheidet jede Menge, jeden Preis und jede Zeit und prüft jede Anfrage: die Entfernung, die Items, die Rechte und dass an einer Pflanze immer nur einer arbeitet.
- Ein Team-Befehl listet die Pflanzen um dich herum und entfernt sie. Hooks, Exports, englische und deutsche Texte sind dabei.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql).
- Ein Inventar, das di_core unterstützt: ox_inventory, qs-inventory, qb-inventory (QBCore) oder das ESX-Standardinventar.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_drugplants`.
2. Lege die Items in deinem Inventar an, wie in [Items](./items.md) aufgelistet.
3. Starte sie in deiner `server.cfg` nach `oxmysql`, `ox_lib`, `di_core` und deinem Framework:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_drugplants
```

4. Starte deinen Server neu. Die Tabelle `di_drugplants` wird beim ersten Start angelegt, und die Konsole zeigt, wie viele Pflanzen geladen wurden:

```bash
[di_drugplants] 0 plants loaded
```

Etwa 15 Sekunden nach dem Start nennt die Konsole jedes Item des Scripts, das dein Inventar noch nicht kennt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Pflanzenkarte (`html/`, ihr Quellcode in `web/`) ist nie per Escrow geschützt.

## Schnellstart

1. Gib dir einen Samen, Wasser und das Erntewerkzeug: `seed_meadow_green`, `plant_water` und `garden_shears`.
2. Stell dich auf eine Wiese und benutze den Samen aus deinem Inventar. Eine durchsichtige Pflanze folgt deinem Blick. Wo sie grün ist, drückst du `E`.
3. Drücke `E` an der Pflanze (oder nutze dein Target an ihr). Die Karte öffnet sich: Die Pflanze ist trocken und wächst noch nicht. Drücke **Gießen**.
4. Mit den Standardwerten ist eine Wiesengrün-Pflanze nach 60 Minuten Wachstum reif. Einmal Gießen reicht für 50 davon, sie braucht also zweimal Wasser.
5. Wenn auf der Karte **Erntereif** steht, drückst du **Ernten**. Du bekommst 3 bis 5 Blüten, weniger, wenn die Pflanze lange trocken stand.
6. Verpacke 5 Blüten und 1 Plastiktüte am Verpackungsort zu einer Tüte, oder verkaufe an einen der Abnehmer.

Zum Testen setzt du `growTime` einer Sorte in der `config.lua` auf `2`.

## Seiten

- [Items](./items.md): die Items, die das Script nutzt, fertig für ox_inventory, qs-inventory, QBCore und ESX.
- [Konfiguration](./configuration.md): Sorten und eigene Pflanzenmodelle, Pflanzregeln, Wachstum, die Pflanze, Polizei, Verpacken und Abnehmer.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und die Pflanzenkarte.
