# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Performs a search and summarizes the units of found items.

## Exact syntax

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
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

#### 1. Count

Performs a search and summarizes the units of found items. Count, with one or two arguments, searches for items owned by self, including equipment and nested bags. CountGround always searches for land, including matching Mobile, but excluding self. Count(type,color,serial) bypasses nested bags, CountEx(type,color,serial) - only direct contents. Restrictions FindDistance/FindVertical apply to land; Ignore applies to found objects. The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory. In this, Basic CountEx replaces the overall search result in the same way as Count. This is different from the Stealth CountEx help where the search fields are restored. Save UO.GetFoundItems() before counting if the old ID array is still needed.

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Count`.

#### 2. Count

The `Count` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Count`.

#### 3. Count

The `Count` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Count`.

#### 4. Count

The `Count` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Count` are called.

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Count`.

#### 5. Count

The `Count` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `FindDistance` is read or changed.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Count`.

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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
