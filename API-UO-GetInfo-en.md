# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the character name only for the exact selector character.

## Exact syntax

```text
UO.GetInfo(arg:String) -> String
```

## Parameters

- `arg` — String. The exact case-sensitive value character calls GetName("self"); any other value is not recognized.

## Returns

String - the name of your character for character; string literal UNKNOWN for all other arguments. If there is no character, the name may be empty.

## Behavior

- StringComparison.Ordinal is case-sensitive. Only the character selector is supported. The command sends no network request: it reads the name from the local character model. FillInfoWindow controls a separate text window.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetInfo

Returns the character name only for the exact selector character. StringComparison.Ordinal is case-sensitive. Only the character selector is supported. The command sends no network request: it reads the name from the local character model. FillInfoWindow controls a separate text window.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetInfo`.

Result of the external command: String - the name of your character for character; string literal UNKNOWN for all other arguments. If there is no character, the name may be empty.


## Examples

### Character name

```vb
# Character name
#
# Returns the character name only for the exact selector character.
#
# String - the name of your character for character; string literal UNKNOWN for all other
# arguments. If there is no character, the name may be empty.

SUB Main()
    # The exact literal character reads self.

    # The exact literal character reads self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Parameter and execution notes:**

- The exact literal character reads self.

### Different register

```vb
# Different register
#
# Returns the character name only for the exact selector character.
#
# String - the name of your character for character; string literal UNKNOWN for all other
# arguments. If there is no character, the name may be empty.

SUB Main()
    # Character does not match and returns UNKNOWN.

    # Character does not match and returns UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Parameter and execution notes:**

- Character does not match and returns UNKNOWN.

### Unknown selector

```vb
# Unknown selector
#
# Returns the character name only for the exact selector character.
#
# String - the name of your character for character; string literal UNKNOWN for all other
# arguments. If there is no character, the name may be empty.

SUB Main()
    # profile is not supported by this implementation.

    # profile is not supported by this implementation.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Parameter and execution notes:**

- profile is not supported by this implementation.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
