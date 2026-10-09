# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Replaces all exact occurrences of a substring.

## Exact syntax

```text
Replace(value:String, search:String, replacement:String) -> String
```

## Parameters

- `value` — Source text.
- `search` — The searched non-empty text; case is taken into account. An empty search preserves the original string.
- `replacement` — Replacement text; an empty string removes matches.

## Returns

String - full text after replacements; if there are no matches, the original string. The text is returned, not the number of replacements. New matches within replacement are not replaced again.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicReplace

Replaces all exact occurrences of a substring. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicReplace`.

Result of the external command: String - full text after replacements; if there are no matches, the original string. The text is returned, not the number of replacements. New matches within replacement are not replaced again.


## Examples

### Replace separators

```vb
# Replace separators
#
# Replaces all exact occurrences of a substring.
#
# String - full text after replacements; if there are no matches, the original string. The text
# is returned, not the number of replacements. New matches within replacement are not replaced
# again.

SUB Main()
    # value - list; search=","; replacement=";".
    # Expected result: string a;b;c. result stores the result of the expression; Print only shows
    # it.

    # value - list; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- value - list; search=","; replacement=";".
- Expected result: string a;b;c. result stores the result of the expression; Print only shows it.

### Remove spaces

```vb
# Remove spaces
#
# Replaces all exact occurrences of a substring.
#
# String - full text after replacements; if there are no matches, the original string. The text
# is returned, not the number of replacements. New matches within replacement are not replaced
# again.

SUB Main()
    # Every normal space is replaced with an empty string.
    # Expected result: string abc. result stores the result of the expression; Print only shows it.

    # Every normal space is replaced with an empty string.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Every normal space is replaced with an empty string.
- Expected result: string abc. result stores the result of the expression; Print only shows it.

### Blank search is safe

```vb
# Blank search is safe
#
# Replaces all exact occurrences of a substring.
#
# String - full text after replacements; if there are no matches, the original string. The text
# is returned, not the number of replacements. New matches within replacement are not replaced
# again.

SUB Main()
    # An empty search does not insert x between characters.
    # Expected result: string abc. result stores the result of the expression; Print only shows it.

    # An empty search does not insert x between characters.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- An empty search does not insert x between characters.
- Expected result: string abc. result stores the result of the expression; Print only shows it.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
