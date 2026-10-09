# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the character's combat or peaceful mode.

## Exact syntax

```text
UO.SetWarMode(Value:Any) -> Unit
```

## Parameters

- `Value` — 0 - peaceful mode; any non-zero integer is combat mode.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the character's combat or peaceful mode.

WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WarMode`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the character's combat or peaceful mode.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the character's combat or peaceful mode.

    # Requests the character's combat or peaceful mode.
    UO.SetWarMode(1)
End Sub
```

**Parameter and execution notes:**

- Requests the character's combat or peaceful mode.

### Explicit option

```vb
# Explicit option
#
# Requests the character's combat or peaceful mode.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # WarMode transfers mode to GameActions.ToggleWarMode: 0 disables, any non-zero value
    # includes. Without Player there is no action.

    # WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.
    UO.SetWarMode(0)
End Sub
```

**Parameter and execution notes:**

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.

### Complete helper function

```vb
# Complete helper function
#
# Requests the character's combat or peaceful mode.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode is passed as a separate argument
    UO.SetWarMode(mode)
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
