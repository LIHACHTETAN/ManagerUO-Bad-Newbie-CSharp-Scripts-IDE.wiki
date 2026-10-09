# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Logical exclusive OR of two numeric conditions. This is not a bitwise XOR mask.

## Exact syntax

```text
BasicXor(left:Any, right:Any) -> Integer
```

## Parameters

- `left` — The number Integer/Decimal or a number string with a dot and an optional exponent, such as "-1.25e2". The conversion is independent of the interface language. The unrecognized string, Unit, Array and Object are converted to 0. For user input, check IsNumeric first.
- `right` — The number Integer/Decimal or a number string with a dot and an optional exponent, such as "-1.25e2". The conversion is independent of the interface language. The unrecognized string, Unit, Array and Object are converted to 0. For user input, check IsNumeric first.

## Returns

Integer 1 when exactly one of the two converted arguments is nonzero. In other cases 0. BasicXor(2,4)=0: both arguments are true, the bitwise result 6 is not here.

## Behavior

- It is calculated locally, without waiting for a server response.
- Decimal is stored as double in this language: there may be a binary arithmetic error. This is not a decimal financial type .NET decimal.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicXor

Logical exclusive OR of two numeric conditions. This is not a bitwise XOR mask. It is calculated locally, without waiting for a server response. Decimal is stored as double in this language: there may be a binary arithmetic error. This is not a decimal financial type .NET decimal.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicXor`.

The result of the external command is: Integer 1 when exactly one of the two converted arguments is non-zero. In other cases 0. BasicXor(2,4)=0: both arguments are true, the bitwise result 6 is not here.


## Examples

### One true condition

```vb
# One true condition
#
# Logical exclusive OR of two numeric conditions. This is not a bitwise XOR mask.
#
# Integer 1 when exactly one of the two converted arguments is nonzero. In other cases 0.
# BasicXor(2,4)=0: both arguments are true, the bitwise result 6 is not here.

SUB Main()
    # left=1 is true, right=0 is false.
    # Expected result: 1. value stores the returned value; Print only outputs it.

    # left=1 is true, right=0 is false.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- left=1 is true, right=0 is false.
- Expected result: 1. value stores the returned value; Print only outputs it.

### Two non-zero numbers

```vb
# Two non-zero numbers
#
# Logical exclusive OR of two numeric conditions. This is not a bitwise XOR mask.
#
# Integer 1 when exactly one of the two converted arguments is nonzero. In other cases 0.
# BasicXor(2,4)=0: both arguments are true, the bitwise result 6 is not here.

SUB Main()
    # Both values are considered true.
    # Expected result: 0. value stores the returned value; Print only outputs it.

    # Both values are considered true.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- Both values are considered true.
- Expected result: 0. value stores the returned value; Print only outputs it.

### Allow exactly one mode

```vb
# Allow exactly one mode
#
# Logical exclusive OR of two numeric conditions. This is not a bitwise XOR mask.
#
# Integer 1 when exactly one of the two converted arguments is nonzero. In other cases 0.
# BasicXor(2,4)=0: both arguments are true, the bitwise result 6 is not here.

SUB Main()
    # left=buyMode and right=sellMode are script flags.
    # Both 0 or both non-zero fall into ELSE; the function does not trigger a buy or sell.

    # left=buyMode and right=sellMode are script flags.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**Parameter and execution notes:**

- left=buyMode and right=sellMode are script flags.
- Both 0 or both non-zero fall into ELSE; the function does not trigger a buy or sell.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
