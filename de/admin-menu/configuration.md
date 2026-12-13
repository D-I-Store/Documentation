---
order: 2
---

# Konfiguration

Alles wird in der `config.lua` eingestellt. Die Datei bleibt bearbeitbar, auch wenn die Ressource per Escrow geschützt ist.

## Allgemein

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Locale` | `'auto'` | Die Sprache. `'auto'` übernimmt die Sprache von di_core. Oder der Code einer Datei in `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Schreibt in die Konsole, was das Menü tut. |
| `Config.Open.command` | `'admin'` | Der Chatbefehl. `false` für keinen. |
| `Config.Open.key` | `'F9'` | Die Standardtaste. `false` für keine. Spieler ändern sie in der Tastenbelegung des Spiels. |
| `Config.Dim` | `true` | Dunkelt das Spiel hinter dem Menü ab. |
| `Config.MaxRows` | `200` | Listen zeigen höchstens so viele Zeilen. Die Suche grenzt sie ein. |

## Teamränge

`Config.Ranks` listet die Ränge deines Teams, den niedrigsten zuerst. `id` ist, was Config, Datenbank und Ace benutzen; `label` ist, was das Menü zeigt. Die Stufe eines Rangs ist sein Platz in der Liste.

```lua
Config.Ranks = {
    { id = 'helper', label = 'Helper' },
    { id = 'supporter', label = 'Supporter' },
    { id = 'administrator', label = 'Administrator' },
    { id = 'manager', label = 'Manager' },
    { id = 'owner', label = 'Owner' },
}
```

Ein Spieler bekommt einen Rang auf vier Wegen. Der höchste zählt:

| Weg | Wie |
|-----|-----|
| `Config.GroupRanks` | Die Teamgruppen, die dein Framework schon hat: die Gruppe eines Spielers auf ESX, die Aces `admin`, `mod` und `support` auf Qbox. Siehe unten. |
| `ServerConfig.Staff` | Eine feste Liste in der `config_server.lua`: ein beliebiger Identifier des Spielers und die Rang-ID. Die Datei erreicht nie das Spiel eines Spielers, die Identifier deines Teams bleiben also auf dem Server. |
| Das Menü | **Rang setzen** auf der Seite eines Spielers. Er wird in der Datenbank gehalten. |
| Ein Ace | `di_admin.rank.<id>`, zum Beispiel `add_ace group.admin di_admin.rank.administrator allow` in der `server.cfg`. |

```lua
-- config_server.lua
ServerConfig.Staff = {
    ['license:0123456789abcdef0123456789abcdef01234567'] = 'owner',
    ['discord:123456789012345678'] = 'manager',
}
```

### Ränge aus ESX und Qbox

Das Team, das dein Server schon hat, ist das Team des Menüs, ohne Einrichtung:

```lua
Config.GroupRanks = {
    esx = { superadmin = 'owner', admin = 'owner', mod = 'supporter' },
    qbox = { admin = 'owner', mod = 'supporter', support = 'helper' },
}
```

| Framework | Was gelesen wird | Standard |
|-----------|------------------|----------|
| ESX | Die Gruppe des Spielers, gesetzt mit `/setgroup` und gespeichert in der Spalte `group` von `users`. | `superadmin` und `admin` sind Owner, `mod` ist Supporter. |
| Qbox | Die Aces aus der `permissions.cfg` von Qbox: `group.admin` hat `admin`, `group.mod` hat `mod`, `group.support` hat `support`. | `admin` ist Owner, `mod` ist Supporter, `support` ist Helper. |

Links steht die Gruppe oder der Ace, rechts die ID eines Rangs aus `Config.Ranks`. Eine eigene Gruppe ist eine weitere Zeile, und `false` statt eines Rangs gibt einer Gruppe keinen Rang. Eine geänderte Gruppe zählt nach wenigen Sekunden, niemand muss neu verbinden.

Mit der `server.cfg`, die beide Frameworks mitliefern, kann ein Admin jeden Befehl des Servers ausführen, auch die, die Gruppen vergeben. Deshalb ist ein Admin im Standard Owner. Wenn du Admins hier einen niedrigeren Rang gibst, nimm `group.admin` in deiner `server.cfg` auch `command` weg, sonst gilt der niedrigere Rang nur im Menü.

