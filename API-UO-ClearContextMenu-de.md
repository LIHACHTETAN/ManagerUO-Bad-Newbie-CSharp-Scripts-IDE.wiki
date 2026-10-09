# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt das aktuelle lokale Kontextmenümodell.

## Genaue Syntax

```text
UO.ClearContextMenu() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ruft Dispose von ServerMenus.Context auf, wenn ein Modell vorhanden ist; Nach der nächsten Anfrage erscheint möglicherweise ein neues Servermenü. Das ist nicht CloseMenu.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt das aktuelle lokale Kontextmenümodell. Zu diesem Zeitpunkt werden `ClearContextMenu` aufgerufen. Ruft Dispose von ServerMenus.Context auf, wenn ein Modell vorhanden ist; Nach der nächsten Anfrage erscheint möglicherweise ein neues Servermenü. Das ist nicht CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

Die `ClearContextMenu`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearContextMenu`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Entfernt das aktuelle lokale Kontextmenümodell.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernt das aktuelle lokale Kontextmenümodell.

    # Entfernt das aktuelle lokale Kontextmenümodell.
    UO.ClearContextMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernt das aktuelle lokale Kontextmenümodell.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Entfernt das aktuelle lokale Kontextmenümodell.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Lokales Kontextmenü nach dem Lesen des Snapshots entfernen.

    # Lokales Kontextmenü nach dem Lesen des Snapshots entfernen.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lokales Kontextmenü nach dem Lesen des Snapshots entfernen.

### Nachreinigung

```vb
# Nachreinigung
#
# Entfernt das aktuelle lokale Kontextmenümodell.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
