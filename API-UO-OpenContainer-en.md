# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests to open a container.

## Exact syntax

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `timeout` — Optional Integer, milliseconds; default 0. A negative value does not add anticipation.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.
- Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. OpenContainer

Requests to open a container.

Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `OpenContainer`.

Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.


## Examples

### Direct call

```vb
# Direct call
#
# Requests to open a container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests to open a container.

    # Requests to open a container.
    UO.OpenContainer("lasttarget")
End Sub
```

**Parameter and execution notes:**

- Requests to open a container.

### Explicit option

```vb
# Explicit option
#
# Requests to open a container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. Pause
    # fixed; the presence/contents of the container are not checked.

    # Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.OpenContainer calls UseObject(id), then Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.

### Complete helper function

```vb
# Complete helper function
#
# Requests to open a container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Without timeout there is no pause. The end of a pause should not be considered evidence of an opening or complete
    # download content.

    # Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Parameter and execution notes:**

- Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
