# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.

## Exact syntax

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Array<String> - non-empty texts of labels, HTML, input fields and radio button labels. [] - invalid index or no matching elements. The row index starts with 0; it is not ID control.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Text only; ButtonID, dimensions and structure are not included. Doesn't print anything extra.
- GetGumpTextLines does not open a text window.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns non-empty texts of labels, HTML, input fields and labels of server gump switches. At this stage `GetGumpTextLines` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. Text only; ButtonID, dimensions and structure are not included. Doesn't print anything extra. GetGumpTextLines does not open a text window.

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 3. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 4. GetGumpTextLines

The `GetGumpTextLines` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpTextLines`.

Result of the external command: Array<String> - non-empty texts of labels, HTML, input fields and switch labels. [] - invalid index or no matching elements. The row index starts with 0; it is not ID control.


## Examples

### Read first line

```vb
# Read first line
#
# Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.
#
# Array<String> - non-empty texts of labels, HTML, input fields and radio button labels. [] -
# invalid index or no matching elements. The row index starts with 0; it is not ID control.

SUB Main()
    # 0 — window index. GetArrayLength checks for the presence of the string before calling
    # lines[0].

    # 0 — window index. GetArrayLength checks for the presence of the string before calling lines[0].
    VAR lines = UO.GetGumpTextLines(0)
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
# Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.
#
# Array<String> - non-empty texts of labels, HTML, input fields and radio button labels. [] -
# invalid index or no matching elements. The row index starts with 0; it is not ID control.

SUB Main()
    # SetSilentMode(1) disables the additional text window. The explicit Print in the example still
    # outputs strings.
    # i — array index; Take ID of the desired button/switch from the corresponding description.

    # SetSilentMode(1) disables the additional text window. The explicit Print in the example still outputs strings.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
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
# Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.
#
# Array<String> - non-empty texts of labels, HTML, input fields and radio button labels. [] -
# invalid index or no matching elements. The row index starts with 0; it is not ID control.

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

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
