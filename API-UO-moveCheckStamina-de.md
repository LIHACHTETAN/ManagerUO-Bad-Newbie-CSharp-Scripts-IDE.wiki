# UO.moveCheckStamina

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Mindestausdauer für Bewegungsbefehle.

## Genaue Syntax

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

## Parameter

- `value` — Optionaler neuer Wert. Ganzzahl >=0; Negativ wird zu 0. Null deaktiviert die Schwellenwertprüfung.

## Rückgabewert

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Der Standardwert ist 1. Der Wert 0 deaktiviert diese lokale Prüfung; positiv legt die Mindestausdauer fest. Unterhalb der Schwelle wird der Start abgelehnt oder die Bewegung gestoppt, anstatt auf die Wiederherstellung der Ausdauer zu warten.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Mindestausdauer für Bewegungsbefehle.

Eingetragene Formulare:
```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.

Getestetes Fragment C#:
```csharp
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Mindestausdauer für Bewegungsbefehle.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # Es gibt keine Argumente, der Zustand ändert sich nicht.
    # value ist der numerische Wert dieser Einstellung.

    VAR value = UO.moveCheckStamina()
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

### Legen Sie einen expliziten Wert fest

```vb
# Legen Sie einen expliziten Wert fest
#
# Mindestausdauer für Bewegungsbefehle.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # value=15. Ganzzahl >=0; Negativ wird zu 0. Null deaktiviert die Schwellenwertprüfung.
    # applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

    VAR applied = UO.moveCheckStamina(15)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=15. Ganzzahl >=0; Negativ wird zu 0. Null deaktiviert die Schwellenwertprüfung.
- applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

### Auf einen Abschnitt des Skripts anwenden

```vb
# Auf einen Abschnitt des Skripts anwenden
#
# Mindestausdauer für Bewegungsbefehle.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
    # Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

---

[ru](API-UO-moveCheckStamina) · [en](API-UO-moveCheckStamina-en) · [uk](API-UO-moveCheckStamina-uk) · [de](API-UO-moveCheckStamina-de) · [fr](API-UO-moveCheckStamina-fr) · [it](API-UO-moveCheckStamina-it) · [es](API-UO-moveCheckStamina-es) · [zh-tw](API-UO-moveCheckStamina-zh-tw) · [ja](API-UO-moveCheckStamina-ja) · [ko](API-UO-moveCheckStamina-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
