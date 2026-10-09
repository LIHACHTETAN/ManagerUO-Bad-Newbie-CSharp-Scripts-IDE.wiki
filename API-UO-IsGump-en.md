# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks if there is at least one active server gump.

## Exact syntax

```text
UO.IsGump() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks if there is at least one active server gump.

Registered forms:
```text
UO.IsGump() -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpCount`.

Integer — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.


## Examples

### Conditional reading

```vb
# Conditional reading
#
# Checks if there is at least one active server gump.
#
# Integer — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.

SUB Main()
    # There are no arguments. GetGumpInfo(0) reads the first element and may return an empty array if the window
    # already closed.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no arguments. GetGumpInfo(0) reads the first element and may return an empty array if the window has already been closed.

### Distinguish between quantity and availability

```vb
# Distinguish between quantity and availability
#
# Checks if there is at least one active server gump.
#
# Integer — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.

SUB Main()
    # With three stable windows present=1, count=3.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**Parameter and execution notes:**

- With three stable windows present=1, count=3.

### Limited Wait

```vb
# Limited Wait
#
# Checks if there is at least one active server gump.
#
# Integer — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.

SUB Main()
    # Wait no longer than approximately 3000 ms, check every 50 ms. The final present shows
    # state after waiting.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**Parameter and execution notes:**

- Wait no longer than approximately 3000 ms, check every 50 ms. The final present shows the status after waiting.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
