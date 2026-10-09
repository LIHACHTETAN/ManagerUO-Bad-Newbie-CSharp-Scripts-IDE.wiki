# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das lokale Kalenderdatum des Computers als YYMMDD für Tagesbezeichnungen oder das Erkennen eines Datumswechsels.

## Genaue Syntax

```text
UO.Date() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer YYMMDD: 2026-09-30 -> 260930. Ohne Trennzeichen oder gespeicherte führende Nullen. Keine Dauer, Unix-Zeit oder TRUE/FALSE-Angabe.

## Verhalten

- Keine Parameter oder Überladungen mit Argumenten. Leere Klammern lesen nur die Uhr; der Aufruf wartet nicht, startet keinen Timer und sendet keine Spielpakete.
- RealTimeSource.Now liest DateTime.Now: lokale Computerzeit, weder UTC noch Shard- oder Spielzeit. Zeitzone, Sommerzeit und manuelle Änderungen wirken sich aus. Jeder Aufruf erfasst einen eigenen Zeitpunkt.
- Nur die letzten zwei Jahresziffern bleiben: 2000-01-01 und 2100-01-01 ergeben beide 101. Jahrhunderte sind nicht unterscheidbar. Separate Date- und Time-Aufrufe können Mitternacht überschreiten.
- Kalendercodes nicht voneinander abziehen, um Wartezeiten zu messen. Zwei Timer()-Werte desselben Laufs verwenden. Kalenderuhren können rückwärts springen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Tatsächliche interne C#-Schritte. Hilfsfunktionen in den Beispielen sind vollständig definierte Benutzerfunktionen, keine zusätzlichen Runtime-Befehle.

#### 1. Date

Date liest timeSource.Now einmal und berechnet (Year % 100) * 10000 + Month * 100 + Day.

Integer YYMMDD: 2026-09-30 -> 260930. Ohne Trennzeichen oder gespeicherte führende Nullen. Keine Dauer, Unix-Zeit oder TRUE/FALSE-Angabe.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Date`.

RealTimeSource.Now liest DateTime.Now: lokale Computerzeit, weder UTC noch Shard- oder Spielzeit. Zeitzone, Sommerzeit und manuelle Änderungen wirken sich aus. Jeder Aufruf erfasst einen eigenen Zeitpunkt. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Nur die letzten zwei Jahresziffern bleiben: 2000-01-01 und 2100-01-01 ergeben beide 101. Jahrhunderte sind nicht unterscheidbar. Separate Date- und Time-Aufrufe können Mitternacht überschreiten.


## Beispiele

### Eine tägliche Sammelserie benennen

```vb
# Eine tägliche Sammelserie benennen
#
# Liest das lokale Kalenderdatum des Computers als YYMMDD für Tagesbezeichnungen oder das
# Erkennen eines Datumswechsels.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Ohne Trennzeichen oder gespeicherte führende Nullen.
# Keine Dauer, Unix-Zeit oder TRUE/FALSE-Angabe.

SUB Main()
    # Der parameterlose Aufruf wird einmal gespeichert; sessionLabel ist etwa harvest-260930. Print
    # zeigt nur die Bezeichnung; es wird keine Datei erstellt und kein Sammeln gestartet.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der parameterlose Aufruf wird einmal gespeichert; sessionLabel ist etwa harvest-260930. Print zeigt nur die Bezeichnung; es wird keine Datei erstellt und kein Sammeln gestartet.

### Eine Serie beim Tageswechsel beenden

```vb
# Eine Serie beim Tageswechsel beenden
#
# Liest das lokale Kalenderdatum des Computers als YYMMDD für Tagesbezeichnungen oder das
# Erkennen eines Datumswechsels.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Ohne Trennzeichen oder gespeicherte führende Nullen.
# Keine Dauer, Unix-Zeit oder TRUE/FALSE-Angabe.

SUB Main()
    # originalDate speichert das Anfangsdatum. Timer begrenzt die Beobachtung auf 60 Sekunden;
    # WAIT(1000) prüft ungefähr sekündlich. Ein Wechsel beendet Main. Kein unbegrenztes Warten auf
    # Mitternacht und keine Aussage zum Servertag.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- originalDate speichert das Anfangsdatum. Timer begrenzt die Beobachtung auf 60 Sekunden; WAIT(1000) prüft ungefähr sekündlich. Ein Wechsel beendet Main. Kein unbegrenztes Warten auf Mitternacht und keine Aussage zum Servertag.

### Jahr, Monat und Tag herauslösen

```vb
# Jahr, Monat und Tag herauslösen
#
# Liest das lokale Kalenderdatum des Computers als YYMMDD für Tagesbezeichnungen oder das
# Erkennen eines Datumswechsels.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Ohne Trennzeichen oder gespeicherte führende Nullen.
# Keine Dauer, Unix-Zeit oder TRUE/FALSE-Angabe.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) ist vollständig definiert: Abrunden und MOD 100 extrahieren den Monat. day
    # enthält die letzten zwei Ziffern; shortYear ist kein vollständiges Jahr. 260930 ergibt 26, 9,
    # 30.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- MonthPart(stamp) ist vollständig definiert: Abrunden und MOD 100 extrahieren den Monat. day enthält die letzten zwei Ziffern; shortYear ist kein vollständiges Jahr. 260930 ergibt 26, 9, 30.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
