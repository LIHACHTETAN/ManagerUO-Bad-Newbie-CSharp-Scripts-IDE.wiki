# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds the closest loaded mobile with one of the given graphic bodies. Used to search for a specific type of creature. This team does not look for items in the chest or on the ground: they require FindType/FindList.

## Exact syntax

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Parameters

- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same cell X/Y. Not the length of the route; obstacles and floors are not checked by this parameter.
- `type` — Graphic body mobile, not serial and not graphic item. Number 0..65534 or hex string, for example 0x003B. Multiple values ​​are combined as OR: the number 5, the string "5|6", or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported.
- `type2` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type3` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type4` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type5` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type6` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type7` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type8` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type9` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type10` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type11` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type12` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type13` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type14` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type15` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type16` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type17` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type18` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type19` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type20` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type21` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type22` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type23` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type24` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type25` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type26` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type27` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type28` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type29` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type30` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.
- `type31` — Optional additional mask type; same shapes as type. Combines with the previous ones through OR, does not set a separate radius, hue, Z or priority.

## Returns

Integer - serial of the selected mobile or 0, if there is no suitable one. This is ID, not graphic/type, the number of objects found or TRUE/FALSE: use IF found <> 0 THEN, not found = TRUE. Once found, ID can be passed to UO.AddObject, UO.Attack, or UO.Follow, but each game action is called separately.

## Behavior

- The search only reads mobiles already downloaded by the client; destroyed records and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. A server's Enemy status does not make any NPC eligible.
- Does not change FindItem, FindCount or GetFoundItems. These fields may contain the results of a previous other command: use the returned ID directly.
- From 2 to 32 arguments: distance and to 31 masks type. A flat array allows you to pass more values. Each subsequent value after type is still body/type, not hue or notoriety.
- This team does not have a Z, notoriety, player race or clothing class filter. Self is NOT excluded: if your own graphic is included in the mask and self is not in Ignore, you can get your own serial at a distance of 0.
- Selects the closest one; the same distance is allowed by smaller serial. -1/any/0xFFFF/an empty mask with no concrete types gives 0: The command requires at least one explicit type. Near specific type wildcard is ignored.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. RegisterCompactSearchApi

Logs the exact number of arguments and parameter names.

Options do not become options for another command with a similar name.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Prepares the request mask and constraints.

Returns the first matching serial or Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Converts scalars and flat mask elements to a set of integers.

A completely erroneous mask receives a no-match marker; the nested array does not become 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Expands individual flat masks into a single array of values.

Does not build pairs body/hue; the number of arguments is limited by registration.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Returns serial of loaded undeleted mobiles, including self.

FindAnyType checks Ignore, radius and graphic, then sorts by distance and serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

The examples show ready-made procedures and complete user-defined functions; internal C# methods are not called separately from BASIC.


## Examples

### Save the nearest creature of the desired type

```vb
SUB Main()
    # Replace 0x003B with graphic on your server's creature body.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x003B - body, not ID. Return creature - ID of the specific found mobile. The team does not check Z, health or aggressiveness.

### Array of views and additional view

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Protection from your own ID if the mask is later changed.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Parameter and execution notes:**

- bodies and separate 0x000C are combined. If self is found, this example will simply skip the action; he is not looking for the next candidate. To exclude self in the query itself, use the corresponding GetMobiles filter.

### Return the distance to the closest desired view

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 is a helper here and is not a return of FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Parameter and execution notes:**

- body - graphic, radius - search limit X/Y. The assistant returns the distance or its own code -1; UO.FindAnyType itself returns serial or 0.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
