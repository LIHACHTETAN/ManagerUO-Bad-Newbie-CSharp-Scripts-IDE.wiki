# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Measures the distance in cells based on the maximum differences X/Y. This is geometric estimation without pathfinding.

## Exact syntax

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Parameters

- `id` — One argument: serial or the alias of the loaded object, the distance to which you want to get.
- `ObjID` — One argument: serial or the alias of the loaded object, the distance to which you want to get.
- `x` — Two arguments: world destination. The beginning is GetX(self), GetY(self).
- `y` — Two arguments: world destination. The beginning is GetX(self), GetY(self).
- `id1` — In the form with three arguments - serial/alias of the object whose coordinates serve as the origin.
- `x1` — In four-argument form, the origin coordinates. No object is needed for this form.
- `y1` — In four-argument form, the origin coordinates. No object is needed for this form.
- `x2` — In forms with three/four arguments, the end coordinates. Don't confuse them with serial of the second object.
- `y2` — In forms with three/four arguments, the end coordinates. Don't confuse them with serial of the second object.

## Returns

Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical and diagonal to an adjacent cell have a distance of 1. Z height and obstacles are not taken into account. For the unknown serial, the one-argument form returns 0; for an existing object in the absence of a character - 65535. For the unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.

## Behavior

- The single-object form uses the current range center World.RangeSize and the last position in the moving mob's step queue. While driving, the result may differ from the calculation via GetX/GetY.
- Coordinate forms work with passed numbers. For game coordinates use the range 0..65535; Integer extreme values ​​and delta overflow are not supported coordinates.
- The team does not promise that the goal will be achievable. To move you need MoveXY/NewMoveXY and checking its result; walls can make the actual path longer.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetDistance

Measures the distance in cells based on the maximum differences X/Y. This is geometric estimation without pathfinding. The single-object form uses the current range center World.RangeSize and the last position in the moving mob's step queue. While driving, the result may differ from the calculation via GetX/GetY. Coordinate forms work with passed numbers. For game coordinates use the range 0..65535; extreme values ​​Integer and difference overflow are not supported coordinates. The team does not promise that the goal will be achievable. To move you need MoveXY/NewMoveXY and checking its result; walls can make the actual path longer.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 2. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetDistance` are called.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 3. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetX`, `GetY` are called.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 4. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 5. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetX`, `GetY` are called.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 6. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetHP`, `GetMaxHP`, `GetNotoriety` are called.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDistance`.

#### 7. ExecuteClientApiCompatibility

The `ExecuteClientApiCompatibility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetDistance` are called.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 8. GetDistance

The `GetDistance` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDistance`.

#### 9. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 10. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 11. GetHP

The `GetHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetHP`.

#### 12. GetMaxHP

The `GetMaxHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMaxHP`.

#### 13. GetNotoriety

The `GetNotoriety` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetNotoriety`.

Result of the external command: Integer - max(abs(x2-x1), abs(y2-y1)): the horizontal, vertical and diagonal to the adjacent cell have a distance of 1. Z height and obstacles are not taken into account. For the unknown serial, the one-argument form returns 0; for an existing object in the absence of a character - 65535. For the unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.


## Examples

### Check range to target

```vb
# Check range to target
#
# Measures the distance in cells based on the maximum differences X/Y. This is geometric
# estimation without pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical and diagonal to an adjacent cell
# have a distance of 1. Z height and obstacles are not taken into account. For the unknown
# serial, the one-argument form returns 0; for an existing object in the absence of a character
# - 65535. For the unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.

SUB Main()
    # target - serial, not type. The Exists check prevents the zero of an unknown object from being
    # mistaken for a close target.
    # distance<=2 checks the range against X/Y. Visibility and passability are checked separately.

    # target - serial, not type. The Exists check prevents the zero of an unknown object from being mistaken for a close target.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- target - serial, not type. The Exists check prevents the zero of an unknown object from being mistaken for a close target.
- distance<=2 checks the range against X/Y. Visibility and passability are checked separately.

### Distance between two points

```vb
# Distance between two points
#
# Measures the distance in cells based on the maximum differences X/Y. This is geometric
# estimation without pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical and diagonal to an adjacent cell
# have a distance of 1. Z height and obstacles are not taken into account. For the unknown
# serial, the one-argument form returns 0; for an existing object in the absence of a character
# - 65535. For the unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. The differences are 3 and 4.
    # The result is 4, not 7 and not Euclidean 5.

    # x1=100, y1=200, x2=103, y2=204. The differences are 3 and 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Parameter and execution notes:**

- x1=100, y1=200, x2=103, y2=204. The differences are 3 and 4.
- The result is 4, not 7 and not Euclidean 5.

### Start from the object and from your character

```vb
# Start from the object and from your character
#
# Measures the distance in cells based on the maximum differences X/Y. This is geometric
# estimation without pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical and diagonal to an adjacent cell
# have a distance of 1. Z height and obstacles are not taken into account. For the unknown
# serial, the one-argument form returns 0; for an existing object in the absence of a character
# - 65535. For the unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.

SUB Main()
    # The two arguments x/y use the current position of self. The three arguments id1/x2/y2 allow
    # you to explicitly specify the start object.
    # With a constant position, both quantities are equal to 3. The coordinates must remain within
    # the boundaries of the map.

    # The two arguments x/y use the current position of self. The three arguments id1/x2/y2 allow you to explicitly specify the start object.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Parameter and execution notes:**

- The two arguments x/y use the current position of self. The three arguments id1/x2/y2 allow you to explicitly specify the start object.
- With a constant position, both quantities are equal to 3. The coordinates must remain within the boundaries of the map.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
