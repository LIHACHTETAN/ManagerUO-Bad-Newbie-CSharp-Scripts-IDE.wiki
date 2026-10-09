# UO.moveExitOnDisconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.

## Genaue Syntax

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

## Parameter

- `value` — Optionaler neuer Wert. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Durch das Deaktivieren der Überprüfung wird verhindert, dass Sie sich ohne Verbindung auf dem Server bewegen.

## Rückgabewert

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.

Eingetragene Formulare:
```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

Die Einstellung wird im Zustand runtime gespeichert und von den entsprechenden Befehlen beim Start verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.

Getestetes Fragment C#:
```csharp
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # Es gibt keine Argumente, der Zustand ändert sich nicht.
    # value ist der numerische Wert dieser Einstellung.

    VAR value = UO.moveExitOnDisconnect()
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
# Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # value=1. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Wenn Sie die Prüfung deaktivieren, können Sie nicht weitermachen
    # Server ohne Verbindung.
    # applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

    VAR applied = UO.moveExitOnDisconnect(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=1. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Durch das Deaktivieren der Überprüfung wird verhindert, dass Sie sich ohne Verbindung auf dem Server bewegen.
- applied zeigt den gespeicherten Wert an, nicht die erfolgreiche Zielerreichung.

### Auf einen Abschnitt des Skripts anwenden

```vb
# Auf einen Abschnitt des Skripts anwenden
#
# Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.
#
# Integer ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit Argumentrückgaben
# der Wert nach Anwendung der Regeln ist höher. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

SUB Main()
    # previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
    # Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

    VAR previous = UO.moveExitOnDisconnect()
    UO.moveExitOnDisconnect(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveExitOnDisconnect(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous speichert die ursprüngliche Einstellung; NewMoveXY ist auf 3000 ms beschränkt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

---

[ru](API-UO-moveExitOnDisconnect) · [en](API-UO-moveExitOnDisconnect-en) · [uk](API-UO-moveExitOnDisconnect-uk) · [de](API-UO-moveExitOnDisconnect-de) · [fr](API-UO-moveExitOnDisconnect-fr) · [it](API-UO-moveExitOnDisconnect-it) · [es](API-UO-moveExitOnDisconnect-es) · [zh-tw](API-UO-moveExitOnDisconnect-zh-tw) · [ja](API-UO-moveExitOnDisconnect-ja) · [ko](API-UO-moveExitOnDisconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
