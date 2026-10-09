# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Antwortlatenz des Spielservers: ohne Argument den letzten Messwert, mit Zeitlimit eine neue Antwort.

## Genaue Syntax

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## Parameter

- `timeout` — timeout / timeoutMS: Wartezeit je Versuch in Millisekunden, als Integer mit Minimum 0. Bei 0 kann eine Anfrage gesendet werden, es wird aber nicht gewartet. Nicht unbegrenzt.

## Rückgabewert

Integer in Millisekunden: >= 0 ist ein Messwert, auch 0 ms. -1 bedeutet nicht verfügbar; beim Zeitlimit konnte die Anfrage nicht laufen oder die Antwort kam zu spät. Kein Boolean: 0 ist kein Fehler, -1 kein Erfolg.

## Verhalten

- GetPing() sendet nichts und liest sofort den letzten ServerPing. Ein alter Wert belegt keine aktuell gesunde Verbindung. Es ist Server-Echo, nicht die geglättete/TCP-Ersatzanzeige oder ICMP Ping(host). GetPing(timeout) wartet auf eine neue Antwort und liest den neuesten Serverwert.
- Warten betrifft den aufrufenden Skript, bestätigt aber keine Spielaktion. Kein Neuverbinden oder Ändern der Netzwerkeinstellungen. Server können Echo ignorieren; ein Fehlschlag beweist keine Trennung. Threadplanung beeinflusst die Dauer. Nicht jedes Bild prüfen; Skriptstopp unterbricht das Warten.
- [UO.GetPing](API-UO-GetPing-de) · [UO.CheckLag](API-UO-CheckLag-de) · [UO.IsOnline](API-UO-IsOnline-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Liest die Antwortlatenz des Spielservers: ohne Argument den letzten Messwert, mit Zeitlimit eine neue Antwort.

#### 1. GetPing

timeout

GetPing() sendet nichts und liest sofort den letzten ServerPing. Ein alter Wert belegt keine aktuell gesunde Verbindung. Es ist Server-Echo, nicht die geglättete/TCP-Ersatzanzeige oder ICMP Ping(host). GetPing(timeout) wartet auf eine neue Antwort und liest den neuesten Serverwert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetPing`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing prüft Welt und Verbindung im Spielthread, sendet einen Token mit SendPingProbe und wartet mit Wait-Intervallen bis 10 ms auf dessen neue Echogeneration. PingReceived aktualisiert ServerPing. Bei Zeitablauf wird kein alter Erfolgswert eingesetzt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing prüft Welt und Verbindung im Spielthread, sendet einen Token mit SendPingProbe und wartet mit Wait-Intervallen bis 10 ms auf dessen neue Echogeneration. PingReceived aktualisiert ServerPing. Bei Zeitablauf wird kein alter Erfolgswert eingesetzt.

Projektquelle: `src/ClassicUO.Client/Network/NetStatistics.cs`; Funktion `PingReceived`.

Warten betrifft den aufrufenden Skript, bestätigt aber keine Spielaktion. Kein Neuverbinden oder Ändern der Netzwerkeinstellungen. Server können Echo ignorieren; ein Fehlschlag beweist keine Trennung. Threadplanung beeinflusst die Dauer. Nicht jedes Bild prüfen; Skriptstopp unterbricht das Warten.


## Beispiele

### GetPing — 1

```vb
# GetPing — 1
#
# Liest die Antwortlatenz des Spielservers: ohne Argument den letzten Messwert, mit Zeitlimit
# eine neue Antwort.
#
# Integer in Millisekunden: >= 0 ist ein Messwert, auch 0 ms. -1 bedeutet nicht verfügbar; beim
# Zeitlimit konnte die Anfrage nicht laufen oder die Antwort kam zu spät. Kein Boolean: 0 ist
# kein Fehler, -1 kein Erfolg.

SUB Main()
    # Cache ohne neuen Verkehr: 250 ms Schwelle wählt 50 oder 200 ms Skriptpause. Unbekannter Wert
    # wird gesondert behandelt. Beispielwerte, keine allgemeinen Servergrenzen.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Cache ohne neuen Verkehr: 250 ms Schwelle wählt 50 oder 200 ms Skriptpause. Unbekannter Wert wird gesondert behandelt. Beispielwerte, keine allgemeinen Servergrenzen.

### GetPing — 2

```vb
# GetPing — 2
#
# Liest die Antwortlatenz des Spielservers: ohne Argument den letzten Messwert, mit Zeitlimit
# eine neue Antwort.
#
# Integer in Millisekunden: >= 0 ist ein Messwert, auch 0 ms. -1 bedeutet nicht verfügbar; beim
# Zeitlimit konnte die Anfrage nicht laufen oder die Antwort kam zu spät. Kein Boolean: 0 ist
# kein Fehler, -1 kein Erfolg.

SUB Main()
    # 1000 ist das Antwortlimit in Millisekunden. -1 beendet die Prozedur. Eine erfolgreiche Messung
    # erlaubt eine getrennte Hiding-Anfrage, bestätigt aber nicht deren Erfolg.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1000 ist das Antwortlimit in Millisekunden. -1 beendet die Prozedur. Eine erfolgreiche Messung erlaubt eine getrennte Hiding-Anfrage, bestätigt aber nicht deren Erfolg.

### GetPing — 3

```vb
# GetPing — 3
#
# Liest die Antwortlatenz des Spielservers: ohne Argument den letzten Messwert, mit Zeitlimit
# eine neue Antwort.
#
# Integer in Millisekunden: >= 0 ist ein Messwert, auch 0 ms. -1 bedeutet nicht verfügbar; beim
# Zeitlimit konnte die Anfrage nicht laufen oder die Antwort kam zu spät. Kein Boolean: 0 ist
# kein Fehler, -1 kein Erfolg.

SUB Main()
    # Vollständige MeanPing(samples, timeoutMs): drei Versuche zu 500 ms; fehlgeschlagene Werte
    # zählen nicht zum Mittel. Ohne Erfolg -1. samples: 1–10; WAIT(100) verteilt die Anfragen.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Vollständige MeanPing(samples, timeoutMs): drei Versuche zu 500 ms; fehlgeschlagene Werte zählen nicht zum Mittel. Ohne Erfolg -1. samples: 1–10; WAIT(100) verteilt die Anfragen.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
