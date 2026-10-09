# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether local right-click closing of server gump is allowed.

## Exact syntax

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Integer — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not a result of the closure or the presence of the Cancel button.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- NoClose prohibits CloseSimpleGump; the ability to send ButtonID to the server is a separate action.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks whether local right-click closing of server gump is allowed.

Registered forms:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

NoClose prohibits CloseSimpleGump; the ability to send ButtonID to the server is a separate action.

Tested fragment C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsGumpCanBeClosed`.

Integer — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not a result of the closure or the presence of the Cancel button.


## Examples

### Conditional closing

```vb
# Conditional closing
#
# Checks whether local right-click closing of server gump is allowed.
#
# Integer — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not the result
# closing and lack of presence of the Cancel button.

SUB Main()
    # 0 — window index. Verification and closure are different challenges; the index may change between them.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 — window index. Verification and closure are different challenges; the index may change between them.

### Show closing prohibition

```vb
# Show closing prohibition
#
# Checks whether local right-click closing of server gump is allowed.
#
# Integer — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not the result
# closing and lack of presence of the Cancel button.

SUB Main()
    # closable=0 for an existing window means that closing is prohibited, not the absence of a window.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Parameter and execution notes:**

- closable=0 for an existing window means that closing is prohibited, not the absence of a window.

### Invalid index

```vb
# Invalid index
#
# Checks whether local right-click closing of server gump is allowed.
#
# Integer — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not the result
# closing and lack of presence of the Cancel button.

SUB Main()
    # -1 is invalid for this index command and yields 0; this is not the last window selection.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Parameter and execution notes:**

- -1 is invalid for this index command and yields 0; this is not the last window selection.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
