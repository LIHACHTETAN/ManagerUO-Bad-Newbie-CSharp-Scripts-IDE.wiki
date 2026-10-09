# right

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the part of the string from the end.

## Exact syntax

```text
right(str:String, length:Integer) -> String
```

## Parameters

- `str` — Source text.
- `length` — Number of units UTF-16. A negative value is replaced by 0; too large is limited by the length of the string.

## Returns

String - selected part. length<=0 returns an empty string; with length>=Len(str) the entire source text is returned.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Right

Returns the part of the string from the end. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
public static string Right(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(str.Length - length, length);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; function `Right`.

Result of the external command: String - selected part. length<=0 returns an empty string; with length>=Len(str) the entire source text is returned.


## Examples

### Select three characters

```vb
# Select three characters
#
# Returns the part of the string from the end.
#
# String - selected part. length<=0 returns an empty string; with length>=Len(str) the entire
# source text is returned.

SUB Main()
    # str="abcdef", length=3; reading comes from the end.
    # Expected result: string def. result stores the result of the expression; Print only shows it.

    # str="abcdef", length=3; reading comes from the end.
    VAR result = right('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- str="abcdef", length=3; reading comes from the end.
- Expected result: string def. result stores the result of the expression; Print only shows it.

### Length longer than text

```vb
# Length longer than text
#
# Returns the part of the string from the end.
#
# String - selected part. length<=0 returns an empty string; with length>=Len(str) the entire
# source text is returned.

SUB Main()
    # length=100 is limited to three available symbols.
    # Expected result: string abc. result stores the result of the expression; Print only shows it.

    # length=100 is limited to three available symbols.
    VAR result = right('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- length=100 is limited to three available symbols.
- Expected result: string abc. result stores the result of the expression; Print only shows it.

### Zero quantity

```vb
# Zero quantity
#
# Returns the part of the string from the end.
#
# String - selected part. length<=0 returns an empty string; with length>=Len(str) the entire
# source text is returned.

SUB Main()
    # Zero means the empty part, not the whole string.
    # Expected result: empty string. result stores the result of the expression; Print only shows
    # it.

    # Zero means the empty part, not the whole string.
    VAR result = right('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Zero means the empty part, not the whole string.
- Expected result: empty string. result stores the result of the expression; Print only shows it.

---

[ru](API-right) · [en](API-right-en) · [uk](API-right-uk) · [de](API-right-de) · [fr](API-right-fr) · [it](API-right-it) · [es](API-right-es) · [zh-tw](API-right-zh-tw) · [ja](API-right-ja) · [ko](API-right-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
