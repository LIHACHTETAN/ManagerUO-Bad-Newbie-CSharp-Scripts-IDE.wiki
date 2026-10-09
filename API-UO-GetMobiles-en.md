# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Gets the ID array of matching loaded characters/NPC. It is needed when the script needs to check several targets, select its own, calculate the environment, or add its own condition before an action.

## Exact syntax

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Parameters

- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same cell X/Y. Not the length of the route; obstacles and floors are not checked by this parameter.
- `notoriety` — Character relationship status received from the server: 0 - unknown, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string, or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy, and does not automatically select any NPC/monster; actual values ​​depend on the server.
- `body` — Graphic character's body/NPC, not ID of a specific character and not type of armor worn. A number, a hex string, a "0x0190|0x0191" string, or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; [table of standard bodies](API-human). A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array separately - any body. Unknown text without a valid number produces an empty result.
- `maxZ` — Maximum abs(Z target - Z of your character) inclusive, in units of Z world. This is not the number of floors or cells X/Y. maxZ=4 with Z player 10 allows Z targets 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, equal to Z can eliminate the desired target. Even a small difference Z does not prove the accessibility of the floor.
- `nearest` — true/1 sorts the array from closest to farthest, then by serial if equal. false/0 preserves the client order by default. This is not an additional radius or a selection of one object.
- `includeSelf` — true/1 allows you to enable self if all other filters and Ignore allow it. false/0 excludes self by default. Inclusion does not guarantee the presence of self as a result.
- `aliveOnly` — true/1 excludes mobiles with IsDead != 0; false/0 does not add this condition by default. Not comparing HP to zero, not searching for corpse items, and not guaranteeing that the target will remain alive after being summoned.
- `visibleOnly` — true/1 requires IsVisible=1 according to the current state of ClassicUO; false/0 does not add a condition by default. This is the visibility of the loaded object to the client, not a wall/sight line check. For geometric checking there is a separate UO.CheckLOS with coordinates; the server may still reject the action.

## Returns

Array<Integer> - serial mobiles. An empty array means there are no matches; check GetArrayLength before targets[0]. Not body/type, not total HP, not 1/0. The form without arguments still applies FindDistance/FindVertical/Ignore and excludes self.

## Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in the commands that support it. Containers and items are not mobiles.
- Conditions apply together (AND). Valid alternatives within body/notoriety are combined through OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, the mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no limitation, transfer -1 separately. Do not carry this rule over to classMask: an unknown class name rejects the entire list.
- Teams do not open an area of the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- The transmission of true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- 0..8 positional arguments are supported. classMask and color are not in this command; do not carry over the order of the arguments AttackNearest here.
- Array - snapshot ID. The target may disappear later; recheck Exists if there was a wait between the search and the action. Nothing attacks on its own.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. CompactGetMobiles

Parses 0..8 arguments; nearest defaults to false.

Passes filters without parameters classMask and color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Iterates through the loaded mobiles and applies the conditions.

Doesn't build a route or send an attack.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

When nearest=true sorts by distance and serial, then creates an array of values Integer.

An empty search returns an array of length 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

This is a local list of objects, not a server-side request for the entire population of the map.


## Examples

### Select the closest ally and enable following

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; assigned by the server.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # Distance Follow=2 is a separate setting from radius=12 search.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Parameter and execution notes:**

- nearestFirst=true makes allies[0] the closest ally. Follow includes background walking; UO.Follow(0) stops. The ally's name/class is not determined by this command.

### Count dangerous targets and choose an action based on their number

```vb
SUB Main()
    # Statuses 5/6, radius 5, any body, difference from Z to 4, without sorting/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # With multiple targets, this scenario does not initiate an attack.
        UO.Alarm()
    END IF
END SUB
```

**Parameter and execution notes:**

- Here nearest=false is appropriate: the counter is important. GetArrayLength is the number of mobiles, not the number of items in the stack. Alarm prints a notification to the journal.

### List on the same cell and height including itself

```vb
SUB Main()
    # We limit both X/Y and Z, after which we count the remaining characters.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Parameter and execution notes:**

- distance=0 - identical X/Y, maxZ=0 - identical Z. body is limited to two graphic. includeSelf=true allows self, but it must still fit body and aliveOnly. The example reports other characters on the same square.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
