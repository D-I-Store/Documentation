---
order: 35
icon: i-lucide-shirt
---

# Kleidung & Tattoos

Kleidung & Tattoos (`di_clothing`) gibt deinen Kleidungsläden und Tattoostudios einen eigenen Bildschirm. Wer hereinkommt, probiert Hüte, Jacken und Schuhe an oder wählt Tattoos für jede Körperstelle, sieht jedes Stück am Charakter und bezahlt den ganzen Einkaufswagen auf einmal.

## Funktionen

- Zwei Arten von Laden in einer Resource: der Kleidungsladen und das Tattoostudio, jeder mit eigener Farbe und eigenem Logo.
- Der Kleidungsladen: eine Leiste mit 14 Kategorien (Hüte, Brillen, Masken, Ohrringe, Jacken, Shirts, Westen, Taschen, Krawatten und Ketten, Armbänder, Arme und Handschuhe, Uhren, Hosen, Schuhe). Jede Kategorie listet die Kleidungslinien, die das Spiel für das Modell des Charakters hat: das Grundspiel, jedes DLC und jedes Kleidungspaket, das dein Server streamt. Pfeile unter der Liste wählen Style und Farbe.
- Das Tattoostudio: sechs Körperstellen, die Tattoos des Spiels, eine Suche und ein zweiter Tab mit den Tattoos, die der Charakter hat, jedes mit einem X zum Entfernen.
- Live-Vorschau: was gewählt ist, trägt der Charakter sofort. Die Ansicht fährt zum Kopf, zum Körper oder zu den Füßen, und ein Schieberegler dreht den Charakter.
- Im Tattoostudio zieht der Charakter Oberteil, Hose und Schuhe aus, solange der Bildschirm offen ist, damit die Haut zu sehen ist.
- Ein Einkaufswagen mit dem Gesamtpreis. Wer ein Stück anprobiert, hat es im Einkaufswagen, ein Stück pro Kategorie.
- Das gekaufte Aussehen wird dort gespeichert, wo dein Server Aussehen speichert: über den [Char Creator](../char-creator/README.md), im Datensatz von illenium-appearance, im ESX-Skin oder im eigenen Speicher des Scripts.
- Beliebig viele Läden, jeder mit eigenem Titel, Logo, Job oder Gang und eigenen Konten. 14 Kleidungsläden und 6 Tattoostudios sind eingerichtet.
- Preise pro Kategorie, pro Kleidungslinie und pro Körperstelle. Linien, die du nicht verkaufen willst (deine Polizeiuniformen), werden ausgeblendet.
- Der Server legt jeden Preis fest, prüft Laden, Modell, jedes Stück und jedes Tattoo, bevor er das Geld nimmt, und gibt das Geld zurück, wenn ein Aussehen nicht gespeichert werden kann.
- Englische und deutsche Texte sind dabei. Du kannst deine eigene Sprache ergänzen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Brücke von D.I-Store, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib) und [oxmysql](https://github.com/overextended/oxmysql).
- Ein Freemode-Charakter (`mp_m_freemode_01` oder `mp_f_freemode_01`). Mit einem Ped-Modell kann man nicht einkaufen.
- Optional: [Char Creator](../char-creator/README.md) ab 1.1.0, illenium-appearance oder esx_skin. Ohne sie speichert das Script die Aussehen selbst.

## Installation

1. Schalte die Kleidungsläden und Tattoostudios deiner alten Scripts ab, damit sich nicht zwei Bildschirme an derselben Stelle öffnen.
2. Lege die Resource in deinen `resources`-Ordner. Der Ordner muss `di_clothing` heißen.
3. Starte sie in deiner `server.cfg` nach `ox_lib`, `oxmysql`, `di_core` und deinem Aussehen-Script:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_clothing
```

4. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource verschlüsselt ist: `config.lua`, `shops.lua`, `locales/*.lua`, `server/open.lua` und `client/open.lua`. Der Bildschirm (`html/`, sein Quelltext in `web/`) wird nie verschlüsselt.

## Schnellstart

1. Geh in einen Kleidungsladen. Der Hinweis erscheint.
2. Drücke `E`. Die Ansicht fährt vor deinen Charakter und der Bildschirm öffnet sich.
3. Wähle eine Kategorie in der Leiste und eine Linie in der Liste. Dein Charakter trägt sofort ihren ersten Style, und er liegt im Einkaufswagen.
4. Ändere Style und Farbe mit den Pfeilen des Kastens unten.
5. Drücke **Bezahlen**. Die Stücke gehören dir und sind auch nach dem nächsten Einloggen noch an.

Im Tattoostudio wählst du eine Körperstelle in der Leiste und klickst ein Tattoo an, um es in den Einkaufswagen zu legen. Der Tab **Deine Tattoos** listet, was dein Charakter hat: das X legt das Entfernen in den Einkaufswagen.

### Tasten auf dem Bildschirm

| Taste | Was sie tut |
|-------|-------------|
| Pfeil hoch, Pfeil runter | Die Zeile darüber oder darunter. |
| Pfeil links, Pfeil rechts | Im Kleidungsladen: der vorige oder nächste Style. |
| Enter | Im Tattoostudio: legt das gewählte Tattoo in den Einkaufswagen oder nimmt es heraus. |
| Maus über dem Spiel ziehen | Dreht den Charakter. |
| Escape | Schließt den Bildschirm. Dein Charakter trägt, was er vorher trug, außer dem, was bezahlt ist. |

## Seiten

- [Konfiguration](./configuration.md): der Bildschirm, die Läden, Preise, Tattoos, Bezahlung und wo ein Aussehen gespeichert wird.
- [Anpassung](./customization.md): Sprachen, Hooks, Exports und der Bildschirm.
