# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Converts letters to uppercase.

## Exact syntax

```text
UCase(value:String) -> String
```

## Parameters

- `value` — Source string; the original variable is not changed.

## Returns

String - converted text. An empty line remains empty. Case change uses invariant Unicode rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Converts letters to uppercase. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: String - converted text. An empty line remains empty. Case change uses invariant Unicode rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.


## Examples

### Convert text

```vb
# Convert text
#
# Converts letters to uppercase.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # value contains the source text shown.
    # Expected result: 'ABC'. result stores the result of the expression; Print only shows it.

    # value contains the source text shown.
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- value contains the source text shown.
- Expected result: 'ABC'. result stores the result of the expression; Print only shows it.

### Handle empty value

```vb
# Handle empty value
#
# Converts letters to uppercase.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # An empty string is acceptable.
    # Expected result: empty string. result stores the result of the expression; Print only shows
    # it.

    # An empty string is acceptable.
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- An empty string is acceptable.
- Expected result: empty string. result stores the result of the expression; Print only shows it.

### Check without changing the original variable

```vb
# Check without changing the original variable
#
# Converts letters to uppercase.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # The function result is compared with the expected string, including any remaining spaces.
    # Expected result: 1. result stores the result of the expression; Print only shows it.

    # The function result is compared with the expected string, including any remaining spaces.
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The function result is compared with the expected string, including any remaining spaces.
- Expected result: 1. result stores the result of the expression; Print only shows it.

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
