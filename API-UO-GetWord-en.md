# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Extracts a word or field from text. Useful for coordinates, priority lists and saved script settings.

## Exact syntax

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## Parameters

- `value` — Input string. Only this text is parsed; the function does not read journals, files, equipment or the world itself.
- `wordIndex` — Integer word index starting at 0: 0 is first, 1 is second. Negative indexes and indexes at or beyond the word count return an empty string.
- `delimiter` — Optional separator. Omitted, "" or a single space " " means any Unicode whitespace, including tabs and newlines. Any other separator is an exact complete sequence: "::" means two consecutive colons, not either colon. Empty parts are removed; nonempty parts are not trimmed.

## Returns

String: the selected nonempty part, or "" for a missing index. This is text, not an ID, type or number; validate with IsNumeric and convert separately when a number is required.

## Behavior

- Local operation with no packets or game actions. GetWord and UO.GetWord share a handler, as do GetWordCount and UO.GetWordCount. Every call splits the whole text again. Cache the count before a loop; for repeated large parses, keep parsed fields in an array. This is not a CSV parser: quotes do not protect separators and empty columns are lost.
- [GetWord](API-GetWord-en) · [GetWordCount](API-GetWordCount-en) · [IsNumeric](API-IsNumeric-en)

### Internal functions: from call to result

Local operation with no packets or game actions. GetWord and UO.GetWord share a handler, as do GetWordCount and UO.GetWordCount. Every call splits the whole text again. Cache the count before a loop; for repeated large parses, keep parsed fields in an array. This is not a CSV parser: quotes do not protect separators and empty columns are lost.

#### 1. SplitWords

Input string. Only this text is parsed; the function does not read journals, files, equipment or the world itself. Optional separator. Omitted, "" or a single space " " means any Unicode whitespace, including tabs and newlines. Any other separator is an exact complete sequence: "::" means two consecutive colons, not either colon. Empty parts are removed; nonempty parts are not trimmed.

String[]

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `SplitWords`.

#### 2. GetWord

Integer word index starting at 0: 0 is first, 1 is second. Negative indexes and indexes at or beyond the word count return an empty string.

String: the selected nonempty part, or "" for a missing index. This is text, not an ID, type or number; validate with IsNumeric and convert separately when a number is required.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `GetWord`.




## Examples

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# Extracts a word or field from text. Useful for coordinates, priority lists and saved script
# settings.
#
# String: the selected nonempty part, or "" for a missing index. This is text, not an ID, type
# or number; validate with IsNumeric and convert separately when a number is required.

SUB Main()
    # ReadX receives "move   1445 1690". It checks three words and the name move; index 1 selects X.
    # IsNumeric validates the text and CInt returns 1445. This only parses a setting and does not
    # move the character. Invalid input returns -1.
    # ReadX also requires a whole X in 0..65535 before CInt; NaN, infinity and fractional X are
    # rejected. Y is not checked here.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**Parameter and execution notes:**

- ReadX receives "move   1445 1690". It checks three words and the name move; index 1 selects X. IsNumeric validates the text and CInt returns 1445. This only parses a setting and does not move the character. Invalid input returns -1.
- ReadX also requires a whole X in 0..65535 before CInt; NaN, infinity and fractional X are rejected. Y is not checked here.

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# Extracts a word or field from text. Useful for coordinates, priority lists and saved script
# settings.
#
# String: the selected nonempty part, or "" for a missing index. This is text, not an ID, type
# or number; validate with IsNumeric and convert separately when a number is required.

SUB Main()
    # PriorityAt receives "mage||tank|archer|" and index=1. Separator | removes empty entries, so it
    # returns tank. Names are arbitrary; this does not register ClassMask or examine clothing. Count
    # and select using the same splitting rules.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**Parameter and execution notes:**

- PriorityAt receives "mage||tank|archer|" and index=1. Separator | removes empty entries, so it returns tank. Names are arbitrary; this does not register ClassMask or examine clothing. Count and select using the same splitting rules.

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# Extracts a word or field from text. Useful for coordinates, priority lists and saved script
# settings.
#
# String: the selected nonempty part, or "" for a missing index. This is text, not an ID, type
# or number; validate with IsNumeric and convert separately when a number is required.

SUB Main()
    # ReadPlace splits "Britain::Bank:west" on exact separator ::. Index 1 returns Bank:west,
    # preserving the single colon inside. The helper returns "" unless there are exactly two
    # nonempty parts. Spaces around parts remain.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**Parameter and execution notes:**

- ReadPlace splits "Britain::Bank:west" on exact separator ::. Index 1 returns Bank:west, preserving the single colon inside. The helper returns "" unless there are exactly two nonempty parts. Spaces around parts remain.

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
