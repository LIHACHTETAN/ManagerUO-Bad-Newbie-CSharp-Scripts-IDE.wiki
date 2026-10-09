# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads brief information about the running client.

## Exact syntax

```text
UO.ClientInfo() -> Array
```

## Parameters

No parameters.

## Returns

Array of three String: [0] - product name, [1] - version of the running client, [2] - client directory. The indices start with 0. This is not the string JSON or a dictionary.

## Behavior

- Data is read from RuntimeProductName, RuntimeProductVersion and ClientPath. The command does not change anything and does not send anything to the server.
- Use GetArrayLength before indexing in a general helper function. Don't confuse client information with character stats or server version.
- Reads information about the current client ClassicUO.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Reads three properties of bridge in the given order.

Creates a new array of three strings InjectionValue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

The function does not list installed plugins, computer hardware, or available scripts.


## Examples

### Read all three fields

```vb
# Read all three fields
#
# Reads brief information about the running client.
#
# Array of three String: [0] - product name, [1] - version of the running client, [2] - client
# directory. The indices start with 0. This is not the string JSON or a dictionary.

SUB Main()
    # 0 - product, 1 - version, 2 - catalog. The version value is taken at startup; in the example
    # it is not fixed.

    # 0 - product, 1 - version, 2 - catalog. The version value is taken at startup; in the example it is not fixed.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**Parameter and execution notes:**

- 0 - product, 1 - version, 2 - catalog. The version value is taken at startup; in the example it is not fixed.

### Loop through array

```vb
# Loop through array
#
# Reads brief information about the running client.
#
# Array of three String: [0] - product name, [1] - version of the running client, [2] - client
# directory. The indices start with 0. This is not the string JSON or a dictionary.

SUB Main()
    # GetArrayLength returns the number of fields. The last valid index is equal to the length minus
    # 1.

    # GetArrayLength returns the number of fields. The last valid index is equal to the length minus 1.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- GetArrayLength returns the number of fields. The last valid index is equal to the length minus 1.

### Full function of obtaining client signature

```vb
# Full function of obtaining client signature
#
# Reads brief information about the running client.
#
# Array of three String: [0] - product name, [1] - version of the running client, [2] - client
# directory. The indices start with 0. This is not the string JSON or a dictionary.

SUB Main()
    # ClientCaption returns a string of title and version. The original array is not changed.

    # ClientCaption returns a string of title and version. The original array is not changed.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**Parameter and execution notes:**

- ClientCaption returns a string of title and version. The original array is not changed.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
