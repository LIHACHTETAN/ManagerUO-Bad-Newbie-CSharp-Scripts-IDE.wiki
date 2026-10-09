# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates or replaces a custom equipment class for classMask into UO.AttackNearest. You choose a name and graphic/type things; built-in job titles are not required.

## Exact syntax

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Parameters

- `name` — A non-empty string with your name, for example "DTMH", "my_group", "archer_with_shield". Case is not important, spaces around the edges are removed. | , ; prohibited: these are priority separators. any/all/-1 are reserved for disabling the filter.
- `required` — One type, a flat array of alternatives or an array of mandatory groups. Each group is type or a flat array. You need at least one thing from each group; empty required groups are not allowed. Each type is a Integer/numeric/hex-string 1..65534. Nesting deeper than an array of groups is not accepted. This is graphic things, not serial and not body character.
- `forbidden` — Optional type or flat array of illegal types. By default, there are no prohibited items; an empty array is also allowed. If any such item is worn, the rule does not match. The same boundaries 1..65534; -1/any are not accepted here. It is impossible to completely prohibit all alternatives to a mandatory group.

## Returns

Integer 1 - the rule has been checked and recorded. An invalid type/name/empty required group/inconsistency causes a script error that can be caught by TRY/CATCH; the previous rule remains. Does not return serial or found characters, does not start an attack.

## Behavior

- The name is a custom label, not a server profession. You can call the rule DTMH, my_group or any other word. The engine does not determine skills/class on the server by character name.
- In required, one type or flat array means at least one thing from the list. An array of groups means: you need at least one thing from EACH group. For example, [leather, staves] requires leather AND a staff. This is a set of alternatives, and not a requirement to wear the entire wardrobe listed.
- Any equipped item from forbidden excludes the character from this rule, even with required completed. Leather plus the forbidden chain does not pass the leather rule. Other rules continue to be tested.
- Only loaded items worn on layers 1..24 are taken into account except for the backpack 21. The contents of the backpack/chest, mount 25, store 26..28 and bank 29 are not considered clothing. Compares graphic/type; serial, name and hue things are not used here.
- The list does not match without the appropriate equipment loaded. The absence of a prohibited item in local data does not prove its absence on the server if the server has not yet sent the equipment. The client does not guess hidden data.
- The rules belong to one runtime script, including its functions and Include; are not transferred to other independent launches and are not saved in the profile. When starting again, define them again, for example by the general setup procedure. Repeated SetClassMask replaces the rule with the same name, only after the new data has been fully verified.
- Arrays are copied during registration. Changing the original array does not change the rule: repeat SetClassMask. Multiple matching rules are resolved by the order of the names in classMask. There are no standard server clothing tables.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ReadClassName

Checks the name and reserved delimiters.

No dictionary of fixed professions.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Checks types and creates separate sets graphic.

Script arrays do not change the rule after being called.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Checks for inconsistencies and atomically replaces the rule under the dictionary lock.

Returns 1; If there is an error, there is no replacement.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

The rules are stored in the InjectionApiUO instance, without network packets and without recording profile settings.


## Examples

### DTMH: your own skin without chain

```vb
FUNCTION Gear(ParamArray values())
    # Returns an array of passed values, without searching in the game.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Any one listed leather item; not a single chain from the ban.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- DTMH - just your name. Values ​​in myLeather/forbiddenChain are examples: replace/supplement with real graphic of your server. A flat list means OR, not a complete set.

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

### Full set of required types via DIM

```vb
SUB Main()
    # Two separate groups: you must wear BOTH types listed.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # The things in the backpack are not suitable. Hue things are not taken into account.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- DIM required[1] creates two elements with indexes 0 and 1. The two nested groups require torso AND weapon; flat [torsoType,weaponType] would mean torso OR weapon.

### Change clothes in rule before next attack

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Now we want to look for another graphic: just changing the array is not enough.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- Re-registration replaces a copy of the rule. The old name remains the same, so there is no need to rewrite the priority line.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
