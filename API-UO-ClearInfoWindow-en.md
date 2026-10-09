# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the lines of the client text window.

## Exact syntax

```text
UO.ClearInfoWindow() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- TextClear clears the buffer; if the window was open, updates it with empty content. The window does not necessarily close.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Clears the lines of the client text window. At this stage `TextClear` are called. TextClear clears the buffer; if the window was open, updates it with empty content. The window does not necessarily close.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Clears the lines of the client text window.
#
# Unit - There is no return value.

SUB Main()
    # Clears the lines of the client text window.

    # Clears the lines of the client text window.
    UO.ClearInfoWindow()
END SUB
```

**Parameter and execution notes:**

- Clears the lines of the client text window.

### Clear after setup

```vb
# Clear after setup
#
# Clears the lines of the client text window.
#
# Unit - There is no return value.

SUB Main()
    # Clear a previously added text window line.

    # Clear a previously added text window line.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Parameter and execution notes:**

- Clear a previously added text window line.

### Re-cleaning

```vb
# Re-cleaning
#
# Clears the lines of the client text window.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
