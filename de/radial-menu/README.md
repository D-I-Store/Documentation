---
order: 22
icon: i-lucide-circle-dot
---

# Radial Menu

Radial Menu (`di_radialmenu`) legt die Aktionen deines Servers auf eine Taste. Der Spieler hält die Taste, zeigt auf eine Aktion und lässt los. Die Einträge kommen aus deiner Config und aus deinen anderen Scripts.

## Funktionen

- Der Ring: ein gleich großes Stück pro Aktion, das Stück unter der Maus leuchtet, die Mitte nennt es. Ist nichts markiert, nennt die Mitte den Spieler oder das Fahrzeug im Blick.
- Taste halten, zeigen, loslassen: Die Aktion läuft. Ein kurzes Antippen lässt das Menü für einen Klick offen.
- Der Spieler läuft und fährt weiter, während das Menü offen ist.
- Maus, Mausrad oder die Pfeiltasten mit Enter. Escape, Rücktaste, ein Rechtsklick oder ein Klick in die Mitte gehen zurück oder schließen.
- Untermenüs, so tief du willst. Mehr Einträge, als ein Ring fasst, wandern in ein Stück "Mehr".
- Ein Eintrag löst ein Client-Event, ein Server-Event, einen Befehl, einen Export oder deine eigene Funktion aus.
- Ein Eintrag erscheint nur, wenn er passt: ein Job, eine Gang, im Dienst, im Fahrzeug, als Fahrer, zu Fuß, solange eine andere Ressource läuft, oder solange der Spieler einen Spieler oder ein Fahrzeug in der Nähe ansieht.
- Sofort nutzbar, mit dem Zustand jedes Teils in der zweiten Zeile:
  - das Fahrzeug: Motor, Türen, Fenster, Sitze und Extras (nur, was das Fahrzeug hat)
  - Kleidung: Hut, Brille, Maske, Oberteil, Hose, Schuhe oder ein Accessoire ablegen und wieder anlegen
  - der Ausweis, wenn [ID Card](../id-card/README.md) läuft
  - die Polizei- und Rettungsdienst-Menüs von qbx_police, qbx_ambulancejob, qb-policejob, qb-ambulancejob, esx_policejob und esx_ambulancejob, solange das Script läuft und der Spieler im Dienst ist
- Kein Menü für tote, bewusstlose oder gefesselte Spieler, und es schließt sich, wenn ein Spieler es wird.
- Andere Scripts fügen eigene Einträge mit Exports hinzu und entfernen sie wieder.
- Jedes kostenlose Font-Awesome-Symbol über seinen Namen, auch Marken-Symbole, oder deine eigenen Bilder. Ein Symbol, das nicht lädt, zeigt stattdessen das Label. Akzentfarbe und Größe in der Config.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D-I Store, auf Qbox, QBCore, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib). Das QBCore-Rezept bringt es nicht mit: auf QBCore musst du es hinzufügen.

## Installation

1. Lege die Ressource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_radialmenu`.
2. Starte sie in deiner `server.cfg` nach `ox_lib` und `di_core`:

```bash
ensure ox_lib
ensure di_core
ensure di_radialmenu
```

3. Starte deinen Server neu.

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Ressource per Escrow geschützt ist: `config.lua`, `locales/*.lua`, `client/open.lua` und `client/actions.lua`. Die Bilder in `images/` und das Menü (`html/`, sein Quellcode in `web/`) sind nie per Escrow geschützt.

> [!WARNING]
> Die Menü-Taste ist standardmäßig `F1`, dieselbe Taste wie bei qb-radialmenu und qbx_radialmenu. Qbox bringt qbx_radialmenu mit, das QBCore-Rezept qb-radialmenu (es startet mit dem ganzen Ordner `[qb]`: verschiebe es in einen Ordner, der nicht gestartet wird). Läuft auf deinem Server ein anderes Radialmenü, stoppe es oder gib einem der beiden eine andere Taste.

## Schnellstart

1. Setz dich in ein Fahrzeug und halte `F1`. Das Menü öffnet sich, der Cursor steht in der Mitte.
2. Bewege die Maus Richtung **Fahrzeug** und lass `F1` los. Das Untermenü öffnet sich: Motor, Türen, Fenster, Sitze und Extras.
3. Zeige auf **Motor an / aus**: Die zweite Zeile in der Mitte sagt **An** oder **Aus**. Klicke darauf. Das Menü schließt sich und der Motor geht aus oder an.
4. Tippe `F1` nur kurz an, statt es zu halten: Das Menü bleibt offen und wartet auf einen Klick. `F1` noch einmal schließt es.
5. Jeder Spieler legt seine eigene Taste fest, unter **Einstellungen > Tastenbelegung > FiveM**.

Zu Fuß zeigt das Menü die Kleidung und den Ausweis, wenn ID Card läuft. Polizisten und Sanitäter im Dienst bekommen ihr Job-Menü. Gibt es keinen Eintrag zu zeigen, macht die Taste nichts. Als Nächstes fügst du eigene Einträge hinzu: [Menü-Einträge](./menu-items.md).

## So bedient ein Spieler das Menü

| Eingabe | Was passiert |
|---------|--------------|
| Menü-Taste halten, zeigen, loslassen | Löst den Eintrag aus, auf den die Maus zeigt. Loslassen in der Mitte schließt das Menü. |
| Menü-Taste antippen | Öffnet das Menü und lässt es offen. |
| Linksklick auf ein Stück | Löst den Eintrag aus oder öffnet sein Untermenü. |
| Linksklick in die Mitte, Rechtsklick, Rücktaste | Eine Ebene zurück. Ganz oben: schließt das Menü. |
| Mausrad, Pfeiltasten | Bewegen die Markierung. Enter löst den Eintrag aus. |
| Escape, die Menü-Taste noch einmal | Schließen das Menü. |

Das Menü schließt sich von selbst, wenn der Spieler stirbt, bewusstlos oder gefesselt wird oder das Pausenmenü öffnet.

## Seiten

- [Menü-Einträge](./menu-items.md): deine eigenen Einträge, was sie tun, wann sie erscheinen, Einträge aus anderen Scripts.
- [Konfiguration](./configuration.md): die Taste, Halten oder Klicken, das Aussehen, der Spieler und das Fahrzeug im Blick, Sitze und Kleidung.
- [Anpassung](./customization.md): Sprachen, deine eigenen Symbole, Hooks, Exports und das Menü selbst.
