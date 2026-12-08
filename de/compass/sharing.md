---
order: 2
---

# Wer einen Ping sieht

Jeder Spieler sieht immer seine eigenen Pings. `Config.Audience` legt fest, wer sie sonst noch sieht.

Der Server liest die Einstellung, wenn der Ping gesetzt wird. Wer danach Job oder Gang wechselt, sieht die Pings, die er schon bekommen hat, weiter, bis sie ablaufen.

Der Server hält Job, Dienst und Gang jedes Spielers über die Events von di_core aktuell. So kostet ein Ping auch auf einem vollen Server fast nichts. Auf Standalone hat di_core keine Job-Events: Dort liest der Server die Jobs alle 10 Sekunden aus deinem eigenen System (`custom/server.lua` in di_core) und den Job des Absenders bei jedem Ping.

## Die Einstellungen

```lua
Config.Audience = {
    sameBucket = true,
    job = true,
    jobs = nil,
    ignoreJobs = { 'unemployed' },
    onDutyOnly = false,
    gang = true,
    ignoreGangs = { 'none' },
    radius = 0,
    everyone = false,
}
```

| Option | Bedeutung |
|--------|-----------|
| `sameBucket` | Nur Spieler im Routing Bucket (Dimension) des Absenders sehen den Ping. Lass es an, außer du weißt, warum nicht. |
| `job` | Spieler mit demselben Job sehen die Pings der anderen. |
| `jobs` | Nur diese Jobs teilen Pings, zum Beispiel `{ 'police', 'ambulance' }`. `nil` = jeder Job. |
| `ignoreJobs` | Diese Jobs teilen nie Pings. `unemployed` steht in der Liste, weil fast jeder ihn hat. |
| `onDutyOnly` | Mit `job`: nur solange beide Spieler im Dienst sind. |
| `gang` | Spieler in derselben Gang sehen die Pings der anderen (Qbox und QBCore; ESX hat keine Gangs). |
| `ignoreGangs` | Diese Gangs teilen nie Pings. `none` ist bei Qbox und QBCore „keine Gang“. |
| `radius` | Zusätzlich alle im Umkreis von so vielen Metern um den Absender. `0` = aus. Diese Spieler sind Fremde, siehe [Teammitglieder und Fremde](#teammitglieder-und-fremde). |
| `everyone` | Jeder Spieler auf dem Server sieht jeden Ping. Wer kein Teammitglied ist, ist ein Fremder. |

Alles, was du einschaltest, summiert sich. Ist alles aus, ist ein Ping eine persönliche Markierung, die nur ihr Besitzer sieht.

Nur Spieler mit geladenem Charakter bekommen Pings. Wer in der Charakterauswahl ist, sieht nichts.

## Beispiele

Nur Polizei und Rettungsdienst teilen Pings, und nur im Dienst:

```lua
Config.Audience = {
    sameBucket = true,
    job = true,
    jobs = { 'police', 'ambulance' },
    onDutyOnly = true,
    gang = false,
    radius = 0,
    everyone = false,
}
```

Gangs teilen Pings, Jobs nicht:

```lua
Config.Audience = {
    sameBucket = true,
    job = false,
    gang = true,
    ignoreGangs = { 'none' },
    radius = 0,
    everyone = false,
}
```

Ein PvP- oder Event-Server, auf dem jeder jeden Ping sieht. Hier ist niemand ein Teammitglied, deshalb erscheinen die Pings ohne Namen, und ein Gegner-Ping kann jeden markieren:

```lua
Config.Audience = {
    sameBucket = true,
    everyone = true,
}
```

## Teammitglieder und Fremde

Ein Spieler sieht einen Ping als Teammitglied oder als Fremder:

- **Teammitglieder** haben denselben Job oder dieselbe Gang wie der Absender (`job`, `gang`) oder kommen aus deinem Party-Script (`Open.GetAudience`).
- **Fremde** sehen den Ping nur über `radius` oder `everyone`.

Wer beides ist, zum Beispiel ein Teammitglied innerhalb des Radius, ist ein Teammitglied.

Die beiden unterscheiden sich in drei Punkten:

- **Der Name.** Nur Teammitglieder sehen den Namen des Absenders unter dem Ping (`Config.Ping.ownerName`). Fremde sehen den Ping und seine Entfernung, aber nicht, wer ihn gesetzt hat.
- **Teammitglieder sind nie Gegner.** Ein Gegner-Ping innerhalb von `Config.Ping.mateRadius` (2,5 Meter) um ein Teammitglied, das ihn sieht, markiert dieses Teammitglied. Der Server macht daraus einen Orts-Ping, damit niemand vom eigenen Team rot markiert wird. Fremde zählen hier nicht: Ein Gegner-Ping auf einem Fremden bleibt ein Gegner-Ping.
- **Der markierte Spieler erfährt es nicht.** Ein Gegner-Ping wird nicht an Fremde geschickt, die innerhalb von `mateRadius` um seine Stelle stehen. Der Spieler, den du markierst, und jeder direkt neben ihm erfahren also nie davon.

## Dein eigenes Party-Script oder Squad-Script

Binde ein Party-, Squad- oder Crew-Script in `server/open.lua` an. `Open.GetAudience` gibt die Server-IDs zurück, die die Pings des Spielers zusätzlich zu `Config.Audience` sehen:

```lua
function Open.GetAudience(src)
    return exports['my_party']:GetMembers(src) or {}
end
```

Spieler in einem anderen Routing Bucket bleiben weiter außen vor, solange `sameBucket` an ist, und Spieler ohne geladenen Charakter bekommen nie Pings. Setze `job` und `gang` auf `false`, wenn nur die Party Pings teilen soll. Party-Mitglieder sind Teammitglieder: Sie sehen den Namen des Absenders, und ein Gegner-Ping auf einem von ihnen wird zum Orts-Ping.

## Wann Pings verschwinden

- Ein Ping läuft ab (`duration` seiner Art).
- Sein Besitzer drückt die Taste erneut auf ihm: mit seiner Raute unter dem Fadenkreuz (auch durch eine Wand oder aus großer Entfernung, `Config.Ping.removeScreenRadius`) oder nah an seiner Stelle (`Config.Ping.removeRadius`).
- Sein Besitzer setzt einen Ping mehr als `Config.Ping.maxLive`: Der älteste verschwindet.
- Sein Besitzer loggt sich aus seinem Charakter aus oder verlässt den Server: Alle seine Pings verschwinden für jeden, der sie gesehen hat.
