# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses the current character, usually revealing paperdoll.

## Exact syntax

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or pressing of the paperdoll element; this is a normal request UseObject for self.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Uses the current character, usually revealing paperdoll.

ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or pressing of the paperdoll element; this is a normal request UseObject for self.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or pressing of the paperdoll element; this is a normal request UseObject for self.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Uses the current character, usually revealing paperdoll.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Uses the current character, usually revealing paperdoll.

    # Uses the current character, usually revealing paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Parameter and execution notes:**

- Uses the current character, usually revealing paperdoll.

### Explicit option

```vb
# Explicit option
#
# Uses the current character, usually revealing paperdoll.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). No separate reading
    # or pressing the element paperdoll; this is a normal request UseObject for self.

    # ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or pressing of the paperdoll element; this is a normal request UseObject for self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or pressing of the paperdoll element; this is a normal request UseObject for self.

### Complete helper function

```vb
# Complete helper function
#
# Uses the current character, usually revealing paperdoll.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
