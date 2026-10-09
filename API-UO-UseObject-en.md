# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; The item is not searched for type.

## Exact syntax

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- GetObject resolves alias; unknown name gives -1. After calling runtime, it updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UseObject

Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; The item is not searched for type.

GetObject resolves alias; unknown name gives -1. After calling runtime, it updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseObject`.

#### 2. UseObject

GetObject resolves alias; unknown name gives -1. After calling runtime, it updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; subject
# not searched for type.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; subject
    # not searched for type.

    # Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; The item is not searched for type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; The item is not searched for type.

### Explicit option

```vb
# Explicit option
#
# Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; subject
# not searched for type.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # GetObject resolves alias; unknown name gives -1. After calling runtime updates TicksUse
    # value UO.Timer; This is the moment of the request, not the server's confirmation.

    # GetObject resolves alias; unknown name gives -1. After calling runtime, it updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- GetObject resolves alias; unknown name gives -1. After calling runtime, it updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

### Complete helper function

```vb
# Complete helper function
#
# Requests the use of the object by serial. Bridge calls GameActions.DoubleClick; subject
# not searched for type.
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
        UO.UseObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
