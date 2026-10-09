# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses a container/object, typically requesting that it be opened.

## Exact syntax

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Parameters

- `container` — Optional serial/alias. Default is bridge.LastTarget. The command does not check for IsContainer or affiliation.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is a regular double-click request, and not a separate client algorithm for the Snooping skill.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Uses a container/object, typically requesting that it be opened.

ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is a regular double-click request, and not a separate client algorithm for the Snooping skill.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is a regular double-click request, and not a separate client algorithm for the Snooping skill.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Uses a container/object, typically requesting that it be opened.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Uses a container/object, typically requesting that it be opened.

    # Uses a container/object, typically requesting that it be opened.
    UO.Snoop()
End Sub
```

**Parameter and execution notes:**

- Uses a container/object, typically requesting that it be opened.

### Explicit option

```vb
# Explicit option
#
# Uses a container/object, typically requesting that it be opened.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is normal
    # double-click is a request, not a separate client algorithm for the Snooping skill.

    # ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is a regular double-click request, and not a separate client algorithm for the Snooping skill.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls bridge.UseObject(Arg(0,bridge.LastTarget)). This is a regular double-click request, and not a separate client algorithm for the Snooping skill.

### Complete helper function

```vb
# Complete helper function
#
# Uses a container/object, typically requesting that it be opened.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
