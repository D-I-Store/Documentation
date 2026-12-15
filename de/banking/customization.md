---
order: 3
---

# Anpassung

Ändere die Texte, füge eine Sprache hinzu, hänge deinen eigenen Code in Banking ein und ändere das Bank-Fenster. Alles hier bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Was bearbeitbar bleibt

| Datei | Inhalt |
|-------|--------|
| `config.lua` | Jede Einstellung. |
| `locales/*.lua` | Die Texte, eine Datei pro Sprache, im Spiel und im Bank-Fenster. |
| `server/open.lua` | Server-Hooks: zusätzliche Regeln, bevor die Bank öffnet oder Geld bewegt wird, ein Callback pro Transaktion, die Todesprüfung. |
| `client/open.lua` | Client-Hooks: eine zusätzliche Regel, bevor die Bank öffnet, die Todesprüfung, der Fortschrittsbalken beim Öffnen, der Hinweis, Callbacks beim Öffnen und Schließen. |
| `html/`, `web/` | Das Bank-Fenster und sein Quellcode. |

## Sprachen

Englisch und Deutsch liegen dem Script bei. `Config.Locale = 'auto'` folgt di_core. So gilt eine Einstellung dort für jedes Script von D.I-Store. Ein fester Code setzt die Sprache nur für die Bank.

### Sprache hinzufügen

1. Kopiere `locales/en.lua` und benenne die Kopie nach dem Sprachcode, zum Beispiel `locales/fr.lua`.
2. Ändere in der Kopie `Locales.en` in `Locales.fr` und übersetze die Texte auf der rechten Seite.
3. Setze `Config.Locale = 'fr'` in `config.lua`, oder in der `config.lua` von di_core für alle Scripts.
4. Starte `di_banking` neu.

Behalte jedes `%s`: Es wird durch einen Betrag, eine Bank-ID oder einen Namen ersetzt. Ein Text, den du weglässt, erscheint auf Englisch. Das Bank-Fenster nimmt seine Texte aus derselben Datei, in `html/` gibt es also nichts zu übersetzen.

Der Server schreibt die Zeilen des Verlaufs, wenn das Fenster öffnet, in der Sprache aus `Config.Locale`. Jeder Spieler sieht sie in dieser Sprache, und eine Änderung ändert auch die alten Zeilen.

## Server-Hooks

`server/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `Open.CanUseBank(src, point)` | Bevor die Bank öffnet, nach jeder eingebauten Prüfung. `point` ist `{ kind = 'atm', position }` oder `{ kind = 'branch', id }`. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.CanMoveMoney(src, action, amount, target)` | Vor einer Einzahlung, Auszahlung oder Überweisung. `action` ist `'deposit'`, `'withdraw'` oder `'transfer'`. `target` ist bei einer Überweisung die Server-ID des Empfängers. Gib `false` und eine Meldung zurück, um abzulehnen. |
| `Open.OnTransaction(src, data)` | Nachdem Geld bewegt wurde, für deine Logs oder einen Discord-Webhook. `data` enthält `action`, `amount`, `bankId` und bei einer Überweisung `targetSrc` und `targetBankId`. |
| `Open.IsDead(src)` | Ob der Spieler als tot oder am Boden gilt. Standardmäßig prüft der Hook die Gesundheit des Peds, die Todes-Metadaten von Qbox (`isdead`, `inlaststand`) und die State Bags `isDead` / `dead`. Nutzt dein Death-Script eine andere Prüfung, ergänze sie hier und in `OpenClient.IsDead`. |

Beispiel: nachts keine Bank.

```lua
function Open.CanUseBank(src, point)
    local hour = os.date('*t').hour
    if hour < 6 then return false, 'The bank is closed until 6 am.' end
    return true
end
```

## Client-Hooks

`client/open.lua`:

| Hook | Wann er läuft |
|------|---------------|
| `OpenClient.CanOpenBank(kind)` | Bevor die Bank öffnet. Gib `false` zurück, um sie zu sperren, zum Beispiel in Handschellen. |
| `OpenClient.IsDead()` | Ob der Spieler als tot oder am Boden gilt. Dann öffnet die Bank nicht, noch bevor eine Animation läuft, und ein offenes Fenster schließt. Dieselben Prüfungen wie `Open.IsDead` auf dem Server: Ändere beide zusammen. |
| `OpenClient.Progress(options)` | Der kurze Balken vor dem Fenster ([Öffnungsanimation](./configuration.md#öffnungsanimation)). Nutzt standardmäßig den Fortschrittsbalken von di_core. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | Der Hinweis `[E] Geldautomat benutzen` im Tasten-Modus. `entity` ist das, wozu der Hinweis gehört (di_interact umrandet es), oder `nil`. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | Das Fenster wurde geöffnet oder geschlossen, zum Beispiel um dein HUD so lange auszublenden. `OnClose` läuft auch, wenn `di_banking` stoppt, während das Fenster offen ist. |

## Server-Exports

```lua
-- Die Bank-ID des Spielers als "XXX XXXX" (wird bei der ersten Nutzung angelegt).
local bankId = exports.di_banking:GetBankId(source)

-- Eine Zeile im Verlauf des Spielers, z. B. nachdem dein Shop die Karte belastet hat.
-- Negativ = bezahlt. Es bewegt kein Geld: Buche zuerst mit di_core ab.
if DI.RemoveMoney(source, 'bank', 250, 'clothing store') then
    exports.di_banking:AddHistory(source, -250, 'Clothing store')
end

-- Ob der Spieler das Bank-Fenster offen hat.
exports.di_banking:IsBankOpen(source)

-- Löscht die Bank-ID und den Verlauf eines Charakters, z. B. wenn dein Charakter-Script den
-- Charakter löscht. Erwartet den Identifier des Charakters (DI.GetIdentifier: Qbox
-- Citizen-ID, ESX char1:license). Die nächste Nutzung legt eine neue Bank-ID an. Gibt true zurück, wenn
-- es geklappt hat.
exports.di_banking:ResetAccount(identifier)
```

Auf ESX und Qbox brauchst du `ResetAccount` für gelöschte Charaktere nicht. Siehe [Gelöschte Charaktere](./configuration.md#gelöschte-charaktere).

## Client-Exports

```lua
exports.di_banking:IsBankOpen()  -- ob das Fenster offen ist
exports.di_banking:CloseBank()   -- schließt es
```

## Das Bank-Fenster

Das Fenster ist eine kleine Vue-App. `html/` enthält die gebauten Dateien, die das Spiel lädt, `web/` den Quellcode. Der Name, die Akzentfarbe, die Währung und die Schnellbeträge kommen aus `config.lua`, die meisten Änderungen brauchen also keinen neuen Build.

Um das Fenster selbst zu ändern:

```bash
cd web
pnpm install
pnpm build
```

Der Build schreibt `html/` neu. `pnpm dev` öffnet das Fenster mit Beispieldaten in einem normalen Browser. So arbeitest du ohne das Spiel am Aussehen.
