# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds serial gump to the local exclusion list used by `UO.GetGumpInfo`.

## Exact syntax

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Parameters

- `Serial` — numeric serial gump, which returns `UO.GetGumpInfo`.

## Returns

`Unit`. Adding serial does not close the window or confirm that the server has processed it.

## Behavior

- The list is stored in the current state BASIC runtime. If the serial of the current gump matches, the subsequent `UO.GetGumpInfo(index)` returns an empty array. The command does not close gump or change the list of visible windows. `UO.ClearGumpsIgnore()` clears exceptions for both serial and ID.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds serial gump to the local exclusion list used by `UO.GetGumpInfo`. The status of `IgnoredGumpSerials` is read or changed. The list is stored in the current state BASIC runtime. If the serial of the current gump matches, the subsequent `UO.GetGumpInfo(index)` returns an empty array. The command does not close gump and does not change the list of visible windows. `UO.ClearGumpsIgnore()` clears exceptions for both serial and ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

External command result: `Unit`. Adding serial does not close the window or confirm that the server has processed it.


## Examples

### Exclude gump with serial 1073741824 from the result of UO.GetGumpInfo.

```vb
# Exclude gump with serial 1073741824 from the result of UO.GetGumpInfo.
#
# Adds serial gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding serial does not close the window or confirm that the server has processed it.

SUB Main()
    # Exclude gump with serial 1073741824 from the result of UO.GetGumpInfo.

    # Exclude gump with serial 1073741824 from the result of UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Parameter and execution notes:**

- Exclude gump with serial 1073741824 from the result of UO.GetGumpInfo.

### Pass serial from variable.

```vb
# Pass serial from variable.
#
# Adds serial gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding serial does not close the window or confirm that the server has processed it.

SUB Main()
    # Pass serial from variable.

    # Pass serial from variable.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Parameter and execution notes:**

- Pass serial from variable.

### Exclude two serial gump from the issuance of GetGumpInfo.

```vb
# Exclude two serial gump from the issuance of GetGumpInfo.
#
# Adds serial gump to the local exclusion list used by `UO.GetGumpInfo`.
#
# `Unit`. Adding serial does not close the window or confirm that the server has processed it.

SUB Main()
    # Exclude two serial gump from the issuance of GetGumpInfo.

    # Exclude two serial gump from the issuance of GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Parameter and execution notes:**

- Exclude two serial gump from the issuance of GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
