# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Opens a local crosshair for manually selecting an item or character.

## Exact syntax

```text
UO.ClientRequestObjectTarget() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- The previous result of this runtime is reset. The command returns immediately, without waiting for a click.
- The result is read through ClientTargetResponse after WaitForClientTargetResponse or ClientTargetResponsePresent.
- Stopping a running procedure removes the scope belonging to it in the nearest frame. If another request has already replaced the cursor, canceling it is not affected.
- One client interface crosshair cannot be used simultaneously for two independent manual selections. Do not start a new request until the previous one has been processed.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Opens a local crosshair for manually selecting an item or character. At this stage `RequestClientTarget` are called. The previous result of this runtime is reset. The command returns immediately, without waiting for a click. The result is read through ClientTargetResponse after WaitForClientTargetResponse or ClientTargetResponsePresent. Stopping a running procedure removes the scope belonging to it in the nearest frame. If another request has already replaced the cursor, canceling it is not affected. One client interface crosshair cannot be used simultaneously for two independent manual selections. Do not start a new request until the previous one has been processed.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

The `RequestClientTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `ReleaseObjectSelection` are called.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestClientTarget`.

Result of the external command: Unit - no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Select an item or character

```vb
# Select an item or character
#
# Opens a local crosshair for manually selecting an item or character.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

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
# Opens a local crosshair for manually selecting an item or character.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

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
# Opens a local crosshair for manually selecting an item or character.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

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

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
