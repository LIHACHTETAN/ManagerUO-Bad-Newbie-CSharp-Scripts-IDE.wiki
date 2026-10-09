# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Locally sets the overall illumination of the client.

## Exact syntax

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## Parameters

- `value` — Optional integer: 0..30, limited to this range. The no-argument form uses 0; This is a write, not a read.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight assigns Light.Overall and Light.RealOverall the limited value of byte.
- Does not change the illumination of other players and does not request it from the server. The following lighting server package can replace the value.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Locally sets the overall illumination of the client.

ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight assigns Light.Overall and Light.RealOverall the limited value of byte.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight assigns Light.Overall and Light.RealOverall the limited value of byte.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetLight`.

Does not change the illumination of other players and does not request it from the server. The following lighting server package can replace the value.


## Examples

### Direct call

```vb
# Direct call
#
# Locally sets the overall illumination of the client.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Locally sets the overall illumination of the client.

    # Locally sets the overall illumination of the client.
    UO.Light()
End Sub
```

**Parameter and execution notes:**

- Locally sets the overall illumination of the client.

### Explicit option

```vb
# Explicit option
#
# Locally sets the overall illumination of the client.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight
    # assigns Light.Overall and Light.RealOverall the limited value byte.

    # ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight assigns Light.Overall and Light.RealOverall the limited value of byte.
    UO.Light(15)
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias passes Arg(0), where the missing argument is 0. SetLight assigns Light.Overall and Light.RealOverall the limited value of byte.

### Complete helper function

```vb
# Complete helper function
#
# Locally sets the overall illumination of the client.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Does not change the illumination of other players and does not request it from the server. Next server
    # lighting package can replace the value.

    # Does not change the illumination of other players and does not request it from the server. The following lighting server package can replace the value.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**Parameter and execution notes:**

- Does not change the illumination of other players and does not request it from the server. The following lighting server package can replace the value.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
