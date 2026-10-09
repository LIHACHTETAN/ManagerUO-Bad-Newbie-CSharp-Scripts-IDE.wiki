# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Decodes the literal notation EasyUO in radix 26 with A=0.

## Exact syntax

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Parameters

- `easyValue` — String/value EasyUO. Letters are converted to uppercase; non-letter characters are skipped.

## Returns

String — hex-string Injection of the resulting serial.

## Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. An empty string and a string without letters gives 0. Doesn't look for any objects in the world.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. EUO2Inj

Decodes the letter notation EasyUO to base 26 with A=0. Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow is wrapped around the 32 bits. An empty string and a string without letters gives 0. Doesn't look for any objects in the world.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `EUO2Inj`.

Result of the external command: String - hex-string Injection of the received serial.


## Examples

### Single letter value

```vb
# Single letter value
#
# Decodes the literal notation EasyUO in radix 26 with A=0.
#
# String — hex-string Injection of the resulting serial.

SUB Main()
    # B encodes the number 1.

    # B encodes the number 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Parameter and execution notes:**

- B encodes the number 1.

### Non-letter characters

```vb
# Non-letter characters
#
# Decodes the literal notation EasyUO in radix 26 with A=0.
#
# String — hex-string Injection of the resulting serial.

SUB Main()
    # Case is not important; The hyphen and exclamation point are skipped.

    # Case is not important; The hyphen and exclamation point are skipped.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Parameter and execution notes:**

- Case is not important; The hyphen and exclamation point are skipped.

### Null entry

```vb
# Null entry
#
# Decodes the literal notation EasyUO in radix 26 with A=0.
#
# String — hex-string Injection of the resulting serial.

SUB Main()
    # A encodes zero; the result does not indicate the object found.

    # A encodes zero; the result does not indicate the object found.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Parameter and execution notes:**

- A encodes zero; the result does not indicate the object found.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
