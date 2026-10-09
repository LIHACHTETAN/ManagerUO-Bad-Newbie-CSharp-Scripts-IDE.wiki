# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the text window, adds one line and shows it.

## Exact syntax

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Parameters

- `S` — String text; the value is converted to String.

## Returns

Unit - There is no return value.

## Behavior

- Before TextPrint, TextClear is executed; previously accumulated rows are deleted.
- TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not the server gump and not the UO.GetInfo.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Clears the text window, adds one line and shows it. At this stage, `TextClear`, `TextPrint`, `TextOpen` are called. Before TextPrint, TextClear is executed; previously accumulated rows are deleted. TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not the server gump and not the UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. TextClear

The `TextClear` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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
# Clears the text window, adds one line and shows it.
#
# Unit - There is no return value.

SUB Main()
    # The text is sent to the client text window.

    # The text is sent to the client text window.
    UO.FillNewWindow('Status ready')
END SUB
```

**Parameter and execution notes:**

- The text is sent to the client text window.

### Text from variable

```vb
# Text from variable
#
# Clears the text window, adds one line and shows it.
#
# Unit - There is no return value.

SUB Main()
    # The line is formed from the local current HP.

    # The line is formed from the local current HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Parameter and execution notes:**

- The line is formed from the local current HP.

### Two consecutive lines

```vb
# Two consecutive lines
#
# Clears the text window, adds one line and shows it.
#
# Unit - There is no return value.

SUB Main()
    # The second command replaces the contents: second remains.

    # The second command replaces the contents: second remains.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Parameter and execution notes:**

- The second command replaces the contents: second remains.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
