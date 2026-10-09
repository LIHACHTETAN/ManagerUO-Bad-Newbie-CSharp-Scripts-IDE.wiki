# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Kalenderzeitpunkt des letzten Verbindungsabbruchs. Dient der Diagnose und der geschätzten Dauer einer beendeten Verbindung, nicht dem Zählen von Anmeldeversuchen.

## Genaue Syntax

```text
UO.DisconnectedTime() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Decimal: Tage seit 1899-12-30 einschließlich Tagesbruchteil. Nach einem Abbruch: Zeitpunkt seiner Erkennung durch den Client; davor: Erstellungszeit des Sitzungsprozesses. Kein Offline-Flag und keine Millisekunden.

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

Decimal: Tage seit 1899-12-30 einschließlich Tagesbruchteil. Nach einem Abbruch: Zeitpunkt seiner Erkennung durch den Client; davor: Erstellungszeit des Sitzungsprozesses. Kein Offline-Flag und keine Millisekunden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UpdateConnectionState`.

Lokale Rechnerzeit. Differenz mal 86400 ergibt Kalendersekunden; Uhr- oder Zeitzonenänderungen können sie verfälschen. Für Fristen den monotonen Timer() verwenden. Einzelne Aufrufe sind keine atomare Momentaufnahme; Zeitpunkte sind keine eindeutigen Verbindungs-IDs.


## Beispiele

### Dauer einer beendeten Verbindung schätzen

```vb
# Dauer einer beendeten Verbindung schätzen
#
# Liest den Kalenderzeitpunkt des letzten Verbindungsabbruchs. Dient der Diagnose und der
# geschätzten Dauer einer beendeten Verbindung, nicht dem Zählen von Anmeldeversuchen.
#
# Decimal: Tage seit 1899-12-30 einschließlich Tagesbruchteil. Nach einem Abbruch: Zeitpunkt
# seiner Erkennung durch den Client; davor: Erstellungszeit des Sitzungsprozesses. Kein
# Offline-Flag und keine Millisekunden.

SUB Main()
    # CompletedConnectionSeconds() liefert Sekunden oder -1, falls keine beendete Verbindung
    # vorliegt oder der Eintritt zwischen Abfragen wechselte. 86400 = Sekunden pro Tag. Nur das
    # letzte Paar wird ausgewertet, nicht die Gesamthistorie.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**Erläuterung der Parameter und Ausführung:**

- CompletedConnectionSeconds() liefert Sekunden oder -1, falls keine beendete Verbindung vorliegt oder der Eintritt zwischen Abfragen wechselte. 86400 = Sekunden pro Tag. Nur das letzte Paar wird ausgewertet, nicht die Gesamthistorie.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Nach kurzer Offline-Wartezeit anmelden

```vb
# Nach kurzer Offline-Wartezeit anmelden
#
# Liest den Kalenderzeitpunkt des letzten Verbindungsabbruchs. Dient der Diagnose und der
# geschätzten Dauer einer beendeten Verbindung, nicht dem Zählen von Anmeldeversuchen.
#
# Decimal: Tage seit 1899-12-30 einschließlich Tagesbruchteil. Nach einem Abbruch: Zeitpunkt
# seiner Erkennung durch den Client; davor: Erstellungszeit des Sitzungsprozesses. Kein
# Offline-Flag und keine Millisekunden.

SUB Main()
    # Bei aktivierter Abbruchpause endet dieser Controller sofort; für Offline-Ausführung vorher
    # deaktivieren. Nach WAIT(1000) werden Offline-Status und unveränderter Abbruchzeitpunkt erneut
    # geprüft. Connect garantiert keinen Erfolg und ersetzt nicht die Neuanmeldeeinstellung.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei aktivierter Abbruchpause endet dieser Controller sofort; für Offline-Ausführung vorher deaktivieren. Nach WAIT(1000) werden Offline-Status und unveränderter Abbruchzeitpunkt erneut geprüft. Connect garantiert keinen Erfolg und ersetzt nicht die Neuanmeldeeinstellung.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Einen Abbruch zwischen Prüfungen bemerken

```vb
# Einen Abbruch zwischen Prüfungen bemerken
#
# Liest den Kalenderzeitpunkt des letzten Verbindungsabbruchs. Dient der Diagnose und der
# geschätzten Dauer einer beendeten Verbindung, nicht dem Zählen von Anmeldeversuchen.
#
# Decimal: Tage seit 1899-12-30 einschließlich Tagesbruchteil. Nach einem Abbruch: Zeitpunkt
# seiner Erkennung durch den Client; davor: Erstellungszeit des Sitzungsprozesses. Kein
# Offline-Flag und keine Millisekunden.

SUB Main()
    # previousLoss erkennt einen Abbruch auch nach erneuter Anmeldung. Das 30-Sekunden-Budget gilt
    # bei laufender Ausführung; WAIT(250) gibt den Thread frei. Mehrere Abbrüche können nur eine
    # Meldung ergeben.
    # WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese
    # Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen
    # noch automatische Neuanmeldung aus.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previousLoss erkennt einen Abbruch auch nach erneuter Anmeldung. Das 30-Sekunden-Budget gilt bei laufender Ausführung; WAIT(250) gibt den Thread frei. Mehrere Abbrüche können nur eine Meldung ergeben.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
