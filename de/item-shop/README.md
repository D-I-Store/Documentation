---
order: 14
icon: i-lucide-shopping-basket
---

# Item Shop

Item Shop (`di_shops`) gibt deinen Shops ein Shop-Fenster: Produkte als Kacheln, ein Warenkorb, Bargeld oder Bankkarte. Deine Shops behalten Orte, Verkäufer, Blips, Items und Preise. Nur das Fenster ändert sich.

## Funktionen

- Das Shop-Fenster: jedes Produkt als Kachel mit Bild und Preis, auf Wunsch Kategorien, ein Warenkorb mit Plus und Minus, die Summe, Bezahlung bar oder mit Bankkarte.
- Behält deine Shops: findet und liest von selbst die `data/shops.lua` von ox_inventory, die Konfiguration von esx_shops oder die Konfiguration von qb-shops. Ohne beides nutzt es seine eigene `shops.lua`.
- Von den Shops aus ox_inventory wird alles übernommen: Job-Gruppen, Mindestränge, Lizenzen, Bestand, Schwarzgeld und Items als Währung, Waffen-Metadaten, Verkaufsautomaten.
- Verkäufer, Blips, Verkaufsautomaten, ein Tasten-Hinweis oder ox_target / qb-target, so wie der Shop sie hatte.
- Optionaler Ankauf: Ein Shop kauft seine eigenen Waren für einen Anteil des Preises zurück.
- Der Server berechnet jeden Warenkorb aus der Liste des Shops und prüft Theke, Job, Lizenz, Bestand und Platz in den Taschen, bevor er das Geld nimmt. Danach zählt er jedes Item, das ankommt. Was nicht passt, wird erstattet, und der Spieler erfährt, was es war.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- Ein Inventar, das di_core unterstützt: ox_inventory, qs-inventory, das ESX-Inventar oder qb-inventory auf QBCore.

## Installation

1. Schalte die Shops deines alten Systems ab, wie in [Deine Shops](./your-shops.md) beschrieben. Ihre Daten bleiben, wo sie sind.
2. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_shops`.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `di_core` und deinem Inventar:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_shops
```

4. Starte deinen Server neu. Die Konsole zeigt, woher die Shops kommen:

```bash
[di_shops] 8 shops from ox_inventory
```

Die Zahl umfasst jeden Shop der Quelle: die an Theken, Verkäufern und Verkaufsautomaten, und jeden Shop ohne Ort, den nur `exports.di_shops:OpenShop` öffnet.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `shops.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Das Shop-Fenster (`html/`, sein Quellcode in `web/`) ist nie per Escrow geschützt.

## Schnellstart

1. Geh in einen 24/7 und zur Theke.
2. Drücke `E` (oder nutze dein Target an der Theke).
3. Klick auf ein Produkt, um es in den Warenkorb zu legen. Der Warenkorb erscheint neben den Produkten. Ändere die Menge mit Plus und Minus.
4. Wähle **Bargeld** oder **Bankkarte** neben **Bezahlen** und drücke **Bezahlen**. Die Items sind in deinen Taschen, das Fenster schließt sich.

## Seiten

- [Deine Shops](./your-shops.md): woher die Shops kommen und was du abschaltest.
- [Konfiguration](./configuration.md): das Fenster, Bezahlung, Bilder, Ankauf, Interaktion und die eigene Shop-Liste.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und das Shop-Fenster.
