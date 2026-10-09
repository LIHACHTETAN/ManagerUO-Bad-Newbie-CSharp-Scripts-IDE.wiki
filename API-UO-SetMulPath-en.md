# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves the path string mulPath to runtime.

## Exact syntax

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Parameters

- `pathValue` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Assigns mulPath = ToString or an empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetMulPath

Saves the path string mulPath to runtime.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetMulPath`.

This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.


## Examples

### Direct call

```vb
# Direct call
#
# Saves the path string mulPath to runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Saves the path string mulPath to runtime.

    # Saves the path string mulPath to runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Parameter and execution notes:**

- Saves the path string mulPath to runtime.

### Explicit option

```vb
# Explicit option
#
# Saves the path string mulPath to runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Assigns mulPath = ToString or an empty string. The file does not open, the card data does not
    # are rebooted and path availability is not checked by this function.

    # Assigns mulPath = ToString or an empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.
    UO.SetMulPath("")
End Sub
```

**Parameter and execution notes:**

- Assigns mulPath = ToString or an empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.

### Complete helper function

```vb
# Complete helper function
#
# Saves the path string mulPath to runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is the compatibility storage of the current runtime. There are no consumers in the project private
    # mulPath/showZ; the change does not reset the assets or change the altitude display.

    # This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value is transmitted without hidden object search
    UO.SetMulPath(value)
End Sub
```

**Parameter and execution notes:**

- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reset the assets or change the altitude display.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
