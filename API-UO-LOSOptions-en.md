# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or saves the local parameter mask LOS runtime.

## Exact syntax

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Parameters

- `value` — Optional Integer; no argument read only. In this thread, the range and individual bits are not checked. The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.

## Returns

Integer - state.LosOptions after possible recording. This is a parameter code/mask, not Boolean and not the result of a visibility check.

## Behavior

- ExecuteClientApiCompatibility assigns state.LosOptions if given an argument and returns the same field. The call does not execute CheckLOS and does not check walls.
- The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.
- The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.
- A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.
- CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads or saves the local parameter mask LOS runtime.

Integer - state.LosOptions after possible recording. This is a parameter code/mask, not Boolean and not the result of a visibility check.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.

A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.

CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CheckWorldStep`.

#### 4. CheckLosCell

The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.

CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CheckLosCell`.

The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.


## Examples

### Direct call

```vb
# Direct call
#
# Reads or saves the local parameter mask LOS runtime.
#
# Integer - state.LosOptions after possible recording. This is a parameter code/mask, not Boolean and not
# visibility check result.

Sub Main()
    # Reads or saves the local parameter mask LOS runtime.

    # Reads or saves the local parameter mask LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Parameter and execution notes:**

- Reads or saves the local parameter mask LOS runtime.

### Explicit option

```vb
# Explicit option
#
# Reads or saves the local parameter mask LOS runtime.
#
# Integer - state.LosOptions after possible recording. This is a parameter code/mask, not Boolean and not
# visibility check result.

Sub Main()
    # ExecuteClientApiCompatibility assigns state.LosOptions given an argument and returns
    # this is the same field. The call does not execute CheckLOS and does not check walls.

    # ExecuteClientApiCompatibility assigns state.LosOptions if given an argument and returns the same field. The call does not execute CheckLOS and does not check walls.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility assigns state.LosOptions if given an argument and returns the same field. The call does not execute CheckLOS and does not check walls.

### Complete helper function

```vb
# Complete helper function
#
# Reads or saves the local parameter mask LOS runtime.
#
# Integer - state.LosOptions after possible recording. This is a parameter code/mask, not Boolean and not
# visibility check result.

Sub Main()
    # The setting belongs to runtime. It does not guarantee server visibility and is not a method
    # moving through obstacles.

    # The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Parameter and execution notes:**

- The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
