# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads an item's graphic or a character's body and returns it in hexadecimal text.

## Exact syntax

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Parameters

- `id` — Serial of a specific object or a resolvable alias, such as "self", "backpack", "lasttarget", or the stored name AddObject. Graphic/type is not transmitted here. The no-argument form uses self.

## Returns

String of the form "0x0EED" - graphical type/body object. This is not a unique ID/serial. For an unknown object, bridge returns graphic 0, which is formatted as "0x0000". The command does not return true/false.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetGraphics

Reads an item's graphic or a character's body and returns it in hexadecimal text. The command reads the client's local data. It does not send target and does not change the object on the server. The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetGraphics`.

#### 2. GetGraphics

The `GetGraphics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetGraphics`.

#### 3. GetGraphics

The `GetGraphics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetGraphics` are called.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetGraphics`.

#### 4. GetGraphics

The `GetGraphics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGraphics`.

Result of the external command: String of the form "0x0EED" - graphical type/body of the object. This is not a unique ID/serial. For an unknown object, bridge returns graphic 0, which is formatted as "0x0000". The command does not return true/false.


## Examples

### Check type of the found item

```vb
# Check type of the found item
#
# Reads an item's graphic or a character's body and returns it in hexadecimal text.
#
# String of the form "0x0EED" - graphical type/body object. This is not a unique ID/serial. For
# an unknown object, bridge returns graphic 0, which is formatted as "0x0000". The command does
# not return true/false.

SUB Main()
    # FindType receives type gold and returns serial.
    # GetGraphic(serial) returns the text "0x0EED"; the variables item and graphic have different
    # meanings.

    # FindType receives type gold and returns serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType receives type gold and returns serial.
- GetGraphic(serial) returns the text "0x0EED"; the variables item and graphic have different meanings.

### Read body your character

```vb
# Read body your character
#
# Reads an item's graphic or a character's body and returns it in hexadecimal text.
#
# String of the form "0x0EED" - graphical type/body object. This is not a unique ID/serial. For
# an unknown object, bridge returns graphic 0, which is formatted as "0x0000". The command does
# not return true/false.

SUB Main()
    # The form without an argument uses self.
    # body is the character's appearance code, not his serial.

    # The form without an argument uses self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Parameter and execution notes:**

- The form without an argument uses self.
- body is the character's appearance code, not his serial.

### Pass read graphic to new search

```vb
# Pass read graphic to new search
#
# Reads an item's graphic or a character's body and returns it in hexadecimal text.
#
# String of the form "0x0EED" - graphical type/body object. This is not a unique ID/serial. For
# an unknown object, bridge returns graphic 0, which is formatted as "0x0000". The command does
# not return true/false.

SUB Main()
    # lastobject - sample; graphic is the string hex, which FindType accepts as type.
    # -1 allows any color, backpack specifies the search area. sameType is again serial.

    # lastobject - sample; graphic is the string hex, which FindType accepts as type.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Parameter and execution notes:**

- lastobject - sample; graphic is the string hex, which FindType accepts as type.
- -1 allows any color, backpack specifies the search area. sameType is again serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
