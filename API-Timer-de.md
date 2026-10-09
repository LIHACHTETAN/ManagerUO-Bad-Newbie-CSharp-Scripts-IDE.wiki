# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest verstrichene Laufzeitsekunden einschließlich Nachkommastellen für Dauerberechnungen und begrenztes Warten.

## Genaue Syntax

```text
Timer() -> Decimal
```

## Parameter

Keine Parameter.

## Rückgabewert

Decimal Sekunden. 399 ms ergeben ungefähr 0.399. Kein Integer, Boolean, Datum oder Sekundenwert seit Mitternacht.

## Verhalten

- Keine Parameter oder Überladungen mit Argumenten. Leere Klammern lesen nur die Uhr; der Aufruf wartet nicht, startet keinen Timer und sendet keine Spielpakete.
- Der Nullpunkt gehört zu dieser Runtime-Instanz. Eine neu gestartete Prozedur kann eine neue Uhr erhalten. Keine Werte verschiedener Läufe vergleichen oder als absolute Daten speichern. Während WAIT und Skriptpause läuft die reale Zeit weiter.
- UO.Timer(): Zehntelsekunden; Now(): Millisekunden; Timer(): Decimal-Sekunden. Beide Messwerte mit derselben Funktion erfassen. Die Semantik unterscheidet sich von gleichnamigen Visual-Basic-Funktionen.
- Keine Int32-Sättigung. Die Genauigkeit hängt von monotoner Stoppuhr und Gleitkommadarstellung ab, nicht von einer garantierten Ausführungsplanung.
- Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Tatsächliche interne C#-Schritte. Hilfsfunktionen in den Beispielen sind vollständig definierte Benutzerfunktionen, keine zusätzlichen Runtime-Befehle.

#### 1. Register

Register bindet Timer an timeSource.SinceStart.TotalSeconds; der Rückgabewert ist Decimal.

Decimal Sekunden. 399 ms ergeben ungefähr 0.399. Kein Integer, Boolean, Datum oder Sekundenwert seit Mitternacht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

RealTimeSource startet im Konstruktor eine Stopwatch. get_SinceStart liefert monotone verstrichene Zeit, unabhängig von Änderungen an der Kalenderuhr des Computers. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Der Nullpunkt gehört zu dieser Runtime-Instanz. Eine neu gestartete Prozedur kann eine neue Uhr erhalten. Keine Werte verschiedener Läufe vergleichen oder als absolute Daten speichern. Während WAIT und Skriptpause läuft die reale Zeit weiter.


## Beispiele

### Dauer eines Vorgangs messen

```vb
# Dauer eines Vorgangs messen
#
# Liest verstrichene Laufzeitsekunden einschließlich Nachkommastellen für Dauerberechnungen und
# begrenztes Warten.
#
# Decimal Sekunden. 399 ms ergeben ungefähr 0.399. Kein Integer, Boolean, Datum oder
# Sekundenwert seit Mitternacht.

SUB Main()
    # WAIT(250) fordert 250 ms an; die tatsächliche Verzögerung kann größer sein. Die Differenz
    # zweier Messwerte durch 1.0 teilen, um Sekunden zu erhalten. UO.Timer löst nur 100 ms auf.

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT(250) fordert 250 ms an; die tatsächliche Verzögerung kann größer sein. Die Differenz zweier Messwerte durch 1.0 teilen, um Sekunden zu erhalten. UO.Timer löst nur 100 ms auf.

### Höchstens ungefähr drei Sekunden auf einen angeforderten Zielcursor warten

```vb
# Höchstens ungefähr drei Sekunden auf einen angeforderten Zielcursor warten
#
# Liest verstrichene Laufzeitsekunden einschließlich Nachkommastellen für Dauerberechnungen und
# begrenztes Warten.
#
# Decimal Sekunden. 399 ms ergeben ungefähr 0.399. Kein Integer, Boolean, Datum oder
# Sekundenwert seit Mitternacht.

SUB Main()
    # Das Limit 3.0 verwendet die Einheiten dieser Funktion. WAIT(50) gibt zwischen Prüfungen die
    # Ausführung frei. UO.Targeting prüft einen Cursor; das Beispiel zaubert nicht und wählt kein
    # Ziel. Bleibt der Cursor aus, endet die Schleife.
    # Abfrageintervall und Ausführungsplanung können das Warten verlängern; zuletzt wird der
    # Cursorstatus erneut gelesen.

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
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

- Das Limit 3.0 verwendet die Einheiten dieser Funktion. WAIT(50) gibt zwischen Prüfungen die Ausführung frei. UO.Targeting prüft einen Cursor; das Beispiel zaubert nicht und wählt kein Ziel. Bleibt der Cursor aus, endet die Schleife.
- Abfrageintervall und Ausführungsplanung können das Warten verlängern; zuletzt wird der Cursorstatus erneut gelesen.

### Wiederverwendbarer Abstand zwischen Versuchen

```vb
# Wiederverwendbarer Abstand zwischen Versuchen
#
# Liest verstrichene Laufzeitsekunden einschließlich Nachkommastellen für Dauerberechnungen und
# begrenztes Warten.
#
# Decimal Sekunden. 399 ms ergeben ungefähr 0.399. Kein Integer, Boolean, Datum oder
# Sekundenwert seit Mitternacht.

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) ist unter Main vollständig definiert. interval=0.5
    # entspricht einer halben Sekunde. Negative Intervalle, rückläufige Uhren und die
    # Integer-Obergrenze ergeben FALSE; die Intervallgrenze ist eingeschlossen.
    # Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit
    # oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- IntervalPassed(started,current,interval) ist unter Main vollständig definiert. interval=0.5 entspricht einer halben Sekunde. Negative Intervalle, rückläufige Uhren und die Integer-Obergrenze ergeben FALSE; die Intervallgrenze ist eingeschlossen.
- Gemessen wird die eigene Wartezeit, nicht eine serverseitige Fertigkeits-/Zauberabklingzeit oder ein Erfolg. Serverbeschränkungen für Bewegung oder Skripte werden nicht umgangen.

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
