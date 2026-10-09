# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.

## Genaue Syntax

```text
UO.ClearUserStatics() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- State.UserStatics- und Managerobjekte werden gelöscht. Hochgeladene Kartendateien und echte Serverelemente werden nicht gelöscht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht alle Benutzereinträge static runtime und lokale statische Managerobjekte. Zu diesem Zeitpunkt werden `ClearUserStatics` aufgerufen. Der Status von `UserStatics` wird gelesen oder geändert. State.UserStatics- und Managerobjekte werden gelöscht. Hochgeladene Kartendateien und echte Serverelemente werden nicht gelöscht.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

Die `ClearUserStatics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearUserStatics`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.

    # Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.
    UO.ClearUserStatics()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Fügen Sie der aktuellen Zelle eine lokale Statik hinzu und entfernen Sie dann alle
    # benutzerdefinierten Statiken.

    # Fügen Sie der aktuellen Zelle eine lokale Statik hinzu und entfernen Sie dann alle benutzerdefinierten Statiken.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fügen Sie der aktuellen Zelle eine lokale Statik hinzu und entfernen Sie dann alle benutzerdefinierten Statiken.

### Nachreinigung

```vb
# Nachreinigung
#
# Löscht alle Benutzereinträge static runtime und lokalen statischen Managerobjekte.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
