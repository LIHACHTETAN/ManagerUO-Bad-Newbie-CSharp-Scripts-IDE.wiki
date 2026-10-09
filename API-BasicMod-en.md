# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Calculates the remainder of an integer division. BASIC also uses the Mod operator.

## Exact syntax

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Parameters

- `numerator` — The signed integer int32 is the dividend.
- `denominator` — Signed integer int32 is a divisor. Zero causes error BASIC Mod cannot divide by zero.

## Returns

Integer - remainder. The sign of the non-zero remainder coincides with the sign of the dividend. The divisor -1 gives 0, including the minimum int32.

## Behavior

- It is calculated locally, without waiting for a server response.
- Decimal is stored as double in this language: there may be a binary arithmetic error. This is not a decimal financial type .NET decimal.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicMod

Calculates the remainder of an integer division. BASIC also uses the Mod operator. The error branches throw NativeSubrutineException: the conditions are given in the code. It is calculated locally, without waiting for a server response. Decimal is stored as double in this language: there may be a binary arithmetic error. This is not a decimal financial type .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicMod`.

Result of the external command: Integer - remainder. The sign of the non-zero remainder coincides with the sign of the dividend. The divisor -1 gives 0, including the minimum int32.


## Examples

### Remainder of division

```vb
# Remainder of division
#
# Calculates the remainder of an integer division. BASIC also uses the Mod operator.
#
# Integer - remainder. The sign of the non-zero remainder coincides with the sign of the
# dividend. The divisor -1 gives 0, including the minimum int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Expected result: 2. value stores the returned value; Print only outputs it.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- numerator=17, denominator=5: 17=3*5+2.
- Expected result: 2. value stores the returned value; Print only outputs it.

### Negative dividend

```vb
# Negative dividend
#
# Calculates the remainder of an integer division. BASIC also uses the Mod operator.
#
# Integer - remainder. The sign of the non-zero remainder coincides with the sign of the
# dividend. The divisor -1 gives 0, including the minimum int32.

SUB Main()
    # numerator=-17, denominator=5. This is a remainder, and not always positive modulo.
    # Expected result: -2. value stores the returned value; Print only outputs it.

    # numerator=-17, denominator=5. This is a remainder, and not always positive modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- numerator=-17, denominator=5. This is a remainder, and not always positive modulo.
- Expected result: -2. value stores the returned value; Print only outputs it.

### Perform the action once every five cycles

```vb
# Perform the action once every five cycles
#
# Calculates the remainder of an integer division. BASIC also uses the Mod operator.
#
# Integer - remainder. The sign of the non-zero remainder coincides with the sign of the
# dividend. The divisor -1 gives 0, including the minimum int32.

SUB Main()
    # numerator=i - iteration number, denominator=5 - period.
    # Messages appear when i=5 and i=10. The loop is finite and does not move anything in the game.

    # numerator=i - iteration number, denominator=5 - period.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Parameter and execution notes:**

- numerator=i - iteration number, denominator=5 - period.
- Messages appear when i=5 and i=10. The loop is finite and does not move anything in the game.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
