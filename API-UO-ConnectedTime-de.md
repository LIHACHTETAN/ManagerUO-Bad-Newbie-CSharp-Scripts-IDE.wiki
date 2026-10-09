# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Kalenderzeitpunkt des letzten erfolgreichen Eintritts in die Spielwelt. Damit lässt sich vor der Fortsetzung einer Aufgabe eine neue Verbindung nach einer Wartezeit oder Pause erkennen.

## Genaue Syntax

```text
UO.ConnectedTime() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Decimal: Tage seit 1899-12-30, Bruchteil = Tageszeit (OLE Automation date). 0 bedeutet, dass dieser Sitzungsprozess noch nie die Welt betreten hat. Nach einem Abbruch bleibt der letzte Anmeldezeitpunkt erhalten. Kein Boolean und keine Dauer in Sekunden.

## Verhalten

- Keine Argumente. Alle Skripte eines Sitzungsprozesses teilen die Historie. Später Skriptstart, Pause und Schließen der IDE ändern sie nicht. Ein neuer Prozess beginnt neu; dies ist kein vollständiges Verbindungsprotokoll.
- Eine fehlgeschlagene Anmeldung ohne Eintritt in die Welt zählt nicht als Verbindung. Wiederholte Offline-Prüfungen ändern den Abbruchzeitpunkt nicht. Aktuellen Status mit UO.Connected() prüfen, nicht mit einer von null verschiedenen Datumszahl.
- Lokale Rechnerzeit. Differenz mal 86400 ergibt Kalendersekunden; Uhr- oder Zeitzonenänderungen können sie verfälschen. Für Fristen den monotonen Timer() verwenden. Einzelne Aufrufe sind keine atomare Momentaufnahme; Zeitpunkte sind keine eindeutigen Verbindungs-IDs.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Interne Funktionen: vom Aufruf zum Ergebnis

Tatsächliche interne C#-Schritte. Benutzerfunktionen sind in den Beispielen vollständig definiert.

#### 1. EnterWorld

EnterWorld erfasst den Eintritt; Update erkennt Transportverlust; Clear erfasst den Austritt vor dem Leeren der Welt und behält die Historie.

Keine Argumente. Alle Skripte eines Sitzungsprozesses teilen die Historie. Später Skriptstart, Pause und Schließen der IDE ändern sie nicht. Ein neuer Prozess beginnt neu; dies ist kein vollständiges Verbindungsprotokoll.

Projektquelle: `src/ClassicUO.Client/Network/PacketHandlers.cs`; Funktion `EnterWorld`.

#### 2. Update

EnterWorld erfasst den Eintritt; Update erkennt Transportverlust; Clear erfasst den Austritt vor dem Leeren der Welt und behält die Historie.

Keine Argumente. Alle Skripte eines Sitzungsprozesses teilen die Historie. Später Skriptstart, Pause und Schließen der IDE ändern sie nicht. Ein neuer Prozess beginnt neu; dies ist kein vollständiges Verbindungsprotokoll.

Projektquelle: `src/ClassicUO.Client/Game/World.cs`; Funktion `Update`.

#### 3. Clear

EnterWorld erfasst den Eintritt; Update erkennt Transportverlust; Clear erfasst den Austritt vor dem Leeren der Welt und behält die Historie.

Eine fehlgeschlagene Anmeldung ohne Eintritt in die Welt zählt nicht als Verbindung. Wiederholte Offline-Prüfungen ändern den Abbruchzeitpunkt nicht. Aktuellen Status mit UO.Connected() prüfen, nicht mit einer von null verschiedenen Datumszahl.

Projektquelle: `src/ClassicUO.Client/Game/World.cs`; Funktion `Clear`.

#### 4. Observe

Observe ändert Daten nur beim Wechsel online/offline. Der Konstruktor initialisiert den Abbruchzeitpunkt und lässt den Anmeldezeitpunkt leer.

Eine fehlgeschlagene Anmeldung ohne Eintritt in die Welt zählt nicht als Verbindung. Wiederholte Offline-Prüfungen ändern den Abbruchzeitpunkt nicht. Aktuellen Status mit UO.Connected() prüfen, nicht mit einer von null verschiedenen Datumszahl.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; Funktion `Observe`.

#### 5. GetConnectionTimes

Die Brücke liest beide Daten im Sitzungsthread. Runtime ersetzt veralteten wiederhergestellten Skriptzustand durch die Sitzungshistorie und konvertiert DateTime mit ToOADate.

Keine Argumente. Alle Skripte eines Sitzungsprozesses teilen die Historie. Später Skriptstart, Pause und Schließen der IDE ändern sie nicht. Ein neuer Prozess beginnt neu; dies ist kein vollständiges Verbindungsprotokoll.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetConnectionTimes`.

#### 6. UpdateConnectionState

