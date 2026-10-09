# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests status character by serial.

## Exact syntax

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array of characteristics and does not wait for a response; GetHP/GetStr after it the local model is read.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests status character by serial.

RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array of characteristics and does not wait for a response; GetHP/GetStr after it the local model is read.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array of characteristics and does not wait for a response; GetHP/GetStr after it the local model is read.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestStats`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests status character by serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests status character by serial.

    # Requests status character by serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Requests status character by serial.

### Explicit option

```vb
# Explicit option
#
# Requests status character by serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array
    # characteristics and does not expect an answer; GetHP/GetStr after it the local model is read.

    # RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array of characteristics and does not wait for a response; GetHP/GetStr after it the local model is read.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Parameter and execution notes:**

- RequestStats calls RequestMobileStatus(_world, serial, true). The call does not return an array of characteristics and does not wait for a response; GetHP/GetStr after it the local model is read.

### Complete helper function

```vb
# Complete helper function
#
# Requests status character by serial.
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
        UO.RequestStats(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
