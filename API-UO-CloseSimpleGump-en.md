# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Locally closes a server gump that is allowed to be closed by a strict index.

## Exact syntax

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Unit - returns nothing. The result cannot be interpreted as confirmation of the server or Boolean.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- An invalid index and NoClose do not change anything. The command does not send the button response to the server. For this answer, use SendGumpSelect.
- Closing modifies the list and indexes. To mass close, traverse the list from the last index to the first.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Locally closes a server gump that is allowed to be closed by a strict index. At this stage `CloseSimpleGump` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. An invalid index and NoClose do not change anything. The command does not send the button response to the server. For this answer, use SendGumpSelect. Closing modifies the list and indexes. To mass close, traverse the list from the last index to the first.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

The `CloseSimpleGump` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseSimpleGump`.

Result of the external command: Unit - returns nothing. The result cannot be interpreted as confirmation of the server or Boolean.


## Examples

### Close first window

```vb
# Close first window
#
# Locally closes a server gump that is allowed to be closed by a strict index.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation of the server or
# Boolean.

SUB Main()
    # 0 is an index, not ID. If the window prohibits closing, it remains open.

    # 0 is an index, not ID. If the window prohibits closing, it remains open.
    UO.CloseSimpleGump(0)
END SUB
```

**Parameter and execution notes:**

- 0 is an index, not ID. If the window prohibits closing, it remains open.

### Close all enabled windows

```vb
# Close all enabled windows
#
# Locally closes a server gump that is allowed to be closed by a strict index.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation of the server or
# Boolean.

SUB Main()
    # Reverse traversal reduces the impact of post-closing index shifts. When opening new windows in
    # parallel, check the list again.

    # Reverse traversal reduces the impact of post-closing index shifts. When opening new windows in parallel, check the list again.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**Parameter and execution notes:**

- Reverse traversal reduces the impact of post-closing index shifts. When opening new windows in parallel, check the list again.

### Save information before closing

```vb
# Save information before closing
#
# Locally closes a server gump that is allowed to be closed by a strict index.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation of the server or
# Boolean.

SUB Main()
    # info[1] - saved GumpID. The action does not return anything, so the result is not assigned to
    # the variable.

    # info[1] - saved GumpID. The action does not return anything, so the result is not assigned to the variable.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- info[1] - saved GumpID. The action does not return anything, so the result is not assigned to the variable.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
