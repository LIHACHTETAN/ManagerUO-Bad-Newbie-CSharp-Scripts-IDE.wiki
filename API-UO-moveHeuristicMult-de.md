# UO.moveHeuristicMult

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Heuristischer Multiplikator Pathfinder in Prozent.

## Genaue Syntax

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

## Parameter

- `value` — Optionaler neuer Wert. Die Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=FALSE, wird 1 verwendet.

## Rückgabewert

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Heuristischer Multiplikator Pathfinder in Prozent.

Eingetragene Formulare:
```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.

Getestetes Fragment C#:
```csharp
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Heuristischer Multiplikator Pathfinder in Prozent.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # Es gibt keine Argumente, der Zustand ändert sich nicht.
    # value ist der numerische Wert dieser Einstellung.

    VAR value = UO.moveHeuristicMult()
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
# Heuristischer Multiplikator Pathfinder in Prozent.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # value=100. Die Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der Wert 100 entspricht dem Üblichen
    # Einschätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wann
    # Optimized=FALSE wird von 1 verwendet.
    # applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

    VAR applied = UO.moveHeuristicMult(100)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=100. Die Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=FALSE, wird 1 verwendet.
- applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

### Auf einen Abschnitt des Skripts anwenden

```vb
# Auf einen Abschnitt des Skripts anwenden
#
# Heuristischer Multiplikator Pathfinder in Prozent.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
    # Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

    VAR previous = UO.moveHeuristicMult()
    UO.moveHeuristicMult(100)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveHeuristicMult(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

---

[ru](API-UO-moveHeuristicMult) · [en](API-UO-moveHeuristicMult-en) · [uk](API-UO-moveHeuristicMult-uk) · [de](API-UO-moveHeuristicMult-de) · [fr](API-UO-moveHeuristicMult-fr) · [it](API-UO-moveHeuristicMult-it) · [es](API-UO-moveHeuristicMult-es) · [zh-tw](API-UO-moveHeuristicMult-zh-tw) · [ja](API-UO-moveHeuristicMult-ja) · [ko](API-UO-moveHeuristicMult-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
