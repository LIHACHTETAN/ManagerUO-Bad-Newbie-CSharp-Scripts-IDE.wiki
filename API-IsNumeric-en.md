# IsNumeric

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether an input is numeric before interpreting it as a quantity, interval or limit.

## Exact syntax

```text
IsNumeric(value:Any) -> Integer
```

## Parameters

- `value` — One required value of any runtime kind. Integer/Decimal always pass. String uses invariant floating-point syntax, with sign, dot, surrounding whitespace and exponent. Commas, hexadecimal text, empty text, Array, Object and Unit do not pass.

## Returns

Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range check.

## Behavior

- One required value of any runtime kind. Integer/Decimal always pass. String uses invariant floating-point syntax, with sign, dot, surrounding whitespace and exponent. Commas, hexadecimal text, empty text, Array, Object and Unit do not pass.
- Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range check.

### Internal functions: from call to result

Checks whether an input is numeric before interpreting it as a quantity, interval or limit.

#### 1. BasicIsNumeric

One required value of any runtime kind. Integer/Decimal always pass. String uses invariant floating-point syntax, with sign, dot, surrounding whitespace and exponent. Commas, hexadecimal text, empty text, Array, Object and Unit do not pass.

Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range check.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicIsNumeric`.




## Examples

### IsNumeric — 1

```vb
# IsNumeric — 1
#
# Checks whether an input is numeric before interpreting it as a quantity, interval or limit.
#
# Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF
# result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing
# exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range
# check.

SUB Main()
    # The signed scientific notation " -1.5e2 " is numeric and returns 1. This does not say that a
    # negative quantity is allowed for a game action.

    RETURN IsNumeric(" -1.5e2 ")
END SUB
```

**Parameter and execution notes:**

- The signed scientific notation " -1.5e2 " is numeric and returns 1. This does not say that a negative quantity is allowed for a game action.

### IsNumeric — 2

```vb
# IsNumeric — 2
#
# Checks whether an input is numeric before interpreting it as a quantity, interval or limit.
#
# Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF
# result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing
# exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range
# check.

SUB Main()
    # The text "0x0EED" returns 0. An item graphic written as hexadecimal text must be handled by an
    # appropriate ID/type conversion, not this floating-point validator.

    RETURN IsNumeric("0x0EED")
END SUB
```

**Parameter and execution notes:**

- The text "0x0EED" returns 0. An item graphic written as hexadecimal text must be handled by an appropriate ID/type conversion, not this floating-point validator.

### IsNumeric — 3

```vb
# IsNumeric — 3
#
# Checks whether an input is numeric before interpreting it as a quantity, interval or limit.
#
# Integer 1 (True) when the value is numeric or parsable numeric text; otherwise 0 (False). IF
# result, result = True and result = 1 are equivalent checks. NaN, Infinity and overflowing
# exponent text may pass: this is a spelling/type check, not a finite-number or gameplay-range
# check.

SUB Main()
    # ReadQuantity receives text="25", maximum=100. It accepts only a finite whole number in
    # 1..maximum and returns Integer 25. Empty text, NaN, fractional values and values above the
    # maximum return -1 before any item operation.

    RETURN ReadQuantity("25",100)
END SUB

SUB ReadQuantity(text,maximum)
    IF NOT IsNumeric(text) THEN
        RETURN -1
    END IF
    IF NOT IsNumeric(maximum) THEN
        RETURN -1
    END IF
    VAR limit = CDbl(maximum)
    IF CStr(limit) = "NaN" OR limit < 1 OR limit > 2147483647 THEN
        RETURN -1
    END IF
    VAR quantity = CDbl(text)
    IF CStr(quantity) = "NaN" OR quantity < 1 OR quantity > limit THEN
        RETURN -1
    END IF
    IF quantity <> Fix(quantity) THEN
        RETURN -1
    END IF
    RETURN CInt(quantity)
END SUB
```

**Parameter and execution notes:**

- ReadQuantity receives text="25", maximum=100. It accepts only a finite whole number in 1..maximum and returns Integer 25. Empty text, NaN, fractional values and values above the maximum return -1 before any item operation.

[Русский](API-IsNumeric) · [English](API-IsNumeric-en) · [Українська](API-IsNumeric-uk) · [Français](API-IsNumeric-fr) · [Deutsch](API-IsNumeric-de) · [Italiano](API-IsNumeric-it) · [Español](API-IsNumeric-es) · [繁體中文](API-IsNumeric-zh-tw) · [日本語](API-IsNumeric-ja) · [한국어](API-IsNumeric-ko)
