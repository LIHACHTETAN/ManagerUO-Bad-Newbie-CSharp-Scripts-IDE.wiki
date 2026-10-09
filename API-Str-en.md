# str

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Str(value) formats a Basic scalar as text.

## Exact syntax

```text
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
```

## Parameters

- `value` — One required Integer, Decimal or String. The overload is selected from the actual value kind. Array, Object and Unit have no matching Str overload.

## Returns

String: invariant numeric text, or the original String unchanged. Positive numbers get no leading space. No rounding-precision argument is available.

## Behavior

- Both functions run locally without game queries. A missing argument is an error. Int() and Str() are not character getters: use UO.Int() and UO.Str() for those attributes. Int dispatches through BasicDouble and Math.Floor; Str dispatches to the matching InternalSubrutines.Str overload with invariant formatting.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Str

Str(value) converts the scalar value Basic to text. Both functions are evaluated locally without reference to the game. The absence of an argument is an error. Int() and Str() do not read characteristics: UO.Int() and UO.Str() are used for this. Int passes through BasicDouble and Math.Floor; Str selects the corresponding InternalSubrutines.Str with language-independent formatting.

```csharp
public int Str() => bridge.Strength;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Str`.

Result of the external command: String: numeric text in a language-independent format or the original String without changes. There is no space added before a positive number. There is no parameter for the number of characters.


## Examples

### Str — 1

```vb
# Str — 1
#
# Str(value) formats a Basic scalar as text.
#
# String: invariant numeric text, or the original String unchanged. Positive numbers get no
# leading space. No rounding-precision argument is available.

SUB Main()
    # value=42 is an Integer. Str returns "42" without a leading blank; Main returns that String.

    RETURN Str(42)
END SUB
```

**Parameter and execution notes:**

- value=42 is an Integer. Str returns "42" without a leading blank; Main returns that String.

### Str — 2

```vb
# Str — 2
#
# Str(value) formats a Basic scalar as text.
#
# String: invariant numeric text, or the original String unchanged. Positive numbers get no
# leading space. No rounding-precision argument is available.

SUB Main()
    # amount=-12.5 is Decimal. Str stores "-12.5" in text with a dot for every UI language. Main
    # returns text; the original amount stays numeric.

    VAR amount = -12.5
    VAR text = Str(amount)
    RETURN text
END SUB
```

**Parameter and execution notes:**

- amount=-12.5 is Decimal. Str stores "-12.5" in text with a dot for every UI language. Main returns text; the original amount stays numeric.

### Str — 3

```vb
# Str — 3
#
# Str(value) formats a Basic scalar as text.
#
# String: invariant numeric text, or the original String unchanged. Positive numbers get no
# leading space. No rounding-precision argument is available.

SUB Main()
    # ItemLabel takes name="ore" and count=3. Str(name) preserves the name; Str(count) produces "3".
    # The helper joins both Strings with " x" and Main returns "ore x3".

    RETURN ItemLabel("ore",3)
END SUB

SUB ItemLabel(name,count)
    RETURN Str(name) + " x" + Str(count)
END SUB
```

**Parameter and execution notes:**

- ItemLabel takes name="ore" and count=3. Str(name) preserves the name; Str(count) produces "3". The helper joins both Strings with " x" and Main returns "ore x3".

---

[ru](API-Str) · [en](API-Str-en) · [uk](API-Str-uk) · [de](API-Str-de) · [fr](API-Str-fr) · [it](API-Str-it) · [es](API-Str-es) · [zh-tw](API-Str-zh-tw) · [ja](API-Str-ja) · [ko](API-Str-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
