# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Loads saved macros and hotkeys.

## Exact syntax

```text
UO.LoadHotkeys() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Loads saved macros and hotkeys.

LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `LoadHotkeys`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Loads saved macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Loads saved macros and hotkeys.

    # Loads saved macros and hotkeys.
    UO.LoadHotkeys()
End Sub
```

**Parameter and execution notes:**

- Loads saved macros and hotkeys.

### Explicit option

```vb
# Explicit option
#
# Loads saved macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced
    # local profile data.

    # LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**Parameter and execution notes:**

- LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.

### Complete helper function

```vb
# Complete helper function
#
# Loads saved macros and hotkeys.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
