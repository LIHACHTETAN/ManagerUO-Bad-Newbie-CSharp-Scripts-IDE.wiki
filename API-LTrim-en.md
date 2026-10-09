# LTrim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the leftmost whitespace characters.

## Exact syntax

```text
LTrim(value:String) -> String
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

Removes the leftmost whitespace characters. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<string, string, int>)BasicInStr));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<int, string, string, int>)BasicInStr));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: String - converted text. An empty line remains empty. Case change uses invariant Unicode rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.


## Examples

### Convert text

```vb
# Convert text
#
# Removes the leftmost whitespace characters.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # value contains the source text shown.
    # Expected result: 'text  '. result stores the result of the expression; Print only shows it.

    # value contains the source text shown.
    VAR result = LTrim('  text  ')
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- value contains the source text shown.
- Expected result: 'text  '. result stores the result of the expression; Print only shows it.

### Handle empty value

```vb
# Handle empty value
#
# Removes the leftmost whitespace characters.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # An empty string is acceptable.
    # Expected result: empty string. result stores the result of the expression; Print only shows
    # it.

    # An empty string is acceptable.
    VAR result = LTrim('')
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
# Removes the leftmost whitespace characters.
#
# String - converted text. An empty line remains empty. Case change uses invariant Unicode
# rules; Trim/LTrim/RTrim remove Unicode whitespace, preserving spaces within the text.

SUB Main()
    # The function result is compared with the expected string, including any remaining spaces.
    # Expected result: 1. result stores the result of the expression; Print only shows it.

    # The function result is compared with the expected string, including any remaining spaces.
    VAR result = LTrim('  text  ') = 'text  '
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- The function result is compared with the expected string, including any remaining spaces.
- Expected result: 1. result stores the result of the expression; Print only shows it.

---

[ru](API-LTrim) · [en](API-LTrim-en) · [uk](API-LTrim-uk) · [de](API-LTrim-de) · [fr](API-LTrim-fr) · [it](API-LTrim-it) · [es](API-LTrim-es) · [zh-tw](API-LTrim-zh-tw) · [ja](API-LTrim-ja) · [ko](API-LTrim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
