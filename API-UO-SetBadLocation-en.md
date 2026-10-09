# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ, PMove and requests GetPathArray/GetPathArray3D.

## Exact syntax

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Parameters

- `X` — World X excluded cell.
- `Y` — World Y excluded cell.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- The key consists of X/Y, without card and Z. The coordinates must be integers within 0..65535; going out of range causes a script error.
- Prohibitions apply to runtime of the calling script. The new route or request receives a snapshot of it. An already running route saves its snapshot, including internal recalculation. After changing the list, start a new route.
- This is not a map change: normal manual movement and other runtime's routes do not receive this ban. You can leave the original square, even if it is marked as forbidden.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ, PMove and requests GetPathArray/GetPathArray3D.

Registered forms:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

The key consists of X/Y, without card and Z. The coordinates must be integers within 0..65535; going out of range causes a script error.

Tested fragment C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Exclude adjacent cell from calculation

```vb
# Exclude adjacent cell from calculation
#
# Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ,
# PMove and requests GetPathArray/GetPathArray3D.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # X/Y - cell east of the character.
    # If a traversal is possible, another full path is returned; the character doesn't move.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- X/Y - cell east of the character.
- If a traversal is possible, another full path is returned; the character doesn't move.

### Add two cells

```vb
# Add two cells
#
# Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ,
# PMove and requests GetPathArray/GetPathArray3D.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # Each call adds one pair X/Y.
    # Repeating a pair does not create a second separate prohibition; Z is not a parameter.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Parameter and execution notes:**

- Each call adds one pair X/Y.
- Repeating a pair does not create a second separate prohibition; Z is not a parameter.

### Clear application bans before new route

```vb
# Clear application bans before new route
#
# Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ,
# PMove and requests GetPathArray/GetPathArray3D.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # ClearBadLocationList deletes all saved pairs.
    # Natural map obstacles are still taken into account.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- ClearBadLocationList deletes all saved pairs.
- Natural map obstacles are still taken into account.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
