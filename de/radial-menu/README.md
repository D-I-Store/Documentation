---
order: 22
icon: i-lucide-circle-dot
---

# Radial Menu

Radial Menu (`di_radialmenu`) legt die Aktionen deines Servers auf eine Taste. Der Spieler hält die Taste, zeigt auf eine Aktion und lässt los. Die Einträge kommen aus deiner Config und aus deinen anderen Scripts.

## Funktionen

- Der Ring: ein gleich großes Stück pro Aktion, das Stück unter der Maus leuchtet, die Mitte nennt es. Ist nichts markiert, nennt die Mitte den Spieler oder das Fahrzeug im Blick.
- Taste halten, zeigen, loslassen: Die Aktion läuft. Loslassen auf einem Untermenü öffnet es für einen Klick.
- Im Fahrzeug zeigt das Menü nur die Einträge des Fahrzeugs: Motor, Tempomat, Abschließen, Türen und mehr.
- Der Spieler läuft und fährt weiter, während das Menü offen ist.
- Maus, Mausrad oder die Pfeiltasten mit Enter. Escape, Rücktaste, ein Rechtsklick oder ein Klick in die Mitte gehen zurück oder schließen.
- Untermenüs, so tief du willst. Mehr Einträge, als ein Ring fasst, wandern in ein Stück "Mehr".
- Ein Eintrag löst ein Client-Event, ein Server-Event, einen Befehl, einen Export oder deine eigene Funktion aus.
- Ein Eintrag erscheint nur, wenn er passt: ein Job, eine Gang, im Dienst, im Fahrzeug, als Fahrer, zu Fuß, solange eine andere Ressource läuft, oder solange der Spieler einen Spieler oder ein Fahrzeug in der Nähe ansieht.
- Sofort nutzbar, mit dem Zustand jedes Teils in der zweiten Zeile:
  - das Fahrzeug: Motor, Tempomat, Ab- und Aufschließen, Warnblinker, Türen, Fenster, Sitze und Extras (nur, was das Fahrzeug hat)
  - zu Fuß an einem Fahrzeug: ab- und aufschließen, Kofferraum oder Motorhaube öffnen, im Kofferraum verstecken
  - die Sprachreichweite von pma-voice, das Emote-Menü und die Interaktionen von qbx_police für den Spieler im Blick (ausrauben, entführen, abführen, fesseln)
  - Kleidung: Hut, Brille, Maske, Oberteil, Hose, Schuhe oder ein Accessoire ablegen und wieder anlegen
  - der Ausweis, wenn [ID Card](../id-card/README.md) läuft
  - die Polizei- und Rettungsdienst-Menüs von qbx_police, qbx_ambulancejob, esx_policejob und esx_ambulancejob, solange das Script läuft und der Spieler im Dienst ist
- Kein Menü für tote, bewusstlose oder gefesselte Spieler, und es schließt sich, wenn ein Spieler es wird.
- Andere Scripts fügen eigene Einträge mit Exports hinzu und entfernen sie wieder.
- Jedes kostenlose Font-Awesome-Symbol über seinen Namen, auch Marken-Symbole, oder deine eigenen Bilder. Ein Symbol, das nicht lädt, zeigt stattdessen das Label. Akzentfarbe und Größe in der Config.
- Englische und deutsche Texte sind dabei. Du kannst eine eigene Sprache hinzufügen.

## Voraussetzungen

- [di_core](../di_core/README.md), die kostenlose Bridge von D.I-Store, auf Qbox, ESX oder Standalone.
- [ox_lib](https://github.com/overextended/ox_lib).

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
> Die Menü-Taste ist standardmäßig `X`. ox_lib hat ein eigenes Radialmenü (Taste `Z`, auf einer deutschen Tastatur `Y`), und Qbox füllt es über qbx_radialmenu. Radial Menu schaltet es aus, solange es läuft (`Config.Menu.replaceOxRadial`). Stoppe also qbx_radialmenu in deiner `server.cfg` (`stop qbx_radialmenu`).
>
> Zwei verbreitete Scripts nutzen `X` ebenfalls: scully_emotemenu bricht damit ein Emote ab (`setr scully_emotemenu:emoteCancelKey ""` gibt die Taste frei), und ox_lib bricht damit einen Fortschrittsbalken ab. Das Menü bleibt zu, solange ein Fortschrittsbalken läuft, das stört also nicht.

## Schnellstart

1. Setz dich in ein Fahrzeug und halte `X`. Das Menü öffnet sich, der Cursor steht in der Mitte, und es zeigt die Einträge des Fahrzeugs: Motor, Tempomat, Abschließen, Warnblinker, Türen, Fenster, Sitze und Extras.
2. Halte `X` weiter und zeige auf **Motor an / aus**: Die zweite Zeile in der Mitte sagt **An** oder **Aus**. Lass `X` los. Das Menü schließt sich und der Motor geht aus oder an.
3. Halte `X` wieder, zeige auf **Türen** und lass los: Das Untermenü öffnet sich und bleibt offen. Klicke eine Tür an.
4. Lass `X` in der Mitte los: Das Menü schließt sich, und nichts wird ausgelöst.
5. Jeder Spieler legt seine eigene Taste fest, unter **Einstellungen > Tastenbelegung > FiveM**.

Zu Fuß zeigt das Menü die Kleidung und den Ausweis, wenn ID Card läuft. Schaust du ein Fahrzeug in der Nähe an, schließt **Fahrzeug** es ab, öffnet Kofferraum oder Motorhaube oder versteckt dich im Kofferraum. Polizisten und Sanitäter im Dienst bekommen ihr Job-Menü. Gibt es keinen Eintrag zu zeigen, macht die Taste nichts. Als Nächstes fügst du eigene Einträge hinzu: [Menü-Einträge](./menu-items.md).

## So bedient ein Spieler das Menü

| Eingabe | Was passiert |
|---------|--------------|
| Menü-Taste halten, zeigen, loslassen | Löst die Aktion aus, auf die die Maus zeigt. Auf einem Eintrag mit Untermenü: öffnet es, das Menü bleibt für einen Klick offen. In der Mitte: schließt das Menü. |
| Linksklick auf ein Stück | Löst den Eintrag aus oder öffnet sein Untermenü. |
| Linksklick in die Mitte, Rechtsklick, Rücktaste | Eine Ebene zurück. Ganz oben: schließt das Menü. |
| Mausrad, Pfeiltasten | Bewegen die Markierung. Enter löst den Eintrag aus. |
| Escape, die Menü-Taste noch einmal | Schließen das Menü. |

Das Menü schließt sich von selbst, wenn der Spieler stirbt, bewusstlos oder gefesselt wird oder das Pausenmenü öffnet.

## Seiten

- [Menü-Einträge](./menu-items.md): deine eigenen Einträge, was sie tun, wann sie erscheinen, Einträge aus anderen Scripts.
- [Konfiguration](./configuration.md): die Taste, Halten oder Klicken, das Aussehen, der Spieler und das Fahrzeug im Blick, der Kofferraum, Sitze und Kleidung.
- [Anpassung](./customization.md): Sprachen, deine eigenen Symbole, Hooks, Exports und das Menü selbst.
