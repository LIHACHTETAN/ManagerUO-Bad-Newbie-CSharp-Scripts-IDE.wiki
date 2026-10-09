# GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Counts nonempty text fields. Use to validate a coordinate field count or bound a list loop.

## Exact syntax

```text
GetWordCount(value:String) -> Integer
GetWordCount(value:String, delimiter:String) -> Integer
```

## Parameters

- `value` — Input string. Only this text is parsed; the function does not read journals, files, equipment or the world itself.
- `delimiter` — Optional separator. Omitted, "" or a single space " " means any Unicode whitespace, including tabs and newlines. Any other separator is an exact complete sequence: "::" means two consecutive colons, not either colon. Empty parts are removed; nonempty parts are not trimmed.

## Returns

Integer: number of nonempty parts. Empty input or separators only yield 0. This is a count, not a Boolean: 2 is also valid; compare count > 0 or test the required exact count.

## Behavior

- Local operation with no packets or game actions. GetWord and UO.GetWord share a handler, as do GetWordCount and UO.GetWordCount. Every call splits the whole text again. Cache the count before a loop; for repeated large parses, keep parsed fields in an array. This is not a CSV parser: quotes do not protect separators and empty columns are lost.
- [GetWord](API-GetWord-en) · [GetWordCount](API-GetWordCount-en) · [IsNumeric](API-IsNumeric-en)

### Internal functions: from call to result

Local operation with no packets or game actions. GetWord and UO.GetWord share a handler, as do GetWordCount and UO.GetWordCount. Every call splits the whole text again. Cache the count before a loop; for repeated large parses, keep parsed fields in an array. This is not a CSV parser: quotes do not protect separators and empty columns are lost.

#### 1. SplitWords

Input string. Only this text is parsed; the function does not read journals, files, equipment or the world itself. Optional separator. Omitted, "" or a single space " " means any Unicode whitespace, including tabs and newlines. Any other separator is an exact complete sequence: "::" means two consecutive colons, not either colon. Empty parts are removed; nonempty parts are not trimmed.

String[]

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `SplitWords`.

#### 2. GetWordCount

Optional separator. Omitted, "" or a single space " " means any Unicode whitespace, including tabs and newlines. Any other separator is an exact complete sequence: "::" means two consecutive colons, not either colon. Empty parts are removed; nonempty parts are not trimmed.

Integer: number of nonempty parts. Empty input or separators only yield 0. This is a count, not a Boolean: 2 is also valid; compare count > 0 or test the required exact count.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `GetWordCount`.




## Examples

### GetWordCount — 1

```vb
# GetWordCount — 1
#
# Counts nonempty text fields. Use to validate a coordinate field count or bound a list loop.
#
# Integer: number of nonempty parts. Empty input or separators only yield 0. This is a count,
# not a Boolean: 2 is also valid; compare count > 0 or test the required exact count.

SUB Main()
    # HasPoint receives "1445 1690 0". It requires exactly three words, each numeric, and returns 1;
    # otherwise 0. This checks the format only, not map validity, coordinate bounds or walkability.
    # GetWordCount returns 3 here; the helper produces the Boolean.
    # HasPoint also rejects NaN and infinities that IsNumeric itself may accept. Finite fractions
    # remain allowed; validate integer game coordinates separately before moving.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**Parameter and execution notes:**

- HasPoint receives "1445 1690 0". It requires exactly three words, each numeric, and returns 1; otherwise 0. This checks the format only, not map validity, coordinate bounds or walkability. GetWordCount returns 3 here; the helper produces the Boolean.
- HasPoint also rejects NaN and infinities that IsNumeric itself may accept. Finite fractions remain allowed; validate integer game coordinates separately before moving.

### GetWordCount — 2

```vb
# GetWordCount — 2
#
# Counts nonempty text fields. Use to validate a coordinate field count or bound a list loop.
#
# Integer: number of nonempty parts. Empty input or separators only yield 0. This is a count,
# not a Boolean: 2 is also valid; compare count > 0 or test the required exact count.

SUB Main()
    # JoinPriorities receives "mage||tank|archer|". It counts three nonempty entries once, visits
    # indexes 0..2 and returns "mage > tank > archer". Leading, trailing and repeated | do not
    # create extra priorities.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**Parameter and execution notes:**

- JoinPriorities receives "mage||tank|archer|". It counts three nonempty entries once, visits indexes 0..2 and returns "mage > tank > archer". Leading, trailing and repeated | do not create extra priorities.

### GetWordCount — 3

```vb
# GetWordCount — 3
#
# Counts nonempty text fields. Use to validate a coordinate field count or bound a list loop.
#
# Integer: number of nonempty parts. Empty input or separators only yield 0. This is a count,
# not a Boolean: 2 is also valid; compare count > 0 or test the required exact count.

SUB Main()
    # CountPlaces receives "Britain::Bank:west::". Separator :: produces two fields and drops the
    # trailing empty part: result 2. A single : inside Bank:west does not split the text. This is
    # your setting format, not a built-in list of cities.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN GetWordCount(text, "::")
END SUB
```

**Parameter and execution notes:**

- CountPlaces receives "Britain::Bank:west::". Separator :: produces two fields and drops the trailing empty part: result 2. A single : inside Bank:west does not split the text. This is your setting format, not a built-in list of cities.

---

[ru](API-GetWordCount) · [en](API-GetWordCount-en) · [uk](API-GetWordCount-uk) · [de](API-GetWordCount-de) · [fr](API-GetWordCount-fr) · [it](API-GetWordCount-it) · [es](API-GetWordCount-es) · [zh-tw](API-GetWordCount-zh-tw) · [ja](API-GetWordCount-ja) · [ko](API-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
