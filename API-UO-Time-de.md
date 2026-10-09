# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die lokale Tageszeit des Computers als HHMMSS für Zeitfenster, nicht zur Dauermessung.

## Genaue Syntax

```text
UO.Time() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht -> 0. Null ist eine gültige Uhrzeit, kein Fehler oder FALSE-Flag.

## Verhalten

- Keine Parameter oder Überladungen mit Argumenten. Leere Klammern lesen nur die Uhr; der Aufruf wartet nicht, startet keinen Timer und sendet keine Spielpakete.
- RealTimeSource.Now liest DateTime.Now: lokale Computerzeit, weder UTC noch Shard- oder Spielzeit. Zeitzone, Sommerzeit und manuelle Änderungen wirken sich aus. Jeder Aufruf erfasst einen eigenen Zeitpunkt.
- Keine führenden Nullen oder Millisekunden. 13:00:00 minus 12:59:59 ergibt numerisch 4041, obwohl nur eine Sekunde vergangen ist. Um Mitternacht wird der Wert null.
- Kalendercodes nicht voneinander abziehen, um Wartezeiten zu messen. Zwei Timer()-Werte desselben Laufs verwenden. Kalenderuhren können rückwärts springen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Tatsächliche interne C#-Schritte. Hilfsfunktionen in den Beispielen sind vollständig definierte Benutzerfunktionen, keine zusätzlichen Runtime-Befehle.

#### 1. Time

Time liest timeSource.Now einmal und berechnet Hour * 10000 + Minute * 100 + Second.

Integer HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht -> 0. Null ist eine gültige Uhrzeit, kein Fehler oder FALSE-Flag.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Time`.

RealTimeSource.Now liest DateTime.Now: lokale Computerzeit, weder UTC noch Shard- oder Spielzeit. Zeitzone, Sommerzeit und manuelle Änderungen wirken sich aus. Jeder Aufruf erfasst einen eigenen Zeitpunkt. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Keine führenden Nullen oder Millisekunden. 13:00:00 minus 12:59:59 ergibt numerisch 4041, obwohl nur eine Sekunde vergangen ist. Um Mitternacht wird der Wert null.


## Beispiele

### Die Zeitfelder einzeln anzeigen

```vb
# Die Zeitfelder einzeln anzeigen
#
# Liest die lokale Tageszeit des Computers als HHMMSS für Zeitfenster, nicht zur Dauermessung.
#
# Integer HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht ->
# 0. Null ist eine gültige Uhrzeit, kein Fehler oder FALSE-Flag.

SUB Main()
    # stamp wird einmal gelesen. Int(stamp/10000) liefert Stunden; Int(stamp/100) MOD 100 Minuten;
    # MOD 100 Sekunden. Die einfache Ausgabe ergänzt keine führenden Nullen.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- stamp wird einmal gelesen. Int(stamp/10000) liefert Stunden; Int(stamp/100) MOD 100 Minuten; MOD 100 Sekunden. Die einfache Ausgabe ergänzt keine führenden Nullen.

### Eine Serie nur am Abend zulassen

```vb
# Eine Serie nur am Abend zulassen
#
# Liest die lokale Tageszeit des Computers als HHMMSS für Zeitfenster, nicht zur Dauermessung.
#
# Integer HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht ->
# 0. Null ist eine gültige Uhrzeit, kein Fehler oder FALSE-Flag.

SUB Main()
    # 180000 bedeutet 18:00:00 einschließlich; 220000 bedeutet 22:00:00 ausschließlich. Eine Prüfung
    # entscheidet, ob Main fortfährt. Kein Zeitplan wird registriert und kein Vorgang automatisch
    # gestartet.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 180000 bedeutet 18:00:00 einschließlich; 220000 bedeutet 22:00:00 ausschließlich. Eine Prüfung entscheidet, ob Main fortfährt. Kein Zeitplan wird registriert und kein Vorgang automatisch gestartet.

### Ein Zeitfenster über Mitternacht prüfen

```vb
# Ein Zeitfenster über Mitternacht prüfen
#
# Liest die lokale Tageszeit des Computers als HHMMSS für Zeitfenster, nicht zur Dauermessung.
#
# Integer HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht ->
# 0. Null ist eine gültige Uhrzeit, kein Fehler oder FALSE-Flag.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) erhält gültige HHMMSS-Werte. 230000..20000 bedeutet 23:00
    # einschließlich bis 02:00 ausschließlich; OR berücksichtigt Mitternacht. Gleiche Grenzen
    # ergeben ein leeres Fenster. Main endet während der Ruhezeit; die Hilfsfunktion ist vollständig
    # enthalten.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ClockInWindow(stamp,first,last) erhält gültige HHMMSS-Werte. 230000..20000 bedeutet 23:00 einschließlich bis 02:00 ausschließlich; OR berücksichtigt Mitternacht. Gleiche Grenzen ergeben ein leeres Fenster. Main endet während der Ruhezeit; die Hilfsfunktion ist vollständig enthalten.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
