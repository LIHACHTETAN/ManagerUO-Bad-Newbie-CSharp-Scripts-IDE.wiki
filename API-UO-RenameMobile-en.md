# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests a character/pet name change.

## Exact syntax

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## Parameters

- `mobile` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `MobID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `newName` — Text via ToString; saved as transmitted.
- `NewName` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial, name). API does not check CanChangeName and does not change the local Name itself.
- The server checks the permission to rename. For pet, check MobileCanBeRenamed first; the request does not guarantee acceptance of the name.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests a character/pet name change.

The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial, name). API does not check CanChangeName and does not change the local Name itself.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial, name). API does not check CanChangeName and does not change the local Name itself.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RenameMobile`.

The server checks the permission to rename. For pet, check MobileCanBeRenamed first; the request does not guarantee acceptance of the name.


## Examples

### Direct call

```vb
# Direct call
#
# Requests a character/pet name change.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests a character/pet name change.

    # Requests a character/pet name change.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**Parameter and execution notes:**

- Requests a character/pet name change.

### Explicit option

```vb
# Explicit option
#
# Requests a character/pet name change.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial,
    # name). API does not check CanChangeName and does not change the local Name itself.

    # The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial, name). API does not check CanChangeName and does not change the local Name itself.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**Parameter and execution notes:**

- The order is serial, then the new name. Bridge.RenameMobile calls GameActions.Rename(serial, name). API does not check CanChangeName and does not change the local Name itself.

### Complete helper function

```vb
# Complete helper function
#
# Requests a character/pet name change.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The server checks the permission to rename. For pet, check MobileCanBeRenamed first;
    # the request does not guarantee acceptance of the name.

    # The server checks the permission to rename. For pet, check MobileCanBeRenamed first; the request does not guarantee acceptance of the name.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # Local attribute check allows request to be sent
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**Parameter and execution notes:**

- The server checks the permission to rename. For pet, check MobileCanBeRenamed first; the request does not guarantee acceptance of the name.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
