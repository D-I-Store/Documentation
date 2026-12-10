---
order: 1
---

# Deine Shops

Item Shop ersetzt nur das Shop-Fenster. Die Shops bleiben in dem System, das du schon hast: ihre Orte, Verkäufer, Blips, Items und Preise.

## Woher sie kommen

`Config.Source = 'auto'` sucht in dieser Reihenfolge und nimmt die erste Quelle, die Shops hat:

| Quelle | Woher die Shops gelesen werden |
|--------|--------------------------------|
| `ox_inventory` | `ox_inventory/data/shops.lua` |
| `esx_shops` | die Konfiguration von esx_shops (`shared/config/shops.lua`, bei älteren Versionen `config.lua`) |
| `qb-shops` | die `config.lua` von qb-shops (QBCore) |
| `config` | `shops.lua` von di_shops, im Format von ox_inventory |

Die Serverkonsole nennt die Quelle beim Start. Um eine zu erzwingen, trag sie ein, zum Beispiel `Config.Source = 'config'`. Item Shop liest diese Dateien nur und ändert sie nie.

## ox_inventory

ox_inventory würde an seinen Theken weiter sein eigenes Shop-Fenster öffnen. Es muss seine Shops deshalb Item Shop überlassen. Füge diese Zeile ganz oben in `ox_inventory/data/shops.lua` ein:

```lua
if GetResourceState('di_shops') ~= 'missing' then return {} end -- di_shops betreibt diese Shops
```

ox_inventory lädt dann keine Shops, solange di_shops installiert ist, und Item Shop liest weiterhin die ganze Liste unter der Zeile. Entfernst du di_shops, kommen die Shops von ox_inventory von selbst zurück.

Ohne die Zeile öffnen sich an jedem Shop beide Fenster. Die Serverkonsole warnt dann bei jedem Start:

```bash
[di_shops] ox_inventory/data/shops.lua has no di_shops line: ox_inventory still opens its own shop window at every shop. Add the line from the documentation (Item Shop, Your shops) at the top of that file.
```

Von einem Shop wird alles übernommen:

