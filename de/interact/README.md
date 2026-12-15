---
order: 32
icon: i-lucide-hexagon
---

# Progress & Prompt

Progress & Prompt (`di_interact`) zeichnet eine Progressbar und einen Tasten-Hinweis unten in der Mitte des Bildschirms, jeweils im Look von Cloud Roleplay und von CloudPVP. Dazu zeigt sie Benachrichtigungen am linken Rand und Ansagen an alle oben in der Mitte. Jedes D.I-Store Script nutzt beides, sobald die Resource läuft, und deine eigenen Scripts rufen sie mit einem Export auf.

## Funktionen

- Eine Progressbar in drei Looks: die Leiste von Cloud Roleplay mit Hexagon-Icon, dieselbe Leiste ohne Hexagon und die Leiste von CloudPVP mit Stoppuhr, Kästchen, die sich fließend füllen, und der Prozentzahl daneben.
- Ein Tasten-Hinweis in zwei Looks: das CloudPVP-Hexagon mit Umriss, der Taste darin und dem Text darunter, und eine Cloud-Roleplay-Variante mit dem gefüllten Hexagon. Aus `[E] Tür öffnen` werden von selbst die Taste `E` und der Text.
- Ein Hinweis ohne Taste, zum Beispiel "Das brauchst du hier: Axt", zeigt ein Icon im Hexagon.
- Eine Umrandung um das, wozu der Hinweis gehört: den Geldautomaten, die Zapfsäule, die Pflanze, die Tür oder das Auto, an dem du arbeitest. Sie lässt sich ausschalten, Farbe und Stil wählst du selbst.
- Dein eigenes Interaktionssystem: solange di_interact installiert ist, nutzt jedes D.I-Store Script auf `'auto'` die Taste E mit diesem Hinweis und der Umrandung statt des Targets (ox_target). Umgestellt wird das mit [`Config.Interaction`](../di_core/configuration.md#interaktion) von di_core.
- Benachrichtigungen in vier Arten (Info, Erfolg, Warnung, Fehler): eine dunkle Karte mit dem Hexagon ihrer Art, Titel, Text und einem kleinen Ring, der sich leert, solange sie steht. Bis zu fünf stapeln sich am linken Rand über der Karte.
- Eine Ansage an alle: eine Karte oben in der Mitte mit Megafon-Hexagon, zum Beispiel für einen Neustart. Eine neue ersetzt die alte.
- Die Leiste nimmt die Optionen von ox_libs `progressBar`: Dauer, Text, Abbrechen-Taste, Animation oder Szenario, Props in der Hand und die Steuerung, die sie sperrt.
- Hinweis und Leiste teilen sich eine Spalte. Zeigen beide, steht der Hinweis über der Leiste, und beide öffnen und schließen mit einer kurzen Animation.
- Looks, Akzentfarbe, Icon, Positionen, Größen, Zeiten und Abbrechen-Taste stellst du in der `config.lua` ein.
- Jede Größe richtet sich nach der Höhe des Spielfensters, das Bild ist also bei jeder Auflösung gleich.
- Keine Voraussetzungen: Die Resource läuft auf jedem Server, mit oder ohne Framework. Englisch und Deutsch sind dabei.

## Voraussetzungen

Für die Resource selbst keine. Damit D.I-Store Scripts sie von selbst nutzen: [di_core](../di_core/README.md) 0.7.0 oder neuer.

## Installation

1. Lege die Resource in deinen `resources`-Ordner. Behalte den Ordnernamen `di_interact`: Die Exports nutzen ihn.
2. Starte sie in deiner `server.cfg`. Die Stelle in der Datei spielt keine Rolle:

```bash
ensure di_interact
```

3. Starte deinen Server neu.

D.I-Store Scripts finden sie über di_core. Dort stehen `Config.UI.notify`, `Config.UI.progress` und `Config.UI.textUI` von Haus aus auf `'auto'`: di_interact, solange es läuft, sonst ox_lib. Ist die `config.lua` deines di_core älter und steht dort noch `'ox_lib'`, stelle sie auf `'auto'` (siehe [UI-Provider](../di_core/ui-providers.md)).

> [!NOTE]
> Diese Dateien bleiben bearbeitbar, wenn die Resource escrowed ist: `config.lua` und `locales/*.lua`.

## Schnellstart

1. Starte die Resource und verbinde dich mit deinem Server.
2. Geh zu einem Ort eines D.I-Store Scripts, der einen Hinweis zeigt, zum Beispiel zu einem Spot von Farming im Tasten-Modus. Das Hexagon mit der Taste erscheint unten in der Mitte.
3. Drück die Taste: Die Progressbar des Scripts läuft im eingestellten Look.

Zum Ausprobieren ohne anderes Script, in einem eigenen Client-Script:

```lua
exports.di_interact:ShowPrompt('[E] Tür öffnen')
local done = exports.di_interact:Progress({ duration = 5000, label = 'Öffne', canCancel = true })
exports.di_interact:HidePrompt()
exports.di_interact:Notify('Das Tor ist offen.', 'success', 5000, 'Garage')
```

Eine Ansage an alle kommt aus einem Server-Script:

```lua
TriggerClientEvent('di_interact:client:announce', -1, 'Server', 'Neustart in 10 Minuten.', 15000)
```

## Seiten

- [Konfiguration](./configuration.md): die Looks, Farbe, Icon, Positionen, die Abbrechen-Taste, die Umrandung, die Benachrichtigungen und die Ansage.
- [Exports](./exports.md): Hinweis, Umrandung, Progressbar, Benachrichtigungen und Ansagen aus deinen eigenen Scripts, und wie di_core sie nutzt.
