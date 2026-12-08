---
order: 1
---

# Deine Bank ersetzen

Banking ersetzt die Bank, die dein Framework mitbringt. Beide nutzen dieselben Geldautomaten, schalte deshalb die Spielerseite der alten Bank ab. Sonst bekommen Spieler an jedem Automaten zwei Hinweise.

## Qbox: Renewed-Banking

> [!IMPORTANT]
> Stoppe Renewed-Banking nicht. Qbox führt darin das Geld von Jobs und Gangs (Society-Konten): `qbx_core` zahlt daraus Gehälter, und `qbx_police`, `qbx_ambulancejob` und `qbx_vehicleshop` buchen Bußgelder, Rechnungen und Verkäufe darauf.

Lass es laufen und schalte nur seine Geldautomaten und Bankangestellten ab. Füge am Ende von `Renewed-Banking/config.lua` hinzu:

```lua
-- di_banking ist jetzt die Bank für Spieler. Renewed-Banking läuft für die
-- Society-Konten weiter.
Config.atms = {}
Config.peds = {}
```

Starte Renewed-Banking und Banking neu. Renewed-Banking behält die Society-Konten und seine Exports. Spieler sehen nur Banking.

> [!NOTE]
> Chefs, die ihr Society-Konto über das eigene Fenster von Renewed-Banking verwalten, verlieren dieses Fenster zusammen mit den Bankangestellten. Verwalte das Society-Geld stattdessen über dein Boss-Menü (`qbx_management`).

## QBCore: qb-banking

> [!IMPORTANT]
> Stoppe qb-banking nicht. QBCore führt darin das Geld von Jobs und Gangs: `qb-core` zahlt daraus Gehälter (mit `PayCheckSociety`), und `qb-policejob`, `qb-ambulancejob`, `qb-vehicleshop` und `qb-houses` buchen über seine Exports Bußgelder, Rechnungen und Verkäufe darauf.

Lass es laufen und schalte nur seine Banken und Geldautomaten ab. Setze in `qb-banking/config.lua`:

```lua
locations = {},
atmModels = {},
```

Mit leerem `locations` zeigt qb-banking keine Bank-Blips und keine Bankpunkte. Mit leerem `atmModels` öffnet kein Geldautomat sein Fenster, auch nicht mit einer Bankkarte. Starte qb-banking und Banking neu. qb-banking behält die Job- und Gang-Konten und seine Exports. Spieler sehen nur Banking.

> [!NOTE]
> Chefs verwalten die Job- und Gang-Konten im eigenen Fenster von qb-banking. Dieses Fenster fällt mit seinen Banken und Geldautomaten weg, ebenso die gemeinsamen Konten, die Spieler dort eröffnet haben. Das Boss-Menü von QBCore (`qb-management`) hat keine Geldseite. Brauchen deine Chefs das Society-Geld, gib ihnen einen anderen Weg dorthin, zum Beispiel über die Exports von qb-banking in einem eigenen Script.

## ESX: esx_banking

Nichts anderes hängt von `esx_banking` ab, es kann also weg. Stoppe es in deiner `server.cfg` oder entferne seinen Ordner aus `resources`:

```bash
# ensure esx_banking
```

Liegt `esx_banking` in einem Ordner, der als Ganzes gestartet wird (zum Beispiel `[esx_addons]`), verschiebe es aus diesem Ordner heraus.

Das Geld der Jobs (`esx_society`) ist nicht betroffen.

## Andere Bank-Scripts

Jede andere Bank (okokBanking, eine gekaufte) schaltest du genauso ab: Stoppe sie, oder entferne ihre Interaktionen an Geldautomaten und Schaltern, falls andere Ressourcen ihre Exports brauchen.

## Was übernommen wird

- **Kontostände:** ja. Banking führt keine eigenen Kontostände: Es liest und bewegt die Konten `cash` und `bank` des Frameworks. Jeder Spieler behält also sein Geld.
- **Orte:** ja. Die Banken behalten ihre Schalter, Bankangestellten und Blips, übernommen von esx_banking auf ESX, von qb-banking auf QBCore (das keine Bankangestellten hat, Banking stellt deshalb an jeden Schalter einen) und von Renewed-Banking auf Qbox ([Schalter](./configuration.md#schalter)). Jeder Geldautomat der Karte funktioniert wie bisher.
- **Verlauf:** nein. Banking beginnt einen eigenen Verlauf. Alte Transaktionen bleiben in den Tabellen der alten Bank.
- **Kontonummern:** nein. Jeder Charakter bekommt bei der ersten Nutzung eine neue 7-stellige Bank-ID.

## Geld aus anderen Scripts

Gehälter, Shops und Bußgelder funktionieren weiter: Sie ändern das Bankkonto des Frameworks, das Banking anzeigt. In Bankings Verlauf erscheinen sie nur, wenn das Script mit dem Export `AddHistory` eine Zeile hinzufügt (siehe [Anpassung](./customization.md#server-exports)).
