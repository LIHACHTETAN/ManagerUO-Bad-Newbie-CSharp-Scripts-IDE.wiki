# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Parses the entire string as an integer or fraction.

## Exact syntax

```text
val(str:String) -> Any
```

## Parameters

- `str` — Numeric text with optional sign, outer spaces, decimal point, and exponent. Hex 0x is not supported: use ASC(text,fallback) or UO.Hex2Int.

## Returns

Integer, if you managed to disassemble Int32; otherwise Decimal, if it was possible to disassemble double; otherwise Integer 0. Invalid input is indistinguishable by one result from the number 0. Inside Decimal the double is used, not the financial type decimal.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Val

Parses the entire string as an integer or fraction.

Registered forms:
```text
val(str:String) -> Any
```

Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.

Tested fragment C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; function `Val`.

Integer, if you managed to disassemble Int32; otherwise Decimal, if it was possible to disassemble double; otherwise Integer 0. Invalid input is indistinguishable by one result from the number 0. Inside Decimal the double is used, not the financial type decimal.


## Examples

### Whole quantity

```vb
# Whole quantity
#
# Parses the entire string as an integer or fraction.
#
# Integer, if you managed to disassemble Int32; otherwise Decimal, if it was possible to disassemble double; otherwise
# Integer 0. Invalid input is indistinguishable by one result from the number 0. Inside Decimal
# double is used, not the financial type decimal.

SUB Main()
    # The entire line fits into Int32.
    # Expected result: 350 (Integer). result stores the result of the expression; Print only
    # shows it.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The entire line fits into Int32.
- Expected result: 350 (Integer). result stores the result of the expression; Print only shows it.

### Fraction with exponent

```vb
# Fraction with exponent
#
# Parses the entire string as an integer or fraction.
#
# Integer, if you managed to disassemble Int32; otherwise Decimal, if it was possible to disassemble double; otherwise
# Integer 0. Invalid input is indistinguishable by one result from the number 0. Inside Decimal
# double is used, not the financial type decimal.

SUB Main()
    # The exponent is allowed for fractional parsing; dot is used.
    # Expected result: 125 (Decimal). result stores the result of the expression; Print only
    # shows it.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The exponent is allowed for fractional parsing; dot is used.
- Expected result: 125 (Decimal). result stores the result of the expression; Print only shows it.

### Text with an extraneous suffix

```vb
# Text with an extraneous suffix
#
# Parses the entire string as an integer or fraction.
#
# Integer, if you managed to disassemble Int32; otherwise Decimal, if it was possible to disassemble double; otherwise
# Integer 0. Invalid input is indistinguishable by one result from the number 0. Inside Decimal
# double is used, not the financial type decimal.

SUB Main()
    # Unlike some BASIC implementations, the 50 prefix is not separately extracted.
    # Expected result: 0 (Integer). result stores the result of the expression; Print only
    # shows it.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Unlike some BASIC implementations, the 50 prefix is not separately extracted.
- Expected result: 0 (Integer). result stores the result of the expression; Print only shows it.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
