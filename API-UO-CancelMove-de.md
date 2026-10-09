# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Deaktiviert die weitere Bewegung durch das Skript über MoveOff.

## Genaue Syntax

```text
UO.CancelMove() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ruft MoveOff auf, wodurch runtime/manager in den Status MoveEnabled=false versetzt wird. Um die Bewegung wieder zu ermöglichen, wird MoveOn benötigt. Der Befehl setzt bereits gesendete Schritte nicht zurück.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Deaktiviert die weitere Bewegung durch das Skript über MoveOff. Ruft MoveOff auf, wodurch runtime/manager in den Status MoveEnabled=false versetzt wird. Um die Bewegung wieder zu ermöglichen, wird MoveOn benötigt. Der Befehl setzt bereits gesendete Schritte nicht zurück.

```csharp
case "cancelmove": MoveOff(); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. MoveOff

Die `MoveOff`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `EnableMove` aufgerufen.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveOff`.

#### 3. EnableMove

Die `EnableMove`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `MoveEnabled` wird gelesen oder geändert.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `EnableMove`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Bewegung verweigern

```vb
# Bewegung verweigern
#
# Deaktiviert die weitere Bewegung durch das Skript über MoveOff.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die folgenden Bewegungsbefehle berücksichtigen die ausgeschaltete Auflösung.

    # Die folgenden Bewegungsbefehle berücksichtigen die ausgeschaltete Auflösung.
    UO.CancelMove()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die folgenden Bewegungsbefehle berücksichtigen die ausgeschaltete Auflösung.

### Bewegung wieder zulassen

```vb
# Bewegung wieder zulassen
#
# Deaktiviert die weitere Bewegung durch das Skript über MoveOff.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # MoveOn stellt die Auflösung eindeutig wieder her.

    # MoveOn stellt die Auflösung eindeutig wieder her.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MoveOn stellt die Auflösung eindeutig wieder her.

### Schutzstopp bei fehlender Verbindung

```vb
# Schutzstopp bei fehlender Verbindung
#
# Deaktiviert die weitere Bewegung durch das Skript über MoveOff.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Eine getrennte Verbindung wird als Bedingung verwendet, um weitere Schritte zu verhindern.

    # Eine getrennte Verbindung wird als Bedingung verwendet, um weitere Schritte zu verhindern.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine getrennte Verbindung wird als Bedingung verwendet, um weitere Schritte zu verhindern.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
