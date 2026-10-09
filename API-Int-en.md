# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Int(value) rounds a Basic number down toward negative infinity.

## Exact syntax

```text
Int(value:Any) -> Integer
```

## Parameters

- `value` — One required Integer/Decimal number or numeric string. Numeric text uses a dot independently of UI language. Unrecognized text, Array, Object and Unit are converted to 0; validate input with IsNumeric first.

## Returns

Integer: floor(value), e.g. 2.9 -> 2 and -2.9 -> -3. Keep the rounded value within signed Int32 limits; do not use non-finite or out-of-range inputs. After rounding, the result must be finite and within -2147483648..2147483647. NaN, infinity and an out-of-range result raise a runtime error catchable by TRY/CATCH; FINALLY still runs. A failed assignment leaves the variable’s previous value unchanged. The number is neither clamped nor replaced with the minimum Integer. This applies to CInt, CLng, Int and Fix; invalid text still converts to 0 under the existing rule.

## Behavior

- Both functions run locally without game queries. A missing argument is an error. Int() and Str() are not character getters: use UO.Int() and UO.Str() for those attributes. Int dispatches through BasicDouble and Math.Floor; Str dispatches to the matching InternalSubrutines.Str overload with invariant formatting.
- After rounding, the result must be finite and within -2147483648..2147483647. NaN, infinity and an out-of-range result raise a runtime error catchable by TRY/CATCH; FINALLY still runs. A failed assignment leaves the variable’s previous value unchanged. The number is neither clamped nor replaced with the minimum Integer. This applies to CInt, CLng, Int and Fix; invalid text still converts to 0 under the existing rule.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Int(value) rounds the number Basic down to minus infinity. Both functions are evaluated locally without reference to the game. The absence of an argument is an error. Int() and Str() do not read characteristics: UO.Int() and UO.Str() are used for this. Int passes through BasicDouble and Math.Floor; Str selects the corresponding InternalSubrutines.Str with language-independent formatting. After rounding, the result should be final and located in -2147483648..2147483647. NaN, infinity and exceeding this range cause a runtime error available in TRY/CATCH; FINALLY is running. If an error occurs, the assignment does not change the previous value of the variable. The number is not cut off or replaced with the minimum Integer. This rule is common for CInt, CLng, Int and Fix; incorrect text is converted to 0 according to the same rule.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: Integer: floor(value), for example 2.9 -> 2, -2.9 -> -3. The rounded number must fit into the signed Int32; do not use infinity, NaN and overrange. After rounding, the result should be final and located in -2147483648..2147483647. NaN, infinity and exceeding this range cause a runtime error available in TRY/CATCH; FINALLY is running. If an error occurs, the assignment does not change the previous value of the variable. The number is not cut off or replaced with the minimum Integer. This rule is common for CInt, CLng, Int and Fix; incorrect text is converted to 0 according to the same rule.


## Examples

### Int — 1

```vb
# Int — 1
#
# Int(value) rounds a Basic number down toward negative infinity.
#
# Integer: floor(value), e.g. 2.9 -> 2 and -2.9 -> -3. Keep the rounded value within signed
# Int32 limits; do not use non-finite or out-of-range inputs. After rounding, the result must be
# finite and within -2147483648..2147483647. NaN, infinity and an out-of-range result raise a
# runtime error catchable by TRY/CATCH; FINALLY still runs. A failed assignment leaves the
# variable’s previous value unchanged. The number is neither clamped nor replaced with the
# minimum Integer. This applies to CInt, CLng, Int and Fix; invalid text still converts to 0
# under the existing rule.

SUB Main()
    # value=2.9. Int discards the positive fractional part by rounding down; Main returns Integer 2.

    RETURN Int(2.9)
END SUB
```

**Parameter and execution notes:**

- value=2.9. Int discards the positive fractional part by rounding down; Main returns Integer 2.

### Int — 2

```vb
# Int — 2
#
# Int(value) rounds a Basic number down toward negative infinity.
#
# Integer: floor(value), e.g. 2.9 -> 2 and -2.9 -> -3. Keep the rounded value within signed
# Int32 limits; do not use non-finite or out-of-range inputs. After rounding, the result must be
# finite and within -2147483648..2147483647. NaN, infinity and an out-of-range result raise a
# runtime error catchable by TRY/CATCH; FINALLY still runs. A failed assignment leaves the
# variable’s previous value unchanged. The number is neither clamped nor replaced with the
# minimum Integer. This applies to CInt, CLng, Int and Fix; invalid text still converts to 0
# under the existing rule.

SUB Main()
    # value=-2.9. Rounding down moves to -3, whereas truncation toward zero would give -2. Main
    # returns Integer -3.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**Parameter and execution notes:**

- value=-2.9. Rounding down moves to -3, whereas truncation toward zero would give -2. Main returns Integer -3.

### Int — 3

```vb
# Int — 3
#
# Int(value) rounds a Basic number down toward negative infinity.
#
# Integer: floor(value), e.g. 2.9 -> 2 and -2.9 -> -3. Keep the rounded value within signed
# Int32 limits; do not use non-finite or out-of-range inputs. After rounding, the result must be
# finite and within -2147483648..2147483647. NaN, infinity and an out-of-range result raise a
# runtime error catchable by TRY/CATCH; FINALLY still runs. A failed assignment leaves the
# variable’s previous value unchanged. The number is neither clamped nor replaced with the
# minimum Integer. This applies to CInt, CLng, Int and Fix; invalid text still converts to 0
# under the existing rule.

SUB Main()
    # WholeUnits receives total=27 and size=5. Nonpositive size returns 0; otherwise Int(total/size)
    # rounds 5.4 down. Main returns 5 complete units. The helper and its two parameters are defined
    # in full.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**Parameter and execution notes:**

- WholeUnits receives total=27 and size=5. Nonpositive size returns 0; otherwise Int(total/size) rounds 5.4 down. Main returns 5 complete units. The helper and its two parameters are defined in full.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