Die Brücke liest beide Daten im Sitzungsthread. Runtime ersetzt veralteten wiederhergestellten Skriptzustand durch die Sitzungshistorie und konvertiert DateTime mit ToOADate.

Decimal: Tage seit 1899-12-30, Bruchteil = Tageszeit (OLE Automation date). 0 bedeutet, dass dieser Sitzungsprozess noch nie die Welt betreten hat. Nach einem Abbruch bleibt der letzte Anmeldezeitpunkt erhalten. Kein Boolean und keine Dauer in Sekunden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UpdateConnectionState`.

Lokale Rechnerzeit. Differenz mal 86400 ergibt Kalendersekunden; Uhr- oder Zeitzonenänderungen können sie verfälschen. Für Fristen den monotonen Timer() verwenden. Einzelne Aufrufe sind keine atomare Momentaufnahme; Zeitpunkte sind keine eindeutigen Verbindungs-IDs.


## Beispiele

### Die erste Anmeldung anfordern

```vb
# Die erste Anmeldung anfordern
#
# Liest den Kalenderzeitpunkt des letzten erfolgreichen Eintritts in die Spielwelt. Damit lässt
# sich vor der Fortsetzung einer Aufgabe eine neue Verbindung nach einer Wartezeit oder Pause
# erkennen.
#
# Decimal: Tage seit 1899-12-30, Bruchteil = Tageszeit (OLE Automation date). 0 bedeutet, dass
# dieser Sitzungsprozess noch nie die Welt betreten hat. Nach einem Abbruch bleibt der letzte
# Anmeldezeitpunkt erhalten. Kein Boolean und keine Dauer in Sekunden.

SUB Main()
    # 0 prüft, ob dieser Prozess noch nie angemeldet war. Connect fordert nur die Anmeldung mit
    # gespeichertem Profil an. Eine bereits beendete Verbindung stellt dieses Beispiel absichtlich
    # nicht wieder her.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 prüft, ob dieser Prozess noch nie angemeldet war. Connect fordert nur die Anmeldung mit gespeichertem Profil an. Eine bereits beendete Verbindung stellt dieses Beispiel absichtlich nicht wieder her.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Ein vorgemerktes Ziel nach neuer Anmeldung löschen

```vb
# Ein vorgemerktes Ziel nach neuer Anmeldung löschen
#
# Liest den Kalenderzeitpunkt des letzten erfolgreichen Eintritts in die Spielwelt. Damit lässt
# sich vor der Fortsetzung einer Aufgabe eine neue Verbindung nach einer Wartezeit oder Pause
# erkennen.
#
# Decimal: Tage seit 1899-12-30, Bruchteil = Tageszeit (OLE Automation date). 0 bedeutet, dass
# dieser Sitzungsprozess noch nie die Welt betreten hat. Nach einem Abbruch bleibt der letzte
# Anmeldezeitpunkt erhalten. Kein Boolean und keine Dauer in Sekunden.

SUB Main()
    # 30.0 ist das Timer-Budget in Sekunden, 250 das WAIT-Intervall in ms. Bei geändertem
    # Anmeldezeitpunkt löscht CancelWaitTarget das alte vorgemerkte Ziel. Ohne neue Anmeldung endet
    # die Schleife ohne diese Aktion.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 30.0 ist das Timer-Budget in Sekunden, 250 das WAIT-Intervall in ms. Bei geändertem Anmeldezeitpunkt löscht CancelWaitTarget das alte vorgemerkte Ziel. Ohne neue Anmeldung endet die Schleife ohne diese Aktion.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Verbindung vor Fortsetzung prüfen

```vb
# Verbindung vor Fortsetzung prüfen
#
# Liest den Kalenderzeitpunkt des letzten erfolgreichen Eintritts in die Spielwelt. Damit lässt
# sich vor der Fortsetzung einer Aufgabe eine neue Verbindung nach einer Wartezeit oder Pause
# erkennen.
#
# Decimal: Tage seit 1899-12-30, Bruchteil = Tageszeit (OLE Automation date). 0 bedeutet, dass
# dieser Sitzungsprozess noch nie die Welt betreten hat. Nach einem Abbruch bleibt der letzte
# Anmeldezeitpunkt erhalten. Kein Boolean und keine Dauer in Sekunden.

SUB Main()
    # SameConnection(login) liefert Boolean. Zeitpunkt speichern, 500 ms warten und bei
    # Offline-Status oder neuem Eintritt nicht fortfahren. Eine erneute Prüfung garantiert keine
    # zukünftige Erreichbarkeit.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**Erläuterung der Parameter und Ausführung:**

- SameConnection(login) liefert Boolean. Zeitpunkt speichern, 500 ms warten und bei Offline-Status oder neuem Eintritt nicht fortfahren. Eine erneute Prüfung garantiert keine zukünftige Erreichbarkeit.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
