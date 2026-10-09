# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.

## Exact syntax

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Parameters

- `MaxWaitTimeMS` — Maximum time in milliseconds. 0 and negative values ​​give one check, without waiting indefinitely.

## Returns

Integer 1 - a response has already been received, including cancellation; 0 - timeout has expired. For 1, still check the length of ClientTargetResponse. With 0, the cursor itself does not close automatically.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The wait occurs in the script thread at intervals of up to 25 ms and is interrupted by stopping the script.
- Without the previous ClientRequest*, a new selection does not start.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Waits for completion of local selection ClientRequestObjectTarget/ClientRequestTileTarget.

Registered forms:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

The wait occurs in the script thread at intervals of up to 25 ms and is interrupted by stopping the script.

Tested fragment C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Without the previous ClientRequest*, a new selection does not start.

Tested fragment C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitForClientTargetResponse`.

Integer 1 - a response has already been received, including cancellation; 0 - timeout has expired. For 1, still check the length of ClientTargetResponse. With 0, the cursor itself does not close automatically.


## Examples

### Select an item or character

```vb
# Select an item or character
#
# Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.
#
# Integer 1 - a response has already been received, including cancellation; 0 - timeout has expired. With 1 it’s all the same
# check the length ClientTargetResponse. With 0, the cursor itself does not close automatically.

SUB Main()
    # 5000 — click wait timeout in milliseconds. The new query resets the previous result.
    # An array of five fields indicates the selected object. result[0] - serial, not type.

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
# Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.
#
# Integer 1 - a response has already been received, including cancellation; 0 - timeout has expired. With 1 it’s all the same
# check the length ClientTargetResponse. With 0, the cursor itself does not close automatically.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile serial result[0] is equal to 0.
    # Type, coordinates and serial are separate fields. There is no static layer index in this array.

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
# Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.
#
# Integer 1 - a response has already been received, including cancellation; 0 - timeout has expired. With 1 it’s all the same
# check the length ClientTargetResponse. With 0, the cursor itself does not close automatically.

SUB Main()
    # CancelTarget cancels local selection; callback returns empty result.
    # ClientTargetResponsePresent gives 1, but the length of the array is 0. Do not access result[0] without
    # length checks.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
