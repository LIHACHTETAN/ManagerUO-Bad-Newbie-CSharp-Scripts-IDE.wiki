# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses a seller or registers a permanent menu hook.

## Exact syntax

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## Parameters

- `vendor` — Form with one argument: serial/alias of the seller object.
- `menu` — A form with two arguments: a title and an element menu, both as text. This is a different operation; the first argument is not serial.
- `choice` — A form with two arguments: a title and an element menu, both as text. This is a different operation; the first argument is not serial.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means hook iterable.
- Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.
- For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Uses a seller or registers a permanent menu hook.

One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means hook iterable.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means hook iterable.

Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddMenuHook`.

#### 3. UseObject

Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

#### 4. ProcessMenuHooks

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `TrySelectYokoItem`.

#### 6. Select

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `Select`.

Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.


## Examples

### Direct call

```vb
# Direct call
#
# Uses a seller or registers a permanent menu hook.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Uses a seller or registers a permanent menu hook.

    # Uses a seller or registers a permanent menu hook.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**Parameter and execution notes:**

- Uses a seller or registers a permanent menu hook.

### Explicit option

```vb
# Explicit option
#
# Uses a seller or registers a permanent menu hook.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # One argument calls bridge.UseObject. Two arguments call
    # bridge.AddMenuHook(menu,choice,true), where true means repeatable hook.

    # One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means hook iterable.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**Parameter and execution notes:**

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means hook iterable.

### Complete helper function

```vb
# Complete helper function
#
# Uses a seller or registers a permanent menu hook.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Does not automatically buy or sell. Opening and selecting menus is determined by the server;
    # registered hook is valid for the following applicable menus until cancelled.

    # Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**Parameter and execution notes:**

- Does not automatically buy or sell. Opening and selecting menus is determined by the server; registered hook is valid for the following applicable menus until cancelled.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
