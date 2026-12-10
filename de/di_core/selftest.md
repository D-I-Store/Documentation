---
order: 5
---

# Selbsttest

Der Selbsttest prüft jede Funktion und jedes Event von `di_core` auf deinem laufenden Server. Führe ihn aus, nachdem du `di_core` installiert hast, nachdem du Framework, Inventar oder Target gewechselt hast, und bevor du ein Problem meldest.

## Test ausführen

Betritt den Server und gib im Chat ein:

```bash
/dicore_selftest
```

In der F8-Konsole gibst du den Befehl ohne Schrägstrich ein: `dicore_selftest`.

- Führe ihn im Spiel aus. Der Test braucht einen Spieler mit geladenem Charakter. In der Serverkonsole gibt er nur `Run /dicore_selftest in-game, it needs a player.` aus.
- Der Befehl braucht das Ace `command.dicore_selftest`. Admins haben es meist schon, weil die Standard-`server.cfg` von Qbox, QBCore und ESX `command` an `group.admin` vergibt. So erlaubst du es ausdrücklich:

```bash
add_ace group.admin command.dicore_selftest allow
```

Das Test-Item kommt aus `Config.SelfTest.item` (Standard `'water'`). Es muss in deinem Inventar existieren. Fehlt es, aber `water_bottle` existiert (der Name in den Standard-Items von QBCore), nutzt der Test `water_bottle`. Siehe [Konfiguration](./configuration.md#selbsttest).

> [!CAUTION]
> Der Test ändert deinen Charakter für einen Moment und setzt danach alles zurück: Er fügt `1` Bargeld und `1` auf der Bank hinzu und entfernt sie wieder, setzt das Bargeld auf `+5` und zurück, fügt `1` Schwarzgeld hinzu und entfernt es wieder, wenn Schwarzgeld ein Inventar-Item ist (auf QBCore ein Beutel Markiertes Geld mit dem Wert `1`), schaltet deinen Dienst um und zurück, schreibt und löscht den Metadaten-Schlüssel `di_core_selftest`, fügt ein Test-Item hinzu und entfernt es wieder, und erstellt und entfernt eine Target-Zone an deiner Position. Nutze einen Test-Charakter, nicht den Charakter eines Spielers.

## Was er prüft

| Bereich | Prüfungen |
|---------|-----------|
| Erkennung | Ein Framework und ein Inventar wurden erkannt. |
| Spieler | `GetPlayer`, `GetRawPlayer`, `GetIdentifier`, `GetName`, `GetCharInfo`, `GetPlayerByIdentifier`, `GetOfflinePlayer` (Online-Pfad), der Spieler steht in `GetPlayers`, `IsLoaded`. |
| Jobs | `GetJob`, `HasJob` in allen drei Filterformen, `HasJob` lehnt einen Job ab, den du nicht hast, `GetJobs` und `DoesJobExist` enthalten deinen Job und Rang, `GetPlayersByJob` findet dich. |
| Dienst | `SetDuty` schaltet deinen Dienst um und zurück, und `dutyChanged` wurde ausgelöst. Entfällt, wenn dein Job `unemployed` ist. |
| Gangs | Bei Qbox und QBCore: `GetGang`, `HasGang`, `GetGangs` ist nicht leer. Bei ESX und Standalone: `GetGang` liefert `nil` und `SetGang` lehnt ab. |
| Geld | `AddMoney` und `RemoveMoney` hin und zurück für `cash` und `bank`, `SetMoney` hin und zurück für `cash`, `RemoveMoney` lehnt eine Überziehung ab, `AddMoney` lehnt einen negativen Betrag ab, `AddMoney` und `RemoveMoney` hin und zurück für `black`, wenn es ein vorhandenes Inventar-Item ist, `GetAccounts`, und `moneyChanged` wurde ausgelöst. |
| Metadaten | `GetMetadata` liefert eine Tabelle, `SetMetadata`/`GetMetadata` hin und zurück, und `metadataChanged` wurde ausgelöst. |
| Items | `GetItemLabel`, `GetItems` enthält das Test-Item, `AddItem`/`RemoveItem` hin und zurück, `GetInventory` zeigt das Item, `HasItem`, `RemoveItem` lehnt eine fehlende Menge ab, `CanCarryItem`. `FindItemSlot` und `ToolUsable` finden das Test-Item, `RegisterItems` lässt das bekannte Test-Item unverändert (entfällt, wenn das Test-Item unbekannt ist, damit der Selbsttest nie ein Item anlegt), `GetItemImage` liefert einen Pfad (keinen beim ESX-Standardinventar), `Trunk` ohne Fahrzeug ist `nil`. Entfällt ohne Inventar. |
| Berechtigungen | `IsAdmin` und `HasPermission` liefern einen Boolean. |
| Client | Der Client sieht dasselbe Framework, Inventar, denselben Identifier, Job, Dienst, dasselbe Bargeld, dasselbe Schwarzgeld (wenn es ein Item ist) und dieselbe Item-Anzahl wie der Server. `GetCharInfo`, `GetMetadata`, `GetRawPlayerData` und `HasJob` funktionieren auf dem Client, und der Client hat `moneyChanged`-Events erhalten. |
| Target | Eine Box-Zone lässt sich hinzufügen und entfernen. Entfällt, wenn keine Target-Ressource läuft. |

Bei Standalone entfallen die Job-Prüfungen, wenn kein `getJob`-Hook einen Job liefert, und die Geld-Prüfungen, wenn deine Geld-Hooks nicht funktionieren. Siehe [Standalone](./standalone.md).

## Ergebnis lesen

Das Ergebnis steht in der **Serverkonsole**, eine Zeile pro Prüfung:

```bash
[di_core] selftest for player 1 (YourName)
  PASS framework detected | qbox
  PASS inventory detected | ox_inventory
  PASS GetPlayer | ABC12345 | John Doe
  PASS money cash +1/-1 | 500 -> 501 -> 500
  FAIL item water +1/-1 | 0 -> 0 -> 0
  ...
[di_core] 41/42 checks passed
```

- `PASS` (grün) heißt: Die Funktion arbeitet auf deinem Server. `FAIL` (rot) heißt: Sie arbeitet nicht.
- Der Text nach `|` ist das Detail: der erkannte Name, der gelesene Wert oder die Werte eines Hin-und-zurück-Tests (`vorher -> dazwischen -> nachher`).
- Die letzte Zeile zählt die bestandenen Prüfungen. Sie ist grün, wenn alle bestanden sind, sonst rot.
- Im Spiel bekommst du außerdem eine Benachrichtigung mit derselben Zahl und dem Titel `di_core selftest`.

Eine Prüfung mit dem Namen `... (skipped)` gilt immer als bestanden. Sie bedeutet, dass es die Funktion auf deinem Server nicht gibt, zum Beispiel `client target: none running (optional, skipped)`.

Bricht der Test selbst ab, siehst du `FAIL selftest crashed` mit dem Fehler als Detail.

## Häufige Fehler

| Fehler | Was du prüfst |
|--------|---------------|
| `framework detected` oder `inventory detected` | Startreihenfolge in der `server.cfg`: Framework und Inventar müssen vor `di_core` starten. Siehe [Erste Schritte](../getting-started/README.md#startreihenfolge-in-servercfg). |
| `GetItems contains test item`, `item ... +1/-1` | `Config.SelfTest.item` muss ein Item sein, das in deinem Inventar existiert, und dein Charakter muss noch eins tragen können. |
| `client answered` | Der Client hat dem Test nicht geantwortet. Suche in der F8-Konsole nach Fehlern. |
| `client target zone add/remove` | Die Target-Ressource hat einen Fehler ausgelöst. Das Detail zeigt ihn. |

> [!NOTE]
> Auf einem Standalone-Server melden einige Prüfungen derzeit `FAIL`, obwohl `di_core` so arbeitet, wie es unter [Standalone](./standalone.md) steht: `inventory detected`, wenn keine Inventar-Ressource läuft, und `metadataChanged event`, weil Standalone keine Änderungs-Events auslöst. Sind Geld- oder Job-Hooks angebunden, schlagen `moneyChanged event` und `dutyChanged event` aus demselben Grund fehl.
