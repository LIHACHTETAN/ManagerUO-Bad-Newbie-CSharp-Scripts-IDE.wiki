# UO.moveThroughCorner

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.

## Genaue Syntax

```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

## Parameter

- `value` — Optionaler neuer Wert. 0 verbietet, Nicht-Null wird zu 1. Wenn beide Seitenquadrate blockiert sind, wird moveBetweenTwoCorners angewendet.

## Rückgabewert

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.

Eingetragene Formulare:
```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.

Getestetes Fragment C#:
```csharp
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # Es gibt keine Argumente, der Zustand ändert sich nicht.
    # value ist der numerische Wert dieser Einstellung.

    VAR value = UO.moveThroughCorner()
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
# Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # value=0. 0 verbietet, Nicht-Null wird zu 1. Wenn beide Seitenzellen blockiert sind,
    # Es gilt moveBetweenTwoCorners.
    # applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

    VAR applied = UO.moveThroughCorner(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=0. 0 verbietet, Nicht-Null wird zu 1. Wenn beide Seitenquadrate blockiert sind, wird moveBetweenTwoCorners angewendet.
- applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

### Auf einen Abschnitt des Skripts anwenden

```vb
# Auf einen Abschnitt des Skripts anwenden
#
# Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
    # Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

    VAR previous = UO.moveThroughCorner()
    UO.moveThroughCorner(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughCorner(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

---

[ru](API-UO-moveThroughCorner) · [en](API-UO-moveThroughCorner-en) · [uk](API-UO-moveThroughCorner-uk) · [de](API-UO-moveThroughCorner-de) · [fr](API-UO-moveThroughCorner-fr) · [it](API-UO-moveThroughCorner-it) · [es](API-UO-moveThroughCorner-es) · [zh-tw](API-UO-moveThroughCorner-zh-tw) · [ja](API-UO-moveThroughCorner-ja) · [ko](API-UO-moveThroughCorner-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
