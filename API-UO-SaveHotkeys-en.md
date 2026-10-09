# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves macros and hotkeys.

## Exact syntax

```text
UO.SaveHotkeys() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Saves macros and hotkeys.

SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SaveHotkeys`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Saves macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Saves macros and hotkeys.

    # Saves macros and hotkeys.
    UO.SaveHotkeys()
End Sub
```

**Parameter and execution notes:**

- Saves macros and hotkeys.

### Explicit option

```vb
# Explicit option
#
# Saves macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # SaveHotkeys calls _world.Macros.Save via Invoke. Local macro table is saved
    # current profile.

    # SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**Parameter and execution notes:**

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.

### Complete helper function

```vb
# Complete helper function
#
# Saves macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
