# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves the current profile ClassicUO.

## Exact syntax

```text
UO.SaveConfig() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SaveConfig

Saves the current profile ClassicUO.

SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SaveConfig`.

#### 2. SaveConfig

SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SaveConfig`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Saves the current profile ClassicUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Saves the current profile ClassicUO.

    # Saves the current profile ClassicUO.
    UO.SaveConfig()
End Sub
```

**Parameter and execution notes:**

- Saves the current profile ClassicUO.

### Explicit option

```vb
# Explicit option
#
# Saves the current profile ClassicUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes
    # local profile settings; the path is taken from ProfileManager.

    # SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Parameter and execution notes:**

- SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.

### Complete helper function

```vb
# Complete helper function
#
# Saves the current profile ClassicUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
