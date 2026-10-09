# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Packages three color components into a compatible whole TColor.

## Exact syntax

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## Parameters

- `red` — Red component 0..255; going out of range is limited.
- `green` — Green component 0..255; going out of range is limited.
- `blue` — Blue component 0..255; going out of range is limited.

## Returns

Integer — red | green<<8 | blue<<16, that is, 0x00BBGGRR. This is not a palette index UO hue; don't pass it instead of hue to commands that are waiting for a palette.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicRgb

Packages three color components into a compatible whole TColor. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicRgb`.

Result of the external command: Integer - red | green<<8 | blue<<16, that is, 0x00BBGGRR. This is not a palette index UO hue; don't pass it instead of hue to commands that are waiting for a palette.


## Examples

### Red card figure

```vb
# Red card figure
#
# Packages three color components into a compatible whole TColor.
#
# Integer — red | green<<8 | blue<<16, that is, 0x00BBGGRR. This is not a palette index UO hue;
# don't pass it instead of hue to commands that are waiting for a palette.

SUB Main()
    # red=255, green=0, blue=0. Red is stored in the low byte.
    # Expected result: 255. result stores the result of the expression; Print only shows it.

    # red=255, green=0, blue=0. Red is stored in the low byte.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- red=255, green=0, blue=0. Red is stored in the low byte.
- Expected result: 255. result stores the result of the expression; Print only shows it.

### Blue in hex

```vb
# Blue in hex
#
# Packages three color components into a compatible whole TColor.
#
# Integer — red | green<<8 | blue<<16, that is, 0x00BBGGRR. This is not a palette index UO hue;
# don't pass it instead of hue to commands that are waiting for a palette.

SUB Main()
    # Blue is in the highest of the three color bytes.
    # Expected result: string FF0000. result stores the result of the expression; Print only shows
    # it.

    # Blue is in the highest of the three color bytes.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Blue is in the highest of the three color bytes.
- Expected result: string FF0000. result stores the result of the expression; Print only shows it.

### Limit invalid components

```vb
# Limit invalid components
#
# Packages three color components into a compatible whole TColor.
#
# Integer — red | green<<8 | blue<<16, that is, 0x00BBGGRR. This is not a palette index UO hue;
# don't pass it instead of hue to commands that are waiting for a palette.

SUB Main()
    # Red is limited to 255, green to 0, blue remains 0.
    # Expected result: 255. result stores the result of the expression; Print only shows it.

    # Red is limited to 255, green to 0, blue remains 0.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Red is limited to 255, green to 0, blue remains 0.
- Expected result: 255. result stores the result of the expression; Print only shows it.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
