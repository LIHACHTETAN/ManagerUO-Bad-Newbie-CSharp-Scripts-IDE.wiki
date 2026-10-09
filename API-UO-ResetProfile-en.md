# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resets the active profile to default values.

## Exact syntax

```text
UO.ResetProfile() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Resets the active profile to default values.

ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResetProfile`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Resets the active profile to default values.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Resets the active profile to default values.

    # Resets the active profile to default values.
    UO.ResetProfile()
End Sub
```

**Parameter and execution notes:**

- Resets the active profile to default values.

### Explicit option

```vb
# Explicit option
#
# Resets the active profile to default values.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile,
    # an error is displayed. Changes local settings, so saved user values
    # may be lost.

    # ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**Parameter and execution notes:**

- ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.

### Complete helper function

```vb
# Complete helper function
#
# Resets the active profile to default values.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
