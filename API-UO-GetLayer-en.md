# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the item's actual equipment layer and converts it to the layer name Basic.

## Exact syntax

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Parameters

- `id` — Serial of a specific object or a resolvable alias, such as "self", "backpack", "lasttarget", or the stored name AddObject. Graphic/type is not transmitted here. The no-argument form uses self.

## Returns

String is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack", or "Mount". The first canonical name for the layer number is returned, so Helmet is output as "Hat" and Backpack is output as "Bpack". Zero layer, unknown item or self gives "Invalid". An unknown non-zero number is formatted as "0xNN". This is not serial, not graphic and not Z height.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetLayer

Reads the item's actual equipment layer and converts it to the layer name Basic. The command reads the client's local data. It does not send target and does not change the object on the server. The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetLayer`.

#### 2. GetLayer

The `GetLayer` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetLayer` are called.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetLayer`.

#### 3. GetLayer

The `GetLayer` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLayer`.

External command summary: String is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack", or "Mount". The first canonical name for the layer number is returned, so Helmet is output as "Hat" and Backpack is output as "Bpack". Zero layer, unknown item or self gives "Invalid". An unknown non-zero number is formatted as "0xNN". This is not serial, not graphic and not Z height.


## Examples

### Determine the layer of the object in the right hand

```vb
# Determine the layer of the object in the right hand
#
# Reads the item's actual equipment layer and converts it to the layer name Basic.
#
# String is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack", or "Mount". The
# first canonical name for the layer number is returned, so Helmet is output as "Hat" and
# Backpack is output as "Bpack". Zero layer, unknown item or self gives "Invalid". An unknown
# non-zero number is formatted as "0xNN". This is not serial, not graphic and not Z height.

SUB Main()
    # ObjAtLayer("Rhand") selects an item on the right hand; 0 means empty slot.
    # GetLayer receives serial of the found item and returns the string "Rhand".

    # ObjAtLayer("Rhand") selects an item on the right hand; 0 means empty slot.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjAtLayer("Rhand") selects an item on the right hand; 0 means empty slot.
- GetLayer receives serial of the found item and returns the string "Rhand".

### Check backpack layer name

```vb
# Check backpack layer name
#
# Reads the item's actual equipment layer and converts it to the layer name Basic.
#
# String is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack", or "Mount". The
# first canonical name for the layer number is returned, so Helmet is output as "Hat" and
# Backpack is output as "Bpack". Zero layer, unknown item or self gives "Invalid". An unknown
# non-zero number is formatted as "0xNN". This is not serial, not graphic and not Z height.

SUB Main()
    # id="backpack" — serial of the current character's backpack.
    # The canonical name Bpack is checked, not the alias Backpack.

    # id="backpack" — serial of the current character's backpack.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Parameter and execution notes:**

- id="backpack" — serial of the current character's backpack.
- The canonical name Bpack is checked, not the alias Backpack.

### Handle lack of equipment

```vb
# Handle lack of equipment
#
# Reads the item's actual equipment layer and converts it to the layer name Basic.
#
# String is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack", or "Mount". The
# first canonical name for the layer number is returned, so Helmet is output as "Hat" and
# Backpack is output as "Bpack". Zero layer, unknown item or self gives "Invalid". An unknown
# non-zero number is formatted as "0xNN". This is not serial, not graphic and not Z height.

SUB Main()
    # lastobject must be a valid item alias.
    # Invalid means zero layer. This in itself does not prove the item is missing: the item in the
    # bag is also not equipped.

    # lastobject must be a valid item alias.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Parameter and execution notes:**

- lastobject must be a valid item alias.
- Invalid means zero layer. This in itself does not prove the item is missing: the item in the bag is also not equipped.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
