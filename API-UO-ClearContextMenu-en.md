# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the current local context menu model.

## Exact syntax

```text
UO.ClearContextMenu() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Calls Dispose from ServerMenus.Context if there is a model; a new server menu may appear after the next request. This is not CloseMenu.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes the current local context menu model. At this stage `ClearContextMenu` are called. Calls Dispose from ServerMenus.Context if there is a model; a new server menu may appear after the next request. This is not CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

The `ClearContextMenu` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearContextMenu`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Removes the current local context menu model.
#
# Unit - There is no return value.

SUB Main()
    # Removes the current local context menu model.

    # Removes the current local context menu model.
    UO.ClearContextMenu()
END SUB
```

**Parameter and execution notes:**

- Removes the current local context menu model.

### Clear after setup

```vb
# Clear after setup
#
# Removes the current local context menu model.
#
# Unit - There is no return value.

SUB Main()
    # Remove local context menu after reading snapshot.

    # Remove local context menu after reading snapshot.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Parameter and execution notes:**

- Remove local context menu after reading snapshot.

### Re-cleaning

```vb
# Re-cleaning
#
# Removes the current local context menu model.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
