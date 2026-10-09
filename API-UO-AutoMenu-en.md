# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Registers a permanent menu hook: when a server menu with a suitable signature appears, the client selects the appropriate item. The call does not open the menu and does not wait for it synchronously.

## Exact syntax

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## Parameters

- `prompt` — substring of the server menu title.
- `choice` — substring of the menu item signature.

## Returns

`Unit`. The call only logs hook and does not report whether the menu was found or whether the item was successfully selected.

## Behavior

- Each time the client is updated, hook looks for a server menu that has not yet been closed, the title of which contains `prompt`. If an item is found whose signature contains `choice`, the client selects it. Hook remains registered after selection, so it will work on subsequent matching menus. You can remove hooks through `UO.CancelMenu()`.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Registers a permanent menu hook: when a server menu with a suitable signature appears, the client selects the appropriate item. The call does not open the menu and does not wait for it synchronously. At this stage `AddMenuHook` are called. Each time the client is updated, hook looks for a server menu that has not yet been closed, the title of which contains `prompt`. If an item is found whose signature contains `choice`, the client selects it. Hook remains registered after selection, so it will work on subsequent suitable menus. You can remove hooks through `UO.CancelMenu()`.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

The `AddMenuHook` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `AddMenuHook` are called.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddMenuHook`.

External command result: `Unit`. The call only logs hook and does not report whether the menu was found or whether the item was successfully selected.


## Examples

### Wait for a menu with the title "Choose material" and select the item with the text "Copper".

```vb
# Wait for a menu with the title "Choose material" and select the item with the text "Copper".
#
# Registers a permanent menu hook: when a server menu with a suitable signature appears, the
# client selects the appropriate item. The call does not open the menu and does not wait for it
# synchronously.
#
# `Unit`. The call only logs hook and does not report whether the menu was found or whether the
# item was successfully selected.

SUB Main()
    # Wait for a menu with the title "Choose material" and select the item with the text "Copper".

    # Wait for a menu with the title "Choose material" and select the item with the text "Copper".
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**Parameter and execution notes:**

- Wait for a menu with the title "Choose material" and select the item with the text "Copper".

### Substrings are compared case-insensitively; hook also applies to subsequent matched menus.

```vb
# Substrings are compared case-insensitively; hook also applies to subsequent matched menus.
#
# Registers a permanent menu hook: when a server menu with a suitable signature appears, the
# client selects the appropriate item. The call does not open the menu and does not wait for it
# synchronously.
#
# `Unit`. The call only logs hook and does not report whether the menu was found or whether the
# item was successfully selected.

SUB Main()
    # Substrings are compared case-insensitively; hook also applies to subsequent matched menus.

    # Substrings are compared case-insensitively; hook also applies to subsequent matched menus.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**Parameter and execution notes:**

- Substrings are compared case-insensitively; hook also applies to subsequent matched menus.

### Register hook for the duration of this task, then delete all hooks of this client.

```vb
# Register hook for the duration of this task, then delete all hooks of this client.
#
# Registers a permanent menu hook: when a server menu with a suitable signature appears, the
# client selects the appropriate item. The call does not open the menu and does not wait for it
# synchronously.
#
# `Unit`. The call only logs hook and does not report whether the menu was found or whether the
# item was successfully selected.

SUB Main()
    # Register hook for the duration of this task, then delete all hooks of this client.
    # Other script actions can be performed before the menu appears.

    # Register hook for the duration of this task, then delete all hooks of this client.
    UO.AutoMenu('Choose material', 'Iron')
    # Other script actions can be performed before the menu appears.
    UO.CancelMenu()
END SUB
```

**Parameter and execution notes:**

- Register hook for the duration of this task, then delete all hooks of this client.
- Other script actions can be performed before the menu appears.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
