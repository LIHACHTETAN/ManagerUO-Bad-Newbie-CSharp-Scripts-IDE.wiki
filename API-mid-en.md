# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Extracts part of text, such as a setting value or record field. Its two registered forms have different index bases in this engine.

## Exact syntax

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## Parameters

- `value` — Input string, such as a setting or an already-read journal line. The function does not read the journal itself.
- `str` — Input string, such as a setting or an already-read journal line. The function does not read the journal itself.
- `start` — Mid(value,start) uses a position starting at 1; start <= 1 means the beginning. Mid(str,start,length) uses an index starting at 0; negative start returns "". Do not remove the third argument without adjusting the index.
- `length` — Three-argument form only: maximum UTF-16 units. length <= 0 returns ""; excessive length is clamped to the remainder. The two-argument form takes the entire remainder.

## Returns

String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For position p from InStr, including the found character means Mid(text,p) or Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

## Behavior

- Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.
- [InStr](API-InStr-en) · [InStrRev](API-InStrRev-en) · [mid](API-mid-en)

### Internal functions: from call to result

Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.

#### 1. BasicMid

Input string, such as a setting or an already-read journal line. The function does not read the journal itself. Mid(value,start) uses a position starting at 1; start <= 1 means the beginning. Mid(str,start,length) uses an index starting at 0; negative start returns "". Do not remove the third argument without adjusting the index.

String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For position p from InStr, including the found character means Mid(text,p) or Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicMid`.

#### 2. Mid

Mid(value,start) uses a position starting at 1; start <= 1 means the beginning. Mid(str,start,length) uses an index starting at 0; negative start returns "". Do not remove the third argument without adjusting the index. Three-argument form only: maximum UTF-16 units. length <= 0 returns ""; excessive length is clamped to the remainder. The two-argument form takes the entire remainder.

String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For position p from InStr, including the found character means Mid(text,p) or Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; function `Mid`.




## Examples

### mid — 1

```vb
# mid — 1
#
# Extracts part of text, such as a setting value or record field. Its two registered forms have
# different index bases in this engine.
#
# String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For
# position p from InStr, including the found character means Mid(text,p) or
# Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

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

### mid — 2

```vb
# mid — 2
#
# Extracts part of text, such as a setting value or record field. Its two registered forms have
# different index bases in this engine.
#
# String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For
# position p from InStr, including the found character means Mid(text,p) or
# Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

SUB Main()
    # ReadField receives "qty=50;next". It finds = at 4 and the next ; at 7. Three-argument Mid
    # starts at zero-based index p=4 after =, for 7-4-1=2 units: result "50". No numeric conversion.
    # Missing delimiters or empty name return "".

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**Parameter and execution notes:**

- ReadField receives "qty=50;next". It finds = at 4 and the next ; at 7. Three-argument Mid starts at zero-based index p=4 after =, for 7-4-1=2 units: result "50". No numeric conversion. Missing delimiters or empty name return "".

### mid — 3

```vb
# mid — 3
#
# Extracts part of text, such as a setting value or record field. Its two registered forms have
# different index bases in this engine.
#
# String: selected text, or "" beyond the end. Mid("abc",2) = "bc"; Mid("abc",2,1) = "c". For
# position p from InStr, including the found character means Mid(text,p) or
# Mid(text,p-1,length). After it: Mid(text,p+1) or Mid(text,p,length).

SUB Main()
    # UnpackPoint receives the fixed-width nine-unit record "144516900". Zero-based indexes 0,4,8
    # and lengths 4,4,1 select X,Y,Z, returning "1445,1690,0". Wrong length returns "". This sample
    # format has one unsigned Z digit; it is not a general UO coordinate format and does not
    # validate numbers.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**Parameter and execution notes:**

- UnpackPoint receives the fixed-width nine-unit record "144516900". Zero-based indexes 0,4,8 and lengths 4,4,1 select X,Y,Z, returning "1445,1690,0". Wrong length returns "". This sample format has one unsigned Z digit; it is not a general UO coordinate format and does not validate numbers.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
