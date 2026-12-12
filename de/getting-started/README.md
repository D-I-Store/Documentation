---
order: 1
icon: i-lucide-rocket
---

# Erste Schritte

Vom leeren Ressourcen-Ordner zum laufenden D-I Store Script. Jedes Script braucht `di_core`, die kostenlose Bridge zu deinem Framework, Inventar und Target.

## Voraussetzungen

| Was | Erforderlich | Unterstützt |
|-----|--------------|-------------|
| FiveM-Server | ja | |
| [ox_lib](https://github.com/overextended/ox_lib) | ja | Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen. |
| Framework | nein | Qbox (`qbx_core`), QBCore (`qb-core`), ESX Legacy (`es_extended`) oder keins (Standalone) |
| Inventar | bei Qbox: ja | `ox_inventory`, `qs-inventory`, `qb-inventory` (QBCore), das ESX-Standardinventar |
| Target | nein | `ox_target`, `qb-target` |

- **Framework:** Ohne Qbox, QBCore oder ESX läuft `di_core` im Standalone-Modus, nur mit FiveM-Natives. Siehe [Standalone](../di_core/standalone.md).
- **Inventar:** Qbox hat kein eigenes Inventar und braucht deshalb `ox_inventory` oder `qs-inventory`. QBCore nutzt sein Standardinventar `qb-inventory`, außer `ox_inventory` oder `qs-inventory` läuft. ESX kann sein Standardinventar nutzen. Standalone läuft auch ohne Inventar.
- **Target:** Ohne Target nutzen Scripts ihren Modus ohne Target.
- **oxmysql:** keine Abhängigkeit. `di_core` ruft es nur bei ESX auf, um Offline-Spieler aus der Tabelle `users` zu lesen, und ESX braucht oxmysql ohnehin.

> [!NOTE]
> Der Adapter für `qs-inventory` folgt der öffentlichen Dokumentation von qs-inventory und wurde noch nicht auf einem Live-Server getestet.

## di_core installieren

1. Lade `di_core` herunter und lege es in deinen Ordner `resources`.
2. Der Ordner muss genau `di_core` heißen. Scripts finden die Bridge über diesen Namen und brechen mit einem Fehler ab, wenn es keine Ressource namens `di_core` gibt.
3. Optional: Passe `di_core/config.lua` an. Die Standardwerte passen für die meisten Server. Siehe [Konfiguration](../di_core/configuration.md).

## Ein D-I Store Script installieren

1. Lege den Script-Ordner (zum Beispiel `di_airdrop`) in deinen Ordner `resources`.
2. Konfiguriere das Script, wie es auf seiner Dokumentationsseite steht.
3. Trage es in der `server.cfg` nach `di_core` ein, wie unten gezeigt.

## Startreihenfolge in server.cfg

`di_core` erkennt beim Start, welche Ressourcen laufen. Starte es nach allem, womit es arbeitet, und vor jedem D-I Store Script:

1. Das Framework und seine Abhängigkeiten (zum Beispiel `oxmysql`)
2. `ox_lib`
3. Das Inventar und das Target
4. `di_core`
5. Deine D-I Store Scripts

Beispiel für Qbox:

```bash
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

Beispiel für QBCore:

```bash
ensure oxmysql
ensure ox_lib
ensure qb-core
ensure qb-inventory
ensure qb-target

ensure di_core
ensure di_airdrop
```

Das QBCore-Serverrezept startet seine Ressourcen mit `ensure [qb]` und `ensure [standalone]`. Trage `ensure ox_lib` davor ein und starte `di_core` und deine D-I Store Scripts danach.

Beispiel für ESX:

```bash
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

Beispiel für Standalone (ohne Framework):

```bash
ensure ox_lib
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

> [!IMPORTANT]
> Behalte die Startreihenfolge bei, die dein Framework für seine eigenen Abhängigkeiten verlangt. `di_core` fügt nur eine Regel hinzu: erst Framework, `ox_lib`, Inventar und Target, dann `di_core`, dann die D-I Store Scripts. Die einzige Ausnahme ist `di_inventory`: Es braucht `di_core` und startet deshalb direkt danach (siehe [Inventar](../inventory/README.md)).

## Erster Start

Starte den Server und beobachte die Konsole. Sobald `di_core` bereit ist, gibt es seine Version aus und was es erkannt hat:

```bash
[di_core] v0.4.0 ready | framework: qbox | inventory: ox_inventory
```

Auf QBCore mit seinem Standardinventar lautet die Zeile `framework: qbcore | inventory: framework`: `framework` ist der Adapter, der `qb-inventory` nutzt.

Die Versionsnummer entspricht der Version, die du heruntergeladen hast. Weitere Zeilen, die erscheinen können:

| Konsolenzeile | Bedeutung |
|---------------|-----------|
| `running standalone: no framework found (Qbox / QBCore / ESX). See custom/server.lua for money and jobs.` | Kein Framework läuft, `di_core` arbeitet im Standalone-Modus. |
| `no inventory resource found; scripts fall back to their non-inventory mode` | Standalone-Server ohne Inventar-Ressource. Item-Funktionen liefern nichts. |
| `no supported inventory found (supported: ...). Start it before di_core in server.cfg.` | Bei Qbox läuft keine Inventar-Ressource, und `di_inventory` ist nicht installiert. Prüfe, ob `ox_inventory` oder `qs-inventory` vor `di_core` startet. |
| `di_inventory is not started yet; it starts after di_core and becomes the inventory adapter then.` | `di_inventory` ist installiert und startet nach `di_core`, so wie es sein muss. Du musst nichts tun. Bis es startet, zeigt die Bereit-Zeile `inventory: none`. |
| `di_inventory started: the inventory adapter switches from none to di_inventory.` | `di_inventory` ist gestartet, und `di_core` nutzt es ab jetzt. Siehst du die Zeile davor, aber diese nicht, prüfe, ob `ensure di_inventory` in deiner `server.cfg` steht. |
| `unknown framework "..." in config.lua` | In `Config.Framework` steht ein Name, den `di_core` nicht kennt. Bei Qbox, QBCore und ESX gibt ein unbekanntes `Config.Inventory` dieselbe Zeile mit `inventory` aus. |

Ohne Target-Ressource zeigt die Client-Konsole (F8) `no target resource found; scripts fall back to their non-target mode`. Das ist normal, wenn du kein Target nutzt.

## Selbsttest ausführen

Betritt den Server mit einem Admin-Account und führe aus:

```bash
/dicore_selftest
```

Der Test prüft jede Funktion von `di_core` gegen dein Framework, Inventar und Target. Er gibt pro Prüfung `PASS` oder `FAIL` in der Serverkonsole aus und zeigt im Spiel eine Benachrichtigung mit der Zahl der bestandenen Prüfungen. Unter [Selbsttest](../di_core/selftest.md) steht, was er prüft und was er an deinem Charakter ändert.

## Nächste Schritte

- [di_core](../di_core/README.md): was die Bridge macht, ihre Konfiguration, UI-Provider und API.
- [Airdrops](../airdrops/README.md): richte dein erstes D-I Store Script ein.
- [Compass & Ping](../compass/README.md): ein Kompass-HUD und Pings für deine Spieler.
- [Banking](../banking/README.md): die FLEECA-Bank anstelle der Bank deines Frameworks.
- [Gas Station](../gas-station/README.md): ein Zapfsäulen-Bildschirm für dein Tank-System.
- [Item Shop](../item-shop/README.md): ein Shop-Fenster für die Shops, die du schon hast.
- [ID Card](../id-card/README.md): ein Ausweis, den deine Spieler einander zeigen.
- [Lifeinvader](../lifeinvader/README.md): bezahlte Anzeigen, die jeder Spieler sieht.
- [Garage](../garage/README.md): ein Garagen-Bildschirm für die Garagen, die du schon hast.
- [Character Creator](../char-creator/README.md): der Bildschirm, auf dem deine Spieler ihren Charakter bauen.
- [Farming](../farming/README.md): Farming-Routen mit Sammeln, Verarbeiten und Verkaufen.
- [Drug Plants](../drug-plants/README.md): Pflanzen, die deine Spieler überall auf der Karte anbauen, mit Verpacken und Abnehmern.
- [Meth Cooking](../meth-cooking/README.md): ein Labor im Camper und ein Kochvorgang, den deine Spieler steuern, mit Verpacken und Abnehmern.
- [Radial Menu](../radial-menu/README.md): die Aktionen deines Servers auf einer Taste.
- [Phone](../phone/README.md): ein Handy mit Anrufen, Nachrichten, Bank, Notruf, Funk, Kamera und sozialen Apps.
- [Polizei-Tablet](../police-tablet/README.md): ein Tablet für Polizei, FIB, Army, Rettungsdienst, Mechaniker und DMV.
- [Crafting](../crafting/README.md): Werkbänke mit Rezepten, Mengen und Timern.
- [Prop Placer](../prop-placer/README.md): Props live platzieren und als ymap exportieren.
- [Vehicle Shop](../vehicle-shop/README.md): Fahrzeughändler mit Live-Vorschau für die Fahrzeuge, die du schon hast.
