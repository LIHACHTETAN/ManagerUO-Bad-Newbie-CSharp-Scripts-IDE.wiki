# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for downloaded items or mobiles across multiple type/hue. Returns the first serial as a string and stores the entire ordered result for FindItem, FindCount, and GetFoundItems.

## Exact syntax

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Parameters

- `list` — Non-empty set name AddFindList; or a flat array of numeric type; or a string of types delimited by |, comma, semicolon, or space, such as "0x0EED|0x0F7A". Array/string types use any hue. [type,hue] pairs within an array are not supported; for hue, create a named set. The order of the entries determines the priority. The item's Graphic/type is either body mobile, not its serial. Usually Integer 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls.
- `container` — Default -1: items whose root container is a character (including nested bags and equipment). "my" = -1. ground, "ground", UO.Ground(), numeric 0 or 1 select the world: items on the ground and mobiles, except self. Container "backpack" or serial >1 searches only for direct content, without recursion. The object alias resolves to serial; an incorrect alias can give 0, so check it with GetSerial in advance.
- `distance` — Non-negative radius of cells according to max(abs(dx),abs(dy)); diagonal - one cell. Affects the search for ground; the direct contents of the container are not limited by distance. By default and with a negative argument, UO.FindDistance() is taken. 0 - the same X/Y.
- `notoriety` — Default -1, any code. One number, a string "5|6" or a flat array of numbers specifies the allowed codes mobiles; With this filter, Items are excluded. Codes: 0 unknown, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; the meaning of the relationship is determined by the server. An empty mask/any/-1 without specific codes does not limit. When mixing wildcard and codes, the specific codes remain a limitation. Non-numeric tokens are ignored next to valid ones; a mask of only erroneous tokens does not find anything.
- `nearest` — Default is FALSE. FALSE/0: write priority first list, then lower priority serial. TRUE/1: Distance first, then recording priority, then serial. This is an order, not an additional filter.
- `maxZ` — Acceptable absolute difference between Z and the character inclusive. By default or if the argument is negative, UO.FindVertical() is used; 0 only allows the same Z. For an explicit serial container >1, take Z of the loaded container (if there is none, Z things); for other modes - Z candidate. The coordinates of the thing in gump are not the height of the world.
- `includeIgnored` — By default, FALSE: serial from Ignore of a given runtime are excluded. TRUE/1 only includes them in this search and does not clear Ignore.

## Returns

String: hex-serial of the first result (for example "0x40000011") or the empty string "" if there are no matches. This is ID, not type, quantity and not Boolean: check result <> "", not result = TRUE. With a normal non-empty request, FindItem stores the same ID as a number, FindCount() - the number of distinct objects, GetFoundItems() - an array of their numeric serial.

## Behavior

- 1 to 7 positional arguments; You can only skip the tail. To specify maxZ, pass the preceding arguments explicitly. The search is synchronous based on the locally loaded state: does not open the container, does not load content, does not check line of sight/availability, and does not attack.
- Each object is included once, even if it matches several rules. Its priority is the first matched entry. The unknown name tries to be parsed as a type string; unreadable type/hue causes a conversion error.
- A non-empty query clears previous FindItem/FindCount/GetFoundItems before selection; no matches leave empty results. Exception: An empty array or empty string list returns "" BEFORE calling the search and retains the previous results. Do not consider FindCount as a new result after such a call.
- Changing the definitions of AddFindList/ClearFindList/DeleteFindList does not change the already found set. Another search in this runtime replaces FindItem and the overall array, so save GetFoundItems before the nested search.
- The definitions are in the given script state runtime. Independent other runtime has its own set; Closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your set, first call ClearFindList("name"). Changing definitions does not clear already received FindItem/FindCount/GetFoundItems.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares exactly the saved text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine tries to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. CompactFindList

Resolves a named list or parses types, substitutes defaults; converts the container and mask notoriety.

Transfers individual arrays type/hue and all restrictions to bridge.FindList; serial turns into a hex string.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Collects allowed codes; invalid-only mask receives a special negative marker.

This marker should indicate no matches, not an unrestricted search.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Resets previous results, checks type/hue, container, Ignore, distance, Z and notoriety.

Selects only loaded objects; invalid-only mask immediately leaves an empty result.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Distinguishes between the root of your own inventory, the ground, and the direct contents of the specified container.

The radius is applied in the ground mode.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

After sorting, writes the matching serial and the number of units to the overall result.

The first serial specifies the return value; duplicate objects are not added.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

The BASIC helper below shows the setup and use of the result; traversal of the world's internal collections remains within the client.


## Examples

### Select a resource by priority and move one stack

```vb
SUB BuildLoot()
    # Clearing only our set prevents duplicates when called again.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: the entire selected stack. The server checks the possibility of transfer.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Parameter and execution notes:**

- At FALSE, gold has priority over the second type, even at a greater distance. The radius 2 and maxZ=5 limit the candidates; they do not guarantee the right to pick up the thing.
- This is a real game action: only the first object found is transferred. The result MoveItem does not mean the server has confirmed the entire move.

### Save the closest mobile from two notoriety

```vb
SUB Main()
    # A string of types without a named list, any hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Parameter and execution notes:**

- Seven parameters: two body, world, radius 12, codes 5 or 6, closest first, difference Z no more than 10, ignored excluded. There is only selection and saving; the attacking script must separately check for suitable conditions.

### Count stocks of several types from an array

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> quantity of this particular stack.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Parameter and execution notes:**

- DIM types[1] creates indexes 0 and 1 in this engine. The units of the two types are summed, not the number of stacks. backpack is limited to direct content; Inserted bags are not included here.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
