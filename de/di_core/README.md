---
order: 2
icon: i-lucide-cpu
---

# di_core

`di_core` ist die kostenlose Bridge, die jedes D-I Store Script braucht. Es erkennt dein Framework, Inventar und Target und gibt Scripts eine API für alle, damit dasselbe Script ohne Änderungen auf deinem Server läuft. Es ist auch die Drehscheibe zwischen Scripts und Inventaren: Es legt die Items an, die ein Script braucht, nutzt Werkzeuge ab, kommt an Kofferräume und findet Item-Bilder.

## Was di_core erkennt

Beim Start wählt `di_core` aus den laufenden Ressourcen ein System pro Kategorie. Du kannst die Wahl in der [config.lua](./configuration.md#systeme) festlegen.

| Kategorie | Unterstützt | Ressource |
|-----------|-------------|-----------|
| Framework | Qbox | `qbx_core` |
| | QBCore | `qb-core` |
| | ESX Legacy | `es_extended` |
| | Standalone (ohne Framework) | keine (wird genutzt, wenn kein Qbox, QBCore oder ESX läuft) |
| Inventar | di_inventory | `di_inventory` |
| | ox_inventory | `ox_inventory` |
| | qs-inventory | `qs-inventory` |
| | Framework-Inventar (ESX-Standardinventar, qb-inventory auf QBCore) | `es_extended`, `qb-inventory` |
| Target (optional) | ox_target | `ox_target` |
| | qb-target | `qb-target` |

Das Framework wird in dieser Reihenfolge gesucht: `qbx_core`, `qb-core`, `es_extended`, dann Standalone. Qbox meldet sich auch unter dem Namen `qb-core`, deshalb wird ein Qbox-Server immer als Qbox erkannt.

Laufen mehrere Inventare, hat `di_inventory` Vorrang (auch während es noch startet), dann `ox_inventory` vor `qs-inventory`, und alle haben Vorrang vor dem Framework-Inventar (dem ESX-Standardinventar oder qb-inventory auf QBCore). `ox_target` hat Vorrang vor `qb-target`.

`di_core` ist mit qbx_core 1.24.1, qb-core 1.3.0, es_extended 1.16.4, ox_inventory 2.48.1, qb-inventory 2.2.3, ox_target 1.18.1 und qb-target 5.5.0 geprüft. Es nutzt nur Funktionen, die die Dokumentation der Frameworks nicht als veraltet markiert. qs-inventory wird unterstützt, ist aber noch nicht getestet. di_inventory wird ab seiner ersten Version unterstützt.

## Was du bekommst

- **Eine Einrichtung für alle Scripts.** Du stellst Framework, Konten, Admin-Prüfung und UI einmal in `di_core` ein. Jedes D-I Store Script folgt.
- **Deine eigene UI.** Benachrichtigungen, Fortschrittsbalken und Hinweise laufen über eine Stelle: ox_lib, ESX, Qbox, QBCore, ein Client-Event oder deine eigenen Funktionen. Siehe [UI-Provider](./ui-providers.md).
- **Ein Item-Hub.** Scripts legen ihre Items an, nutzen Werkzeuge ab, arbeiten mit Kofferräumen und zeigen Item-Bilder über `di_core`, mit jedem Inventar. Siehe [API: Item-Hub](./api.md#item-hub).
- **Konten-Zuordnung.** Scripts nutzen die Namen `cash`, `bank` und `black`. `di_core` übersetzt sie für dein Framework, auch wenn das Geld ein Inventar-Item ist.
- **Standalone.** Ohne Framework arbeitet `di_core` mit FiveM-Natives, und du kannst deine eigenen Geld- und Job-Systeme anbinden. Siehe [Standalone](./standalone.md).
- **Eine Spracheinstellung.** `Config.Locale` legt die Sprache jedes D-I Store Scripts fest, dessen eigene Sprache auf `'auto'` steht.
- **Ein Selbsttest.** `/dicore_selftest` prüft jede Funktion auf deinem Server. Siehe [Selbsttest](./selftest.md).

## Änderungen in 0.5.0

- Der ox_inventory-Adapter zählt einen Item-Namen in anderer Schreibweise jetzt als `0` (vorher: die eigene Antwort von ox_inventory, eine Tabelle), und `GetInventory` listet die Slots nach Slot-Nummer sortiert.

## Bearbeitbare Dateien

Ressourcen von D-I Store können mit dem Cfx Asset Escrow geschützt sein. Diese Dateien von `di_core` bleiben immer bearbeitbar:

- `config.lua`
- `import.lua`
- `custom/client.lua` und `custom/server.lua`
- jede Datei unter `bridge/`

## Seiten

- [Konfiguration](./configuration.md): jede Option in der `config.lua`.
- [UI-Provider](./ui-providers.md): Benachrichtigungen, Fortschrittsbalken und Hinweise, und wie du deine eigenen einbindest.
- [Standalone](./standalone.md): Betrieb ohne Framework und wie du dein eigenes Geld und deine Jobs anbindest.
- [API](./api.md): die Funktionen und Events, die Scripts nutzen.
- [Selbsttest](./selftest.md): deine Installation im Spiel prüfen.

Neu bei D-I Store? Fang mit [Erste Schritte](../getting-started/README.md) an.
