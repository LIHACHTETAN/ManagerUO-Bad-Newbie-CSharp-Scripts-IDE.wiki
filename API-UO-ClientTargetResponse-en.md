# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Copies the result of the last local ClientRequest* to an array.

## Exact syntax

```text
UO.ClientTargetResponse() -> Any
```

## Parameters

No parameters.

## Returns

Array out of five Integer: [0]=serial object (0 near the ground/static), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. An empty array is returned before selection, after being reset by a new request, or upon cancellation or inappropriate selection. hue, map, static layer index and land/static attribute are missing. This is not an object with named fields.

## Behavior

- Reading does not consume the result: it can be read again. The new ClientRequest* replaces it.
- Always check GetArrayLength(result)=5 before accessing indexes.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Copies the result of the last local ClientRequest* to an array. At this stage `ClientTargetResponse` are called. Reading does not consume the result: it can be read again. The new ClientRequest* replaces it. Always check GetArrayLength(result)=5 before accessing indexes.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

The `ClientTargetResponse` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClientTargetResponse`.

Result of external command: Array out of five Integer: [0]=serial object (0 near the ground/static), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. An empty array is returned before selection, after being reset by a new request, or upon cancellation or inappropriate selection. hue, map, static layer index and land/static attribute are missing. This is not an object with named fields.


## Examples

### Select an item or character

```vb
# Select an item or character
#
# Copies the result of the last local ClientRequest* to an array.
#
# Array out of five Integer: [0]=serial object (0 near the ground/static), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. An empty array is returned before selection, after being reset by a new
# request, or upon cancellation or inappropriate selection. hue, map, static layer index and
# land/static attribute are missing. This is not an object with named fields.

SUB Main()
    # 5000 — click wait timeout in milliseconds. The new query resets the previous result.
    # An array of five fields indicates the selected object. result[0] - serial, not type.

    # 5000 — click wait timeout in milliseconds. The new query resets the previous result.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- 5000 — click wait timeout in milliseconds. The new query resets the previous result.
- An array of five fields indicates the selected object. result[0] - serial, not type.

### Read coordinates of the selected tile

```vb
# Read coordinates of the selected tile
#
# Copies the result of the last local ClientRequest* to an array.
#
# Array out of five Integer: [0]=serial object (0 near the ground/static), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. An empty array is returned before selection, after being reset by a new
# request, or upon cancellation or inappropriate selection. hue, map, static layer index and
# land/static attribute are missing. This is not an object with named fields.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile serial result[0] is equal to 0.
    # Type, coordinates and serial are separate fields. There is no static layer index in this
    # array.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile serial result[0] is equal to 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile serial result[0] is equal to 0.
- Type, coordinates and serial are separate fields. There is no static layer index in this array.

### Cancel is a response, but not an object

```vb
# Cancel is a response, but not an object
#
# Copies the result of the last local ClientRequest* to an array.
#
# Array out of five Integer: [0]=serial object (0 near the ground/static), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. An empty array is returned before selection, after being reset by a new
# request, or upon cancellation or inappropriate selection. hue, map, static layer index and
# land/static attribute are missing. This is not an object with named fields.

SUB Main()
    # CancelTarget cancels local selection; callback returns empty result.
    # ClientTargetResponsePresent gives 1, but the length of the array is 0. Do not access result[0]
    # without checking the length.

    # CancelTarget cancels local selection; callback returns empty result.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Parameter and execution notes:**

- CancelTarget cancels local selection; callback returns empty result.
- ClientTargetResponsePresent gives 1, but the length of the array is 0. Do not access result[0] without checking the length.

---

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
