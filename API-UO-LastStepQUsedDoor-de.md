# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder ändert manuell die Markierung des Türöffnungsversuchs mit dem letzten Befehl StepQ.

## Genaue Syntax

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Parameter

- `value` — Optionale Ganzzahl. Genau diese Zahl wird mit dem Argument gespeichert; Ohne Argument wird der Lesevorgang durchgeführt.

## Rückgabewert

Integer – gespeicherte Markierung. Das übliche StepQ setzt es auf 0 zurück und schreibt, wenn moveOpenDoor aktiviert ist, das Ergebnis von TryOpenDoorForStep: 1, wenn ein Versuch erkannt wird, andernfalls 0. Das manuelle Formular erlaubt andere Nummern. Dies ist keine serial-Tür oder eine Bestätigung ihrer Öffnung.

## Verhalten

- Die Prüfung liest den Türstatus nicht vom Server. Der Fallback-Aufruf OpenDoor verändert die Nullmarke nicht.
- Wenn StepQ aufgrund der Verbindung/Ausdauer vorzeitig fehlschlägt, ist der Reset noch nicht durchgeführt, sodass der vorherige Wert möglicherweise bestehen bleibt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest oder ändert manuell die Markierung des Versuchs, die Tür mit dem letzten Befehl StepQ zu öffnen.

Eingetragene Formulare:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

Die Prüfung liest den Türstatus nicht vom Server. Der Backup-Aufruf OpenDoor verändert die Nullmarke nicht.

Getestetes Fragment C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer – gespeicherte Markierung. Das übliche StepQ setzt es auf 0 zurück und schreibt, wenn moveOpenDoor aktiviert ist, das Ergebnis von TryOpenDoorForStep: 1, wenn ein Versuch erkannt wird, andernfalls 0. Das manuelle Formular erlaubt andere Nummern. Dies ist keine serial-Tür oder eine Bestätigung ihrer Öffnung.


## Beispiele

### Markierung lesen

```vb
# Markierung lesen
#
# Liest oder ändert manuell die Markierung des Türöffnungsversuchs mit dem letzten Befehl StepQ.
#
# Integer – gespeicherte Markierung. Der übliche StepQ setzt es auf 0 zurück und wenn moveOpenDoor eingeschaltet wird
# schreibt das Ergebnis TryOpenDoorForStep: 1, wenn ein Versuch erkannt wird, ansonsten 0. Manuelles Formular
# erlaubt andere Zahlen. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

SUB Main()
    # Ohne Argumente wird die gespeicherte Nummer gelesen.
    # Verwenden Sie es nicht als ID für UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Argumente wird die gespeicherte Nummer gelesen.
- Verwenden Sie es nicht als ID für UseObject.

### Zurücksetzen, bevor Sie einen Schritt versuchen

```vb
# Zurücksetzen, bevor Sie einen Schritt versuchen
#
# Liest oder ändert manuell die Markierung des Türöffnungsversuchs mit dem letzten Befehl StepQ.
#
# Integer – gespeicherte Markierung. Der übliche StepQ setzt es auf 0 zurück und wenn moveOpenDoor eingeschaltet wird
# schreibt das Ergebnis TryOpenDoorForStep: 1, wenn ein Versuch erkannt wird, ansonsten 0. Manuelles Formular
# erlaubt andere Zahlen. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

SUB Main()
    # value=0 löscht die vorherige Markierung. direction=2 - E; run=FALSE.
    # Das Ergebnis StepQ und die Türmarke haben unterschiedliche Bedeutungen.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=0 löscht die vorherige Markierung. direction=2 - E; run=FALSE.
- Das Ergebnis StepQ und die Türmarke haben unterschiedliche Bedeutungen.

### Markierung speichern und wiederherstellen

```vb
# Markierung speichern und wiederherstellen
#
# Liest oder ändert manuell die Markierung des Türöffnungsversuchs mit dem letzten Befehl StepQ.
#
# Integer – gespeicherte Markierung. Der übliche StepQ setzt es auf 0 zurück und wenn moveOpenDoor eingeschaltet wird
# schreibt das Ergebnis TryOpenDoorForStep: 1, wenn ein Versuch erkannt wird, ansonsten 0. Manuelles Formular
# erlaubt andere Zahlen. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

SUB Main()
    # previous – gespeicherter Wert.
    # Bei der manuellen Wiederherstellung wird keine Aktion an der Tür ausgeführt.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- previous – gespeicherter Wert.
- Bei der manuellen Wiederherstellung wird keine Aktion an der Tür ausgeführt.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
