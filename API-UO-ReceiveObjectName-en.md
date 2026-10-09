# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the object name single-click with a query.

## Exact syntax

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `timeout` — Optional Integer, milliseconds; default 0. A negative value does not add anticipation.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.
- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait may indicate timeout.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ReceiveObjectName

Requests the object name single-click with a query.

Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ReceiveObjectName`.

Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait may indicate timeout.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the object name single-click with a query.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the object name single-click with a query.

    # Requests the object name single-click with a query.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Parameter and execution notes:**

- Requests the object name single-click with a query.

### Explicit option

```vb
# Explicit option
#
# Requests the object name single-click with a query.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id)
    # empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.

    # Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pauses no more than 25 ms. An already well-known name ends the wait immediately.

### Complete helper function

```vb
# Complete helper function
#
# Requests the object name single-click with a query.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Without timeout, only Click is executed. There is no return name: read GetName separately;
    # the end of the wait may indicate timeout.

    # Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait may indicate timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Parameter and execution notes:**

- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait may indicate timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
