# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.

## Exact syntax

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Parameters

- `ObjType` — Graphic/type item, 0..65535. 0xFFFF or -1 allows any type. This is not serial of a specific instance.
- `Color` — Hue item, 0..65535. 0xFFFF or -1 allows any color; 0 means exactly hue 0.
- `Radius` — Radius in cells, 0..255 inclusive. 0 excludes an item cell. R excludes the square max(abs(dx),abs(dy)) <= R around it, including the diagonal squares.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- Parameters are required. An inappropriate range causes a script error rather than silent number truncation.
- The rules accumulate in the current runtime. Matching rules are combined: the largest radius is applied to one item. ClearBadObjectList removes all these rules.
- Loaded dynamic items with Container=0 are taken into account, including doors available to the client. Items inside containers, NPC and map statics are not selected by this filter. For characters use avoidMobiles, for individual cells - SetBadLocation.
- When you start MoveXY/NewMoveXY/MoveXYZ/PMove or GetPathArray/GetPathArray3D, a snapshot of the rules and item positions is created. Further changes to the world and list do not change this snapshot; a new launch receives new data.
- The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. Rules X/Y do not have a separate restriction for Z.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.

Registered forms:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

Parameters are required. An inappropriate range causes a script error rather than silent number truncation.

Tested fragment C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ResolveType

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The rules accumulate in the current runtime. Matching rules are combined: the largest radius is applied to one item. ClearBadObjectList removes all these rules.

Tested fragment C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ResolveType`.

#### 3. ResolveType

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Loaded dynamic items with Container=0 are taken into account, including doors accessible to the client. Items inside containers, NPC and map statics are not selected by this filter. For characters use avoidMobiles, for individual cells - SetBadLocation.

Tested fragment C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ResolveType`.

#### 4. ResolveType

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

When you start MoveXY/NewMoveXY/MoveXYZ/PMove or GetPathArray/GetPathArray3D, a snapshot of the rules and item positions is created. Further changes to the world and list do not change this snapshot; a new launch receives new data.

Tested fragment C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ResolveType`.

#### 5. IsTargeting

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. Rules X/Y do not have a separate restriction for Z.

Tested fragment C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsTargeting`.

#### 6. GetWaitTargetQueue

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. Rules X/Y do not have a separate restriction for Z.

Tested fragment C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWaitTargetQueue`.

#### 7. CancelTarget

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. Rules X/Y do not have a separate restriction for Z.

Tested fragment C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelTarget`.

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Bypass objects of a certain type

```vb
# Bypass objects of a certain type
#
# Excludes from the following routes and queries the paths of cells around loaded world objects,
# selected by graphic and hue.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # ObjType=0x398C - example graphic: replace with the type of obstacle on your server. Color=0xFFFF
    # chooses any color; Radius=1 eliminates the square 3×3 around each matching item.
    # NewMoveXY goes five cells east, with exact X/Y, on foot, without callback and with timeout=5000
    # ms. ok=1 means achieving the goal; 0 does not confirm bypass.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- ObjType=0x398C - example graphic: replace with the type of obstacle on your server. Color=0xFFFF selects any color; Radius=1 eliminates the square 3×3 around each matching item.
- NewMoveXY goes five cells to the east, with exact X/Y, on foot, without callback and with timeout=5000 ms. ok=1 means achieving the goal; 0 does not confirm bypass.

### Check path with exact color without movement

```vb
# Check path with exact color without movement
#
# Excludes from the following routes and queries the paths of cells around loaded world objects,
# selected by graphic and hue.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # Color=0x0044 selects only this hue, and Radius=0 excludes only the cell occupied by the item.
    # ClearBadObjectList removes the previous type and color rules.
    # GetPathArray returns the records [x,y,z], including the origin. An empty array means
    # lack of a full path under current restrictions. The character remains in place.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- Color=0x0044 selects only this hue, and Radius=0 excludes only the cell occupied by the item. ClearBadObjectList removes the previous type and color rules.
- GetPathArray returns the records [x,y,z], including the origin. An empty array means there is no full path given the current constraints. The character remains in place.

### Temporarily exclude cells of any objects in the world

```vb
# Temporarily exclude cells of any objects in the world
#
# Excludes from the following routes and queries the paths of cells around loaded world objects,
# selected by graphic and hue.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # ObjType=-1 and Color=-1 - both wildcard. Radius=0 excludes cells of all loaded items
    # world, but not NPC and not the contents of the bags.
    # The cleanup applies to future requests. The already received path is saved; this is an array of coordinates, and
    # not active route.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- ObjType=-1 and Color=-1 - both wildcard. Radius=0 excludes the cells of all loaded world items, but not NPC and not the contents of the bags.
- The cleanup applies to future requests. The already received path is saved; this is an array of coordinates, not the active route.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
