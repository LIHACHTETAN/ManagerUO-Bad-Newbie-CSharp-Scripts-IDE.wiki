# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads serial of the window instance/owner by server gump index.

## Exact syntax

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Integer - 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, Integer is negative: use Hex(value) for display. This is not an item's type or an index.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- For a matched pair serial/GumpID, use one GetGumpInfo: fields info[0] and info[1].

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads serial of the window instance/owner by server gump index. At this stage `GetGumpSerial` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. For a matched serial/GumpID pair, use one GetGumpInfo: fields info[0] and info[1].

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

The `GetGumpSerial` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpSerial`.

Result of the external command: Integer - 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, Integer is negative: use Hex(value) for display. This is not an item's type or an index.


## Examples

### Show ID to hex

```vb
# Show ID to hex
#
# Reads serial of the window instance/owner by server gump index.
#
# Integer - 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also
# be present in the window itself). When the most significant bit is set, Integer is negative:
# use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # 0 is the first index of the server list. Hex stores the bit representation of the negative
    # Integer.

    # 0 is the first index of the server list. Hex stores the bit representation of the negative Integer.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**Parameter and execution notes:**

- 0 is the first index of the server list. Hex stores the bit representation of the negative Integer.

### Read field from snapshot

```vb
# Read field from snapshot
#
# Reads serial of the window instance/owner by server gump index.
#
# Integer - 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also
# be present in the window itself). When the most significant bit is set, Integer is negative:
# use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # The [0] field contains serial of the window instance/owner; the snapshot simultaneously
    # contains both ID and window elements.

    # The [0] field contains serial of the window instance/owner; the snapshot simultaneously contains both ID and window elements.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- The [0] field contains serial of the window instance/owner; the snapshot simultaneously contains both ID and window elements.

### Check list boundary

```vb
# Check list boundary
#
# Reads serial of the window instance/owner by server gump index.
#
# Integer - 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also
# be present in the window itself). When the most significant bit is set, Integer is negative:
# use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # With an immutable list, count is after the last index, so missing=0. The last valid index is
    # count-1.

    # With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**Parameter and execution notes:**

- With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
