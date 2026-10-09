# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds one closest loaded character/creature using joint string filters. The player himself is excluded.

## Exact syntax

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Parameters

- `stateFilter` — Usually all / alive / dead; optional. All arguments in the implementation are filter strings, so it is acceptable to combine multiple words in one argument.
- `rangeFilter` — Typically all / near (0..4) / medium (5..9) / far (from 10 to total radius). Numerical radius is not accepted at this position; the general limit changes through UO.FindDistance(value).
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. This is not a floor or a numerical tolerance Z.
- `directionOrKind` — The fourth position of the form with four arguments: all, north/south/east/west or human/npc/mob. Can be a compound string.
- `directionFilter` — The fourth position of the form with five arguments: all or comparison X/Y north/south/east/west. This is the location relative to self, not the direction of view.
- `kindFilter` — Fifth position: all / human / npc / mob. human includes male AND female bodies: 0x0190 - male-human, 0x0191 - female-human, as well as the standard elf/gargoyle and ghost bodies. Full list: [human](API-human). npc - IsNpc and human; mob - IsNpc and NOT human. The words monster and female are not accepted.

## Returns

Integer: serial of one mobile, or 0 if there are no matches. This is not a quantity, not an array, not type and not Boolean. Checking found <> 0 means the presence of a result; comparison found = TRUE would compare ID with 1 and is incorrect here.

## Behavior

- Applies to UO.FindMobile: 0 to 5 arguments. The missing tail arguments are all. Each argument can contain one word or several words separated by space, tab, comma, semicolon, | or +. All conditions are combined through AND; symbol | here does not mean OR.
- The search looks only at loaded mobiles, excludes self and limits the distance to max(1, UO.FindDistance()). The distance is measured according to the rule max(abs(dx), abs(dy)); a diagonal square counts as one. For moving objects, the distance can take into account the queue of steps, and the X/Y/Z comparisons read the current coordinates.
- The closest one is selected from those that are suitable; at equal distance - smaller serial. Returns Integer serial or 0, not true/false, count or array.
- UO.FindMobile does not change FindItem/FindCount/GetFoundItems, does not apply Ignore and UO.FindVertical, and does not check visibility, passability, or line of sight. It does not move, select target, or load remote objects.
- Numeric radii/Z/directions, words monster, northeast, northwest, southeast, southwest are not filters. An unknown word causes an error when checking a candidate; if there are no candidates, this section may not be executed. For the diagonal area, combine north east, etc.; for numerical verification, use the properties of the found objects or UO.GetMobiles().

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. AddFilterValue

Registers reading the bare name without parentheses.

Returns String with the name written in lowercase. This is a selector string, not a procedure to run.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Completes missing arguments with the value all; gets the list mobiles, coordinates self and FindDistance.

Eliminates self and candidates beyond the horizontal boundary.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Splits strings using supported delimiters.

The empty string is replaced with all. Returns a sequence of words to test one candidate.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Checks condition, distance, Z, X/Y and body type.

Each candidate must satisfy all the words. above/below strictly compare heights, near/medium/far have fixed boundaries.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile uses the standard sort LINQ by distance and ThenBy by serial.

FirstOrDefault takes the first serial. The empty sample gives Integer 0. These are standard C# operations, not BASIC commands.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

The search sequence can be seen in the complete FindAndDescribe helper below. This is a custom wrapper around the actual command, not a promise of access to all internal methods.


## Examples

### Search and check the result

```vb
SUB Main()
    # The object's height is strictly greater than the character's Z. Equal to Z is not suitable.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found is ID, not graphic/type and not a boolean value.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Parameter and execution notes:**

- Transmitted by all, all, above: The height of the object is strictly greater than the character's Z. Equal to Z is not suitable.
- 0 is processed before properties are read. Print shows ID, name and heights; no game action is triggered.

### Combining conditions with a time radius

```vb
SUB Main()
    # Radius common for FindMobile; save the script settings.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Parameter and execution notes:**

- 18 - external limit; alive, near, all, all, mob sets simultaneous conditions. near remains the range up to 4, medium - 5..9, far - from 10.
- Finally returns the previous radius on normal completion or a handled error. The script does not expand world loading.

### Complete function for compound filter

```vb
SUB Main()
    # A space joins conditions through AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters is a string, for example "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Parameter and execution notes:**

- The string "north east" is transmitted to helper. These are several conditions of one request, and not a sequential search for different goals.
- FindAndDescribe is declared in its entirety. It returns ID/0 without changing target or the character.

### Find the creature and separately check the exact distance

```vb
SUB Main()
    # This challenge searches for the nearest living non-human NPC.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # The number 2 is the condition BASIC, not the string filter FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Parameter and execution notes:**

- alive/all/all/all/mob - five supported positions. Distance 2 is checked after the closest result is obtained.
- Such a script does not check the path to the creature and does not start moving.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