`Config.AdminRank` (Standard `'owner'`) ist der Rang eines di_core-Admins, dessen Gruppe keine Zeile in `Config.GroupRanks` hat: jeder Admin eines Standalone-Servers oder jemand, der nur über den Ace aus `Config.AdminAce` von di_core Admin ist. `false`: Admins bekommen auf diesem Weg keinen Rang.

Auf ESX ist die Gruppe eines Spielers erst bekannt, wenn sein Charakter geladen ist. Solange der Server gesperrt ist, kommt ein Teammitglied beim Verbinden mit dem Rang hinein, den sein Account bei seinem letzten Besuch hatte.

Ein Teammitglied vergibt die Ränge unter seinem eigenen. Nur der höchste Rang kann den höchsten Rang vergeben. Ein Rang aus einer Gruppe, aus `ServerConfig.Staff` oder aus einem Ace lässt sich im Menü nicht wegnehmen: Ändere die Gruppe, die Config oder den Ace.

Mit `Config.ProtectStaff = true` (dem Standard) kann ein Teammitglied diese Aktionen nicht auf ein anderes Mitglied mit gleichem oder höherem Rang anwenden: Bannen, Kicken, Verwarnen, Einfrieren, Herholen, Rang, Dimension, Fraktionssperre, Geld, Gegenstände, Job, Leben, Stumm, Jail, Fahrzeug geben, Screenshot, das Inventar und jede Kachel der Fun-Zeile. Einen Spieler in eine Fraktion aufnehmen und ein Mitglied auf der Fraktionsseite entfernen folgen derselben Regel.

Die Regel gilt auch für ein Mitglied, das nicht auf dem Server ist. Das Menü merkt sich den Rang, den ein Account bei seinem letzten Besuch hatte, ein Rang aus einem Ace, aus di_core oder über eine Discord-ID schützt also auch in der Abwesenheit. Niemand kann einen Bann, eine Verwarnung, eine Fraktionssperre oder eine Jail-Zeit aufheben, die er selbst bekommen hat.

## Seiten

`Config.Pages` nennt den niedrigsten Rang, der eine Seite sieht. `false` schaltet eine Seite für alle ab.

```lua
Config.Pages = {
    dashboard = 'helper',
    players = 'helper',
    tools = 'helper',
    vehicles = 'supporter',
    houses = false,
    warehouses = false,
    factions = 'administrator',
    team = 'helper',
    tickets = 'helper',
    reports = 'helper',
    sanctions = 'administrator',
    logs = 'manager',
    resources = 'owner',
}
```

