# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints the known object hue.

## Exact syntax

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Parameters

- `object` — Optional serial/alias. Without an argument - bridge.LastTarget, not self.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For the value Integer use GetColor; the result of this command does not return hue.
- Local color is readable; an unknown object gives the value GetColor according to the rules bridge (usually 0). Zero hue in itself does not prove the absence of an object.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Prints the known object hue.

ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For the value Integer use GetColor; the result of this command does not return hue.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For the value Integer use GetColor; the result of this command does not return hue.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetColor`.

Local color is readable; an unknown object gives the value GetColor according to the rules bridge (usually 0). Zero hue in itself does not prove the absence of an object.


## Examples

### Direct call

```vb
# Direct call
#
# Prints the known object hue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prints the known object hue.

    # Prints the known object hue.
    UO.InfoColor()
End Sub
```

**Parameter and execution notes:**

- Prints the known object hue.

### Explicit option

```vb
# Explicit option
#
# Prints the known object hue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs via
    # SystemMessage. For the value Integer use GetColor; this command does not return the result
    # hue.

    # ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For the value Integer use GetColor; the result of this command does not return hue.
    UO.InfoColor("self")
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For the value Integer use GetColor; the result of this command does not return hue.

### Complete helper function

```vb
# Complete helper function
#
# Prints the known object hue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Local color is readable; an unknown object gives the value GetColor according to the rules bridge (usually
    # 0). Zero hue in itself does not prove the absence of an object.

    # Local color is readable; an unknown object gives the value GetColor according to the rules bridge (usually 0). Zero hue in itself does not prove the absence of an object.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Parameter and execution notes:**

- Local color is readable; an unknown object gives the value GetColor according to the rules bridge (usually 0). Zero hue in itself does not prove the absence of an object.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
