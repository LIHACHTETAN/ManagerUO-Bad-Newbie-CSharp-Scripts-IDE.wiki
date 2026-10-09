# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns four fields of the current client connection configuration.

## Exact syntax

```text
UO.ExtendedInfo() -> Any
```

## Parameters

No parameters.

## Returns

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Behavior

- Field order is fixed. ClientPath and CurrentProfilePath are client paths. GameServerAddress and GameServerPort read global Settings.GlobalSettings.IP/Port; they report configuration, not the actual peer of a Manager session. No password is included and no server query is sent. Values may be empty before a profile/connection is selected.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns four fields of the current client connection configuration. Field order is fixed. ClientPath and CurrentProfilePath are client paths. GameServerAddress and GameServerPort read global Settings.GlobalSettings.IP/Port; they report configuration, not the actual peer of a Manager session. No password is included and no server query is sent. Values may be empty before a profile/connection is selected.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

External command result: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Examples

### Output fields

```vb
# Output fields
#
# Returns four fields of the current client connection configuration.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # The array contains mixed types, so CStr is used.

    # The array contains mixed types, so CStr is used.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Parameter and execution notes:**

- The array contains mixed types, so CStr is used.

### Print address and port

```vb
# Print address and port
#
# Returns four fields of the current client connection configuration.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Indexes 2 and 3 - address and port.

    # Indexes 2 and 3 - address and port.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Parameter and execution notes:**

- Indexes 2 and 3 - address and port.

### Read profile path

```vb
# Read profile path
#
# Returns four fields of the current client connection configuration.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # The 1 index is CurrentProfilePath, not ClientPath.

    # The 1 index is CurrentProfilePath, not ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Parameter and execution notes:**

- The 1 index is CurrentProfilePath, not ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
