# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds the first signed decimal/hex number in the string, starting at position.

## Exact syntax

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## Parameters

- `textValue` — Text via ToString. Searches for the first match of the regular expression [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — Integer, zero position UTF-16. Limited to 0..text.Length; not an index from 1.

## Returns

Integer is the first recognized 32-bit number. There is no match or the number does not fit - 0; a true zero also gives 0.

## Behavior

- Regex.Match applies to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.
- A negative start becomes 0, start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ScanInt

Finds the first signed decimal/hex number in the string, starting at position.

Regex.Match applies to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ScanInt`.

#### 2. TryStr2Int

Regex.Match applies to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.

Integer is the first recognized 32-bit number. There is no match or the number does not fit - 0; a true zero also gives 0.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; function `TryStr2Int`.

A negative start becomes 0, start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.


## Examples

### Direct call

```vb
# Direct call
#
# Finds the first signed decimal/hex number in the string, starting at position.
#
# Integer is the first recognized 32-bit number. There is no match or the number does not fit - 0;
# a true zero also gives 0.

Sub Main()
    # Finds the first signed decimal/hex number in the string, starting at position.

    # Finds the first signed decimal/hex number in the string, starting at position.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**Parameter and execution notes:**

- Finds the first signed decimal/hex number in the string, starting at position.

### Explicit option

```vb
# Explicit option
#
# Finds the first signed decimal/hex number in the string, starting at position.
#
# Integer is the first recognized 32-bit number. There is no match or the number does not fit - 0;
# a true zero also gives 0.

Sub Main()
    # Regex.Match applies to Substring(start). If the first match fails to convert
    # TryStr2Int, the following numbers are not searched. The fractional part, such as .5, is not included in the numeric token.

    # Regex.Match applies to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**Parameter and execution notes:**

- Regex.Match applies to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.

### Complete helper function

```vb
# Complete helper function
#
# Finds the first signed decimal/hex number in the string, starting at position.
#
# Integer is the first recognized 32-bit number. There is no match or the number does not fit - 0;
# a true zero also gives 0.

Sub Main()
    # A negative start becomes 0, start beyond the end of the line becomes text.Length and the result is 0. Original
    # the line doesn't change.

    # A negative start becomes 0, start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**Parameter and execution notes:**

- A negative start becomes 0, start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
