# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.

## Genaue Syntax

```text
UO.GetContextMenu() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array Zeilen aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein leeres Array.

## Verhalten

- Sendet kein RequestContextMenu und wartet nicht auf eine Serverantwort. Um ein neues Menü zu erhalten, fordern Sie es zunächst separat an und warten Sie, bis das Modell angezeigt wird. ClearContextMenu löscht das Modell nach dem Lesen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells. Zu diesem Zeitpunkt werden `GetContextMenu` aufgerufen. Sendet kein RequestContextMenu und wartet nicht auf eine Serverantwort. Um ein neues Menü zu erhalten, fordern Sie es zunächst separat an und warten Sie, bis das Modell angezeigt wird. ClearContextMenu löscht das Modell nach dem Lesen.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 3. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 4. GetContextMenu

Die `GetContextMenu`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetContextMenu`.

#### 5. GetYokoItems

Die `GetYokoItems`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `GetYokoItems`.

#### 6. GetYokoItems

Die `GetYokoItems`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `GetYokoItems`.

Ergebnis des externen Befehls: Array-Zeilen von ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein leeres Array.


## Beispiele

### Aktuelles Menü lesen

```vb
# Aktuelles Menü lesen
#
# Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.
#
# Array Zeilen aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein
# leeres Array.

SUB Main()
    # Das vorhandene Modell wird gelesen.

    # Das vorhandene Modell wird gelesen.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das vorhandene Modell wird gelesen.

### Fordern Sie an und lesen Sie später

```vb
# Fordern Sie an und lesen Sie später
#
# Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.
#
# Array Zeilen aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein
# leeres Array.

SUB Main()
    # 500 ms – Beispielpause, keine Garantie für eine Serverantwort; Ein leeres Array ist
    # akzeptabel.

    # 500 ms – Beispielpause, keine Garantie für eine Serverantwort; Ein leeres Array ist akzeptabel.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 500 ms – Beispielpause, keine Garantie für eine Serverantwort; Ein leeres Array ist akzeptabel.

### Bild vor der Reinigung

```vb
# Bild vor der Reinigung
#
# Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.
#
# Array Zeilen aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein
# leeres Array.

SUB Main()
    # Das gespeicherte Array verschwindet nach dem Löschen des Menümodells nicht.

    # Das gespeicherte Array verschwindet nach dem Löschen des Menümodells nicht.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gespeicherte Array verschwindet nach dem Löschen des Menümodells nicht.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
