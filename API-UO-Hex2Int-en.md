# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Converts a numeric value or numeric text to Integer.

## Exact syntax

```text
UO.Hex2Int(value:Any) -> Integer
```

## Parameters

- `value` — Integer, Decimal, decimal-text or hex-text with 0x. Spaces around the edges and the sign are allowed. Alias ​​strings "self"/"lasttarget" are not allowed here.

## Returns

Integer with 32 bits; hex 0xFFFFFFFF gives -1. Decimal is truncated to zero with a range check. Array and Unit in NumberConversions.ToInt give 0.

## Behavior

- Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type - InvalidCastException; overflow Decimal - conversion error.
- Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Hex2Int

Converts a numeric value or numeric text to Integer.

Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type - InvalidCastException; overflow Decimal - conversion error.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Hex2Int`.

#### 2. ToInt

Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type - InvalidCastException; overflow Decimal - conversion error.

Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; function `ToInt`.

#### 3. TryStr2Int

Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.

Integer with 32 bits; hex 0xFFFFFFFF gives -1. Decimal is truncated to zero with a range check. Array and Unit in NumberConversions.ToInt give 0.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; function `TryStr2Int`.

Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.


## Examples

### Direct call

```vb
# Direct call
#
# Converts a numeric value or numeric text to Integer.
#
# Integer with 32 bits; hex 0xFFFFFFFF gives -1. Decimal is truncated to zero with a range check.
# Array and Unit in NumberConversions.ToInt give 0.

Sub Main()
    # Converts a numeric value or numeric text to Integer.

    # Converts a numeric value or numeric text to Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Parameter and execution notes:**

- Converts a numeric value or numeric text to Integer.

### Explicit option

```vb
# Explicit option
#
# Converts a numeric value or numeric text to Integer.
#
# Integer with 32 bits; hex 0xFFFFFFFF gives -1. Decimal is truncated to zero with a range check.
# Array and Unit in NumberConversions.ToInt give 0.

Sub Main()
    # Despite the name, decimal text is accepted. The incorrect text gives FormatException,
    # unsupported type - InvalidCastException; overflow Decimal - conversion error.

    # Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type - InvalidCastException; overflow Decimal - conversion error.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Parameter and execution notes:**

- Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type - InvalidCastException; overflow Decimal - conversion error.

### Complete helper function

```vb
# Complete helper function
#
# Converts a numeric value or numeric text to Integer.
#
# Integer with 32 bits; hex 0xFFFFFFFF gives -1. Decimal is truncated to zero with a range check.
# Array and Unit in NumberConversions.ToInt give 0.

Sub Main()
    # Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.

    # Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Parameter and execution notes:**

- Reverse formatting - UO.Int2Hex. A transformation does not prove the existence of an object.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