| ox_inventory | In Item Shop |
|--------------|--------------|
| `name`, `blip`, `locations`, `targets` | Titel, Blip, Tastenpunkte, Target-Zonen |
| `targets` mit `ped` und `scenario` | der Verkäufer, mit dem Target an ihm |
| `model` | Verkaufsautomaten: jedes Prop dieser Modelle auf der Karte (siehe [Verkaufsautomaten](#verkaufsautomaten)) |
| `groups` (oder `jobs`) | nur diese Jobs oder Gangs sehen und öffnen den Shop: ein Name (`'police'`), eine Liste von Namen (`{ 'police', 'sheriff' }`, jeder Rang) oder Namen mit Mindestrang (`{ police = 0, ambulance = 2 }`). Gangs gibt es nur auf Qbox und QBCore. |
| `inventory`: `price`, `count` | Preis, Bestand (siehe [Bestand](#bestand)) |
| `inventory`: `currency` | bezahlt mit Schwarzgeld oder dem Item statt mit Bargeld |
| `inventory`: `license`, `grade`, `metadata` | braucht die Lizenz und den Job-Rang, bekommt die Metadaten (Seriennummern von Waffen) |

> [!NOTE]
> Der Hook `buyItem` von ox_inventory läuft bei Käufen in Item Shop nicht. Nutze stattdessen `Open.OnBuy` in `server/open.lua` (siehe [Anpassung](./customization.md)). Shops, die ein anderes Script mit `exports.ox_inventory:RegisterShop` registriert, öffnen weiterhin das Fenster von ox_inventory. Um so einen Shop in Item Shop zu bringen, registriere ihn stattdessen mit `exports.di_shops:RegisterShop` (siehe [Anpassung](./customization.md#shops-aus-deinen-eigenen-scripts)).

### Verkaufsautomaten

Ein Shop mit `model` (bei ox_inventory `VendingMachineDrinks`) öffnet an jedem Prop dieser Modelle auf der Karte. Läuft ox_target oder qb-target, bekommen die Automaten die Target-Option (außer `Config.Interaction.method` ist `'key'`). Sonst geht der Spieler zu einem Automaten und bekommt denselben `[E]`-Hinweis wie an einer Theke. `Config.Interaction.range` ist in beiden Fällen die Reichweite.

Der Server kennt die Props der Karte nicht. Öffnet ein Spieler einen Automaten, nimmt der Server dessen Position aus dem Spiel des Spielers, prüft, ob das Modell zum Shop gehört, und bindet den Spieler bei jedem Kauf an diese Position. Diese Position ist das Einzige, was der Server dem Client glaubt, wie bei den Geldautomaten von [Banking](../banking/configuration.md#sicherheit).

## esx_shops

esx_shops darf nicht laufen, sonst gibt es jeden Shop doppelt. Es muss aber in deinem `resources`-Ordner bleiben, weil Item Shop seine Konfiguration von dort liest.

- Entferne `ensure esx_shops` aus deiner `server.cfg`.
- Startet es über einen ganzen Ordner (`ensure [esx_addons]`), verschiebe `esx_shops` in einen Ordner, der nicht gestartet wird, zum Beispiel `resources/[disabled]/esx_shops`.

Übernommen werden: die Zonen (je ein Shop), ihre Positionen, Items, Preise, Item-Namen, Kategorien und Blips (`Type`, `Color`, `Size`, `ShowBlip`) sowie `ShowMarker`. Die Steuer von esx_shops wird nicht auf die Preise aufgeschlagen.

Mit dem ESX-Inventar registriert Item Shop die Items von esx_shops so wie esx_shops, mit dem `weight` jedes Items (oder `Config.DefaultItemWeight` von esx_shops).

> [!NOTE]
> Sehr alte Versionen von esx_shops führen ihre Items in der Datenbanktabelle `shops`, nicht in der Konfiguration. Item Shop überspringt solche Zonen und meldet das in der Konsole. Trag diese Shops in die `shops.lua` ein und setze `Config.Source = 'config'`.

## qb-shops

qb-shops darf nicht laufen, sonst gibt es jeden Shop doppelt. Es muss aber in deinem `resources`-Ordner bleiben, weil Item Shop seine `config.lua` von dort liest.

- Die Standard-`server.cfg` von QBCore startet den ganzen Ordner `[qb]` (`ensure [qb]`). Verschiebe `qb-shops` in einen Ordner, der nicht gestartet wird, zum Beispiel `resources/[disabled]/qb-shops`.
- Startest du es mit einer eigenen Zeile, entferne `ensure qb-shops`.

Läuft es trotzdem, warnt die Konsole:

```bash
[di_shops] qb-shops is running too: players see every shop twice. Stop qb-shops (see the documentation: Item Shop, Your shops).
```

In qb-shops ist jeder Ort ein eigener Shop. Item Shop fasst Orte zusammen, die dieselbe Produktliste, denselben Namen, dieselbe Job- oder Gang-Regel, denselben Blip und dieselbe Bestandseinstellung haben: Sie werden ein Shop mit mehreren Punkten. Die Standardkonfiguration von QBCore ergibt 18 Shops. Der Name des Shops in Item Shop ist der alphabetisch erste ihrer Schlüssel (zum Beispiel `247supermarket`). `Config.BuyBack` nutzt diesen Namen.

Was aus `Config.Locations` übernommen wird:

| qb-shops | In Item Shop |
|----------|--------------|
| `label` | der Titel des Fensters |
| `coords` | der Tastenpunkt, und mit Verkäufer dessen Platz und Blickrichtung |
| `ped`, `scenario`, `radius` | der Verkäufer, mit dem Target auf ihm, `radius` als Reichweite des Targets |
| `showblip`, `blipsprite`, `blipcolor`, `blipscale` | der Blip |
| `requiredJob`, `requiredGang` | nur diese Jobs oder Gangs sehen und öffnen den Shop, in denselben Formen wie `groups` |
| `products`: `name`, `price` | die Items und Preise |
| `products`: `requiredLicense` | braucht die Lizenz (die Metadaten `licences`). Bei einer Liste von Lizenzen zählt nur die erste. Die Konsole meldet das. |
| `products`: `requiredGrade` | braucht den Rang im Job, in einem Shop mit `requiredJob` |
| `products`: `info` | die Metadaten des Items |
| `products`: `amount` mit `useStock = true` | Bestand (siehe [Bestand](#bestand)) |

Was nicht übernommen wird:

- **Ein Produkt mit eigenem `requiredJob` oder `requiredGang`**, das strenger ist als die Regel des Shops, fällt weg, damit es nicht an jeden verkauft wird. Die Konsole nennt es. In der Standardkonfiguration von QBCore sind das `repairkit` und `advancedrepairkit` in den Baumärkten.
- **Ein Produkt mit `requiredGrade` in einem Shop ohne `requiredJob`** fällt weg.
- **Shops mit `requiredItem` und Shops, die Job und Gang zugleich verlangen,** werden übersprungen. Die Konsole nennt sie.
- **Der gespeicherte Bestand und der Lieferjob.** qb-shops schreibt seinen Bestand in eine Datei und füllt ihn über Lieferungen auf. Item Shop zählt den Bestand nach jedem Neustart wieder ab `amount`.
- **`targetIcon`, `targetLabel` und `Config.UseTarget`.** Die Target-Option nutzt den eigenen Text von Item Shop, und `Config.Interaction` entscheidet zwischen Taste und Target.

## Ohne beides

Auf einem Server ohne ox_inventory, esx_shops und qb-shops nutzt Item Shop seine eigene `shops.lua`: einen 24/7, einen Spirituosenladen und einen Baumarkt an den üblichen Orten der Karte. Getränke und Essen tragen einen Namen pro Framework, die Namen von QBCore eingeschlossen (`water_bottle`, `tosti`, `kurkakola`). Ändere die Items auf die, die dein Inventar kennt. Siehe [Konfiguration](./configuration.md#die-eigene-shop-liste).

## Bestand

Ein Item mit `count` (ox_inventory oder `shops.lua`) oder `amount` (qb-shops mit `useStock = true`) geht aus. Item Shop zählt den Bestand von `count` herunter, bis der Server neu startet:

- jeder Shop-Punkt (Theke oder Verkäufer) hat seinen eigenen Bestand,
- alle Verkaufsautomaten eines Shops teilen sich einen Bestand,
- jedes Fenster, das `exports.di_shops:OpenShop` ohne Punkt öffnet, teilt sich einen weiteren Bestand dieses Shops.

## Was übernommen wird

- **Orte, Verkäufer, Blips:** ja.
- **Verkaufsautomaten:** ja, aus `model` von ox_inventory.
- **Items und Preise:** ja, aus der Quelle.
- **Job-Gruppen, Ränge, Lizenzen, Währungen:** ja, aus ox_inventory. Job- und Gang-Regeln, Ränge und Lizenzen aus qb-shops, mit den Grenzen oben.
- **Bestand:** ja, von Item Shop ab dem `count` der Quelle (qb-shops: `amount`) gezählt, pro Shop-Punkt (siehe [Bestand](#bestand)).
- **Das Shop-Fenster:** nein, das gehört zu Item Shop.
