# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Formats an integer to hexadecimal text.

## Exact syntax

```text
Hex(value:Integer) -> String
```

## Parameters

- `value` — Signed integer Int32. Negative values ​​are represented by their two's complement 32 bits.

## Returns

String - numbers 0..9/A..F without the 0x prefix and without a fixed minimum width. Hex(0) gives "0", Hex(-1) - "FFFFFFFF". This is text, not graphic and not serial itself.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Formats an integer to hexadecimal text. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: String - numbers 0..9/A..F without the 0x prefix and without a fixed minimum width. Hex(0) gives "0", Hex(-1) - "FFFFFFFF". This is text, not graphic and not serial itself.


## Examples

### Graphic type as hex

```vb
# Graphic type as hex
#
# Formats an integer to hexadecimal text.
#
# String - numbers 0..9/A..F without the 0x prefix and without a fixed minimum width. Hex(0)
# gives "0", Hex(-1) - "FFFFFFFF". This is text, not graphic and not serial itself.

SUB Main()
    # 3821 is the decimal value of 0x0EED.
    # Expected result: string EED. result stores the result of the expression; Print only shows it.

    # 3821 is the decimal value of 0x0EED.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- 3821 is the decimal value of 0x0EED.
- Expected result: string EED. result stores the result of the expression; Print only shows it.

### Add prefix for output serial

```vb
# Add prefix for output serial
#
# Formats an integer to hexadecimal text.
#
# String - numbers 0..9/A..F without the 0x prefix and without a fixed minimum width. Hex(0)
# gives "0", Hex(-1) - "FFFFFFFF". This is text, not graphic and not serial itself.

SUB Main()
    # The prefix is added explicitly; number saves all 32 bits.
    # Expected result: string 0x40001234. result stores the result of the expression; Print only
    # shows it.

    # The prefix is added explicitly; number saves all 32 bits.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The prefix is added explicitly; number saves all 32 bits.
- Expected result: string 0x40001234. result stores the result of the expression; Print only shows it.

### Signed negative value

```vb
# Signed negative value
#
# Formats an integer to hexadecimal text.
#
# String - numbers 0..9/A..F without the 0x prefix and without a fixed minimum width. Hex(0)
# gives "0", Hex(-1) - "FFFFFFFF". This is text, not graphic and not serial itself.

SUB Main()
    # -1 is represented as the eight hex digits of the bicomplementary Int32.
    # Expected result: string FFFFFFFF. result stores the result of the expression; Print only shows
    # it.

    # -1 is represented as the eight hex digits of the bicomplementary Int32.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- -1 is represented as the eight hex digits of the bicomplementary Int32.
- Expected result: string FFFFFFFF. result stores the result of the expression; Print only shows it.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
