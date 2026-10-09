# UO.ApiNameExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Tests whether a native callable name is registered.

## Exact syntax

```text
UO.ApiNameExists(name:String) -> Integer
```

## Parameters

- `name` — Required String: exact registered name, not a call expression. Case and outer spaces are ignored; UO. is never added automatically. Empty or unknown names return 0. User procedures are not included.

## Returns

Integer 1 if the registration exists, otherwise 0. You may compare with TRUE/FALSE or 1/0. This does not confirm a game object, successful action or server permission.

## Behavior

- Names are case-insensitive. InjectionApi registers the bare Basic library; InjectionApiUO registers game calls with UO. The analyzer reports SC005 for a removed short call and suggests a registered UO. replacement. No fallback executes that old call. Character getter values also require UO. ApiNameExists, ApiSignatureExists and ApiParameterExists trim surrounding spaces and check the exact registered name without adding a prefix. They inspect metadata, not server state. The engine does not implement the VB.NET reflection operator GetType(TypeName).

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ApiNameExists

Checks the registration of the name of the native function being called. The case of names is not important. InjectionApi registers the Basic library without a prefix, InjectionApiUO registers game calls with UO. With the old short call, the analyzer outputs SC005 and suggests the registered replacement UO.; there is no hidden execution of the old call. Character stat values ​​also require UO. ApiNameExists, ApiSignatureExists and ApiParameterExists remove spaces around the edges and check the exact registered name without adding a prefix. This is a check of metadata, not server state. The reflection operator VB.NET GetType(TypeName) is not implemented in the engine.

```csharp
public int ApiNameExists(string name)
        {
            string normalized = NormalizeApiName(name);
            return metadata.NativeSubrutines.Any(definition =>
                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ApiNameExists`.

Result of external command: Integer 1 if registration exists, otherwise 0. Comparisons with TRUE/FALSE or 1/0 are acceptable. The result does not confirm the existence of the game object, the success of the action, or the resolution of the server.


## Examples

### UO.ApiNameExists — 1

```vb
# UO.ApiNameExists — 1
#
# Tests whether a native callable name is registered.
#
# Integer 1 if the registration exists, otherwise 0. You may compare with TRUE/FALSE or 1/0.
# This does not confirm a game object, successful action or server permission.

SUB Main()
    # The first example checks an explicitly qualified game API name and returns 1. The exact
    # queried name and argument count, when needed, are visible in the call.

    RETURN UO.ApiNameExists('UO.GetType')
END SUB
```

**Parameter and execution notes:**

- The first example checks an explicitly qualified game API name and returns 1. The exact queried name and argument count, when needed, are visible in the call.

### UO.ApiNameExists — 2

```vb
# UO.ApiNameExists — 2
#
# Tests whether a native callable name is registered.
#
# Integer 1 if the registration exists, otherwise 0. You may compare with TRUE/FALSE or 1/0.
# This does not confirm a game object, successful action or server permission.

SUB Main()
    # The second example checks Basic or a retained argument selector. Int(value) exists, Int() does
    # not; backpack is a selector. The script returns 1 or "1:0" as shown by its calls.

    VAR name = 'CInt'
    RETURN UO.ApiNameExists(name)
END SUB
```

**Parameter and execution notes:**

- The second example checks Basic or a retained argument selector. Int(value) exists, Int() does not; backpack is a selector. The script returns 1 or "1:0" as shown by its calls.

### UO.ApiNameExists — 3

```vb
# UO.ApiNameExists — 3
#
# Tests whether a native callable name is registered.
#
# Integer 1 if the registration exists, otherwise 0. You may compare with TRUE/FALSE or 1/0.
# This does not confirm a game object, successful action or server permission.

SUB Main()
    # The third example defines the helper completely. It compares a removed short form or
    # unsupported arity with a supported form. Parameters name, first, second and count pass the
    # queried names/count unchanged. The result is 0 for the callable checks and "0:1" for the value
    # check.

    RETURN HasBoth('GetType','UO.GetType')
END SUB

FUNCTION HasBoth(first,second)
    RETURN UO.ApiNameExists(first) AndAlso UO.ApiNameExists(second)
END FUNCTION
```

**Parameter and execution notes:**

- The third example defines the helper completely. It compares a removed short form or unsupported arity with a supported form. Parameters name, first, second and count pass the queried names/count unchanged. The result is 0 for the callable checks and "0:1" for the value check.

---

[ru](API-UO-ApiNameExists) · [en](API-UO-ApiNameExists-en) · [uk](API-UO-ApiNameExists-uk) · [de](API-UO-ApiNameExists-de) · [fr](API-UO-ApiNameExists-fr) · [it](API-UO-ApiNameExists-it) · [es](API-UO-ApiNameExists-es) · [zh-tw](API-UO-ApiNameExists-zh-tw) · [ja](API-UO-ApiNameExists-ja) · [ko](API-UO-ApiNameExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
