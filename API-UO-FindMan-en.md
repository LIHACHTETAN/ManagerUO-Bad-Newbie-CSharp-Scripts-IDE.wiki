# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds one serial by notoriety, distance, height, body and hue. Used to pre-select a target without automatic attack.

## Exact syntax

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Parameters

- `notoriety` — Character relationship status received from the server: 0 - unknown, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string, or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy, and does not automatically select any NPC/monster; actual values ​​depend on the server.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same cell X/Y. Not the length of the route; obstacles and floors are not checked by this parameter.
- `nearest` — true/1 by default - the closest, if the distance is equal, the smaller serial; false/0 is the first on the client’s list, not the furthest.
- `maxZ` — Maximum abs(Z target - Z of your character) inclusive, in units of Z world. This is not the number of floors or cells X/Y. maxZ=4 with Z player 10 allows Z targets 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, equal to Z can eliminate the desired target. Even a small difference Z does not prove the accessibility of the floor.
- `body` — Graphic character's body/NPC, not ID of a specific character and not type of armor worn. A number, a hex string, a "0x0190|0x0191" string, or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; [table of standard bodies](API-human). A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array separately - any body. Unknown text without a valid number produces an empty result.
- `color` — Hue of mobile itself: Integer or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely hue 0, and not any value. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `includeSelf` — true/1 allows self if other filters are met; false/0 excludes by default. Ignore also applies to self.

## Returns

Integer serial, or 0 without result. Check out id <> 0; this is not Boolean and not a quantity. Does not change FindItem/FindCount/GetFoundItems and does not start an attack.

## Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in the commands that support it. Containers and items are not mobiles.
- Conditions apply together (AND). Valid alternatives within body/notoriety are combined through OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, the mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no limitation, transfer -1 separately. Do not carry this rule over to classMask: an unknown class name rejects the entire list.
- Teams do not open an area of the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- The transmission of true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- Exact order: notoriety, distance, nearest, maxZ, body, color, includeSelf. Different from AttackNearest and GetMobiles.
- There are no classMask, aliveOnly or visibleOnly parameters. If necessary, check the found ID separately; to select among all living/visible ones, use GetMobiles so that the closest dead one does not obscure the rest.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. CompactFindMan

Parses 1..7 arguments.

Applies general filters via FilterMobiles.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Returns matching mobiles.

When nearest=true then sort by distance and serial; FirstOrDefault returns ID/0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

The search does not have the side effect of an attack.


## Examples

### Find and save the closest ally

```vb
SUB Main()
    # The search does not attack anything: we save the result for the next action.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Parameter and execution notes:**

- 2 - Ally, 12 - radius. The rest: nearest=true, maxZ=FindVertical(), any body/hue, self excluded. The team only saves the target, does not attack.

### Specify each condition before proceeding further

```vb
SUB Main()
    # Here nearest comes third: the order is different from AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- IsDead was checked separately. body specifies bodies; bodyHue=-1 does not limit them to hue. This team does not classify by clothing.

### Find the first mobile with a specific hue

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Example hue BODY; replace with the desired value.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # We save it for inspection/further script, there is no attack.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Parameter and execution notes:**

- The first -1 disables notoriety, the second -1 disables body. false in the third position turns off sorting; the last false excludes self. Hue clothes are not checked.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
