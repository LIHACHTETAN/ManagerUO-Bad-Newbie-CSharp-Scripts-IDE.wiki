# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Short version GetGumpsCount: number of active server gumps.

## Exact syntax

```text
UO.GetGumpCount() -> Integer
```

## Parameters

No parameters.

## Returns

Integer >= 0 - the number of windows, not the index of the last window. 0 - the list is empty.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetGumpCount

Short version GetGumpsCount: number of active server gumps. At this stage `GetGumpCount` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetGumpCount`.

#### 2. GetGumpCount

The `GetGumpCount` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpCount`.

Result of the external command: Integer >= 0 - the number of windows, not the index of the last window. 0 - the list is empty.


## Examples

### Check for windows

```vb
# Check for windows
#
# Short version GetGumpsCount: number of active server gumps.
#
# Integer >= 0 - the number of windows, not the index of the last window. 0 - the list is empty.

SUB Main()
    # There are no arguments. count=0 means there are no server windows in the current list.

    # There are no arguments. count=0 means there are no server windows in the current list.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no arguments. count=0 means there are no server windows in the current list.

### List ID

```vb
# List ID
#
# Short version GetGumpsCount: number of active server gumps.
#
# Integer >= 0 - the number of windows, not the index of the last window. 0 - the list is empty.

SUB Main()
    # i is an index with 0. The resulting ID identifies window types, not positions in the list.
    # If windows change during the walk, the list needs to be re-read; count does not block the
    # interface.

    # i is an index with 0. The resulting ID identifies window types, not positions in the list.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- i is an index with 0. The resulting ID identifies window types, not positions in the list.
- If windows change during the walk, the list needs to be re-read; count does not block the interface.

### Read the last element of the list

```vb
# Read the last element of the list
#
# Short version GetGumpsCount: number of active server gumps.
#
# Integer >= 0 - the number of windows, not the index of the last window. 0 - the list is empty.

SUB Main()
    # count-1 is the last index of the current list, not a guarantee of the newest window. info is
    # empty if the window disappeared before reading.

    # count-1 is the last index of the current list, not a guarantee of the newest window. info is empty if the window disappeared before reading.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Parameter and execution notes:**

- count-1 is the last index of the current list, not a guarantee of the newest window. info is empty if the window disappeared before reading.

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
