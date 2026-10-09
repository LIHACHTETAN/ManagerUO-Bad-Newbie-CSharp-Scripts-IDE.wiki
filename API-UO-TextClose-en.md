# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Closes the local text window, saving the buffer.

## Exact syntax

```text
UO.TextClose() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.
- The action is local interface/buffer; There is no network message or server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TextClose

Closes the local text window, saving the buffer.

Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TextClose`.

#### 2. TextClose

Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextClose`.

The action is local interface/buffer; There is no network message or server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Closes the local text window, saving the buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Closes the local text window, saving the buffer.

    # Closes the local text window, saving the buffer.
    UO.TextClose()
End Sub
```

**Parameter and execution notes:**

- Closes the local text window, saving the buffer.

### Explicit option

```vb
# Explicit option
#
# Closes the local text window, saving the buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. List _textWindow not
    # cleared; TextOpen will show its lines again.

    # Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Parameter and execution notes:**

- Specifies _textWindowOpen=false and Dispose of an existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.

### Complete helper function

```vb
# Complete helper function
#
# Closes the local text window, saving the buffer.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The action is local interface/buffer; network message and server
    # no confirmation.

    # The action is local interface/buffer; There is no network message or server confirmation.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Parameter and execution notes:**

- The action is local interface/buffer; There is no network message or server confirmation.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
