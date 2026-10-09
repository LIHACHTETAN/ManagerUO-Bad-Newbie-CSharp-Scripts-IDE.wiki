# Now

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die verstrichene Laufzeit in Millisekunden für kurze Zeitlimits. Now() liefert in dieser Engine kein Kalenderdatum.

## Genaue Syntax

```text
Now() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 0..2147483647 Millisekunden. 399 ms ergeben 399. Zeitmesswert, kein Boolean oder Datum.

## Verhalten

- Keine Parameter oder Überladungen mit Argumenten. Leere Klammern lesen nur die Uhr; der Aufruf wartet nicht, startet keinen Timer und sendet keine Spielpakete.
- Der Nullpunkt gehört zu dieser Runtime-Instanz. Eine neu gestartete Prozedur kann eine neue Uhr erhalten. Keine Werte verschiedener Läufe vergleichen oder als absolute Daten speichern. Während WAIT und Skriptpause läuft die reale Zeit weiter.
- UO.Timer(): Zehntelsekunden; Now(): Millisekunden; Timer(): Decimal-Sekunden. Beide Messwerte mit derselben Funktion erfassen. Die Semantik unterscheidet sich von gleichnamigen Visual-Basic-Funktionen.
- Angebrochene Millisekunden werden abgeschnitten. Nach etwa 24.85 Tagen bleibt der Wert bei 2147483647 stehen, ohne Überlauf.
- Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Tatsächliche interne C#-Schritte. Hilfsfunktionen in den Beispielen sind vollständig definierte Benutzerfunktionen, keine zusätzlichen Runtime-Befehle.

#### 1. Now

floor(max(0, min(2147483647, Millisekunden))).

Integer 0..2147483647 Millisekunden. 399 ms ergeben 399. Zeitmesswert, kein Boolean oder Datum.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Now`.

RealTimeSource startet im Konstruktor eine Stopwatch. get_SinceStart liefert monotone verstrichene Zeit, unabhängig von Änderungen an der Kalenderuhr des Computers. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Der Nullpunkt gehört zu dieser Runtime-Instanz. Eine neu gestartete Prozedur kann eine neue Uhr erhalten. Keine Werte verschiedener Läufe vergleichen oder als absolute Daten speichern. Während WAIT und Skriptpause läuft die reale Zeit weiter.


## Beispiele

### Dauer eines Vorgangs messen

```vb
# Dauer eines Vorgangs messen
#
# Liest die verstrichene Laufzeit in Millisekunden für kurze Zeitlimits. Now() liefert in dieser
# Engine kein Kalenderdatum.
#
# Integer 0..2147483647 Millisekunden. 399 ms ergeben 399. Zeitmesswert, kein Boolean oder
# Datum.

SUB Main()
    # WAIT(250) fordert 250 ms an; die tatsächliche Verzögerung kann größer sein. Die Differenz
    # zweier Messwerte durch 1000.0 teilen, um Sekunden zu erhalten. UO.Timer löst nur 100 ms auf.

    VAR started = Now()
    WAIT(250)
    VAR elapsed = Now() - started
    VAR seconds = elapsed / 1000.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT(250) fordert 250 ms an; die tatsächliche Verzögerung kann größer sein. Die Differenz zweier Messwerte durch 1000.0 teilen, um Sekunden zu erhalten. UO.Timer löst nur 100 ms auf.

### Höchstens ungefähr drei Sekunden auf einen angeforderten Zielcursor warten

```vb
# Höchstens ungefähr drei Sekunden auf einen angeforderten Zielcursor warten
#
# Liest die verstrichene Laufzeit in Millisekunden für kurze Zeitlimits. Now() liefert in dieser
# Engine kein Kalenderdatum.
#
# Integer 0..2147483647 Millisekunden. 399 ms ergeben 399. Zeitmesswert, kein Boolean oder
# Datum.

SUB Main()
    # Das Limit 3000 verwendet die Einheiten dieser Funktion. WAIT(50) gibt zwischen Prüfungen die
    # Ausführung frei. UO.Targeting prüft einen Cursor; das Beispiel zaubert nicht und wählt kein
    # Ziel. Bleibt der Cursor aus, endet die Schleife.
    # Eine zusätzliche Obergrenzenprüfung beendet das Warten auch bei gesättigter Integer-Uhr. Der
    # abschließende Cursorstatus wird erneut gelesen und kann sich zwischen Abfragen ändern.

    VAR started = Now()
    WHILE Now() - started < 3000 AND NOT UO.Targeting()
        IF Now() >= 2147483647 THEN
            EXIT WHILE
        END IF
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Limit 3000 verwendet die Einheiten dieser Funktion. WAIT(50) gibt zwischen Prüfungen die Ausführung frei. UO.Targeting prüft einen Cursor; das Beispiel zaubert nicht und wählt kein Ziel. Bleibt der Cursor aus, endet die Schleife.
- Eine zusätzliche Obergrenzenprüfung beendet das Warten auch bei gesättigter Integer-Uhr. Der abschließende Cursorstatus wird erneut gelesen und kann sich zwischen Abfragen ändern.

### Wiederverwendbarer Abstand zwischen Versuchen

```vb
# Wiederverwendbarer Abstand zwischen Versuchen
#
# Liest die verstrichene Laufzeit in Millisekunden für kurze Zeitlimits. Now() liefert in dieser
# Engine kein Kalenderdatum.
#
# Integer 0..2147483647 Millisekunden. 399 ms ergeben 399. Zeitmesswert, kein Boolean oder
# Datum.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) ist unter Main vollständig definiert. interval=500
    # entspricht einer halben Sekunde. Negative Intervalle, rückläufige Uhren und die
    # Integer-Obergrenze ergeben FALSE; die Intervallgrenze ist eingeschlossen.
    # Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit
    # oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

    VAR started = Now()
    WAIT(500)
    VAR ready = IntervalPassed(started, Now(), 500)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- IntervalPassed(started,current,interval) ist unter Main vollständig definiert. interval=500 entspricht einer halben Sekunde. Negative Intervalle, rückläufige Uhren und die Integer-Obergrenze ergeben FALSE; die Intervallgrenze ist eingeschlossen.
- Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

---

[ru](API-Now) · [en](API-Now-en) · [uk](API-Now-uk) · [de](API-Now-de) · [fr](API-Now-fr) · [it](API-Now-it) · [es](API-Now-es) · [zh-tw](API-Now-zh-tw) · [ja](API-Now-ja) · [ko](API-Now-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
