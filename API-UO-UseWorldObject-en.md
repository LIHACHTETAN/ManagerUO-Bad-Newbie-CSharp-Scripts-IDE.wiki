# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.

## Exact syntax

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- In metadata registered directly to UserObject. This is a normal use of serial, not searching the entire server world.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UserObject

Resolves serialOrName through GetObject and calls UseObject. String name is an object alias, not the name graphic/type.

In metadata registered directly to UserObject. This is a normal use of serial, not searching the entire server world.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UserObject`.

#### 2. UseObject

In metadata registered directly to UserObject. This is a normal use of serial, not searching the entire server world.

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
        UO.UseWorldObject(id)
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
    # In metadata registered directly to UserObject. This is a normal use of serial, not a search
    # throughout the server world.

    # In metadata registered directly to UserObject. This is a normal use of serial, not searching the entire server world.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- In metadata registered directly to UserObject. This is a normal use of serial, not searching the entire server world.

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
        UO.UseWorldObject(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
