# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.

## Exact syntax

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Parameters

- `notoriety` — Character relationship status received from the server: 0 - unknown, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string, or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy, and does not automatically select any NPC/monster; actual values ​​depend on the server.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same cell X/Y. Not the length of the route; obstacles and floors are not checked by this parameter.
- `body` — Graphic character's body/NPC, not ID of a specific character and not type of armor worn. A number, a hex string, a "0x0190|0x0191" string, or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; [table of standard bodies](API-human). A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array separately - any body. Unknown text without a valid number produces an empty result.
- `maxZ` — Maximum abs(Z target - Z of your character) inclusive, in units of Z world. This is not the number of floors or cells X/Y. maxZ=4 with Z player 10 allows Z targets 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, equal to Z can eliminate the desired target. Even a small difference Z does not prove the accessibility of the floor.
- `nearest` — true/1 defaults to the closest matching character; equal distance is allowed by smaller serial. false/0 saves the first suitable object in the order of the client list, does not select the furthest one. With classMask, the class priority applies first, then the distance within the class.
- `color` — Hue of mobile itself: Integer or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely hue 0, and not any value. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `classMask` — Names of rules predefined by UO.SetClassMask in the same script runtime. For example, "DTMH|hunter|spare" - priority from left to right; an array of strings is also allowed. Any names, case is not important. Line separators: |, comma or ;. Any unknown name/empty element inside the list deselects the entire selection: result 0, no attack. This is not a numeric bitmask: 7 does not mean three classes. A missing argument, -1, "-1", "any", "all", or an empty string separately disables the class filter. Mage/Tank/Archer are not built in: without registering such rules, there will be no matches.
- `aliveOnly` — true/1 excludes mobiles with IsDead != 0; false/0 does not add this condition by default. Not comparing HP to zero, not searching for corpse items, and not guaranteeing that the target will remain alive after being summoned.
- `visibleOnly` — true/1 requires IsVisible=1 according to the current state of ClassicUO; false/0 does not add a condition by default. This is the visibility of the loaded object to the client, not a wall/sight line check. For geometric checking there is a separate UO.CheckLOS with coordinates; the server may still reject the action.

## Returns

Integer - serial of the selected mobile, or 0 when there is no suitable target or classMask is invalid. This is not the 1/0 flag, not the body/type, not the distance or confirmation of the strike. Check out enemy <> 0; enemy = true compares ID with 1 and is incorrect here. If ID is non-zero, the ClassicUO handler can still show confirmation of the Innocent attack; the server may reject the action.

## Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in the commands that support it. Containers and items are not mobiles.
- Conditions apply together (AND). Valid alternatives within body/notoriety are combined through OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, the mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no limitation, transfer -1 separately. Do not carry this rule over to classMask: an unknown class name rejects the entire list.
- Teams do not open an area of the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- The transmission of true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- The name is a custom label, not a server profession. You can call the rule DTMH, my_group or any other word. The engine does not determine skills/class on the server by character name.
- In required, one type or flat array means at least one thing from the list. An array of groups means: you need at least one thing from EACH group. For example, [leather, staves] requires leather AND a staff. This is a set of alternatives, and not a requirement to wear the entire wardrobe listed.
- Any equipped item from forbidden excludes the character from this rule, even with required completed. Leather plus the forbidden chain does not pass the leather rule. Other rules continue to be tested.
- Only loaded items worn on layers 1..24 are taken into account except for the backpack 21. The contents of the backpack/chest, mount 25, store 26..28 and bank 29 are not considered clothing. Compares graphic/type; serial, name and hue things are not used here.
- The list does not match without the appropriate equipment loaded. The absence of a prohibited item in local data does not prove its absence on the server if the server has not yet sent the equipment. The client does not guess hidden data.
- The rules belong to one runtime script, including its functions and Include; are not transferred to other independent launches and are not saved in the profile. When starting again, define them again, for example by the general setup procedure. Repeated SetClassMask replaces the rule with the same name, only after the new data has been fully verified.
- Arrays are copied during registration. Changing the original array does not change the rule: repeat SetClassMask. Multiple matching rules are resolved by the order of the names in classMask. There are no standard server clothing tables.
- 1..9 positional arguments are supported. You can skip the tail; to specify classMask, you need to pass the first six arguments. Use named VAR to see the meaning of each position.
- One target is selected and the attack is sent once. This is not an automatic combat cycle. Without classMask, the equipment filter and item reading are not performed.
- First general filters, then priority from left to right, then nearest. nearest=false still retains class priority, but within the first matching class it selects the first mobile in the client's list.
- The old attempt to search for a substring in a name/title has been replaced by equipment rules. Move such scripts to explicit SetClassMask; The character's name no longer identifies him as a specific class.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. CompactAttackNearest

