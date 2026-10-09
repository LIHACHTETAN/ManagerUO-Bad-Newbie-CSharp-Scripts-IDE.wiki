# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the multi attribute of a loaded object: a house, a ship, or another multi-tile structure.

## Exact syntax

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## Parameters

- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. Unspecified name resolves to 0; the command does not open any new target.

## Returns

Integer 1 is an item with the IsMulti trait. Integer 0 is a regular item, mobile is an unknown or remote object. The name does not limit the result to houses: a ship can also give 1. The team does not return home owner, region or area.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the multi attribute of a loaded object: a house, a ship, or another multi-tile structure.

Registered forms:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsHouse

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsHouse`.

Integer 1 is an item with the IsMulti trait. Integer 0 is a regular item, mobile is an unknown or remote object. The name does not limit the result to houses: a ship can also give 1. The team does not return home owner, region or area.


## Examples

### Check the selected design

```vb
# Check the selected design
#
# Checks the multi attribute of a loaded object: house, ship or other multi-tile
# designs.
#
# Integer 1 is an item with the IsMulti trait. Integer 0 - common item, mobile, unknown or
# remote object. The name does not limit the result to houses: a ship can also give 1.
# The team does not return home owner, region or area.

SUB Main()
    # target should contain serial of object multi, not graphic of a separate wall.
    # 1 means class multi; This is not proof that the structure is a residential building.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**Parameter and execution notes:**

- target should contain serial of object multi, not graphic of a separate wall.
- 1 means class multi; This is not proof that the structure is a residential building.

### Separate multi from a regular item

```vb
# Separate multi from a regular item
#
# Checks the multi attribute of a loaded object: house, ship or other multi-tile
# designs.
#
# Integer 1 is an item with the IsMulti trait. Integer 0 - common item, mobile, unknown or
# remote object. The name does not limit the result to houses: a ship can also give 1.
# The team does not return home owner, region or area.

SUB Main()
    # First, presence is checked, then mobile is excluded.
    # A zero without Exists could mean no object, rather than an ordinary object.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- First, presence is checked, then mobile is excluded.
- A zero without Exists could mean no object, rather than an ordinary object.

### Don't confuse the character's position with the house object

```vb
# Don't confuse the character's position with the house object
#
# Checks the multi attribute of a loaded object: house, ship or other multi-tile
# designs.
#
# Integer 1 is an item with the IsMulti trait. Integer 0 - common item, mobile, unknown or
# remote object. The name does not limit the result to houses: a ship can also give 1.
# The team does not return home owner, region or area.

SUB Main()
    # self - mobile, so the first result is equal to 0 even inside the house.
    # To test a design, pass its own serial; the team is not looking for a house around
    # character.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**Parameter and execution notes:**

- self - mobile, so the first result is equal to 0 even inside the house.
- To test a design, pass its own serial; the team is not looking for a house around the character.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
