# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds a line to a local text window and opens it.

## Exact syntax

```text
UO.TextPrint(text:String) -> Unit
```

## Parameters

- `text` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- When the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a journal and not a speech to the server.
- The action is local interface/buffer; There is no network message or server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TextPrint

Adds a line to a local text window and opens it.

When the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a journal and not a speech to the server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TextPrint`.

#### 2. TextPrint

When the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a journal and not a speech to the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextPrint`.

The action is local interface/buffer; There is no network message or server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Adds a line to a local text window and opens it.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Adds a line to a local text window and opens it.

    # Adds a line to a local text window and opens it.
    UO.TextPrint("Example")
End Sub
```

**Parameter and execution notes:**

- Adds a line to a local text window and opens it.

### Explicit option

```vb
# Explicit option
#
# Adds a line to a local text window and opens it.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # If the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or empty
    # line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a magazine and not a speech
    # server.

    # When the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a journal and not a speech to the server.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**Parameter and execution notes:**

- When the limit is MaxTextWindowLines=2000, deletes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in a journal and not a speech to the server.

### Complete helper function

```vb
# Complete helper function
#
# Adds a line to a local text window and opens it.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The action is local interface/buffer; network message and server
    # no confirmation.

    # The action is local interface/buffer; There is no network message or server confirmation.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**Parameter and execution notes:**

- The action is local interface/buffer; There is no network message or server confirmation.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
