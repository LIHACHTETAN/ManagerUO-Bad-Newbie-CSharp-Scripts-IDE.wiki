# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Encodes the 32-bit number serial with the letters A..Z for EasyUO.

## Exact syntax

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## Parameters

- `serialValue` — Number through NumberConversions.ToInt, then unsigned uint, preserving bits. For an alias, first get GetSerial/Hex2Int.

## Returns

String - regular base digits 26 with A=0..Z=25. Zero gives "A". This is not hex or an object name.

## Behavior

- The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.
- EUO2Inj performs the reverse conversion to the hex string. Encoding does not create an object and does not request it from the client.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Inj2EUO

Encodes the 32-bit number serial with the letters A..Z for EasyUO.

The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Inj2EUO`.

#### 2. EUO2Inj

The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.

String - regular base digits 26 with A=0..Z=25. Zero gives "A". This is not hex or an object name.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `EUO2Inj`.

EUO2Inj performs the reverse conversion to the hex string. Encoding does not create an object and does not request it from the client.


## Examples

### Direct call

```vb
# Direct call
#
# Encodes the 32-bit number serial with the letters A..Z for EasyUO.
#
# String - regular base digits 26 with A=0..Z=25. Zero gives "A". This is not hex or an object name.

Sub Main()
    # Encodes the 32-bit number serial with the letters A..Z for EasyUO.

    # Encodes the 32-bit number serial with the letters A..Z for EasyUO.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**Parameter and execution notes:**

- Encodes the 32-bit number serial with the letters A..Z for EasyUO.

### Explicit option

```vb
# Explicit option
#
# Encodes the 32-bit number serial with the letters A..Z for EasyUO.
#
# String - regular base digits 26 with A=0..Z=25. Zero gives "A". This is not hex or an object name.

Sub Main()
    # The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is your own
    # project conversion, not Excel A1 column number.

    # The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**Parameter and execution notes:**

- The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.

### Complete helper function

```vb
# Complete helper function
#
# Encodes the 32-bit number serial with the letters A..Z for EasyUO.
#
# String - regular base digits 26 with A=0..Z=25. Zero gives "A". This is not hex or an object name.

Sub Main()
    # EUO2Inj performs the reverse conversion to the hex string. Coding does not create an object and does not
    # requests it from the client.

    # EUO2Inj performs the reverse conversion to the hex string. Encoding does not create an object and does not request it from the client.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**Parameter and execution notes:**

- EUO2Inj performs the reverse conversion to the hex string. Encoding does not create an object and does not request it from the client.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
