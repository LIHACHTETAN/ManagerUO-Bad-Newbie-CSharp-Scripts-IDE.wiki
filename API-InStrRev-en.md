# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds the last occurrence of text, useful for separating a file name from its path, its extension or the final part of a category.

## Exact syntax

```text
InStrRev(value:String, search:String) -> Integer
```

## Parameters

- `value` — Input string, such as a setting or an already-read journal line. The function does not read the journal itself.
- `search` — Substring to find, possibly "". For case-insensitive matching, you can apply LCase to both strings beforehand; this is not a function mode.

## Returns

Integer: last match position starting at 1, or 0 if absent. Empty search returns Len(value)+1, including 1 for empty text. Only two arguments; no separate starting position. Test result > 0 for presence, not equality to True.

## Behavior

- Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.
- [InStr](API-InStr-en) · [InStrRev](API-InStrRev-en) · [mid](API-mid-en)

### Internal functions: from call to result

Local text processing without packets or game actions; input is unchanged. Positions and lengths count UTF-16 code units: an emoji may use two, unlike UTF-8 bytes or visible characters. Search is case-sensitive and ordinal; no extra comparison or regular-expression arguments exist.

#### 1. BasicInStrRev

Input string, such as a setting or an already-read journal line. The function does not read the journal itself. Substring to find, possibly "". For case-insensitive matching, you can apply LCase to both strings beforehand; this is not a function mode.

Integer: last match position starting at 1, or 0 if absent. Empty search returns Len(value)+1, including 1 for empty text. Only two arguments; no separate starting position. Test result > 0 for presence, not equality to True.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicInStrRev`.




## Examples

### InStrRev — 1

```vb
# InStrRev — 1
#
# Finds the last occurrence of text, useful for separating a file name from its path, its
# extension or the final part of a category.
#
# Integer: last match position starting at 1, or 0 if absent. Empty search returns Len(value)+1,
# including 1 for empty text. Only two arguments; no separate starting position. Test result > 0
# for presence, not equality to True.

SUB Main()
    # FileName receives "Scripts/harvest.sc". It compares the last / and backslash Chr(92) positions
    # and takes text after the later one: harvest.sc. No separator returns all text; a trailing
    # separator returns "". No file is opened.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**Parameter and execution notes:**

- FileName receives "Scripts/harvest.sc". It compares the last / and backslash Chr(92) positions and takes text after the later one: harvest.sc. No separator returns all text; a trailing separator returns "". No file is opened.

### InStrRev — 2

```vb
# InStrRev — 2
#
# Finds the last occurrence of text, useful for separating a file name from its path, its
# extension or the final part of a category.
#
# Integer: last match position starting at 1, or 0 if absent. Empty search returns Len(value)+1,
# including 1 for empty text. Only two arguments; no separate starting position. Test result > 0
# for presence, not equality to True.

SUB Main()
    # FileStem receives just "harvest.logs.sc", without a path. The last dot marks the extension:
    # result harvest.logs. Without a dot the name is unchanged; a name starting with its only dot
    # gives an empty stem. Text parsing does not rename files.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**Parameter and execution notes:**

- FileStem receives just "harvest.logs.sc", without a path. The last dot marks the extension: result harvest.logs. Without a dot the name is unchanged; a name starting with its only dot gives an empty stem. Text parsing does not rename files.

### InStrRev — 3

```vb
# InStrRev — 3
#
# Finds the last occurrence of text, useful for separating a file name from its path, its
# extension or the final part of a category.
#
# Integer: last match position starting at 1, or 0 if absent. Empty search returns Len(value)+1,
# including 1 for empty text. Only two arguments; no separate starting position. Test result > 0
# for presence, not equality to True.

SUB Main()
    # ParentCategory receives "craft/mining/logs". The last / is at 13; Left(text,p-1) returns
    # craft/mining. Without / the helper returns "". It does not modify groups or their names.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**Parameter and execution notes:**

- ParentCategory receives "craft/mining/logs". The last / is at 13; Left(text,p-1) returns craft/mining. Without / the helper returns "". It does not modify groups or their names.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
