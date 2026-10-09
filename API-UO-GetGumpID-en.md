# UO.GetGumpID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the window type identifier GumpID from the server gump index.

## Exact syntax

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.

## Returns

Integer — 32-bit identifier of the GumpID window type. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, Integer is negative: use Hex(value) for display. This is not an item's type or an index.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- For a matched pair serial/GumpID, use one GetGumpInfo: fields info[0] and info[1].

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the window type identifier GumpID from the server gump index. At this stage `GetGumpId` are called. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. For a matched serial/GumpID pair, use one GetGumpInfo: fields info[0] and info[1].

```csharp
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetGumpId

The `GetGumpId` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpId`.

Result of the external command: Integer - 32-bit identifier of the GumpID window type. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, Integer is negative: use Hex(value) for display. This is not an item's type or an index.


## Examples

### Show ID to hex

```vb
# Show ID to hex
#
# Reads the window type identifier GumpID from the server gump index.
#
# Integer — 32-bit identifier of the GumpID window type. 0 is an invalid index (serial=0 may
# also be present in the window itself). When the most significant bit is set, Integer is
# negative: use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # 0 is the first index of the server list. Hex stores the bit representation of the negative
    # Integer.

    # 0 is the first index of the server list. Hex stores the bit representation of the negative Integer.
    VAR value = UO.GetGumpID(0)
    UO.Print(Hex(value))
END SUB
```

**Parameter and execution notes:**

- 0 is the first index of the server list. Hex stores the bit representation of the negative Integer.

### Read field from snapshot

```vb
# Read field from snapshot
#
# Reads the window type identifier GumpID from the server gump index.
#
# Integer — 32-bit identifier of the GumpID window type. 0 is an invalid index (serial=0 may
# also be present in the window itself). When the most significant bit is set, Integer is
# negative: use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # The [1] field contains the window type identifier GumpID; the snapshot simultaneously contains
    # both ID and window elements.

    # The [1] field contains the window type identifier GumpID; the snapshot simultaneously contains both ID and window elements.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[1]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- The [1] field contains the window type identifier GumpID; the snapshot simultaneously contains both ID and window elements.

### Check list boundary

```vb
# Check list boundary
#
# Reads the window type identifier GumpID from the server gump index.
#
# Integer — 32-bit identifier of the GumpID window type. 0 is an invalid index (serial=0 may
# also be present in the window itself). When the most significant bit is set, Integer is
# negative: use Hex(value) for display. This is not an item's type or an index.

SUB Main()
    # With an immutable list, count is after the last index, so missing=0. The last valid index is
    # count-1.

    # With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpID(count)
    UO.Print(Hex(missing))
END SUB
```

**Parameter and execution notes:**

- With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.

---

[ru](API-UO-GetGumpID) · [en](API-UO-GetGumpID-en) · [uk](API-UO-GetGumpID-uk) · [de](API-UO-GetGumpID-de) · [fr](API-UO-GetGumpID-fr) · [it](API-UO-GetGumpID-it) · [es](API-UO-GetGumpID-es) · [zh-tw](API-UO-GetGumpID-zh-tw) · [ja](API-UO-GetGumpID-ja) · [ko](API-UO-GetGumpID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
