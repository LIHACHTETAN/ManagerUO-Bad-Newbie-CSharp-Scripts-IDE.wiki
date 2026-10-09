# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the hue object and formats it as a hexadecimal string.

## Exact syntax

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Parameters

- `id` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Returns

String of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object, "0x0000" is returned; the same code occurs for an unpainted item. The color is not graphic/type or unique to serial.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetColor

Reads the hue object and formats it as a hexadecimal string. The latest data already known to the client is read; the update request is not sent to the server. An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetColor`.

#### 2. GetColor

The `GetColor` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetColor` are called.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetColor`.

#### 3. GetColor

The `GetColor` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetColor`.

Result of the external command: String of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object, "0x0000" is returned; the same code occurs for an unpainted item. The color is not graphic/type or unique to serial.


## Examples

### Find out the color of the last item

```vb
# Find out the color of the last item
#
# Reads the hue object and formats it as a hexadecimal string.
#
# String of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object,
# "0x0000" is returned; the same code occurs for an unpainted item. The color is not
# graphic/type or unique to serial.

SUB Main()
    # id=lastobject - last used object.
    # The result is already a hex string and does not require Int2Hex.

    # id=lastobject - last used object.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Parameter and execution notes:**

- id=lastobject - last used object.
- The result is already a hex string and does not require Int2Hex.

### Look for an object of the same color

```vb
# Look for an object of the same color
#
# Reads the hue object and formats it as a hexadecimal string.
#
# String of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object,
# "0x0000" is returned; the same code occurs for an unpainted item. The color is not
# graphic/type or unique to serial.

SUB Main()
    # type and hue are different characteristics of the sample; FindType accepts both hex
    # representations.
    # match - found serial or an empty string. Color does not replace type.

    # type and hue are different characteristics of the sample; FindType accepts both hex representations.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Parameter and execution notes:**

- type and hue are different characteristics of the sample; FindType accepts both hex representations.
- match - found serial or an empty string. Color does not replace type.

### Convert hue to an integer for comparison

```vb
# Convert hue to an integer for comparison
#
# Reads the hue object and formats it as a hexadecimal string.
#
# String of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object,
# "0x0000" is returned; the same code occurs for an unpainted item. The color is not
# graphic/type or unique to serial.

SUB Main()
    # GetColor reads self; Hex2Int converts hex text to Integer.
    # The null hue does not by itself indicate whether the character is present in the world.

    # GetColor reads self; Hex2Int converts hex text to Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Parameter and execution notes:**

- GetColor reads self; Hex2Int converts hex text to Integer.
- The null hue does not by itself indicate whether the character is present in the world.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
