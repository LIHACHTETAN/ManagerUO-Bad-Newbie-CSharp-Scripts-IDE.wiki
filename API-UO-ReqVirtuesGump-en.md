# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests a character's virtues window.

## Exact syntax

```text
UO.ReqVirtuesGump() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- RequestVirtuesGump with Player summons ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests a character's virtues window.

RequestVirtuesGump with Player summons ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump with Player summons ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestVirtuesGump`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests a character's virtues window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests a character's virtues window.

    # Requests a character's virtues window.
    UO.ReqVirtuesGump()
End Sub
```

**Parameter and execution notes:**

- Requests a character's virtues window.

### Explicit option

```vb
# Explicit option
#
# Requests a character's virtues window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # RequestVirtuesGump with Player calls ReplyGump with gumpID=0x1CD, button=1 and serial
    # character. Without Player there is no request.

    # RequestVirtuesGump with Player summons ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Parameter and execution notes:**

- RequestVirtuesGump with Player summons ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.

### Complete helper function

```vb
# Complete helper function
#
# Requests a character's virtues window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
