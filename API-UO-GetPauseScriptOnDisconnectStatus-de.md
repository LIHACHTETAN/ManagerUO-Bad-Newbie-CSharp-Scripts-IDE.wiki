# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Skriptpauseneinstellung, wenn der Manager deaktiviert ist.

## Genaue Syntax

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – PauseScriptsOnDisconnect aktiviert; 0 – deaktiviert.

## Verhalten

- Liest das Manager-Flag, nicht die aktuelle Pause eines einzelnen Skripts. Der Anruf selbst wird weder pausiert noch fortgesetzt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die Skriptpauseneinstellung, wenn der Manager deaktiviert ist. Zu diesem Zeitpunkt werden `GetPauseScriptOnDisconnectStatus` aufgerufen. Liest das Manager-Flag, nicht die aktuelle Pause eines einzelnen Skripts. Der Anruf selbst wird weder pausiert noch fortgesetzt.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

Die `GetPauseScriptOnDisconnectStatus`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetPauseScriptOnDisconnectStatus`.

Ergebnis des externen Befehls: Integer 1 - PauseScriptsOnDisconnect aktiviert; 0 – deaktiviert.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Liest die Skriptpauseneinstellung, wenn der Manager deaktiviert ist.
#
# Integer 1 – PauseScriptsOnDisconnect aktiviert; 0 – deaktiviert.

SUB Main()
    # Der Wert beschreibt die Managereinstellung.

    # Der Wert beschreibt die Managereinstellung.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert beschreibt die Managereinstellung.

### Überprüfen Sie die Verbindung separat

```vb
# Überprüfen Sie die Verbindung separat
#
# Liest die Skriptpauseneinstellung, wenn der Manager deaktiviert ist.
#
# Integer 1 – PauseScriptsOnDisconnect aktiviert; 0 – deaktiviert.

SUB Main()
    # Das Konfigurationsflag und die Verbindung werden unabhängig voneinander gelesen.

    # Das Konfigurationsflag und die Verbindung werden unabhängig voneinander gelesen.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Konfigurationsflag und die Verbindung werden unabhängig voneinander gelesen.

### Wert sparen

```vb
# Wert sparen
#
# Liest die Skriptpauseneinstellung, wenn der Manager deaktiviert ist.
#
# Integer 1 – PauseScriptsOnDisconnect aktiviert; 0 – deaktiviert.

SUB Main()
    # Die Variable enthält eine Momentaufnahme der Einstellung zum Zeitpunkt des Lesens.

    # Die Variable enthält eine Momentaufnahme der Einstellung zum Zeitpunkt des Lesens.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Variable enthält eine Momentaufnahme der Einstellung zum Zeitpunkt des Lesens.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
