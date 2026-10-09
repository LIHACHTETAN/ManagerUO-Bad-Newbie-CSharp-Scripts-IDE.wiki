# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for an object of the given graphic on the ground/in the world and immediately causes its application. Typically used for nearby objects, such as opening a backpack. Important feature of this runtime: the search is based on FindType and can also find mobile with such body; this is not strictly a item-only sample. For items with an explicit radius and closest selection, use UseType(..., ground, ...).

## Exact syntax

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Parameters

- `type` — Mandatory graphic. For example 0x0E75 is a backpack. Number or numeric hex-string; negative number/0xFFFF - any graphic. Body values ​​such as 0x0190 (male) and 0x0191 (female) can select mobile; do not substitute them for the type item. Two types are not transmitted at the same time by this form.
- `color` — Optional hue, default -1 (any). Negative number/0xFFFF - any, 0 - only hue 0. There are no other parameters: container, distance, nearest and maxZ are not added to this command.

## Returns

Integer - serial of the first object found, passed to UseObject, or 0. This is not the number of objects, not graphic and not TRUE/FALSE. The object may be found, but the server may not allow it to be used. Check id <> 0 and separately the expected game effect.

## Behavior

- Uses the current FindDistance and FindVertical, takes into account Ignore. The search container is fixed as ground, nested content is not traversed. Mobiles excludes self; there is no separate restriction on life/visibility/notoriety.
- Updates FindItem/FindCount/GetFoundItems with all search matches, but only applies the first result. The closest one is not guaranteed; world items are checked before mobiles.
- Does not pick up an item in the backpack, does not move the character, does not wait for a server response or the end of target. If there is no match, prints a message. To search without action, use [UO.FindType](API-UO-FindType-en).

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. UseFromGround

Transfers type, color, ground=1, default range and recursive=false to bridge.FindType.

For non-zero, serial calls UseObject and returns this serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Resets Find*, goes around world objects, then mobiles with the same filter.

Logs all matches and returns the first ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

The following helpers temporarily change search settings and restore them to Finally.


## Examples

### Open a lying standard type backpack

```vb
# Open a lying standard type backpack
#
# Searches for an object of the given graphic on the ground/in the world and immediately causes its application. Usually
# used for nearby objects, for example to open a backpack. Important Feature
# this runtime: the search is based on FindType and can also find mobile with this body; it's not
# strictly item-only sample. For items with an explicit radius and closest selection, use
# UseType(..., ground, ...).
#
# Integer - serial of the first object found, passed to UseObject, or 0. This is not a number
# objects, not graphic and not TRUE/FALSE. The object may be found, but the server may deny it
# application. Check id <> 0 and separately the expected game effect.

SUB Main()
    # type only; any hue. The current FindDistance/FindVertical are used. bag - ID first
    # result, and not necessarily the closest one. The content will only open if the server allows it.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Parameter and execution notes:**

- type only; any hue. The current FindDistance/FindVertical are used. bag - ID of the first result, and not necessarily the closest. The content will only open if the server allows it.

### Place a backpack of the desired color next to it at the same height

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 is a specific hue, not a quantity or a distance.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Parameter and execution notes:**

- The search is limited to two cells and the same Z. The color 0x0044 is given as an example: replace it with hue of your item. Settings are restored even if there is an error.

### Complete function with explicit search radius

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Remove the window of this backpack after viewing, not another container.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Parameter and execution notes:**

- radius specifies FindDistance, not the third argument UseFromGround. 3000 ms - time to view the example, not confirmation of opening; window type 3 - container. The results of this search remain in Find*.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
