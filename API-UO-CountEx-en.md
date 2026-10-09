# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Performs a search and summarizes the units of found items.

## Exact syntax

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## Parameters

- `type` — Graphic/type of an item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `ObjType` — Graphic/type of an item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `color` — Hue item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is -1.
- `Color` — Hue item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is -1.
- `container` — In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx, the numerical -1 and 0xFFFFFFFF also mean the ground, and the specific serial only means the direct content. CountEx accepts backpack and names AddObject; unknown name causes script error. Check the received serial before calling: an explicit null selects the ground, not the missing container.
- `Container` — In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx, the numerical -1 and 0xFFFFFFFF also mean the ground, and the specific serial only means the direct content. CountEx accepts backpack and names AddObject; unknown name causes script error. Check the received serial before calling: an explicit null selects the ground, not the missing container.

## Returns

Integer - the sum of max(1, Amount) of found items; each Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.

## Behavior

- Count, with one or two arguments, searches for items owned by self, including equipment and nested bags. CountGround always searches for land, including matching Mobile, but excluding self.
- Count(type,color,serial) bypasses nested bags, CountEx(type,color,serial) - only direct contents. Restrictions FindDistance/FindVertical apply to land; Ignore is applied to found objects.
- The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory.
- In this, Basic CountEx replaces the overall search result in the same way as Count. This is different from the Stealth CountEx help where the search fields are restored. Save UO.GetFoundItems() before counting if the old ID array is still needed.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Performs a search and summarizes the units of found items. At this stage, `FindType`, `FindFullQuantity` are called. Count, with one or two arguments, searches for items owned by self, including equipment and nested bags. CountGround always searches for land, including matching Mobile, but excluding self. Count(type,color,serial) bypasses nested bags, CountEx(type,color,serial) - only direct contents. Limits FindDistance/FindVertical apply to land; Ignore applies to found objects. The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory. In this Basic, CountEx replaces the overall search result in the same way as Count. This is different from the Stealth CountEx help where the search fields are restored. Save UO.GetFoundItems() before counting if the old ID array is still needed.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ResolveType

The `ResolveType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ResolveType`.

#### 3. ResolveType

The `ResolveType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `Types` is read or changed.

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

The `ResolveType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `IsTargeting`, `GetWaitTargetQueue`, `CancelTarget` are called.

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

#### 5. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `IgnoreTypeLists`, `SelectedIgnoreList` is read or changed.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindType`.

#### 6. FindFullQuantity

The `FindFullQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindFullQuantity`.

#### 7. IsTargeting

The `IsTargeting` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsTargeting`.

#### 8. GetWaitTargetQueue

The `GetWaitTargetQueue` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetPendingTargetSerials` are called.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWaitTargetQueue`.

#### 9. CancelTarget

The `CancelTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `ClearPendingTargets` are called.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelTarget`.

Result of the external command: Integer - the sum of max(1, Amount) of items found; each Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.


## Examples

### Count units of gold

```vb
# Count units of gold
#
# Performs a search and summarizes the units of found items.
#
# Integer - the sum of max(1, Amount) of found items; each Mobile adds 1. 0 no matches. This is
# the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and
# GetFoundItems are updated at the same time.

SUB Main()
    # type=0x0EED, color=-1. Area - backpack; take into account the difference in recursiveness
    # Count/CountEx.
    # One stack of 1000 will give units=1000, not 1.

    # type=0x0EED, color=-1. Area - backpack; take into account the difference in recursiveness Count/CountEx.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Parameter and execution notes:**

- type=0x0EED, color=-1. Area - backpack; take into account the difference in recursiveness Count/CountEx.
- One stack of 1000 will give units=1000, not 1.

### Show units and number of objects separately

```vb
# Show units and number of objects separately
#
# Performs a search and summarizes the units of found items.
#
# Integer - the sum of max(1, Amount) of found items; each Mobile adds 1. 0 no matches. This is
# the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and
# GetFoundItems are updated at the same time.

SUB Main()
    # FindCount is read immediately after Count, before another search.
    # Two stacks of 50 yield 2 items and 100 units.

    # FindCount is read immediately after Count, before another search.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Parameter and execution notes:**

- FindCount is read immediately after Count, before another search.
- Two stacks of 50 yield 2 items and 100 units.

### Continue only if there is sufficient quantity

```vb
# Continue only if there is sufficient quantity
#
# Performs a search and summarizes the units of found items.
#
# Integer - the sum of max(1, Amount) of found items; each Mobile adds 1. 0 no matches. This is
# the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and
# GetFoundItems are updated at the same time.

SUB Main()
    # 100 is the units threshold in this example.
    # This is a snapshot check, not a reservation of items. Quantities may change between review and
    # transfer.

    # 100 is the units threshold in this example.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Parameter and execution notes:**

- 100 is the units threshold in this example.
- This is a snapshot check, not a reservation of items. Quantities may change between review and transfer.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
