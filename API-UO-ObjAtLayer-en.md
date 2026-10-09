# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds an item on the specified layer of your own character's equipment.

## Exact syntax

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Parameters

- `layer` — One required argument: layer number 1..29 or a string name from the list below. The number 0 and the name Invalid give 0. Case and trailing spaces of the name are ignored. An unknown string name causes a script error; the number string "1" does not replace the number 1.
- `LayerType` — One required argument: layer number 1..29 or a string name from the list below. The number 0 and the name Invalid give 0. Case and trailing spaces of the name are ignored. An unknown string name causes a script error; the number string "1" does not replace the number 1.

## Returns

The numeric form returns Integer - serial for the item, or 0 for an empty/invalid layer. The string form returns String of the form "0x40001001" if the item is found, otherwise Integer 0. This is the ID of the item, not the layer number, graphic/type or quantity. The Any string form metadata reflects two possible result types.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- The self equipment data is being checked. The team does not open the bag, put on the item, or send an inspection request.
- Numbers outside 1..29 give 0 without modulo conversion to 256; for example, 257 cannot select the right hand.
- All supported numeric layers and string names:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ObjAtLayer

Finds an item on the specified layer of your own character's equipment.

Registered forms:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 3. GetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The self equipment data is being checked. The team does not open the bag, put on the item, or send an inspection request.

Tested fragment C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 4. GetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Numbers outside 1..29 give 0 without modulo conversion to 256; for example, 257 cannot select the right hand.

Tested fragment C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 5. GetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

All supported numeric layers and string names:

Tested fragment C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 6. GetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Tested fragment C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; function `GetObject`.

#### 7. ObjAtLayer

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Tested fragment C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ObjAtLayer`.

The numeric form returns Integer - serial for the item, or 0 for an empty/invalid layer. The string form returns String of the form "0x40001001" if the item is found, otherwise Integer 0. This is the ID of the item, not the layer number, graphic/type or quantity. The Any string form metadata reflects two possible result types.


## Examples

### Item in right hand by layer name

```vb
# Item in right hand by layer name
#
# Finds an item on the specified layer of your own character's equipment.
#
# The numeric form returns Integer - serial for the item, or 0 for an empty/invalid layer.
# The string form returns String of the form "0x40001001" if the item is found, otherwise Integer 0. This
# ID of the item, not the layer number, graphic/type or quantity. Metadata Any string form
# reflect two possible types of results.

SUB Main()
    # Rhand selects layer 1. If successful, hand — hex-string; if absent, the number 0.
    # STR allows you to display both possible types. The result cannot be mistaken for graphic weapons.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- Rhand selects layer 1. If successful, hand — hex-string; if absent, the number 0.
- STR allows you to display both possible types. The result cannot be mistaken for graphic weapons.

### Number layer and item properties

```vb
# Number layer and item properties
#
# Finds an item on the specified layer of your own character's equipment.
#
# The numeric form returns Integer - serial for the item, or 0 for an empty/invalid layer.
# The string form returns String of the form "0x40001001" if the item is found, otherwise Integer 0. This
# ID of the item, not the layer number, graphic/type or quantity. Metadata Any string form
# reflect two possible types of results.

SUB Main()
    # The number 2 selects TwoHanded. This form always returns Integer.
    # Exists checks that the item's properties can be read. GetGraphic returns a separate
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Parameter and execution notes:**

- The number 2 selects TwoHanded. This form always returns Integer.
- Exists checks that the item's properties can be read. GetGraphic returns a separate type.

### Get backpack and check for invalid layer

```vb
# Get backpack and check for invalid layer
#
# Finds an item on the specified layer of your own character's equipment.
#
# The numeric form returns Integer - serial for the item, or 0 for an empty/invalid layer.
# The string form returns String of the form "0x40001001" if the item is found, otherwise Integer 0. This
# ID of the item, not the layer number, graphic/type or quantity. Metadata Any string form
# reflect two possible types of results.

SUB Main()
    # 21 - layer Backpack; result 0 is possible before loading equipment.
    # 257 is outside the list and always gives 0. This is not an alternative designation for the 1 layer.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Parameter and execution notes:**

- 21 - layer Backpack; result 0 is possible before loading equipment.
- 257 is outside the list and always gives 0. This is not an alternative designation for the 1 layer.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
