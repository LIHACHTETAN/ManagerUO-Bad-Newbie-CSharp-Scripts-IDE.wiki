# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the local text window's buffer.

## Exact syntax

```text
UO.TextClear() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Cleans _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.
- The action is local interface/buffer; There is no network message or server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TextClear

Clears the local text window's buffer.

Cleans _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TextClear`.

#### 2. TextClear

Cleans _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextClear`.

The action is local interface/buffer; There is no network message or server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Clears the local text window's buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Clears the local text window's buffer.

    # Clears the local text window's buffer.
    UO.TextClear()
End Sub
```

**Parameter and execution notes:**

- Clears the local text window's buffer.

### Explicit option

```vb
# Explicit option
#
# Clears the local text window's buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Cleans _textWindow; if the window was open, re-shows it with an empty list. Closed
    # the window remains closed. The client log is not cleared.

    # Cleans _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**Parameter and execution notes:**

- Cleans _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.

### Complete helper function

```vb
# Complete helper function
#
# Clears the local text window's buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The action is local interface/buffer; network message and server
    # no confirmation.

    # The action is local interface/buffer; There is no network message or server confirmation.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**Parameter and execution notes:**

- The action is local interface/buffer; There is no network message or server confirmation.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
