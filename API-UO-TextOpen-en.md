# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Opens a local text window.

## Exact syntax

```text
UO.TextOpen() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.
- The action is local interface/buffer; There is no network message or server confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TextOpen

Opens a local text window.

Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TextOpen`.

#### 2. TextOpen

Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextOpen`.

The action is local interface/buffer; There is no network message or server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Opens a local text window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Opens a local text window.

    # Opens a local text window.
    UO.TextOpen()
End Sub
```

**Parameter and execution notes:**

- Opens a local text window.

### Explicit option

```vb
# Explicit option
#
# Opens a local text window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. Buffer
    # not cleaned; reopening shows the accumulated rows.

    # Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**Parameter and execution notes:**

- Saves _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.

### Complete helper function

```vb
# Complete helper function
#
# Opens a local text window.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The action is local interface/buffer; network message and server
    # no confirmation.

    # The action is local interface/buffer; There is no network message or server confirmation.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**Parameter and execution notes:**

- The action is local interface/buffer; There is no network message or server confirmation.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
