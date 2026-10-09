# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Formats Integer as hexadecimal serial string.

## Exact syntax

```text
UO.Int2Hex(value:Any) -> String
```

## Parameters

- `value` — Integer or numeric/hex-text; Decimal is truncated to zero with an overflow check. The object alias cannot be found.

## Returns

String "0xXXXXXXXX": eight hex digits, all 32 bits Integer. A negative value is represented in two's complement.

## Behavior

- NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not a test for the existence of serial.
- To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Int2Hex

Formats Integer as hexadecimal serial string.

NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not a test for the existence of serial.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not a test for the existence of serial.

To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; function `ToInt`.

#### 3. ToHex

To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.

String "0xXXXXXXXX": eight hex digits, all 32 bits Integer. A negative value is represented in two's complement.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; function `ToHex`.

To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.


## Examples

### Direct call

```vb
# Direct call
#
# Formats Integer as hexadecimal serial string.
#
# String "0xXXXXXXXX": eight hex digits, all 32 bits Integer. Negative value represented
# in additional code.

Sub Main()
    # Formats Integer as hexadecimal serial string.

    # Formats Integer as hexadecimal serial string.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Parameter and execution notes:**

- Formats Integer as hexadecimal serial string.

### Explicit option

```vb
# Explicit option
#
# Formats Integer as hexadecimal serial string.
#
# String "0xXXXXXXXX": eight hex digits, all 32 bits Integer. Negative value represented
# in additional code.

Sub Main()
    # NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example
    # -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not an existence check
    # serial.

    # NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not a test for the existence of serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Parameter and execution notes:**

- NumberConversions.ToInt does the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not a test for the existence of serial.

### Complete helper function

```vb
# Complete helper function
#
# Formats Integer as hexadecimal serial string.
#
# String "0xXXXXXXXX": eight hex digits, all 32 bits Integer. Negative value represented
# in additional code.

Sub Main()
    # To represent a number, conversion is sufficient; the presence of the object is checked UO.Exists
    # separately.

    # To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Parameter and execution notes:**

- To represent a number, conversion is sufficient; the presence of the object is checked separately by UO.Exists.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
