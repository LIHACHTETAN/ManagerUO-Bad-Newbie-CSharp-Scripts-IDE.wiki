# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Decodes the literal notation EasyUO in radix 26 with A=0.

## Exact syntax

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Parameters

- `EUO` — String/value EasyUO. Letters are converted to uppercase; non-letter characters are skipped.

## Returns

Integer — received 32-bit numeric value; this is not a hex string.

## Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. An empty string and a string without letters gives 0. Doesn't look for any objects in the world.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Decodes the letter notation EasyUO to base 26 with A=0. Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow is wrapped around the 32 bits. An empty string and a string without letters gives 0. Doesn't look for any objects in the world.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

The `DecodeEasyUoId` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `DecodeEasyUoId`.

Result of the external command: Integer - the resulting 32-bit numeric value; this is not a hex string.


## Examples

### Single letter value

```vb
# Single letter value
#
# Decodes the literal notation EasyUO in radix 26 with A=0.
#
# Integer — received 32-bit numeric value; this is not a hex string.

SUB Main()
    # B encodes the number 1.

    # B encodes the number 1.
    VAR value = UO.EUO2ID('B')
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
# Integer — received 32-bit numeric value; this is not a hex string.

SUB Main()
    # Case is not important; The hyphen and exclamation point are skipped.

    # Case is not important; The hyphen and exclamation point are skipped.
    VAR value = UO.EUO2ID('b-!')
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
# Integer — received 32-bit numeric value; this is not a hex string.

SUB Main()
    # A encodes zero; the result does not indicate the object found.

    # A encodes zero; the result does not indicate the object found.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Parameter and execution notes:**

- A encodes zero; the result does not indicate the object found.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
