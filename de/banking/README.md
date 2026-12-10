---
order: 12
icon: i-lucide-landmark
---

# Banking

Banking (`di_banking`) ist die FLEECA-Bank für deinen Server: einzahlen, auszahlen, Geld an eine Bank-ID überweisen und den Transaktionsverlauf ansehen, in einem Fenster an jedem Geldautomaten und Bankschalter. Es ersetzt die Bank, die dein Framework mitbringt.

## Funktionen

- Das FLEECA-Bank-Fenster: Karte mit dem Guthaben, Karte mit der Bank-ID, Kontomanagement, Geld versenden und der Transaktionsverlauf.
- Bargeld einzahlen und auszahlen, mit Schnellbeträgen von $1,000 bis $100,000 und einem Button „Gesamt“.
- Überweisungen an eine 7-stellige Bank-ID. Jeder Charakter bekommt bei der ersten Nutzung eine.
- Der Verlauf zeigt Einzahlungen, Auszahlungen und Überweisungen, die neuesten zuerst, in der Sprache aus `Config.Locale`.
- Jeder Geldautomat der Karte und die Schalter der acht Banken mit Bankangestelltem und Blip, dort, wo deine Spieler sie kennen. Banking übernimmt die Orte von der Bank, die dein Framework mitbringt (esx_banking auf ESX, qb-banking auf QBCore, Renewed-Banking auf Qbox).
- Das Fenster öffnet sofort auf Tastendruck. Auf Wunsch kommt vorher eine kurze, abbrechbare Animation: Der Charakter benutzt den Geldautomaten oder spricht am Schalter mit dem Bankangestellten.
- Interaktion per Taste oder Target (ox_target oder qb-target).
- Der Server prüft jede Anfrage: Der Spieler muss am Geldautomaten oder Schalter stehen, leben und das Geld haben. Eine Überweisung, die nicht gutgeschrieben werden kann, wird zurückgebucht.
- Den Namen der Bank, die Akzentfarbe, die Währung und die Schnellbeträge legst du in `config.lua` fest.
- Englisch und Deutsch sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- [oxmysql](https://github.com/overextended/oxmysql). Banking speichert Bank-IDs und den Verlauf in zwei eigenen Tabellen, die beim ersten Start angelegt werden.

Das Geld bleibt dort, wo dein Framework es führt: Banking bewegt die Konten `cash` und `bank` über di_core.

> [!IMPORTANT]
> Standalone hat kein eigenes Geld. Binde dein Geldsystem in `di_core/custom/server.lua` mit `DI.Standalone.getMoney`, `addMoney` und `removeMoney` an, siehe [di_core: Standalone](../di_core/standalone.md#eigene-systeme-anbinden). Ohne sie ist jeder Kontostand `0`, und jede Einzahlung, Auszahlung und Überweisung wird abgelehnt.

## Installation

1. Schalte die Spielerseite deiner bisherigen Bank ab, siehe [Deine Bank ersetzen](./replacing.md). Auf Qbox läuft Renewed-Banking weiter. Auf QBCore läuft qb-banking weiter.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_banking`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql` und `di_core`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_banking
```

4. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, auch wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Das Bank-Fenster (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Schnellstart

Die Namen im Fenster sind hier die der deutschen Sprache (`Config.Locale = 'de'`).

1. Geh zu einem beliebigen Geldautomaten und drück `E`. Der Charakter benutzt den Automaten kurz, dann öffnet die Bank.
2. Wähle unter **Kontomanagement** den Reiter **Auszahlen**, klick auf `$1,000` und drück **Auszahlen**. Der Kontostand sinkt, dein Bargeld steigt.
3. Deine Bank-ID steht auf der weißen Karte. Gib sie einem anderen Spieler: Unter **Geld versenden** trägt er sie und einen Betrag ein.
4. Der **Transaktionsverlauf** listet alles auf, was du getan hast.
5. `Escape` oder das Kreuz schließt die Bank.

## Seiten

- [Deine Bank ersetzen](./replacing.md): was du auf Qbox, QBCore und ESX abschaltest.
- [Konfiguration](./configuration.md): Fenster, Funktionen, Limits, Geldautomaten, Schalter und Sicherheit.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und das Bank-Fenster.
