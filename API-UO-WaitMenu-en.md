# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Registers up to three one-time menu hooks.

## Exact syntax

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## Parameters

- `prompt` — Header template row server menu. Pairs are passed in order header, element.
- `MenuCaption` — Header template row server menu. Pairs are passed in order header, element.
- `prompt1` — Header template row server menu. Pairs are passed in order header, element.
- `prompt2` — Header template row server menu. Pairs are passed in order header, element.
- `prompt3` — Header template row server menu. Pairs are passed in order header, element.
- `choice` — The element selection line for the corresponding header. Not the ID buttons of the regular gump.
- `ElementCaption` — The element selection line for the corresponding header. Not the ID buttons of the regular gump.
- `choice1` — The element selection line for the corresponding header. Not the ID buttons of the regular gump.
- `choice2` — The element selection line for the corresponding header. Not the ID buttons of the regular gump.
- `choice3` — The element selection line for the corresponding header. Not the ID buttons of the regular gump.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes disposable hook; AutoMenu/two-argument VendorMenu use constant hook.
- Does not block the script until the menu appears. Hook is spent by the manager with a suitable menu; the result of execution by the server is not returned. To have a menu, use WaitingMenu, for hooks - MenuHookPresent.
- For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitMenu

Registers up to three one-time menu hooks.

Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes disposable hook; AutoMenu/two-argument VendorMenu use constant hook.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitMenu`.

#### 2. WaitMenu

Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes disposable hook; AutoMenu/two-argument VendorMenu use constant hook.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitMenu`.

#### 3. ProcessMenuHooks

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `TrySelectYokoItem`.

#### 5. Select

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

For menu/choice forms, the manager matches the first menu whose caption contains prompt, ignoring case; SessionMenu then matches the first item whose name contains choice, also ignoring case. Empty text matches any; numeric text is a literal name fragment, not an index. A successful selection sends the response and disposes the local menu. A one-shot hook is removed only after successful selection; a persistent hook remains.

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `Select`.

Does not block the script until the menu appears. Hook is spent by the manager with a suitable menu; the result of execution by the server is not returned. To have a menu, use WaitingMenu, for hooks - MenuHookPresent.


## Examples

### Direct call

```vb
# Direct call
#
# Registers up to three one-time menu hooks.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Registers up to three one-time menu hooks.

    # Registers up to three one-time menu hooks.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**Parameter and execution notes:**

- Registers up to three one-time menu hooks.

### Explicit option

```vb
# Explicit option
#
# Registers up to three one-time menu hooks.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered Forms -
    # 2/4/6 arguments. false denotes one-time hook; AutoMenu/two-argument VendorMenu
    # use constant hook.

    # Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes disposable hook; AutoMenu/two-argument VendorMenu use constant hook.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**Parameter and execution notes:**

- Each pair is transmitted _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes disposable hook; AutoMenu/two-argument VendorMenu use constant hook.

### Complete helper function

```vb
# Complete helper function
#
# Registers up to three one-time menu hooks.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Does not block the script until the menu appears. Hook is spent by the manager with a suitable menu;
    # the result of execution by the server is not returned. To have a menu, use WaitingMenu, for
    # hooks — MenuHookPresent.

    # Does not block the script until the menu appears. Hook is spent by the manager with a suitable menu; the result of execution by the server is not returned. To have a menu, use WaitingMenu, for hooks - MenuHookPresent.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Parameter and execution notes:**

- Does not block the script until the menu appears. Hook is spent by the manager with a suitable menu; the result of execution by the server is not returned. To have a menu, use WaitingMenu, for hooks - MenuHookPresent.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
