# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.

## Exact syntax

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Same usage path as UO.UseWorldObject. The command does not create a custom object and does not add the name AddObject.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UserObject

Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.

Same usage path as UO.UseWorldObject. The command does not create a custom object and does not add the name AddObject.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UserObject`.

#### 2. UseObject

Same usage path as UO.UseWorldObject. The command does not create a custom object and does not add the name AddObject.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not
# name graphic/type.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not
    # name graphic/type.

    # Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.

### Explicit option

```vb
# Explicit option
#
# Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not
# name graphic/type.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Same usage path as UO.UseWorldObject. The command does not create a custom object and
    # does not add the name AddObject.

    # Same usage path as UO.UseWorldObject. The command does not create a custom object and does not add the name AddObject.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Same usage path as UO.UseWorldObject. The command does not create a custom object and does not add the name AddObject.

### Complete helper function

```vb
# Complete helper function
#
# Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not
# name graphic/type.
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
        UO.UserObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
