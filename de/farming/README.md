---
order: 19
icon: i-lucide-pickaxe
---

# Farming

Farming (`di_farming`) bringt Farming-Routen auf deinen Server: Spieler sammeln mit einem Werkzeug an einer Sammelstelle, lassen die Waren bei einem Arbeiter verarbeiten und verkaufen sie an einen Ankäufer, dessen Preise sich ändern. Es sind keine Routen vorgegeben: Jeder Server baut seine eigenen als Liste in `routes.lua`, ohne Code.

## Funktionen

- Ein Block pro Route enthält alles: ihre Items, den Shop, der ihr Werkzeug verkauft, die Sammelstellen, die Arbeiter mit ihren Peds, die Ankäufer, jede Menge, Zeit, jeden Ort und Preis. Dem Script liegen keine Routen bei: `routes.lua` kommt leer, mit einem kommentierten Beispiel, das jedes Feld zeigt.
- Die Items einer Route gehen beim Start über di_core an dein Inventar: sofort hinzugefügt bei di_inventory und QBCore, für den nächsten Neustart eingetragen bei ESX, als Block zum Einfügen gedruckt für ox_inventory und qs-inventory.
- Ein Shop in der Route verkauft ihre Werkzeuge über di_shops, mit Verkäufer-Ped und Blip.
- Sammeln: ein Werkzeug als Item, das sich jede Runde etwas abnutzt und bei 0 kaputtgeht, eine Arbeitsweise (hacken, abbauen, pflücken) oder eine eigene Animation und ein eigener Prop pro Sammelstelle, und ein Fortschrittsbalken pro Runde. Jeder Punkt einer Sammelstelle hat seinen eigenen Bestand. Ein leerer Punkt verschwindet für alle und kommt nach einer zufälligen Zeit zurück.
- Verarbeiten: der Bildschirm eines Arbeiters mit seinen Rezepten, was eine Runde braucht und ergibt, für wie viele Runden deine Waren reichen, und einer Schaltfläche zum Starten. Mit di_inventory, ox_inventory und qb-inventory können die Waren direkt aus dem Kofferraum eines Fahrzeugs in der Nähe kommen.
- Verkaufen: der Bildschirm eines Ankäufers mit dem Preis jeder Ware. Die Preise werden jede Stunde neu ausgelost, oder nach der eigenen Zeit jedes Ankäufers, und sind für jeden Spieler gleich. Bezahlt wird bar, aufs Konto, auf jedes Konto von di_core oder mit einem Item wie markiertem Geld. Ein Ankäufer kann ein Limit pro Stunde haben.
- Jede Sammelstelle, jeder Arbeiter, jeder Ankäufer und jeder Shop kann auf Jobs oder Gangs beschränkt sein und einen Blip haben oder keinen.
- Ein Tasten-Hinweis oder ox_target / qb-target, so wie dein Server es nutzt.
- Der Server führt jede Runde als eigenen Timer und entscheidet jede Menge, jeden Preis und jede Zeit. Eine Runde zahlt nur aus, wenn ihre Zeit wirklich vergangen ist und der Spieler noch dort steht.
- Hooks für deine eigene Regel vor der Arbeit (ein Level, eine Lizenz), für das, was nach einer Runde passiert (Skill-Punkte, Logs), für deine eigene Art zu bezahlen und dein eigenes Shop-Script. Exports und Events für andere Scripts.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

Nicht Teil dieser Version: gepflanzte Felder, die wachsen, Tiere und eigene Level oder Skills (über die Hooks bindest du dein Skill-Script an).

## Voraussetzungen

- [di_core](../di_core/README.md) 0.5.0 oder neuer, die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone. Mit einem älteren di_core sagt die Konsole das beim Start; Werkzeuge nutzen sich dann nie ab und Kofferräume sind aus.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.
- Ein Inventar, das di_core unterstützt, auch auf einem Standalone-Server: Ohne gibt es keine Items zum Sammeln. Verarbeiten aus dem Kofferraum braucht di_inventory, ox_inventory oder qb-inventory; mit qs-inventory und dem ESX-Standardinventar kommen die Waren aus den Taschen. Werkzeuge nutzen sich mit jedem Inventar ab, das Item-Metadaten speichert (nicht mit dem ESX-Standardinventar).
- [di_shops](../item-shop/README.md) für die Shops deiner Routen (optional: ohne es laufen die Routen, nur ihre Shops werden nicht aufgestellt).

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_farming`.
2. Starte sie in deiner `server.cfg` nach `ox_lib`, `di_core` und deinem Inventar:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # oder dein Inventar
ensure di_shops       # optional, für die Shops deiner Routen
ensure di_farming
```

