# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Repeats one character a specified number of times.

## Exact syntax

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Parameters

- `count` — Number of repetitions; <=0 gives an empty string. Very large numbers require a lot of memory.
- `value` — The string form takes only the first one UTF-16 from value, the empty string selects NUL. The numeric form limits characterCode to the range 0..65535; this is one UTF-16 char, as opposed to Chr with the full Unicode code.
- `characterCode` — The string form takes only the first one UTF-16 from value, the empty string selects NUL. The numeric form limits characterCode to the range 0..65535; this is one UTF-16 char, as opposed to Chr with the full Unicode code.

## Returns

String - count repetitions of one char. The line "abc" repeats only "a", not the entire text. For a full Unicode character outside of BMP, this command is not a replacement for Chr.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicString

Repeats one character a specified number of times. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicString`.

#### 2. BasicString

The `BasicString` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicString`.

Result of the external command: String - count repetitions of one char. The line "abc" repeats only "a", not the entire text. For a full Unicode character outside of BMP, this command is not a replacement for Chr.


## Examples

### dividing line

```vb
# dividing line
#
# Repeats one character a specified number of times.
#
# String - count repetitions of one char. The line "abc" repeats only "a", not the entire text.
# For a full Unicode character outside of BMP, this command is not a replacement for Chr.

SUB Main()
    # count=5, value="-".
    # Expected result: string -----. result stores the result of the expression; Print only shows
    # it.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- count=5, value="-".
- Expected result: string -----. result stores the result of the expression; Print only shows it.

### Numeric character code

```vb
# Numeric character code
#
# Repeats one character a specified number of times.
#
# String - count repetitions of one char. The line "abc" repeats only "a", not the entire text.
# For a full Unicode character outside of BMP, this command is not a replacement for Chr.

SUB Main()
    # characterCode=65 means A, count=3.
    # Expected result: string AAA. result stores the result of the expression; Print only shows it.

    # characterCode=65 means A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- characterCode=65 means A, count=3.
- Expected result: string AAA. result stores the result of the expression; Print only shows it.

### Multi-character string

```vb
# Multi-character string
#
# Repeats one character a specified number of times.
#
# String - count repetitions of one char. The line "abc" repeats only "a", not the entire text.
# For a full Unicode character outside of BMP, this command is not a replacement for Chr.

SUB Main()
    # Only the first unit UTF-16 from value is taken.
    # Expected result: string aaa. result stores the result of the expression; Print only shows it.

    # Only the first unit UTF-16 from value is taken.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Only the first unit UTF-16 from value is taken.
- Expected result: string aaa. result stores the result of the expression; Print only shows it.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
