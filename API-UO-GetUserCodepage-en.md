# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns Encoding.Default.CodePage without reading profile settings.

## Exact syntax

```text
UO.GetUserCodepage() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - Encoding.Default.CodePage of the current process. This is the .NET encoding, not the selected UO speech encoding.

## Behavior

- Returns Encoding.Default.CodePage without reading profile settings. The value depends on the environment .NET; it cannot be considered guaranteed Windows ANSI.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetUserCodepage

Returns Encoding.Default.CodePage without reading profile settings.

Integer - Encoding.Default.CodePage of the current process. This is the .NET encoding, not the selected UO speech encoding.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetUserCodepage`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Returns Encoding.Default.CodePage without reading profile settings.
#
# Integer - Encoding.Default.CodePage of the current process. This is the .NET encoding, not the chosen one
# speech encoding UO.

Sub Main()
    # Returns Encoding.Default.CodePage without reading profile settings.

    # Returns Encoding.Default.CodePage without reading profile settings.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Parameter and execution notes:**

- Returns Encoding.Default.CodePage without reading profile settings.

### Explicit option

```vb
# Explicit option
#
# Returns Encoding.Default.CodePage without reading profile settings.
#
# Integer - Encoding.Default.CodePage of the current process. This is the .NET encoding, not the chosen one
# speech encoding UO.

Sub Main()
    # Returns Encoding.Default.CodePage without reading profile settings. Value depends on environment
    # .NET; it cannot be considered guaranteed Windows ANSI.

    # Returns Encoding.Default.CodePage without reading profile settings. The value depends on the environment .NET; it cannot be considered guaranteed Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Parameter and execution notes:**

- Returns Encoding.Default.CodePage without reading profile settings. The value depends on the environment .NET; it cannot be considered guaranteed Windows ANSI.

### Complete helper function

```vb
# Complete helper function
#
# Returns Encoding.Default.CodePage without reading profile settings.
#
# Integer - Encoding.Default.CodePage of the current process. This is the .NET encoding, not the chosen one
# speech encoding UO.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
