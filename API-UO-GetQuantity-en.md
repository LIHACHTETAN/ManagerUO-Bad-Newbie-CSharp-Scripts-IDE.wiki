# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the number of units in one item stack.

## Exact syntax

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Parameters

- `id` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self. For this command id is required.
- `ObjID` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self. For this command id is required.

## Returns

Integer — field Amount of a specific item. A stack of 1000 units typically returns 1000; single item - 1. For the unknown serial and for the character, 0 returns. This is not the number of child items in the chest, nor is it the MassMove command's items limit.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetQuantity

Reads the number of units in one item stack. The latest data already known to the client is read; the update request is not sent to the server. An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetQuantity`.

#### 2. GetQuantity

The `GetQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetQuantity` are called.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

The `ExecuteClientApiCompatibility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetQuantity` are called.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

The `GetQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetQuantity`.

Result of the external command: Integer - field Amount of a specific item. A stack of 1000 units typically returns 1000; single item - 1. For the unknown serial and for the character, 0 is returned. This is not the number of child items of the chest and not the items limit of the MassMove team.


## Examples

### View the size of the found stack

```vb
# View the size of the found stack
#
# Reads the number of units in one item stack.
#
# Integer — field Amount of a specific item. A stack of 1000 units typically returns 1000;
# single item - 1. For the unknown serial and for the character, 0 returns. This is not the
# number of child items in the chest, nor is it the MassMove command's items limit.

SUB Main()
    # FindType is looking for type gold of any color in the backpack.
    # gold contains one serial, so amount only applies to one stack found.

    # FindType is looking for type gold of any color in the backpack.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType is looking for type gold of any color in the backpack.
- gold contains one serial, so amount only applies to one stack found.

### Check minimum quantity

```vb
# Check minimum quantity
#
# Reads the number of units in one item stack.
#
# Integer — field Amount of a specific item. A stack of 1000 units typically returns 1000;
# single item - 1. For the unknown serial and for the character, 0 returns. This is not the
# number of child items in the chest, nor is it the MassMove command's items limit.

SUB Main()
    # id=sample - last used item.
    # 50 means the ones in this stack. The 50 of individual items is not counted here.

    # id=sample - last used item.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- id=sample - last used item.
- 50 means the ones in this stack. The 50 of individual items is not counted here.

### Distinguish number of stacks from units

```vb
# Distinguish number of stacks from units
#
# Reads the number of units in one item stack.
#
# Integer — field Amount of a specific item. A stack of 1000 units typically returns 1000;
# single item - 1. For the unknown serial and for the character, 0 returns. This is not the
# number of child items in the chest, nor is it the MassMove command's items limit.

SUB Main()
    # FindCount refers to the last search results; GetQuantity - to one serial.
    # Numbers can vary greatly. MassMove quantity limits entire items, including stacks.

    # FindCount refers to the last search results; GetQuantity - to one serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Parameter and execution notes:**

- FindCount refers to the last search results; GetQuantity - to one serial.
- Numbers can vary greatly. MassMove quantity limits entire items, including stacks.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
