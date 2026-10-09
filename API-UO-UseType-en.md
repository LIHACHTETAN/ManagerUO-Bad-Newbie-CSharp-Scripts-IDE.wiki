# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds one item of the desired graphic/type and applies it. For example, drink a potion from a backpack, open a nearby backpack, or use an item from a selected container. This command does not search for or move the character. If an item requires a scope, the target must be prepared separately.

## Exact syntax

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Parameters

- `type` — Graphic item: number or hex-string; for example 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, the accurate graphic is better.
- `ObjType` — Graphic item: number or hex-string; for example 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, the accurate graphic is better.
- `color` — Hue item, default -1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses an unpainted item. Not notoriety and not the text color.
- `Color` — Hue item, default -1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses an unpainted item. Not notoriety and not the text color.
- `container` — Default -1: your backpack and loaded subcontainers. "my" means the same. "backpack" or the explicit serial of the container defines the root of the recursive traversal. ground/"ground"/UO.Ground(), numeric 0/1 denote only objects of the world. Self is not a synonym for backpack; use an explicit backpack. An unknown/null object alias can be resolved as a backpack: first check the transferred container via Exists.
- `distance` — Maximum geometric range X/Y, not path length. By default or with a negative argument - FindDistance. 0 means the same cell. For items in a container, the client takes into account the distance to the owner.
- `nearest` — Default TRUE: select the closest thing, if equal, the smaller one is serial. FALSE: the first one found when traversing without sorting. Not the number of items or the running mode.
- `maxZ` — The maximum absolute difference between the world height Z and the character. By default or with a negative argument - FindVertical. 0 requires the same Z. For the item in the bag, the height of the outer container on the ground or the owner character is used; internal gump coordinates are not considered world coordinates. This is a height filter, not a walkability or line of sight check.

## Returns

Integer - serial of the item for which UseObject is called; 0 if there are no matches. Even registering with ReturnKind Any actually returns a number. This is not TRUE/FALSE or confirmation of server use: check used <> 0, not used = TRUE. A separate check for status, content, or log is required for the effect to be successful.

## Behavior

- From 1 to 6 arguments. To set the range, also specify color and container. To specify maxZ, fill in all six positions. Array type, mask via | and additional goals are not accepted by this command.
- Regular forms with Integer/String and extended forms use CompactUseType: only items, Ignore, distance and height; containers are traversed recursively over already loaded content. The loading container does not open automatically. FindItem/FindCount/GetFoundItems are not updated by this branch.
- The height of shared owners and containers is calculated once per call to avoid repeating the traversal for each stack. A circular or excessively deep chain of containers (128 links without a root found) is not used as a height match.
- The shared compatible registration of the two Any is preserved: it routes the call to bridge.UseType using FindType over the knapsack, updating Find* and selecting the first result. For a predictable, compact form, use Integer/String rather than implicit conversions of inappropriate value types.
- UseObject sends a cast action, but the command does not wait for target, healing, drinking, window opening, or server failure. The search range does not extend the range of use allowed by the server.
- If there is no match, the compact form prints a message and returns 0. If there is no character/connection, the result should not be considered permission to act. For exact ID use [UO.UseObject](API-UO-UseObject-en).

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. CompactUseType

Converts parameters, gets items and applies filters type/hue/Ignore/distance/Z.

Selects one serial, calls UseObject; Find* does not fill in.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Takes GetWorldItems for ground or bypasses GetContent of the root and nested items with replay protection.

Client data only; contents does not request missing ones.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

It climbs ContainerOf to the outer container or mobile and reads its world Z.

The common root is cached per call; loops and too deep a chain are not allowed.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

The general compatible form Any/Any applies the first result of FindType from backpack.

Returns serial/0 and updates Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

The examples use precise numeric arguments in compact form. Selecting an item and confirming the game effect are different stages.


## Examples

### Use a healing potion from the backpack

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # The only parameter is type; Any color, the root is a backpack.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — ID of the item used, not the amount of health restored.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0F0C is an example of a standard type of healing potion. The server may reject the action due to character condition, latency, or its own rules. Color and range are not specified separately: defaults applies.

### Open the nearest backpack on the ground within two cells

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0E75 - type backpack, -1 - any hue, ground - world objects. 2 - cells X/Y, TRUE - closest, 4 - difference Z. Return bag - ID. Access to content is determined by the server; the team does not pick up the backpack.

### Use an item from a pre-selected container

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # The container must be opened in advance for the contents to be loaded.
    # 0 - exact hue, 2 - radius, FALSE - without sorting, 16 - tolerance Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Before starting, select the desired container and open it in the game.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Parameter and execution notes:**

- itemType - graphic things, source - separate serial container. The helper returns serial/0 the same as UseType. Even a found item may be prohibited by the server from being used from someone else’s or a remote container.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
