# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.

## Exact syntax

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to be opened.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.

ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to be opened.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to be opened.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.

    # Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.

### Explicit option

```vb
# Explicit option
#
# Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ObjID refers to the character, not the ID scroll button. The call does not read the structure paperdoll and
    # doesn't wait for it to open.

    # ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to be opened.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Parameter and execution notes:**

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to be opened.

### Complete helper function

```vb
# Complete helper function
#
# Uses the specified serial through bridge.UseObject, usually unlocking a paperdoll character.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