3. Starte deinen Server neu. `routes.lua` kommt leer, also sagt die Konsole, dass es noch nichts zu lesen gibt:

```bash
[di_farming] routes.lua has no routes yet. The documentation explains how to build one (farming/configuration.md).
[di_farming] 0 routes: 0 items, 0 shops, 0 spots (0 points), 0 workers, 0 buyers
```

4. Bau deine erste Route, wie [unten](#deine-erste-route) beschrieben.

Sobald `routes.lua` Routen enthält, zeigt die Konsole, was gelesen wurde. Ein Fehler in `routes.lua` steht mit seiner Route und seinem Ort in der Konsole. Dieser Ort wird weggelassen, der Rest läuft weiter. di_core nennt die Items der Routen, die es hinzugefügt, eingetragen oder nicht gefunden hat, und etwa 15 Sekunden nach dem Start nennt die Konsole jedes andere Item der Routen, das dein Inventar noch nicht kennt.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `routes.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Die Bildschirme (`html/`, ihr Quellcode in `web/`) sind nie per Escrow geschützt.

> [!IMPORTANT]
> Geh jede neue Route einmal auf deinem Server ab. Verschiebe einen Punkt in `routes.lua`, wo ein Prop oder ein Ped auf deiner Karte nicht gut steht.

## Deine erste Route

1. Öffne `routes.lua`. Ganz unten steht eine kommentierte Beispiel-Route (`example`) mit ihren Items, einem Werkzeughändler, einer Sammelstelle, einem Arbeiter mit einem Rezept und einem Ankäufer, die jedes Feld zeigt. Kopiere sie zwischen die Klammern von `Routes = {}` und entferne die Kommentarzeichen (`--`).
2. Setze deine Koordinaten. Stell dich dorthin, wo ein Punkt der Sammelstelle, der Arbeiter, der Ankäufer oder der Shop sein soll, und nimm deine Position: ein `vec3` für jeden Punkt, ein `vec4` mit deiner Blickrichtung für den Arbeiter, den Ankäufer und den Shop. Ändere auch die Namen (`label`), die Peds, die Items und die Preise. [Konfiguration](./configuration.md) erklärt jedes Feld.
3. Starte deinen Server neu. Die Konsole zeigt jetzt deine Route, zum Beispiel `[di_farming] 1 routes: 3 items, 1 shops, 1 spots (2 points), 1 workers, 1 buyers`, und nennt jeden Fehler. di_core gibt die Items der Route an dein Inventar: Auf ESX funktionieren sie nach einem weiteren Neustart, für ox_inventory und qs-inventory druckt die Konsole einen Block zum Einfügen, wie [Items](./items.md) es zeigt.
4. Geh die Route ab. Kauf das Werkzeug im Shop. Geh zur Sammelstelle (sie hat einen Blip auf der Karte) und drücke `E` (oder nutze dein Target daran). Du sammelst Runde für Runde, bis du mit `X` aufhörst, deine Taschen voll sind, der Punkt aufgebraucht ist oder das Werkzeug kaputtgeht. Bring die Waren zum Arbeiter, drücke `E`, wähle die Runden und drücke **Verarbeitung starten**. Bleib bei ihm, bis er fertig ist. Geh dann zum Ankäufer, drücke `E`, klick an, was du verkaufen willst, und drücke **Verkaufen**.

## Seiten

- [Konfiguration](./configuration.md): Routen, Sammelstellen, Arbeiter, Ankäufer, Preise und jede Einstellung.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports, Events und die Bildschirme.
- [Items](./items.md): die Items deiner Routen in deinem Inventar, die Abnutzung der Werkzeuge, die Bilder und was passiert, wenn ein Item fehlt.
