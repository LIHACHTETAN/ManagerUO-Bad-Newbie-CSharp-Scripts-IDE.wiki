# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests an update to an already loaded object.

## Exact syntax

```text
UO.UpdateObject(id:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial is not in both local tables, there is no action. This is not downloading an unknown object or confirming an update.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UpdateObject

Requests an update to an already loaded object.

For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial is not in both local tables, there is no action. This is not downloading an unknown object or confirming an update.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UpdateObject`.

#### 2. UpdateObject

For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial is not in both local tables, there is no action. This is not downloading an unknown object or confirming an update.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UpdateObject`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests an update to an already loaded object.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests an update to an already loaded object.

    # Requests an update to an already loaded object.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Requests an update to an already loaded object.

### Explicit option

```vb
# Explicit option
#
# Requests an update to an already loaded object.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial
    # is not present in both local tables, there is no action. This is not loading an unknown object and
    # no update confirmation.

    # For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial is not in both local tables, there is no action. This is not downloading an unknown object or confirming an update.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- For Mobile, RequestMobileStatus(..., true) is called, for Item - SingleClick. If serial is not in both local tables, there is no action. This is not downloading an unknown object or confirming an update.

### Complete helper function

```vb
# Complete helper function
#
# Requests an update to an already loaded object.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists only checks for local object loading
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
