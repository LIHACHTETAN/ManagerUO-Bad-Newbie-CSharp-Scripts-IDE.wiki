# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Looks for another mobile, one body/type and the allowed notoriety. Suitable when you need a certain kind of character with the right attitude; advanced shapes allow you to limit the radius, height and hue. This is only an object selection, not an attack.

## Exact syntax

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Parameters

- `type` — One numeric body graphic or hex-string; not serial, not type of the item worn and not an array. 0x0190 (400) - male human, 0x0191 (401) - female human; These are different precision filters. Two body require separate calls or GetMobiles with a mask. -1 or 0xFFFF - any body.
- `notoriety` — Character relationship status received from the server: 0 - unknown, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string, or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy, and does not automatically select any NPC/monster; actual values ​​depend on the server. Multiple values ​​are combined as OR: the number 5, the string "5|6", or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported. Feature of the two-argument numeric form: only a negative code disables the filter, the numeric 0xFFFF is considered a literal code and usually does not find anyone.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same cell X/Y. Not the length of the route; obstacles and floors are not checked by this parameter.
- `nearest` — FALSE/0 default: first matching in world listing order, no guarantee of closest or smaller ID. TRUE/1: closest, if equal, smaller serial.
- `maxZ` — Maximum abs(Z target - Z of your character) inclusive, in units of Z world. This is not the number of floors or cells X/Y. maxZ=4 with Z player 10 allows Z targets 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, equal to Z can eliminate the desired target. Even a small difference Z does not prove the accessibility of the floor.
- `color` — Hue of mobile itself: Integer or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely hue 0, and not any value. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `container` — Absent by default: world. When specified, ground/"ground"/UO.Ground(), numbers 0/1, as well as -1/"my" are acceptable as compatible world designations in this particular command. An explicit serial container or "backpack" returns 0: there is no mobiles inside the container. Does not add search for things.

## Returns

Integer - serial of the selected mobile or 0, if there is no suitable one. This is ID, not graphic/type, the number of objects found or TRUE/FALSE: use IF found <> 0 THEN, not found = TRUE. Once found, ID can be passed to UO.AddObject, UO.Attack, or UO.Follow, but each game action is called separately.

## Behavior

- The search only reads mobiles already downloaded by the client; destroyed records and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. A server's Enemy status does not make any NPC eligible.
- From 2 to 7 arguments. To transfer maxZ you need to specify the previous distance and nearest. For multiple notoriety in this command, use a single "5|6" mask or flat array in the second argument; the third argument is distance, not the second status.
- An important difference in form: two NUMERIC arguments notoriety call bridge.FindNotoriety, reset the old FindItem/FindCount/GetFoundItems and record all matches. Two STRING/ARAY arguments, as well as any forms with 3..7 arguments, return only ID, retaining the previous Find* fields. Do not read FindCount as the result of an extended query.
- All forms exclude self and Ignore, use the limit Z; live/visible filters and no line of sight. No matches returns 0. Unreadable type/distance/maxZ/color causes a conversion error.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. RegisterCompactSearchApi

Logs the exact number of arguments and parameter names.

Options do not become options for another command with a similar name.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Prepares the request mask and constraints.

Returns the first matching serial or Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Converts scalars and flat mask elements to a set of integers.

A completely erroneous mask receives a no-match marker; the nested array does not become 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

For two numeric arguments, notoriety resets Find* and registers all matching mobiles.

Returns the first ID found; takes into account FindDistance and FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

The notoriety string/array or extended form uses FilterMobiles and an optional collation.

Returns ID/0 without changing the overall Find* results.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

The examples show ready-made procedures and complete user-defined functions; internal C# methods are not called separately from BASIC.


## Examples

### Count men and women with reputation Enemy

```vb
SUB Main()
    # Numeric notoriety=5: each call refills Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # We save the first quantity BEFORE the second search.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Parameter and execution notes:**

- 0x0190 (400) is a male human body, 0x0191 (401) is a female human body. 5 - Enemy. Each call is answered by ONE body; the string 0x0190|0x0191 is not supported at this position. The current FindDistance/FindVertical are used.
- After the second call, FindItem/FindCount/GetFoundItems refer to female bodies only; the first quantity is stored in menCount. Returned man/woman - first serial or 0, not quantity. NPC with such bodies can also be included in the result; ghosts and other races are not included in these two body.

### Closer of two height-limited statuses

```vb
SUB Main()
    # Any body; Enemy/Murderer; radius 12; nearest; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Parameter and execution notes:**

- -1 in the first parameter is any body; -1 in the sixth - any hue. ground - peace. FindCount was not updated after this form; use found.

### Array of statuses in the second parameter

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # This option returns ID, but does not replace the generic set Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Parameter and execution notes:**

- The array contains two codes. Missing tail arguments mean current radius/Z, nearest=FALSE and any hue. This is not the entry UO.FindNotoriety(type,5,6): there 6 would be the radius.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
