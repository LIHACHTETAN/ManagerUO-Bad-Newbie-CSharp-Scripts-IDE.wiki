# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the numeric ID gump to the local exclusion list used by `UO.GetGumpInfo`.

## Exact syntax

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Parameters

- `ID` — numeric ID gump, which returns `UO.GetGumpInfo`.

## Returns

`Unit`. Adding ID does not close the window or confirm that the server has processed it.

## Behavior

- The list is stored in the current state BASIC runtime. If the ID of the current gump matches, the subsequent `UO.GetGumpInfo(index)` returns an empty array. The command does not close gump or change the list of visible windows. `UO.ClearGumpsIgnore()` clears exceptions for both ID and serial.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds the numeric ID gump to the local exclusion list used by `UO.GetGumpInfo`. The status of `IgnoredGumpIds` is read or changed. The list is stored in the current state BASIC runtime. If the ID of the current gump matches, the subsequent `UO.GetGumpInfo(index)` returns an empty array. The command does not close gump and does not change the list of visible windows. `UO.ClearGumpsIgnore()` clears exceptions for both ID and serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

External command result: `Unit`. Adding ID does not close the window or confirm that the server has processed it.


## Examples

### Exclude gump with ID 123 from the result of UO.GetGumpInfo.

```vb
# Exclude gump with ID 123 from the result of UO.GetGumpInfo.
#
# Adds the numeric ID gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding ID does not close the window or confirm that the server has processed it.

SUB Main()
    # Exclude gump with ID 123 from the result of UO.GetGumpInfo.

    # Exclude gump with ID 123 from the result of UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Parameter and execution notes:**

- Exclude gump with ID 123 from the result of UO.GetGumpInfo.

### Store ID in a variable before adding an exception.

```vb
# Store ID in a variable before adding an exception.
#
# Adds the numeric ID gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding ID does not close the window or confirm that the server has processed it.

SUB Main()
    # Store ID in a variable before adding an exception.

    # Store ID in a variable before adding an exception.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Parameter and execution notes:**

- Store ID in a variable before adding an exception.

### Add some ID; each exception affects GetGumpInfo.

```vb
# Add some ID; each exception affects GetGumpInfo.
#
# Adds the numeric ID gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding ID does not close the window or confirm that the server has processed it.

SUB Main()
    # Add some ID; each exception affects GetGumpInfo.

    # Add some ID; each exception affects GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Parameter and execution notes:**

- Add some ID; each exception affects GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
