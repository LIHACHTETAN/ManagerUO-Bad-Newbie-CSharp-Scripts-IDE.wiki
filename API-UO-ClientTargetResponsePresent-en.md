# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether a response was received to the last local select request.

## Exact syntax

```text
UO.ClientTargetResponsePresent() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 - callback has already responded, including cancellation; 0 - new selection is not yet completed. The value 1 does not guarantee the existence of the object: when canceled, ClientTargetResponse returns an empty Array.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Does not mean the presence of a server sight and does not describe the WaitTarget queue.
- Reading the result does not clear this flag; it is reset by the next ClientRequest*.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Checks whether a response was received to the last local select request. At this stage `ClientTargetResponsePresent` are called. Does not mean the presence of a server sight and does not describe the WaitTarget queue. Reading the result does not clear this flag; it is reset by the next ClientRequest*.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

The `ClientTargetResponsePresent` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClientTargetResponsePresent`.

Result of the external command: Integer 1 - callback has already responded, including cancellation; 0 - new selection is not yet completed. The value 1 does not guarantee the existence of the object: when canceled, ClientTargetResponse returns an empty Array.


## Examples

### Select an item or character

```vb
# Select an item or character
#
# Checks whether a response was received to the last local select request.
#
# Integer 1 - callback has already responded, including cancellation; 0 - new selection is not
# yet completed. The value 1 does not guarantee the existence of the object: when canceled,
# ClientTargetResponse returns an empty Array.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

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
# Checks whether a response was received to the last local select request.
#
# Integer 1 - callback has already responded, including cancellation; 0 - new selection is not
# yet completed. The value 1 does not guarantee the existence of the object: when canceled,
# ClientTargetResponse returns an empty Array.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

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
# Checks whether a response was received to the last local select request.
#
# Integer 1 - callback has already responded, including cancellation; 0 - new selection is not
# yet completed. The value 1 does not guarantee the existence of the object: when canceled,
# ClientTargetResponse returns an empty Array.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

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

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
