# UO.GetGumpFullLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns descriptions of all living elements, including nested server gumps.

## Exact syntax

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Array<String> - descriptions of all living elements, including nested ones. [] - invalid index or no matching elements. The row index starts with 0; it is not ID control.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Descriptions of the current control tree: type, page, ID, X/Y, sizes and supported fields. This is not a raw server markup package.
- When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning an array.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns descriptions of all living elements, including nested server gumps. At this stage `GetGumpFullLines` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. Descriptions of the current control tree: type, page, ID, X/Y, sizes and supported fields. This is not a raw server markup package. When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning an array.

```csharp
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

The `GumpLinesResult` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `TextPrint`, `TextOpen` are called. The status of `SilentMode` is read or changed.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GumpLinesResult`.

#### 3. GetGumpFullLines

The `GetGumpFullLines` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpFullLines`.

#### 4. TextPrint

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

#### 5. TextOpen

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

Result of the external command: Array<String> - descriptions of all living elements, including nested ones. [] - invalid index or no matching elements. The row index starts with 0; it is not ID control.


## Examples

### Read first line

```vb
# Read first line
#
# Returns descriptions of all living elements, including nested server gumps.
#
# Array<String> - descriptions of all living elements, including nested ones. [] - invalid index
# or no matching elements. The row index starts with 0; it is not ID control.

SUB Main()
    # 0 — window index. GetArrayLength checks for the presence of the string before calling
    # lines[0].

    # 0 — window index. GetArrayLength checks for the presence of the string before calling lines[0].
    VAR lines = UO.GetGumpFullLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 — window index. GetArrayLength checks for the presence of the string before calling lines[0].

### Traverse all lines without automatic window

```vb
# Traverse all lines without automatic window
#
# Returns descriptions of all living elements, including nested server gumps.
#
# Array<String> - descriptions of all living elements, including nested ones. [] - invalid index
# or no matching elements. The row index starts with 0; it is not ID control.

SUB Main()
    # SetSilentMode(1) disables the additional text window. The explicit Print in the example still
    # outputs strings.
    # i — array index; Take ID of the desired button/switch from the corresponding description.

    # SetSilentMode(1) disables the additional text window. The explicit Print in the example still outputs strings.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpFullLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still outputs strings.
- i — array index; Take ID of the desired button/switch from the corresponding description.

### Read the same data in one snapshot

```vb
# Read the same data in one snapshot
#
# Returns descriptions of all living elements, including nested server gumps.
#
# Array<String> - descriptions of all living elements, including nested ones. [] - invalid index
# or no matching elements. The row index starts with 0; it is not ID control.

SUB Main()
    # GetGumpInfo returns the matched ID and three arrays. The [4] field contains full descriptions;
    # [2] - texts, [3] - buttons.

    # GetGumpInfo returns the matched ID and three arrays. The [4] field contains full descriptions; [2] - texts, [3] - buttons.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Parameter and execution notes:**

- GetGumpInfo returns the matched ID and three arrays. The [4] field contains full descriptions; [2] - texts, [3] - buttons.

---

[ru](API-UO-GetGumpFullLines) · [en](API-UO-GetGumpFullLines-en) · [uk](API-UO-GetGumpFullLines-uk) · [de](API-UO-GetGumpFullLines-de) · [fr](API-UO-GetGumpFullLines-fr) · [it](API-UO-GetGumpFullLines-it) · [es](API-UO-GetGumpFullLines-es) · [zh-tw](API-UO-GetGumpFullLines-zh-tw) · [ja](API-UO-GetGumpFullLines-ja) · [ko](API-UO-GetGumpFullLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