Häuser und Lagerhallen sind aus: Sie zeigen, was die Hooks `Open.Properties` und `Open.PropertyAction` für dein Haus-Skript zurückgeben, siehe [Anpassung](./customization.md#häuser-und-lagerhallen).

## Berechtigungen

`Config.Permissions` nennt den niedrigsten Rang, der etwas tun darf. `false`: Niemand darf es, und das Menü blendet es aus.

| Schlüssel | Standard | Was er erlaubt |
|-----------|----------|----------------|
| `ban` | `administrator` | Einen Spieler bannen. |
| `kick` | `supporter` | Einen Spieler kicken. |
| `warn` | `helper` | Einen Spieler verwarnen. |
| `freeze` | `supporter` | Einen Spieler einfrieren und auftauen. |
| `spectate` | `helper` | Einen Spieler beobachten. |
| `goto` | `helper` | Zu einem Spieler gehen (auch aus einem Ticket und einem Report). |
| `get` | `supporter` | Einen Spieler herholen. |
| `revive` | `supporter` | Einen Spieler beleben. |
| `rank` | `owner` | Teamränge setzen und wegnehmen. |
| `message` | `helper` | Einem Spieler eine Nachricht senden. |
| `dimension` | `administrator` | Einen Spieler in einen anderen Routing Bucket setzen. |
| `factionblock` | `administrator` | Einen Spieler für Fraktionen sperren. |
| `money`, `item`, `job` | `manager`, `manager`, `administrator` | Geld geben, abziehen oder setzen, Gegenstände geben oder nehmen, den Job (oder die Gang) setzen. |
| `offline` | `administrator` | Die Liste der Offline-Spieler und die Aktionen für sie. |
| `notes`, `noteRemove` | `helper`, `administrator` | Notizen zu einem Spieler lesen und schreiben, und die Notizen anderer entfernen. |
| `inventory`, `screenshot`, `health`, `needs`, `mute` | `administrator`, `supporter`, `administrator`, `supporter`, `supporter` | Die "weiteren Aktionen" auf der Seite eines Spielers: ins Inventar schauen, einen Screenshot machen, Leben und Rüstung setzen, Hunger und Durst auffüllen, stummschalten. |
| `jail`, `unjail` | `supporter`, `supporter` | Einen Spieler ins Admin-Jail stecken und wieder freilassen (auch auf der Sanktionsseite). |
| `givecar` | `manager` | Einem Spieler dauerhaft ein Fahrzeug geben. |
| `history` | `supporter` | Die Historie eines Accounts und seine verknüpften Accounts. |
| `ped`, `ragdoll`, `launch`, `fire`, `explode`, `drunk`, `cage`, `tires`, `eject` | jeweils `administrator` | Die Spaß-Reihe auf der Seite eines Spielers, ein Recht pro Kachel. |
| `unban`, `unwarn`, `unblock` | `manager`, `administrator`, `administrator` | Die Befehle, die einen Bann, eine Verwarnung und eine Fraktionssperre aufheben. |
| `restart`, `announce` | `owner`, `manager` | Den Server neustarten (und den Countdown abbrechen), eine Ankündigung senden. |
| `kickAll`, `reviveAll`, `clearVehicles`, `clearChat`, `lockServer` | `owner`, `manager`, `manager`, `supporter`, `owner` | Die weiteren Server-Buttons des Dashboards. |
| `weather`, `time` | `administrator`, `administrator` | Das Wetter und die Tageszeit setzen. |
| `noclip`, `invisible`, `godmode`, `names`, `blips`, `heal` | `supporter`, `administrator`, `administrator`, `helper`, `supporter`, `supporter` | Die Werkzeuge der Werkzeugseite. |
| `waypoint`, `teleport`, `coords` | `supporter`, `supporter`, `helper` | Zur Kartenmarkierung springen; zu Koordinaten, zu einem Ort und zurück teleportieren; die eigene Position kopieren. Die Markierung lässt sich überall setzen, `waypoint` bringt ein Mitglied also schon an jeden Ort. |
| `vehicleSpawn`, `vehicleRepair`, `vehicleFlip`, `vehicleTune`, `vehiclePlate`, `vehicleDelete` | `administrator`, `supporter`, `supporter`, `administrator`, `administrator`, `supporter` | Die Fahrzeug-Werkzeuge der Werkzeugseite. |
| `cleanup` | `administrator` | Fahrzeuge, Peds und Objekte um dich herum löschen. Dazu gehört auch, was andere Skripte dort platziert haben (ein Shop-Ped, ein Prop), gib das Recht also nur Rängen, denen du vertraust. |
| `resources` | `owner` | Eine Ressource starten, stoppen und neu starten. |
| `teamChat` | `helper` | Den Teamchat lesen und schreiben. |
| `vehicleInventory`, `vehicleGoto`, `vehicleGet`, `vehiclePark` | `administrator`, `supporter`, `supporter`, `supporter` | Das Menü eines Fahrzeugs. |
| `propertyStorage`, `propertyGoto`, `propertyRemove` | `administrator`, `supporter`, `manager` | Das Menü eines Hauses oder einer Lagerhalle. |
| `factionStorage`, `factionMembers`, `factionKick`, `factionAdd` | `administrator`, `administrator`, `manager`, `manager` | Das Menü einer Fraktion, das Entfernen eines Mitglieds und das Aufnehmen eines Spielers in die Fraktion. |
| `removeItems` | `manager` | Gegenstände aus einem Kofferraum oder Lager nehmen. |
| `ticketClose`, `ticketDelete` | `helper`, `manager` | Ein Ticket schließen und löschen. |
| `reportRemove` | `supporter` | Einen Report entfernen. |

## Dashboard

`Config.Dashboard` listet die Zahlen des Dashboards in ihrer Reihenfolge, drei in einer Reihe. Nimm heraus, was du nicht willst.

| Schlüssel | Zahl |
|-----------|------|
| `registered` | Charaktere in der Datenbank (Standalone: Accounts, die das Menü gesehen hat). |
| `online` | Spieler auf dem Server. |
| `money` | Bargeld und Bank aller Charaktere. |
| `team` | Teammitglieder online. |
| `factionMembers` | Spieler online in einer Fraktion. |
| `state` | Spieler online in einem der Jobs aus `Config.Factions.state`. |
| `civilians` | Spieler online ohne Fraktion. |
| `vehicles` | Fahrzeuge der Spieler. |
| `tickets` | Tickets, die warten oder offen sind. |
| `reports` | Reports. |
| `bans` | Aktive Banns. |
| `warns` | Aktive Verwarnungen. |

Deine eigenen Zahlen kommen aus dem Hook `Open.DashboardTiles`, siehe [Anpassung](./customization.md#eigene-zahlen-und-werte).

## Spielerseite

`Config.PlayerInfo` listet die Werte der Seite eines Spielers in ihrer Reihenfolge, zwei in einer Reihe: `name`, `id`, `bank`, `cash`, `vehicles`, `ping`, `faction`, `rank` (der Rang in der Fraktion), `gang` (Qbox), `teamRank`, `character` (der Identifier des Charakters), `account` (der FiveM-Name) und `lastLogin`. Deine eigenen Werte kommen aus dem Hook `Open.PlayerInfo`.

## Fraktionen

`Config.Factions` legt fest, welche Jobs als Fraktionen zählen. Die Fraktionsübersicht listet sie, und eine Fraktionssperre hält einen Spieler aus ihnen heraus.

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `jobs` | `'all'` | `'all'` oder eine Liste von Jobnamen: `{ 'police', 'ambulance', 'mechanic' }`. |
| `ignore` | `{ 'unemployed' }` | Jobnamen, die nie eine Fraktion sind. |
| `gangs` | `true` | Die Gangs von Qbox zählen ebenfalls als Fraktionen. |
| `state` | `{ 'police', 'sheriff', 'ambulance' }` | Die Jobs, die im Dashboard als "Staatsmitglieder" gezählt werden. |
| `fallback` | `{ job = 'unemployed', grade = 0 }` | Der Job eines Spielers, der aus einer Fraktion genommen wird. |
| `gangFallback` | `{ gang = 'none', grade = 0 }` | Dasselbe für eine Gang. |

## Lager

Der Kofferraum eines Fahrzeugs braucht keine Einstellung. Für das Lager einer Fraktion, eines Hauses oder einer Lagerhalle hält `Config.Storages` die Inventar-ID von di_inventory oder ox_inventory. `%s` wird durch den Fraktionsnamen (`police`) oder die ID des Hauses oder der Lagerhalle ersetzt. `false` (der Standard für alle drei) blendet den Menüeintrag aus.

```lua
Config.Storages = {
    faction = 'stash_%s',   -- das Lager der Polizei ist dann 'stash_police'
    house = false,
    warehouse = false,
}
```

Ein anderes Inventar: siehe die Lager-Hooks in der [Anpassung](./customization.md#kofferräume-und-lager).

## Banns, Verwarnungen und Fraktionssperren

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Punish.units` | `{ 'min', 'hour', 'day' }` | Die Zeiteinheiten, die ein Bann oder eine Sperre anbietet. |
| `Config.Punish.identifiers` | license, license2, discord, fivem, steam, xbl, live | Die Identifier, an die ein Bann gebunden ist. Ein Spieler, der mit einem davon zurückkommt, wird abgewiesen. |
| `Config.Punish.tokens` | `true` | Bindet einen Bann auch an die Hardware-Tokens des Computers des Spielers. |
| `Config.Punish.warnDays` | `30` | Eine Verwarnung bleibt so viele Tage aktiv. `0`: für immer. |
| `Config.Punish.commands` | `unban`, `unwarn`, `unblock` | Die Befehle, die einen Bann, eine Verwarnung und eine Sperre aufheben. `false` für keinen. |
| `Config.Punish.templates` | drei für einen Bann, zwei für eine Verwarnung, eine für einen Kick | Womit sich die Dialoge für Bann, Verwarnung und Kick selbst ausfüllen. Eine leere Liste: Dieser Dialog hat kein Vorlagenfeld. |

Eine Vorlage ist ein Name und ein Grund. Eine Bann-Vorlage nennt außerdem ihre Dauer oder `permanent = true`:

```lua
templates = {
    ban = {
        { label = 'Cheating', reason = 'Cheating or use of forbidden programs', permanent = true },
        { label = 'Random deathmatch', reason = 'Killing without a roleplay reason (RDM)', amount = 3, unit = 'day' },
    },
    warn = {
        { label = 'Fail RP', reason = 'Behaviour that breaks the roleplay' },
    },
    kick = {},   -- kein Vorlagenfeld im Kick-Dialog
},
```

Die mitgelieferten Vorlagen sind ein kleines Beispiel auf Englisch. Ersetze sie durch die Regeln deines Servers.

Das Log nennt die ID jedes Banns, jeder Verwarnung und jeder Sperre (`#12`). `/unban 12` hebt Bann 12 auf. Die Befehle funktionieren auch in der Serverkonsole.

## Tickets und Reports

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Tickets.command` | `'ticket'` | Der Befehl der Spieler. `false`: keine Tickets. |
| `Config.Tickets.cooldown` | `60` | Sekunden, die ein Spieler bis zum nächsten Ticket wartet. |
| `Config.Tickets.maxLength` | `500` | Zeichen einer Nachricht. |
| `Config.Tickets.maxLines` | `200` | Wie viele Zeilen ein Spieler in ein Ticket schreiben kann. Ein volles Ticket wird geschlossen und ein neues geöffnet. |
| `Config.Tickets.keepDays` | `30` | Geschlossene Tickets, die älter sind, werden gelöscht. `0`: nie. |
| `Config.Reports.command` | `'report'` | Der Befehl der Spieler. `false`: keine Reports. |
| `Config.Reports.cooldown` | `60` | Sekunden, die ein Spieler bis zum nächsten Report wartet. |
| `Config.Reports.maxLength` | `300` | Zeichen eines Reports. |
| `Config.Reports.keepDays` | `14` | Reports, die älter sind, werden gelöscht. `0`: nie. |
| `Config.Reports.radius` | `50.0` | Wie nah ein Spieler stehen muss, um in einem Report gelistet zu werden. |

## Logs

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Logs.types` | disconnect, connect, kill, death, command, ban, kick, warn, admin, item, jail | Die Arten der Einträge, in der Reihenfolge des Filters. Eine Art, die du herausnimmst, wird weder geschrieben noch gezeigt. |
| `Config.Logs.keepDays` | `30` | Einträge, die älter sind, werden gelöscht. `0`: nie. |
| `Config.Logs.perPage` | `30` | Zeilen, die die Seite auf einmal lädt. |

Das Menü schreibt `connect`, `disconnect`, `kill`, `death`, `ban`, `kick`, `warn`, `admin`, `item` und `jail` (sein eigenes Admin-Jail) selbst. `command` (und eigene Arten) schreiben andere Skripte über den [Export](./customization.md#exports). Ein Polizei-Skript kann seine `jail`-Einträge auf demselben Weg schreiben.

## Neustart

**Server neustarten** im Dashboard warnt jeden Spieler, zählt herunter, ruft den Hook `Open.Restart` auf, kickt die Spieler und führt einen Konsolenbefehl aus.

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Restart.seconds` | `60` | Der Countdown. |
| `Config.Restart.command` | `'quit'` | Der Konsolenbefehl. `quit` stoppt den Server; txAdmin oder das Panel deines Hosters startet ihn wieder. `false`: Nichts wird ausgeführt. |
| `Config.Restart.schedule` | `{}` | Neustarts zu festen Uhrzeiten, in der Zeit des Servers: `{ '06:00', '18:00' }`. Leer: keine. |
| `Config.Restart.scheduleWarn` | `600` | Wie viele Sekunden vor einer solchen Uhrzeit der Countdown beginnt. |

Ein geplanter Neustart läuft wie einer aus dem Dashboard: Die Spieler werden gewarnt (zu Beginn, alle fünf Minuten, in den letzten fünf jede Minute, dann bei 30, 10 und 5 Sekunden), und ein Teammitglied kann ihn im Dashboard abbrechen. Plane denselben Neustart nicht zusätzlich in txAdmin.

Die Ressource braucht das Recht, den Befehl auszuführen:

```bash
add_ace resource.di_admin command.quit allow
```

## Wiederkehrende Ankündigungen

Texte, die jeder Spieler immer wieder liest, einer nach dem anderen.

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Announcements.every` | `30` | Minuten zwischen zwei Texten. |
| `Config.Announcements.messages` | `{}` | Die Texte. Leer: keine. |

```lua
Config.Announcements = {
    every = 30,
    messages = {
        'Lies die Regeln in unserem Discord.',
        'Einen Fehler gefunden? Schreib /report.',
    },
}
```

## Serververwaltung

Die weiteren Server-Buttons des Dashboards brauchen keine Einrichtung. Eine Einstellung gehört zu ihnen:

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Server.kickAllKeepsTeam` | `true` | **Alle Spieler kicken** lässt das Team auf dem Server. `false`: Jeder außer dem Mitglied, das den Button gedrückt hat, wird gekickt. |

Die Sperre des Servers liegt im eigenen Speicher der Ressource, ein gesperrter Server ist also auch nach einem Neustart noch gesperrt. Ein Spieler mit einem Teamrang aus `ServerConfig.Staff`, dem Menü oder einem Ace kommt immer hinein. Den Text, den ein ausgesperrter Spieler liest, findest du als `lock_message` in den Sprachdateien.

## Werkzeuge

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Tools.noclipKey` | `''` | Die Standardtaste für Noclip. Leer: keine. Jedes Teammitglied kann sich in den Tasteneinstellungen des Spiels (FiveM) eine eigene Taste setzen. |
| `Config.Tools.noclipInvisible` | `true` | Ein Teammitglied im Noclip wird von anderen Spielern nicht gesehen. |
| `Config.Tools.noclipSpeeds` | `5, 15, 40, 90, 180` | Die Geschwindigkeiten, durch die das Mausrad schaltet, in Metern pro Sekunde. |
| `Config.Tools.namesDistance` | `60.0` | Wie nah ein Spieler sein muss, damit sein Name erscheint, in Metern. |
| `Config.Tools.places` | sieben Orte der Karte | Die Orte, die der Teleport-Dialog anbietet: `{ label = 'Legion Square', coords = vec4(195.2, -933.8, 30.7, 144.0) }`. |
| `Config.Tools.cleanupMaxRadius` | `300` | **Aufräumen** löscht höchstens so weit um das Teammitglied herum, in Metern. |

Ein gespawntes Fahrzeug bekommt seine Schlüssel über den Hook `Open.GiveKeys`, siehe [Anpassung](./customization.md#das-menü-selbst).

## Admin-Dienst

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Duty.enabled` | `true` | `false`: Es gibt keinen Dienst, und die Werkzeuge gehen immer. |
| `Config.Duty.command` | `'aduty'` | Der Chat-Befehl, der den Dienst umschaltet. `false` für keinen. |
| `Config.Duty.needsDuty` | `true` | Die Werkzeugseite (Noclip, Teleport, Fahrzeug-Werkzeuge, Aufräumen ...) geht nur im Dienst. `false`: Der Dienst zeigt nur das Schild und schreibt ins Log. |
| `Config.Duty.tag` | `true` | Andere Spieler sehen ein Schild über dem Kopf eines Mitglieds im Dienst. |
| `Config.Duty.tagFormat` | `'[%s]'` | Was auf dem Schild steht. `%s` ist der Rang. |
| `Config.Duty.tagDistance` | `25.0` | Wie nah ein Spieler sein muss, um das Schild zu sehen, in Metern. |

Wer den Dienst beendet, bei dem gehen Noclip, Godmode und die anderen Werkzeuge aus. Der Dienst endet, wenn das Teammitglied den Server verlässt. Die Aktionen auf der Seite eines Spielers, die Tickets und die anderen Seiten gehen auch außerhalb des Dienstes. Für ein Dienst-Outfit oder eine Nachricht in deinem Discord gibt es die Hooks `Open.Duty` und `OpenClient.Duty`, siehe [Anpassung](./customization.md#das-menü-selbst).

## Spaß

Die Spaß-Reihe auf der Seite eines Spielers.

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Fun.enabled` | `true` | `false`: Die Reihe ist für alle weg. |
| `Config.Fun.peds` | sechzehn Modelle | Die Modelle, die der Ped-Dialog anbietet. Jeder andere Modellname lässt sich tippen. |
| `Config.Fun.drunkSeconds` | `60` | Wie lange ein Spieler betrunken bleibt. |
| `Config.Fun.fireSeconds` | `6` | Wie lange ein Spieler brennt. |
| `Config.Fun.cageSeconds` | `60` | Wie lange der Käfig stehen bleibt. |
| `Config.Fun.cageModel` | `'prop_gold_cont_01'` | Das Prop, das der Käfig ist. |
| `Config.Fun.explosionType` | `0` | Die Art der Explosion, eine Zahl des Spiels (`0` Granate, `2` Haftbombe). Nimm eine, die dein Anticheat nicht bestraft. |

Jede Kachel hat ihr eigenes Recht, ein Rang kann also den Ped-Wechsel bekommen, ohne die Explosion. Die Explosion verletzt niemanden, das Spiel meldet sie aber trotzdem als Explosion: Ein Anticheat, das Explosionen bestraft, braucht dafür eine Ausnahme, oder du setzt das Recht `explode` auf `false`. **Wieder eigener Charakter** holt das Aussehen über dein Kleidungs-Skript zurück, siehe den Hook `OpenClient.ResetPed` unter [Anpassung](./customization.md#client-hooks).

## Admin-Jail

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Jail.enabled` | `true` | `false`: kein Jail. Die Kachel und der Tab der Sanktionsseite sind weg. |
| `Config.Jail.coords` | der Hof des Bolingbroke-Gefängnisses | Wohin ein Spieler im Jail gebracht wird (ein `vec4`). |
| `Config.Jail.radius` | `40.0` | Ein Spieler im Jail, der sich weiter entfernt, wird zurückgebracht, in Metern. |
| `Config.Jail.release` | vor dem Gefängnis | Wohin der Spieler gebracht wird, wenn die Zeit um ist (ein `vec4`). |
| `Config.Jail.maxMinutes` | `1440` | Die längste Zeit, die ein Teammitglied geben kann. |

Der Spieler im Jail sieht die Restzeit. Sie läuft nur, solange er auf dem Server ist, und sie übersteht einen Relog: Wer geht, kommt wieder ins Jail zurück. Bei einem Spieler, der offline ist, beginnt die Zeit, wenn er beitritt. Hat deine Karte an dieser Stelle ein eigenes Gefängnis oder ein Interior, trag eigene Koordinaten ein.

## Screenshots

**Screenshot** auf der Seite eines Spielers braucht die Ressource screencapture oder screenshot-basic auf deinem Server. Ohne eine davon antwortet die Kachel, dass keine Screenshot-Ressource läuft.

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Screenshots.maxWidth`, `maxHeight` | `1280`, `720` | Die Größe des Bildes (nur screencapture). |

Um jeden Screenshot zusätzlich an Discord zu senden, trag eine Webhook-Adresse in `ServerConfig.Webhooks.screenshots` in `config_server.lua` ein (braucht screencapture), siehe [Discord-Webhooks](#discord-webhooks). Eine andere Screenshot-Ressource: der Hook `Open.Screenshot`.

## Ein Fahrzeug geben

**Fahrzeug** auf der Seite eines Spielers schreibt ein Fahrzeug in die Fahrzeugtabelle, die dein Server benutzt: die Tabelle von di_garage, von Qbox (qbx_vehicles) oder von ESX (`owned_vehicles`).

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Vehicles.garage` | `false` | Die Garage, in der das Fahrzeug steht (die ID, die dein Garagen-Skript benutzt). `false`: Mit di_garage wartet es kostenlos auf dem Abschlepphof, auf Qbox im Depot, und auf ESX ist es als eingeparkt markiert. |

Ein anderes Garagen-Skript: der Hook `Open.GiveVehicle`, siehe [Anpassung](./customization.md#fahrzeuge).

## Wetter und Uhrzeit

Die Buttons **Wetter** und **Uhrzeit** im Dashboard. `Config.World.weathers` listet die Wetterarten, die der Dialog anbietet.

- Mit **Renewed-Weathersync** gibt das Menü die Änderung dorthin weiter.
- Für ein anderes Wetter-Skript füllst du die Hooks `Open.SetWeather` und `Open.SetTime`, siehe [Anpassung](./customization.md#wetter-und-uhrzeit).
- Ohne einen Hook, der die Änderung übernimmt, hält das Menü Wetter und Uhrzeit selbst für alle Spieler gleich, ab dem Moment, in dem ein Teammitglied eines setzt. Der Dialog bietet dann **Automatisch** an, das gibt es wieder ab. Bei esx_weather sagt das Menü dem Skript, dass es solange pausieren soll.

## Ressourcen

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.Resources.protected` | `di_core`, `ox_lib`, `oxmysql` | Ressourcen, die die Seite nie stoppt oder neu startet. Das Admin-Menü selbst ist immer geschützt. |

## Teamchat und Notizen

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| `Config.TeamChat.command` | `'tc'` | Der Chatbefehl, der in den Teamchat schreibt (`/tc hallo`). `false`: keiner. |
| `Config.TeamChat.notify` | `true` | Ein Teammitglied, dessen Menü geschlossen ist, bekommt bei einer neuen Zeile eine Benachrichtigung. |
| `Config.TeamChat.maxLength` | `300` | Zeichen einer Zeile. |
| `Config.TeamChat.keepDays` | `30` | Ältere Zeilen werden gelöscht. `0`: nie. |
| `Config.Notes.maxLength` | `300` | Zeichen einer Notiz zu einem Spieler. |

## Discord-Webhooks

Jeder Eintrag der Log-Seite kann auch an Discord gehen. Die Adressen stehen in `config_server.lua`, einer Datei, die nur der Server liest. Trag eine Webhook-Adresse nie in `config.lua` ein: Diese Datei wird an das Spiel jedes Spielers geschickt.

```lua
ServerConfig.Webhooks = {
    all = 'https://discord.com/api/webhooks/...',   -- jeder Eintrag
    types = {
        ban = 'https://discord.com/api/webhooks/...',   -- ein eigener Kanal für Banns
        connect = false,                                -- wird nie gesendet
    },
    name = 'Admin Log',
    avatar = '',
    colors = { ban = 0xD23B1A, kick = 0xD78D1F },
}
```

| Einstellung | Bedeutung |
|-------------|-----------|
| `all` | Der Webhook, der jeden Eintrag bekommt. Leer: keiner. |
| `screenshots` | Der Webhook, der jeden Screenshot bekommt, den ein Teammitglied macht, siehe [Screenshots](#screenshots). Leer: keiner. |
| `types` | Ein eigener Webhook für eine Art von Eintrag (`ban`, `kick`, `warn`, `admin`, `item` ...). Er ersetzt `all` für diese Art. `false`: Diese Art wird nie gesendet. |
| `name`, `avatar` | Der Name und das Bild, unter dem die Nachrichten erscheinen. |
| `colors` | Die Farbe des Balkens an der Seite einer Nachricht, je Art. |

Die Adresse bekommst du in Discord: Kanaleinstellungen, Integrationen, Webhooks, Neuer Webhook, URL kopieren. Einträge werden gesammelt und zusammen gesendet, höchstens zehn in einer Nachricht alle zwei Sekunden, damit auch ein voller Server innerhalb der Grenzen von Discord bleibt. Ein Name oder Text eines Spielers kann nie jemanden anpingen.

## Limits

`Config.Security` begrenzt, wie viele Anfragen ein Spieler senden darf: `perSecond` (8) und `burst` (30), und wie viele fehlerhafte Anfragen (`invalidLimit`, 20) innerhalb von `invalidWindow` Sekunden (60), bevor ein Spieler so lange ignoriert wird.
