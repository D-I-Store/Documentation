---
order: 19
icon: i-lucide-pickaxe
---

# Farming

Farming (`di_farming`) bringt Farming-Routen auf deinen Server: Spieler sammeln mit einem Werkzeug an einer Sammelstelle, lassen die Waren bei einem Arbeiter verarbeiten und verkaufen sie an einen Ankäufer, dessen Preise sich ändern. Jede Route ist eine Liste in `routes.lua`, du fügst eigene also ohne Code hinzu.

## Funktionen

- Routen aus einer Liste: Sammelstellen, Arbeiter und Ankäufer mit ihren Items, Mengen, Zeiten, Orten und Preisen. Vier Routen sind fertig dabei: Holz, Stein, Erz und Obst, dazu ein Exporthändler.
- Sammeln: ein Werkzeug als Item, eine Arbeitsweise (hacken, abbauen, pflücken) mit ihrer Animation und dem Werkzeug in der Hand, und ein Fortschrittsbalken pro Runde. Jeder Punkt einer Sammelstelle hat seinen eigenen Bestand. Ein leerer Punkt verschwindet für alle und kommt nach einer zufälligen Zeit zurück.
- Verarbeiten: der Bildschirm eines Arbeiters mit seinen Rezepten, was eine Runde braucht und ergibt, für wie viele Runden deine Waren reichen, und einer Schaltfläche zum Starten. Mit ox_inventory können die Waren direkt aus dem Kofferraum eines Fahrzeugs in der Nähe kommen.
- Verkaufen: der Bildschirm eines Ankäufers mit dem Preis jeder Ware. Die Preise werden jede Stunde (oder im Abstand, den du einstellst) neu ausgelost und sind für jeden Spieler gleich. Bezahlt wird bar, aufs Konto, auf jedes Konto von di_core oder mit einem Item wie markiertem Geld. Ein Ankäufer kann ein Limit pro Stunde haben.
- Jede Sammelstelle, jeder Arbeiter und jeder Ankäufer kann auf Jobs oder Gangs beschränkt sein und einen Blip haben oder keinen.
- Ein Tasten-Hinweis oder ox_target / qb-target, so wie dein Server es nutzt.
- Der Server führt jede Runde als eigenen Timer und entscheidet jede Menge, jeden Preis und jede Zeit. Eine Runde zahlt nur aus, wenn ihre Zeit wirklich vergangen ist und der Spieler noch dort steht.
- Hooks für deine eigene Regel vor der Arbeit (ein Level, eine Lizenz), für das, was nach einer Runde passiert (Skill-Punkte, Verschleiß des Werkzeugs), und für deine eigene Art zu bezahlen. Exports und Events für andere Scripts.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

Nicht Teil dieser Version: gepflanzte Felder, die wachsen, Tiere und eigene Level oder Skills (über die Hooks bindest du dein Skill-Script an).

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- Ein Inventar, das di_core unterstützt, auch auf einem Standalone-Server: Ohne gibt es keine Items zum Sammeln. Verarbeiten aus dem Kofferraum braucht ox_inventory; mit jedem anderen Inventar kommen die Waren aus den Taschen.

## Installation

1. Füge die Items der Routen in dein Inventar ein. [Items](./items.md) hat fertige Einträge für ox_inventory, qs-inventory, QBCore und ESX. Du kannst auch die Item-Namen in `routes.lua` auf Items ändern, die du schon hast.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_farming`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `di_core` und deinem Inventar:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_farming
```

4. Starte deinen Server neu. Die Konsole zeigt, was gelesen wurde:

```bash
[di_farming] 5 routes: 4 spots (13 points), 4 workers, 2 buyers
```

Ein Fehler in `routes.lua` steht mit seiner Route und seinem Ort in der Konsole. Dieser Ort wird weggelassen, der Rest läuft weiter. Etwa 15 Sekunden nach dem Start nennt die Konsole außerdem jedes Item der Routen, das dein Inventar noch nicht kennt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `routes.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Bildschirme (`html/`, ihr Quellcode in `web/`) sind nie per Escrow geschützt.

> [!IMPORTANT]
> Die Orte der fertigen Routen sind ein Ausgangspunkt. Geh jede Route einmal auf deinem Server ab und verschiebe einen Punkt in `routes.lua`, wo ein Prop oder ein Ped auf deiner Karte nicht gut steht.

## Schnellstart

1. Gib dir eine Axt (`axe`) und geh zum Holzplatz im Paleto Forest (er hat einen Blip auf der Karte).
2. Geh zum Holz und drücke `E` (oder nutze dein Target daran). Du hackst Runde für Runde, bis du mit `X` aufhörst, deine Taschen voll sind oder das Holz aufgebraucht ist.
3. Bring das Holz zum Kohlenmeiler, drücke beim Arbeiter `E`, wähle die Runden und drücke **Verarbeitung starten**. Bleib bei ihm, bis er fertig ist.
4. Fahr zum Exporthändler am Hafen, drücke `E`, klick an, was du verkaufen willst, wähle **Bargeld** oder **Bankkonto** und drücke **Verkaufen**.

Die Namen der fertigen Routen und Orte stehen in `routes.lua` auf Englisch (`Lumber yard`, `Export trader`). Ändere dort die `label`-Felder, wenn dein Server deutsch ist.

## Seiten

- [Konfiguration](./configuration.md): Routen, Sammelstellen, Arbeiter, Ankäufer, Preise und jede Einstellung.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events und die Bildschirme.
- [Items](./items.md): jedes Item der fertigen Routen, mit Einträgen für dein Inventar.
