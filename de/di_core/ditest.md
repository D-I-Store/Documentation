---
order: 6
---

# Eingebaute Tests

Jedes D.I-Store Script bringt seine eigenen Prüfungen mit. `/ditest` führt sie auf dem Server und in deinem Spiel aus, ein Script nach dem anderen, und gibt ein Ergebnis aus. Nutze es nach dem Installieren oder Aktualisieren von Scripts, nach einem Wechsel von Framework oder Inventar und bevor du ein Problem meldest.

## Tests starten

Verbinde dich mit dem Server und gib im Chat ein:

| Befehl | Was läuft |
|--------|-----------|
| `/ditest` | Die Prüfungen jedes laufenden Scripts, das welche mitbringt. Sie lesen nur, nichts ändert sich. |
| `/ditest di_banking` | Die Prüfungen eines Scripts. |
| `/ditest full` | Auch die Prüfungen, die etwas ändern und es wieder zurücksetzen. Siehe [Volle Läufe](#volle-läufe). |
| `/ditest verbose` | Gibt auch jede bestandene Prüfung aus, nicht nur Fehler und übersprungene. |

Du kannst die Wörter kombinieren: `/ditest di_garage full verbose`.

In der Server-Konsole gibst du es ohne Schrägstrich ein und hängst die Spieler-ID für die Prüfungen im Spiel an: `ditest all 1`. Ohne Spieler-ID laufen nur die Prüfungen auf dem Server.

Der Befehl braucht das Ace `command.ditest`:

```bash
add_ace group.admin command.ditest allow
```

## So läuft ein Test

- Die Scripts laufen nacheinander. Für jedes Script laufen zuerst seine Prüfungen auf dem Server, dann die in deinem Spiel. Eine Prüfung, die deinen Charakter bewegt oder dein Geld zählt, läuft nie gleichzeitig mit einer anderen.
- Ein Script hat pro Seite bis zu 90 Sekunden. Eine Seite, die nicht rechtzeitig antwortet, zeigt `FAIL server: no answer within 90 s` (oder `client`).
- Jedes Script bekommt außerdem diese Prüfungen:
  - seine Abhängigkeiten laufen;
  - das fxmanifest nennt eine Version;
  - `locales/de.lua` hat jeden englischen Text, keinen zusätzlichen und behält die `%s` und `%d` des Englischen;
  - kein Text nutzt den langen Gedankenstrich;
  - die Bildschirmdatei (`ui_page`) existiert, wenn das Script einen Bildschirm hat.

## Volle Läufe

> [!CAUTION]
> Starte `full` nur auf einem Testserver, nie auf einem Live-Server mit Spielern. Ein voller Lauf ändert kurz Dinge und setzt sie wieder zurück:
>
> - Geld und Items deines Charakters;
> - Zeilen in den eigenen Datenbanktabellen des Scripts;
> - Fahrzeuge, Props und Türen, die es erzeugt;
> - die Position deines Charakters: Manche Prüfungen bringen dich an ein Keypad, eine Garage oder einen Shop.
>
> Bricht ein Lauf ab (das Spiel stürzt ab oder du trennst die Verbindung), kann etwas geändert bleiben.

Prüfungen in deinem Spiel können Helfer auf dem Server aufrufen, zum Beispiel um ein Test-Item zu geben und wieder zu nehmen. Diese Helfer antworten nur während eines vollen Laufs, nur für den Spieler dieses Laufs und nur mit dem Geheimnis dieses Laufs. Außerhalb eines Laufs erreicht sie niemand.

## Das Ergebnis lesen

Das Ergebnis steht in der **Server-Konsole**:

```bash
[ditest] run 12 | di_storage | player 1 (YourName) | full
  di_storage             250 passed    0 failed    1 skipped
    SKIP client built-in: screen file | no ui_page
[ditest] 250 passed, 0 failed, 1 skipped
```

- Eine Zeile pro Script mit seinen Zahlen. Darunter jedes `FAIL` und `SKIP` mit der Seite (`server` oder `client`), dem Test, der Prüfung und dem Detail nach `|`.
- `SKIP` heißt, die Prüfung lief nicht, und das Detail sagt warum: Die Funktion gibt es auf deinem Server nicht, das Script kommt dafür ohne Inhalt, oder die Prüfung läuft nur mit `full`.
- `without checks:` listet laufende D.I-Store Scripts, die keine Prüfungen mitbringen.
- Die letzte Zeile zählt alle Prüfungen. Sie ist grün, wenn nichts fehlgeschlagen ist.

Im Spiel bekommst du eine Benachrichtigung mit den Zahlen, und die F8-Konsole zeigt die Fehler (bis zu 60). Der ganze Bericht mit jeder Prüfung wird in `resources/di_core/ditest-report.json` gespeichert.

## Prüfungen für dein eigenes Script schreiben

Das Kit ist `di_core/selftest.lua`. Lade es in deiner `fxmanifest.lua` direkt nach `@di_core/import.lua`:

```lua
shared_scripts { '@ox_lib/init.lua', '@di_core/import.lua', '@di_core/selftest.lua', 'config.lua' }
server_scripts { 'server/main.lua', 'selftest/server.lua' }
client_scripts { 'client/main.lua', 'selftest/client.lua' }
```

Dann legst du Tests in `selftest/server.lua` oder `selftest/client.lua` an:

```lua
Selftest.Add('prices', function(t)
    t.eq(Shop.Price(2, 10), 20, 'two items at 10')
end)

-- full: nur in einem vollen Lauf; player: braucht einen Spieler
Selftest.Add('buy an item', function(t)
    local ok, count = t.server('give', 'water', 1)
    t.ok(ok and count == 1, 'the server gave the item')
end, { full = true, player = true })
```

Auf dem Server benennst du die Helfer, die deine Client-Tests aufrufen dürfen:

```lua
Selftest.Helper('give', function(src, item, amount)
    DI.AddItem(src, item, amount)
    return DI.GetItemCount(src, item)
end)
```

| Funktion | Besteht, wenn |
|----------|---------------|
| `t.ok(cond, label, detail)` | `cond` wahr ist. |
| `t.eq(actual, expected, label)` | Beide gleich sind. Tabellen werden nach Inhalt verglichen. |
| `t.near(actual, expected, tolerance, label)` | Die Zahl innerhalb der Toleranz liegt. |
| `t.type(value, kind, label)` | `type(value)` gleich `kind` ist, zum Beispiel `'vector3'`. |
| `t.coords(value, label, withHeading)` | Der Wert ein `vector3` (oder `vector4`) auf der Karte ist. |
| `t.wait(fn, ms, label)` | `fn()` innerhalb von `ms` wahr wird. |
| `t.pass(label)`, `t.fail(label, detail)`, `t.skip(label, reason)` | Immer bestanden, fehlgeschlagen oder übersprungen. |
| `t.table(name, columns)` | Server: Die Datenbanktabelle hat diese Spalten. |
| `t.item(name)` | Server: Das Inventar kennt das Item. |
| `t.model(model)`, `t.screen()` | Client: Das Spiel kann das Modell laden; die Bildschirmdatei existiert. |
| `t.server(name, ...)` | Client: ruft einen Helfer auf. Gibt `ok` und die Werte des Helfers zurück. |

`t.full` ist in einem vollen Lauf wahr, und auf dem Server ist `t.player` der Spieler des Laufs (oder `nil`). Ein Test läuft in einem Thread und darf warten. Setze alles zurück, was er ändert, auch wenn er fehlschlägt: Pack die Schritte in `pcall` und räume danach auf.

Ein Script, das ohne `di_core` läuft, lädt das Kit nur, wenn `di_core` installiert ist:

```lua
if GetResourceState('di_core') == 'missing' then return end
local kit = LoadResourceFile('di_core', 'selftest.lua')
local loadKit = kit and load(kit, '@di_core/selftest.lua')
if not loadKit then return end
loadKit()
```

Der ältere `/dicore_selftest` prüft weiterhin die Funktionen von `di_core` selbst. Siehe [Selbsttest](./selftest.md).
