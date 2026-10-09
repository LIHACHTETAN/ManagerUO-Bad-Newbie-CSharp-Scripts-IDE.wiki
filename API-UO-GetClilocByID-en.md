# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Translates the cliloc template from game files and substitutes the passed parameters.

## Exact syntax

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## Parameters

- `ClilocID` — Mandatory Integer is the ID of the localized message, not the serial of the object, and not the graphic. For example, the number from row[0] result GetTooltipRec.
- `Params` — Mandatory Array<String> substitutions in order ~1_...~, ~2_...~. One scalar value is allowed: it becomes an array of one string. For a template without parameters, you can pass an empty string. The element #number refers to another cliloc. Elements are converted to strings; It's preferable to pass strings explicitly.

## Returns

String - translated template with substitutions from Params. If there is no cliloc loader, an empty string is returned. If ID is unknown, the loaded ClilocLoader returns the diagnostic text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc ID or a success sign.

## Behavior

- Reads game files and does not send a network request. Params are connected by tabs and transmitted to ClilocLoader. The external function DWScript has an additional form without Params; in this BASIC registration both arguments are required.
- For object properties, first GetTooltipRec(ObjID): message number and object are different ID. For the finished text of all properties, use GetTooltip(ObjID).
- Primary directory: 

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Translates the cliloc template from game files and substitutes the passed parameters. At this stage `GetClilocById` are called. Reads game files and does not send a network request. Params are connected by tabs and transmitted to ClilocLoader. The external function DWScript has an additional form without Params; in this BASIC registration both arguments are required. For object properties, first GetTooltipRec(ObjID): message number and object are different ID. For the finished text of all properties, use GetTooltip(ObjID). Primary reference: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

The `GetClilocById` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetClilocById`.

Result of the external command: String - translated template with substitutions from Params. If there is no cliloc loader, an empty string is returned. If ID is unknown, the loaded ClilocLoader returns the diagnostic text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc ID or a success sign.


## Examples

### Pattern without wildcards

```vb
# Pattern without wildcards
#
# Translates the cliloc template from game files and substitutes the passed parameters.
#
# String - translated template with substitutions from Params. If there is no cliloc loader, an
# empty string is returned. If ID is unknown, the loaded ClilocLoader returns the diagnostic
# text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc
# ID or a success sign.

SUB Main()
    # ClilocID=1042971 - example number; replace with what you need. Params is the empty string
    # passed as the only empty value.
    # For a pattern without wildcard markers, an empty parameter does not change the text. If the
    # template expects data, pass an array as in the following example.

    # ClilocID=1042971 - example number; replace with what you need. Params is the empty string passed as the only empty value.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**Parameter and execution notes:**

- ClilocID=1042971 - example number; replace with what you need. Params is the empty string passed as the only empty value.
- For a pattern without wildcard markers, an empty parameter does not change the text. If the template expects data, pass an array as in the following example.

### Pass two values

```vb
# Pass two values
#
# Translates the cliloc template from game files and substitutes the passed parameters.
#
# String - translated template with substitutions from Params. If there is no cliloc loader, an
# empty string is returned. If ID is unknown, the loaded ClilocLoader returns the diagnostic
# text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc
# ID or a success sign.

SUB Main()
    # ClilocID=1042971 is an example of a template. args[0] and args[1] occupy the positions of the
    # first and second parameters.
    # The index DIM[1] creates two elements: 0 to 1. Use a ID template that expects appropriate
    # parameters.

    # ClilocID=1042971 is an example of a template. args[0] and args[1] occupy the positions of the first and second parameters.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**Parameter and execution notes:**

- ClilocID=1042971 is an example of a template. args[0] and args[1] occupy the positions of the first and second parameters.
- The index DIM[1] creates two elements: 0 to 1. Use a ID template that expects appropriate parameters.

### Translate first real property

```vb
# Translate first real property
#
# Translates the cliloc template from game files and substitutes the passed parameters.
#
# String - translated template with substitutions from Params. If there is no cliloc loader, an
# empty string is returned. If ID is unknown, the loaded ClilocLoader returns the diagnostic
# text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc
# ID or a success sign.

SUB Main()
    # The first argument is the clilocID property; the second is his finished array Params.
    # The presence of at least one record is checked. All parameters are received from the server
    # and are transmitted along with their ID.

    # The first argument is the clilocID property; the second is his finished array Params.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first argument is the clilocID property; the second is his finished array Params.
- The presence of at least one record is checked. All parameters are received from the server and are transmitted along with their ID.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
