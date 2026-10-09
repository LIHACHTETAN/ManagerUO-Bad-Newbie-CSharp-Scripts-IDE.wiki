# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates a string from regular spaces.

## Exact syntax

```text
Space(count:Integer) -> String
```

## Parameters

- `count` — Number of spaces U+0020. <=0 gives an empty string. Larger values ​​require an appropriate amount of memory.

## Returns

String from count spaces, or an empty string with count<=0. This is not a pause in execution.

## Behavior

- Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on.
- Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Creates a string from regular spaces. Runs locally and does not access the game server. The original string does not change: the result must be saved or passed on. Line positions and lengths are counted in units of UTF-16. A symbol outside of BMP, such as emoji, takes up two units. This is not the number of bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: String from count spaces, or an empty line with count<=0. This is not a pause in execution.


## Examples

### Split signatures

```vb
# Split signatures
#
# Creates a string from regular spaces.
#
# String from count spaces, or an empty string with count<=0. This is not a pause in execution.

SUB Main()
    # count=3 inserts three spaces between A and B.
    # Expected result: string A B. result stores the result of the expression; Print only shows it.

    # count=3 inserts three spaces between A and B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- count=3 inserts three spaces between A and B.
- Expected result: string A B. result stores the result of the expression; Print only shows it.

### Check length

```vb
# Check length
#
# Creates a string from regular spaces.
#
# String from count spaces, or an empty string with count<=0. This is not a pause in execution.

SUB Main()
    # Five spaces take up five units UTF-16.
    # Expected result: 5. result stores the result of the expression; Print only shows it.

    # Five spaces take up five units UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Five spaces take up five units UTF-16.
- Expected result: 5. result stores the result of the expression; Print only shows it.

### Zero quantity

```vb
# Zero quantity
#
# Creates a string from regular spaces.
#
# String from count spaces, or an empty string with count<=0. This is not a pause in execution.

SUB Main()
    # Zero creates an empty string.
    # Expected result: 0. result stores the result of the expression; Print only shows it.

    # Zero creates an empty string.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Parameter and execution notes:**

- Zero creates an empty string.
- Expected result: 0. result stores the result of the expression; Print only shows it.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
