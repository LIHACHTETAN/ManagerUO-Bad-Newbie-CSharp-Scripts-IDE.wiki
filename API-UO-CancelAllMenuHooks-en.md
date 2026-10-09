# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes all registered automatic hooks old client server menus.

## Exact syntax

```text
UO.CancelAllMenuHooks() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Calls ClearMenuHooks manager. Removes one-time and persistent selection rules, including AutoMenu and WaitMenu. This command does not close already open menus; CloseMenu is used for this.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes all registered automatic hooks old client server menus. At this stage `ClearMenuHooks` are called. Calls ClearMenuHooks manager. Removes one-time and persistent selection rules, including AutoMenu and WaitMenu. This command does not close already open menus; CloseMenu is used for this.

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

The `ClearMenuHooks` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearMenuHooks`.

Result of the external command: Unit - no return value.


## Examples

### Remove all hooks

```vb
# Remove all hooks
#
# Removes all registered automatic hooks old client server menus.
#
# Unit - There is no return value.

SUB Main()
    # The deletion applies to the entire client set menu hooks.

    # The deletion applies to the entire client set menu hooks.
    UO.CancelAllMenuHooks()
END SUB
```

**Parameter and execution notes:**

- The deletion applies to the entire client set menu hooks.

### Restrict action AutoMenu

```vb
# Restrict action AutoMenu
#
# Removes all registered automatic hooks old client server menus.
#
# Unit - There is no return value.

SUB Main()
    # Hook is immediately deleted; future matched menus are no longer automatically selected.

    # Hook is immediately deleted; future matched menus are no longer automatically selected.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**Parameter and execution notes:**

- Hook is immediately deleted; future matched menus are no longer automatically selected.

### Stop automatic selection and close menu

```vb
# Stop automatic selection and close menu
#
# Removes all registered automatic hooks old client server menus.
#
# Unit - There is no return value.

SUB Main()
    # The first command removes hooks; the second separately cancels open old menus.

    # The first command removes hooks; the second separately cancels open old menus.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Parameter and execution notes:**

- The first command removes hooks; the second separately cancels open old menus.

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