Parses nine positional values and their default values.

Does not create its own combat cycle.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Resolves all names into the rules snapshot once. An unknown name rejects the entire list.

No replacement with an empty filter or search by name mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Excludes self/Ignore; checks distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

Filters are applied up to class priority.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

On a game stream, in one call, removes graphic of worn items.

Goes through the equipment of one mobile, not all items in the world; does not request anything from the server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

One pass through the candidates: the lower class number, then the distance and serial.

There is no need to completely sort the list. When nearest=false the first one inside the class is saved.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Calls GameActions.Attack, including routine confirmation of a potentially criminal attack.

The returned ID means target selection, not a successful strike.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

The cost depends on the number of loaded candidates, their belongings and rules. There are no new threads, waiting or network polling for equipment.


## Examples

### Nearest Enemy in five cells: short form

```vb
SUB Main()
    # 5 = Enemy by notoriety; second 5 = radius, these are different parameters.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # In this case there was no attack.
        RETURN
    END IF
    # We remember ID of the already selected target for the next script actions.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Parameter and execution notes:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask disabled, aliveOnly=false, visibleOnly=false. To be sure to exclude dead people, use the full form below.

### Only given bodies and same height: all flags without classes

```vb
SUB Main()
    # Each variable corresponds to one call position below.
    VAR status = "5|6"          # Enemy or Murderer, not 5th/6th item.
    VAR radius = 8              # Radius 8 cells, no delay.
    VAR bodies = "0x0190|0x0191" # Only these two body; not an armor type.
    VAR heightTolerance = 0     # The target's Z must match the player's Z.
    VAR chooseNearest = true    # Closest filtered.
    VAR bodyHue = -1            # Hue bodies are not limited; 0 would mean hue 0.
    VAR equipmentClasses = -1   # No clothing/class priority filter.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- maxZ=0 is useful for strict height comparisons, but may cut off the target on a step. visibleOnly does not check the wall. All nine arguments are signed; returns ID, not true.

### Your names, your things and order of attack

```vb
FUNCTION Gear(ParamArray values())
    # Returns an array of passed values, without searching in the game.
    RETURN values
END FUNCTION

SUB Main()
    # Approximate graphic/type. Check your items using Info/GetType.
    # The list contains only the types you allow, these are not serial items.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: one item from leather AND one from staves; chain is prohibited.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # hunter: one item from bows; We don’t limit other things.
    UO.SetClassMask("охотник", bows)
    # heavy: at least one listed plate thing.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy OR Murderer.
    VAR distance = 12         # Up to 12 cells X/Y inclusive.
    VAR body = -1             # Any body, not just human.
    VAR maxZ = 8              # The height difference is not more than 8 units Z.
    VAR nearest = true        # Nearest INSIDE first available class.
    VAR color = -1            # Any hue body, clothes by hue are not filtered.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # We weed out the dead mobiles.
    VAR visibleOnly = true    # Visible to the client; this is not CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest has already sent the target to the attack handler; the second Attack is not needed.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Parameter and execution notes:**

- DTMH is selected first; only if there are no suitable DTMH - heavy, then hunter. DTMH on 10 cells has priority over heavy on 2 cells. To reverse the order, change the line classMask. Of the two DTMH, the closest one is selected.
- Gear is a completely reduced user function BASIC, not a separate command UO. The two arrays in Gear(leather, staves) form two required groups. The addition of the type to leather expands the alternatives; does not require wearing two leather items.

### nearest=false: first in the list, not the furthest one

```vb
SUB Main()
    # There is no need for order by distance; we demand Enemy, alive and visible.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Parameter and execution notes:**

- 10 - radius, 4 - permissible difference Z, both -1 after the flag disable color and classMask. The order of the client list is not guaranteed between world updates. For predictable proximity, use true.

### Reorder custom groups

```vb
FUNCTION Gear(ParamArray values())
    # Returns an array of passed values, without searching in the game.
    RETURN values
END FUNCTION

SUB Main()
    # Approximate graphic/type. Check your items using Info/GetType.
    # The list contains only the types you allow, these are not serial items.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: one item from leather AND one from staves; chain is prohibited.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # hunter: one item from bows; We don’t limit other things.
    UO.SetClassMask("охотник", bows)
    # heavy: at least one listed plate thing.
    UO.SetClassMask("тяжёлый", plate)

    # Same clothes, but now the hunter is more important than DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- Only the order of the labels changes: no new clothing tables or names need to be added to the client. To ban fallback from being heavy, remove it from priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
