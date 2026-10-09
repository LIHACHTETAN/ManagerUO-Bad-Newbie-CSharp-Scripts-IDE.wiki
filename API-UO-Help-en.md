# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Shows local hint about Basic IDE.

## Exact syntax

```text
UO.Help() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias prints a line about UO.*, the configured chat prefix and Options > Basic IDE > Manual via SystemMessage. A help request is not sent to the server.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Shows local hint about Basic IDE.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Shows local hint about Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Shows local hint about Basic IDE.

    # Shows local hint about Basic IDE.
    UO.Help()
End Sub
```

**Parameter and execution notes:**

- Shows local hint about Basic IDE.

### Explicit option

```vb
# Explicit option
#
# Shows local hint about Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias prints a line about UO.*, the configured chat prefix and Options > Basic
    # IDE > Manual via SystemMessage. A help request is not sent to the server.

    # ExecuteLegacyManualAlias prints a line about UO.*, the configured chat prefix and Options > Basic IDE > Manual via SystemMessage. A help request is not sent to the server.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias prints a line about UO.*, the configured chat prefix and Options > Basic IDE > Manual via SystemMessage. A help request is not sent to the server.

### Complete helper function

```vb
# Complete helper function
#
# Shows local hint about Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
