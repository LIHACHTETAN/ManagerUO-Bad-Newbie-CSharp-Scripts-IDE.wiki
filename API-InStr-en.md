# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds the first occurrence of text, such as the separator between a setting name and value or a word in an already-read message.

## Exact syntax

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## Parameters

- `value` — Input string, such as a setting or an already-read journal line. The function does not read the journal itself.
- `search` — Substring to find, possibly "". For case-insensitive matching, you can apply LCase to both strings beforehand; this is not a function mode.
- `start` — Optional first argument of InStr(start,value,search), an inclusive position starting at 1. Omitted or any start <= 1 begins at the start. start > Len(value)+1 returns 0.

## Returns

Integer: first match position starting at 1, or 0 if absent. An empty search matches the selected position, including Len(value)+1. This is a position, not a Boolean: position 5 does not equal True (1). Check result > 0.

## Behavior

- Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.
- [InStr](API-InStr-en) · [InStrRev](API-InStrRev-en) · [mid](API-mid-en)

### Internal functions: from call to result

Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.

#### 1. BasicInStr

Input string, such as a setting or an already-read journal line. The function does not read the journal itself. Substring to find, possibly "". For case-insensitive matching, you can apply LCase to both strings beforehand; this is not a function mode. Optional first argument of InStr(start,value,search), an inclusive position starting at 1. Omitted or any start <= 1 begins at the start. start > Len(value)+1 returns 0.

Integer: first match position starting at 1, or 0 if absent. An empty search matches the selected position, including Len(value)+1. This is a position, not a Boolean: position 5 does not equal True (1). Check result > 0.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicInStr`.




## Examples

### InStr — 1

```vb
# InStr — 1
#
# Finds the first occurrence of text, such as the separator between a setting name and value or
# a word in an already-read message.
#
# Integer: first match position starting at 1, or 0 if absent. An empty search matches the
# selected position, including Len(value)+1. This is a position, not a Boolean: position 5 does
# not equal True (1). Check result > 0.

SUB Main()
    # ReadSetting receives "loot=gold". InStr finds = at 5; p < 2 rejects a missing = or empty name.
    # Mid(text,p+1) uses 1-based position 6 and returns gold. An empty value is allowed. The helper
    # does not save settings.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Parameter and execution notes:**

- ReadSetting receives "loot=gold". InStr finds = at 5; p < 2 rejects a missing = or empty name. Mid(text,p+1) uses 1-based position 6 and returns gold. An empty value is allowed. The helper does not save settings.

### InStr — 2

```vb
# InStr — 2
#
# Finds the first occurrence of text, such as the separator between a setting name and value or
# a word in an already-read message.
#
# Integer: first match position starting at 1, or 0 if absent. An empty search matches the
# selected position, including Len(value)+1. This is a position, not a Boolean: position 5 does
# not equal True (1). Check result > 0.

SUB Main()
    # CountMatches receives text="aaaa", needle="aa" and returns 2 non-overlapping matches. The next
    # search starts at p + Len(needle). Empty needle returns 0 to prevent a stalled loop; no matches
    # also return 0.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**Parameter and execution notes:**

- CountMatches receives text="aaaa", needle="aa" and returns 2 non-overlapping matches. The next search starts at p + Len(needle). Empty needle returns 0 to prevent a stalled loop; no matches also return 0.

### InStr — 3

```vb
# InStr — 3
#
# Finds the first occurrence of text, such as the separator between a setting name and value or
# a word in an already-read message.
#
# Integer: first match position starting at 1, or 0 if absent. An empty search matches the
# selected position, including Len(value)+1. This is a position, not a Boolean: position 5 does
# not equal True (1). Check result > 0.

SUB Main()
    # MentionsBackpack receives already-read text "You put logs in your backpack.". After LCase,
    # finding backpack at a position > 0 makes the helper return 1. Substring detection is not proof
    # of successful movement: a negative message containing the same word also matches. Change the
    # search word for other languages.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**Parameter and execution notes:**

- MentionsBackpack receives already-read text "You put logs in your backpack.". After LCase, finding backpack at a position > 0 makes the helper return 1. Substring detection is not proof of successful movement: a negative message containing the same word also matches. Change the search word for other languages.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
