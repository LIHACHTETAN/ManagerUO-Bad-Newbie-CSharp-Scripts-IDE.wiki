# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Converts the script value to text.

## Exact syntax

```text
CStr(value:Any) -> String
```

## Parameters

- `value` — Any value of BASIC: number, String, Array, Object or Unit.

## Returns

String: numbers are formatted regardless of the language Windows, with a dot at fractions; the line is saved. Array connects the text of elements with the symbol |, Object gives the name of the object type, Unit gives the text <unit>. This is an output representation, not a reversible serialization of arrays.

## Behavior

- Number formatting is localization independent. For an explicit hex without a prefix, use Hex.
- Separator | inside array elements is not escaped. To store structured data, use explicit fields rather than parsing CStr(Array).
- A circular array (directly or indirectly containing itself) and nesting of more than 256 levels causes a script error. The same nested array with two independent elements is acceptable.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Converts the script value to text. Number formatting is localization independent. For an explicit hex without a prefix, use Hex. Separator | inside array elements is not escaped. To store structured data, use explicit fields rather than parsing CStr(Array). A circular array (directly or indirectly containing itself) and nesting of more than 256 levels causes a script error. The same nested array with two independent elements is acceptable.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: String: numbers are formatted regardless of the language Windows, with a dot at the fractions; the line is saved. Array connects the text of elements with the symbol |, Object gives the name of the object type, Unit gives the text <unit>. This is an output representation, not a reversible serialization of arrays.


## Examples

### Fractional number in any interface language

```vb
# Fractional number in any interface language
#
# Converts the script value to text.
#
# String: numbers are formatted regardless of the language Windows, with a dot at fractions; the
# line is saved. Array connects the text of elements with the symbol |, Object gives the name of
# the object type, Unit gives the text <unit>. This is an output representation, not a
# reversible serialization of arrays.

SUB Main()
    # value - Decimal. The decimal separator is always a dot.
    # Expected result: string -1.25. result stores the result of the expression; Print only shows
    # it.

    # value - Decimal. The decimal separator is always a dot.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- value - Decimal. The decimal separator is always a dot.
- Expected result: string -1.25. result stores the result of the expression; Print only shows it.

### Compose a message with a number

```vb
# Compose a message with a number
#
# Converts the script value to text.
#
# String: numbers are formatted regardless of the language Windows, with a dot at fractions; the
# line is saved. Array connects the text of elements with the symbol |, Object gives the name of
# the object type, Unit gives the text <unit>. This is an output representation, not a
# reversible serialization of arrays.

SUB Main()
    # CStr converts Integer to connect to the signature.
    # Expected result: string Amount: 50. result stores the result of the expression; Print only
    # shows it.

    # CStr converts Integer to connect to the signature.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- CStr converts Integer to connect to the signature.
- Expected result: string Amount: 50. result stores the result of the expression; Print only shows it.

### Save the string without parsing it again

```vb
# Save the string without parsing it again
#
# Converts the script value to text.
#
# String: numbers are formatted regardless of the language Windows, with a dot at fractions; the
# line is saved. Array connects the text of elements with the symbol |, Object gives the name of
# the object type, Unit gives the text <unit>. This is an output representation, not a
# reversible serialization of arrays.

SUB Main()
    # The input is already String: hex is not converted to decimal.
    # Expected result: string 0x0EED. result stores the result of the expression; Print only shows
    # it.

    # The input is already String: hex is not converted to decimal.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The input is already String: hex is not converted to decimal.
- Expected result: string 0x0EED. result stores the result of the expression; Print only shows it.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
