# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds one line to a text window and displays it.

## Exact syntax

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Parameters

- `S` — String text; the value is converted to String.

## Returns

Unit - There is no return value.

## Behavior

- Previously accumulated rows are retained up to the limit of MaxTextWindowLines.
- TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not the server gump and not the UO.GetInfo.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds one line to a text window and displays it. At this stage, `TextPrint`, `TextOpen` are called. Previously accumulated rows are retained up to the limit of MaxTextWindowLines. TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not the server gump and not the UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. TextPrint

The `TextPrint` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextPrint`.

#### 3. TextOpen

The `TextOpen` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextOpen`.

Result of the external command: Unit - no return value.


## Examples

### Show line

```vb
# Show line
#
# Adds one line to a text window and displays it.
#
# Unit - There is no return value.

SUB Main()
    # The text is sent to the client text window.

    # The text is sent to the client text window.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Parameter and execution notes:**

- The text is sent to the client text window.

### Text from variable

```vb
# Text from variable
#
# Adds one line to a text window and displays it.
#
# Unit - There is no return value.

SUB Main()
    # The line is formed from the local current HP.

    # The line is formed from the local current HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Parameter and execution notes:**

- The line is formed from the local current HP.

### Two consecutive lines

```vb
# Two consecutive lines
#
# Adds one line to a text window and displays it.
#
# Unit - There is no return value.

SUB Main()
    # The second command adds second after first.

    # The second command adds second after first.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Parameter and execution notes:**

- The second command adds second after first.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
