# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Opens a local client log window.

## Exact syntax

```text
UO.ShowJournal() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.
- Modifies or displays only the specified local data. This command does not have server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Opens a local client log window.

ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ShowJournal`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Opens a local client log window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Opens a local client log window.

    # Opens a local client log window.
    UO.ShowJournal()
End Sub
```

**Parameter and execution notes:**

- Opens a local client log window.

### Explicit option

```vb
# Explicit option
#
# Opens a local client log window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server
    # is sent.

    # ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**Parameter and execution notes:**

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.

### Complete helper function

```vb
# Complete helper function
#
# Opens a local client log window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
