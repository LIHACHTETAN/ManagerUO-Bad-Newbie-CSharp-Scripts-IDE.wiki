# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Analysiert die numerische Maske tile flags in ein Array von Aufzählungsnamen TileFlag.

## Genaue Syntax

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Parameter

- `Group` — Integer: Nur 1 oder 2 ermöglichen die Konvertierung; Jeder andere Wert führt zu einem leeren Array.
- `Value` — Eine Maske, die Arg in das vorzeichenbehaftete 32-Bit Integer umwandelt, dann führt bridge zu ulong. Bei Flags mit hohem 64-Bit behält dieses Formular nicht die vollständige Maske bei.

## Rückgabewert

Array-Strings mit Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden sind. Die Maske 0 liefert ein leeres Array.

## Verhalten

- Group 1 und 2 verwenden dasselbe Enum.GetValues<TileFlag>, keine unterschiedlichen Verzeichnisse. Dies ist eine lokale Maskentransformation; tiledata-Daten werden nicht angefordert.
- Die API-Registrierung verwendet Any, aber der Dispatcher Arg (1) überträgt int. Negativ int sign-extends bei Reduzierung auf ulong. GetTileFlags gibt außerdem nur die niedrigen Bits von 32 als signed zurück. Integer: Dieses kompatible Paar stellt nicht den vollständigen 64-Bitvertrag von tiledata bereit.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Analysiert die numerische Maske tile flags in ein Array von Aufzählungsnamen TileFlag. Zu diesem Zeitpunkt werden `ConvertTileFlags` aufgerufen. Group 1 und 2 verwenden dasselbe Enum.GetValues<TileFlag>, keine unterschiedlichen Verzeichnisse. Dies ist eine lokale Maskentransformation; tiledata-Daten werden nicht angefordert. Für die API-Registrierung wird Any verwendet, aber der Dispatcher Arg (1) überträgt int. Negativ int sign-extends bei Reduzierung auf ulong. GetTileFlags gibt außerdem nur die niedrigen Bits von 32 als signed zurück. Integer: Dieses kompatible Paar bietet nicht den vollständigen 64-Bitvertrag von tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

Die `ConvertTileFlags`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ConvertTileFlags`.

Ergebnis des externen Befehls: Array-Zeilen mit Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden sind. Die Maske 0 liefert ein leeres Array.


## Beispiele

### Nullmaske

```vb
# Nullmaske
#
# Analysiert die numerische Maske tile flags in ein Array von Aufzählungsnamen TileFlag.
#
# Array-Strings mit Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden
# sind. Die Maske 0 liefert ein leeres Array.

SUB Main()
    # In der Maske 0 ist kein flag ungleich Null vorhanden.

    # In der Maske 0 ist kein flag ungleich Null vorhanden.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- In der Maske 0 ist kein flag ungleich Null vorhanden.

### Low-Bit-Maske

```vb
# Low-Bit-Maske
#
# Analysiert die numerische Maske tile flags in ein Array von Aufzählungsnamen TileFlag.
#
# Array-Strings mit Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden
# sind. Die Maske 0 liefert ein leeres Array.

SUB Main()
    # Das Array enthält die echten Namen TileFlag der ausgewählten Maske.

    # Das Array enthält die echten Namen TileFlag der ausgewählten Maske.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Array enthält die echten Namen TileFlag der ausgewählten Maske.

### Falsche Gruppe

```vb
# Falsche Gruppe
#
# Analysiert die numerische Maske tile flags in ein Array von Aufzählungsnamen TileFlag.
#
# Array-Strings mit Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden
# sind. Die Maske 0 liefert ein leeres Array.

SUB Main()
    # Die Gruppe 0 wird von diesem Befehl nicht akzeptiert und gibt ein leeres Array zurück.

    # Die Gruppe 0 wird von diesem Befehl nicht akzeptiert und gibt ein leeres Array zurück.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Gruppe 0 wird von diesem Befehl nicht akzeptiert und gibt ein leeres Array zurück.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
