# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints a local list of trade lines.

## Exact syntax

```text
UO.Shop() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for SystemMessage. The seller menu does not open, buying/selling is not carried out.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Prints a local list of trade lines.

ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for SystemMessage. The seller menu does not open, buying/selling is not carried out.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for SystemMessage. The seller menu does not open, buying/selling is not carried out.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetShopList`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Prints a local list of trade lines.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prints a local list of trade lines.

    # Prints a local list of trade lines.
    UO.Shop()
End Sub
```

**Parameter and execution notes:**

- Prints a local list of trade lines.

### Explicit option

```vb
# Explicit option
#
# Prints a local list of trade lines.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for
    # SystemMessage. The seller menu does not open, buying/selling is not carried out.

    # ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for SystemMessage. The seller menu does not open, buying/selling is not carried out.
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias reads bridge.GetShopList and concatenates the lines through " | " for SystemMessage. The seller menu does not open, buying/selling is not carried out.

### Complete helper function

```vb
# Complete helper function
#
# Prints a local list of trade lines.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
