# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the local flag showZ runtime.

## Exact syntax

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Parameters

- `stateValue` — 0 turns off; any non-zero integer includes.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetShowZ

Changes the local flag showZ runtime.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetShowZ`.

This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.


## Examples

### Direct call

```vb
# Direct call
#
# Changes the local flag showZ runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes the local flag showZ runtime.

    # Changes the local flag showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Parameter and execution notes:**

- Changes the local flag showZ runtime.

### Explicit option

```vb
# Explicit option
#
# Changes the local flag showZ runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself is not
    # changes coordinates and does not send the packet.

    # Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.
    UO.SetShowZ(0)
End Sub
```

**Parameter and execution notes:**

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.

### Complete helper function

```vb
# Complete helper function
#
# Changes the local flag showZ runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is the compatibility storage of the current runtime. There are no consumers in the project private
    # mulPath/showZ; the change does not reset the assets or change the altitude display.

    # This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value is transmitted without hidden object search
    UO.SetShowZ(value)
End Sub
```

**Parameter and execution notes:**

- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
