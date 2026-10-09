# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.

## Genaue Syntax

```text
UO.CloseHandle() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- CloseUO wird an denselben bridge.CloseHandle gesendet. Exit läuft im Spielthread; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl schließt kein separates gump.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. CloseHandle

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf. Zu diesem Zeitpunkt werden `CloseHandle` aufgerufen. CloseUO wird an denselben bridge.CloseHandle gesendet. Exit läuft im Spielthread; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl schließt kein separates gump.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CloseHandle`.

#### 2. CloseHandle

Die `CloseHandle`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CloseHandle`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Client beenden

```vb
# Client beenden
#
# Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Aufruf fordert die Beendigung der Clientanwendung an.

    # Der Aufruf fordert die Beendigung der Clientanwendung an.
    UO.CloseHandle()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf fordert die Beendigung der Clientanwendung an.

### Explizite Beendigungsbedingung

```vb
# Explizite Beendigungsbedingung
#
# Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

    # Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

### Abschlussverfahren

```vb
# Abschlussverfahren
#
# Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.
#
# Unit – Es gibt keinen Rückgabewert.

SUB FinishClient(enabled)
    # Die Ausgabe wird nur gesendet, wenn enabled ungleich Null ist.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # Ein vollständig deklariertes helper ermöglicht die explizite Aktivierung der Ausgabe.

    FinishClient(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein vollständig deklariertes helper ermöglicht die explizite Aktivierung der Ausgabe.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
