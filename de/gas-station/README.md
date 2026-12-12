---
order: 13
icon: i-lucide-fuel
---

# Gas Station

Gas Station (`di_fuel`) gibt deinen Zapfsäulen einen Bildschirm: Kraftstoff wählen, Menge einstellen, bar oder mit Bankkarte bezahlen. Füllstand und Verbrauch bleiben bei deinem Tank-System. Ein Server ohne eines bekommt den eigenen Verbrauch von Gas Station.

## Funktionen

- Der Tankstellen-Bildschirm: vier Kraftstoffe mit ihren Preisen, Schnelltasten (25, 50, 100 %), ein Schieberegler, die laufende Zapfsäule mit Litern und Preis, Stoppen, Bezahlen.
- Findet dein Tank-System von selbst: ox_fuel, qb-fuel, LegacyFuel, cdn-fuel, ps-fuel, lj-fuel oder qs-fuelstations. Ohne eines nutzt es den Füllstand des Spiels und einen eigenen Verbrauch: pro Minute, nach Drehzahl, mit einem Faktor pro Fahrzeugklasse oder Modell.
- Läuft an jeder Zapfsäule der 27 Tankstellen der Karte und an Tankstellen, die du selbst hinzufügst (ein MLO, ein Flugplatz, ein Hafen). Die Blips deines Tank-Systems bleiben.
- Benzin, Diesel, Strom und Kerosin: Flugzeuge und Helikopter tanken Kerosin, Lkw Diesel, Elektroautos Strom. Nur der Kraftstoff, den das Fahrzeug tankt, ist wählbar, die anderen sind ausgegraut, und der Server lehnt einen falschen ab.
- Der Server berechnet jeden Tankvorgang selbst und prüft Zapfsäule, Abstand des Fahrzeugs, Motor und Fahrersitz, bevor er das Geld nimmt. Kraftstoff, der nicht in den Tank ging, wird erstattet, und jede Erstattung wird protokolliert.
- Preise, Zahlungsarten, Tempo der Zapfsäule, Tankgrößen und der Kraftstoff jedes Fahrzeugs stehen in der `config.lua`.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D.I-Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- Optional: dein Tank-System (siehe [Dein Tank-System](./fuel-systems.md)).

## Installation

1. Schalte die Zapfsäulen-Interaktion deines Tank-Systems ab, wie in [Dein Tank-System](./fuel-systems.md) beschrieben. Das Tank-System selbst läuft weiter.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_fuel`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `di_core` und deinem Tank-System:

```bash
ensure ox_lib
ensure di_core
ensure ox_fuel        # oder dein Tank-System
ensure di_fuel
```

4. Starte deinen Server neu. Die Konsole zeigt, in welches Tank-System getankt wird:

```bash
[di_fuel] fills go into: ox_fuel
```

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Zapfsäulen-Bildschirm (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Schnellstart

1. Parke neben einer Zapfsäule, stell den Motor ab und steig aus.
2. Geh zur Zapfsäule und drücke `E`.
3. Der Kraftstoff, den dein Fahrzeug tankt, ist schon gewählt (die anderen Kacheln sind abgedunkelt). Drücke **100%** und **Betanken**.
4. Wenn die Zapfsäule stoppt, wähle **Bankkarte** oder **Bargeld** in der Liste neben der Schaltfläche und drücke **Bezahlen**. Der Tank ist voll, der Bildschirm schließt sich.

`Esc` schließt den Bildschirm jederzeit. Eine abgelehnte Füllung (zu weit weg, nicht genug Geld) erscheint als Benachrichtigung.

## Seiten

- [Dein Tank-System](./fuel-systems.md): was du in ox_fuel, qb-fuel, LegacyFuel und den anderen abschaltest.
- [Konfiguration](./configuration.md): Preise, Bezahlung, Fahrzeuge, Tanks, Zapfsäulen, Regeln und Blips.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und der Zapfsäulen-Bildschirm.
