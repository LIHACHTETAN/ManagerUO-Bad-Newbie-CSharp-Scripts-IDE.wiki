# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the numeric graphic of an item or body of a character.

## Exact syntax

```text
UO.GetType(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Mandatory serial/ID game object or string alias "self", "backpack", "lasttarget" or name AddObject. This is not graphic/type or a name like Basic. To read yourself, explicitly pass "self"; There is no form without arguments.

## Returns

Integer - graphic/type of an item or body of a character, for example 0x0EED (3821) for gold. The value 0 is returned if the object is not found. GetType does not return serial or the text "0x…"; the string form is given by GetGraphic.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the numeric graphic of an item or body of a character.

Registered forms:
```text
UO.GetType(ObjID:Any) -> Any
```

The command reads the client's local data. It does not send target and does not change the object on the server.

Tested fragment C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

Tested fragment C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGraphics`.

Integer - graphic/type of an item or body of a character, for example 0x0EED (3821) for gold. The value 0 is returned if the object is not found. GetType does not return serial or the text "0x…"; the string form is given by GetGraphic.


## Examples

### Compare numeric type with a constant

```vb
# Compare numeric type with a constant
#
# Reads the numeric graphic of an item or body of a character.
#
# Integer - graphic/type of an item or body of a character, for example 0x0EED (3821) for gold.
# The value 0 is returned if the object is not found. GetType does not return serial or the text "0x…";
# the string form is given by GetGraphic.

SUB Main()
    # ObjID="lastobject" - alias of a specific object.
    # 0x0EED is the number of graphic; comparison does not look for an object with such serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID="lastobject" - alias of a specific object.
- 0x0EED is the number of graphic; comparison does not look for an object with such serial.

### Get type your own backpack

```vb
# Get type your own backpack
#
# Reads the numeric graphic of an item or body of a character.
#
# Integer - graphic/type of an item or body of a character, for example 0x0EED (3821) for gold.
# The value 0 is returned if the object is not found. GetType does not return serial or the text "0x…";
# the string form is given by GetGraphic.

SUB Main()
    # ObjID="backpack" - current backpack.
    # CStr formats the returned number for output.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Parameter and execution notes:**

- ObjID="backpack" - current backpack.
- CStr formats the returned number for output.

### Check object existence before reading type

```vb
# Check object existence before reading type
#
# Reads the numeric graphic of an item or body of a character.
#
# Integer - graphic/type of an item or body of a character, for example 0x0EED (3821) for gold.
# The value 0 is returned if the object is not found. GetType does not return serial or the text "0x…";
# the string form is given by GetGraphic.

SUB Main()
    # The empty string FindType is checked before Exists.
    # Exists returns boolean 1/0; GetType returns the number graphic.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- The empty string FindType is checked before Exists.
- Exists returns boolean 1/0; GetType returns the number graphic.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
