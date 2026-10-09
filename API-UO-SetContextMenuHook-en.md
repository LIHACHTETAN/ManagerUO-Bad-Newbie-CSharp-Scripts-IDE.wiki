# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Registers a one-time selection of a context menu item.

## Exact syntax

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Parameters

- `MenuID` — Serial menu object, cast to uint; 0 fits any serial. This is not server gump ID.
- `EntryNumber` — Zero-based item index; a negative value disables the pending context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge transmits data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler is waiting for an existing matching context menu.
- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Registers a one-time selection of a context menu item.

Bridge transmits data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler is waiting for an existing matching context menu.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge transmits data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler is waiting for an existing matching context menu.

If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetContextMenuHook`.

#### 3. SetContextMenuHook

If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `SetContextMenuHook`.

#### 4. ProcessMenuHooks

If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `ProcessMenuHooks`.

If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.


## Examples

### Direct call

```vb
# Direct call
#
# Registers a one-time selection of a context menu item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Registers a one-time selection of a context menu item.

    # Registers a one-time selection of a context menu item.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Parameter and execution notes:**

- Registers a one-time selection of a context menu item.

### Explicit option

```vb
# Explicit option
#
# Registers a one-time selection of a context menu item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge transmits data to _manager.SetContextMenuHook, where it is stored
    # _contextMenuSerial/_contextMenuEntry. The ProcessMenuHooks handler is waiting for an existing match
    # context menu.

    # Bridge transmits data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler is waiting for an existing matching context menu.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Parameter and execution notes:**

- Bridge transmits data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler is waiting for an existing matching context menu.

### Complete helper function

```vb
# Complete helper function
#
# Registers a one-time selection of a context menu item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter:
    # use RequestContextMenu separately. The call itself does not block or confirm the server
    # action.

    # If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Parameter and execution notes:**

- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
