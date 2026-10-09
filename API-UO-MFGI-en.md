# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints the current list of search results.

## Exact syntax

```text
UO.MFGI() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX, and concatenates the lines with the delimiter " | ". No new search is performed; an empty list gives an empty string.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Prints the current list of search results.

ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX, and concatenates the lines with the delimiter " | ". No new search is performed; an empty list gives an empty string.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX, and concatenates the lines with the delimiter " | ". No new search is performed; an empty list gives an empty string.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetFoundItems`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Prints the current list of search results.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prints the current list of search results.

    # Prints the current list of search results.
    UO.MFGI()
End Sub
```

**Parameter and execution notes:**

- Prints the current list of search results.

### Explicit option

```vb
# Explicit option
#
# Prints the current list of search results.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX and
    # joins lines with the delimiter " | ". No new search is performed; empty list gives empty
    # line.

    # ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX, and concatenates the lines with the delimiter " | ". No new search is performed; an empty list gives an empty string.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX, and concatenates the lines with the delimiter " | ". No new search is performed; an empty list gives an empty string.

### Complete helper function

```vb
# Complete helper function
#
# Prints the current list of search results.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
