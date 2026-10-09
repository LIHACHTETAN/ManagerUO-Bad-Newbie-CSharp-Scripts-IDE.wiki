# UO.moveBetweenTwoCorners

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Diagonale Auflösung mit zwei blockierten Seitenquadraten.

## Genaue Syntax

```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

## Parameter

- `value` — Optionaler neuer Wert. 0 verbietet, Nicht-Null wird zu 1. Der Server kann einen solchen Pass unabhängig von der Konfiguration des Clients ablehnen.

## Rückgabewert

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Diagonale Auflösung mit zwei blockierten Seitenquadraten.

Eingetragene Formulare:
```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.

Getestetes Fragment C#:
```csharp
case "movebetweentwocorners":
                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Diagonale Auflösung mit zwei blockierten Seitenquadraten.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # Es gibt keine Argumente, der Zustand ändert sich nicht.
    # value ist der numerische Wert dieser Einstellung.

    VAR value = UO.moveBetweenTwoCorners()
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
# Diagonale Auflösung mit zwei blockierten Seitenquadraten.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # value=0. 0 verbietet, Nicht-Null wird zu 1. Der Server kann einen solchen Pass trotzdem ablehnen
    # aus den Client-Einstellungen.
    # applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

    VAR applied = UO.moveBetweenTwoCorners(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=0. 0 verbietet, Nicht-Null wird zu 1. Der Server kann einen solchen Pass unabhängig von der Konfiguration des Clients ablehnen.
- applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

### Auf einen Abschnitt des Skripts anwenden

```vb
# Auf einen Abschnitt des Skripts anwenden
#
# Diagonale Auflösung mit zwei blockierten Seitenquadraten.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
    # Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

    VAR previous = UO.moveBetweenTwoCorners()
    UO.moveBetweenTwoCorners(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveBetweenTwoCorners(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

---

[ru](API-UO-moveBetweenTwoCorners) · [en](API-UO-moveBetweenTwoCorners-en) · [uk](API-UO-moveBetweenTwoCorners-uk) · [de](API-UO-moveBetweenTwoCorners-de) · [fr](API-UO-moveBetweenTwoCorners-fr) · [it](API-UO-moveBetweenTwoCorners-it) · [es](API-UO-moveBetweenTwoCorners-es) · [zh-tw](API-UO-moveBetweenTwoCorners-zh-tw) · [ja](API-UO-moveBetweenTwoCorners-ja) · [ko](API-UO-moveBetweenTwoCorners-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
