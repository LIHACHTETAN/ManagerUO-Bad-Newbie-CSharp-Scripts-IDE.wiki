# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests dismounting if the character is currently mounted.

## Exact syntax

```text
UO.Dismount() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call as a separate line, do not compare the result with 1/TRUE. Check the 25 layer after the server responds.

## Behavior

- The command sends a request to use the UO (0x06) protocol object, without mouse emulation. It bypasses the common interface handler double-click: in war mode the request is not replaced by an attack.
- The state of the mount is read from layer 25. It changes after the server data; returning from the command does not confirm the completion of the landing/dismounting.
- Repeated mount/dismount requests are temporarily merged: until the layer changes, the character changes, or 5 seconds expire, a new request is not sent. This protects against duplication between scripts.
- If the character is absent, out of game or for a dead character, the request is not sent. The final rules for ownership, availability, and seating are determined by the server.
- If layer 25 is empty, there is no query and paperdoll does not open. Utility boat item with graphic 0x3E96 does not count as a normal mount for this team.
- UO.Exec("dismount") calls the same handler and uses the same replay protection. You cannot pass parameters in the dismount line: an extra argument causes an error and does not send the request.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Branch Dismount calls the dedicated method bridge.Dismount.

The common UseObject/GameActions.DoubleClick is not used.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

Transfers a request for a game stream to the general BasicMountController.

The controller checks for the player, layer, target, and pending previous request.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

For a valid request, remembers the character/current layer and time.

Passes serial to Send_DoubleClick - the name of the 0x06 package function. The layer itself does not change.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

The wait example below is time-limited and tests an observable state; the server may fail.


## Examples

### Request dismounting

```vb
# Request dismounting
#
# Requests dismounting if the character is currently mounted.
#
# Unit - There is no return value. Call as a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # There are no parameters. There is no return value either.

    # If the 25 layer is empty, the command does not send anything.
    UO.Dismount()
END SUB
```

**Parameter and execution notes:**

- There are no parameters. There is no return value either.

### Check availability of mount item before request

```vb
# Check availability of mount item before request
#
# Requests dismounting if the character is currently mounted.
#
# Unit - There is no return value. Call as a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # ridden - ID of the layer item, not the target for calling Mount again. Dismount takes zero
    # arguments.

    # ridden - ID of the layer item, not the target for calling Mount again. Dismount takes zero arguments.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**Parameter and execution notes:**

- ridden - ID of the layer item, not the target for calling Mount again. Dismount takes zero arguments.

### Complete empty layer wait function

```vb
# Complete empty layer wait function
#
# Requests dismounting if the character is currently mounted.
#
# Unit - There is no return value. Call as a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # Helper returns TRUE if the layer is already empty or became empty within the expectation. It
    # sends no more than one request.
    # This is a check of the client state after the server response, not the return value of
    # UO.Dismount.

    # Helper returns TRUE if the layer is already empty or became empty within the expectation. It sends no more than one request.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Parameter and execution notes:**

- Helper returns TRUE if the layer is already empty or became empty within the expectation. It sends no more than one request.
- This is a check of the client state after the server response, not the return value of UO.Dismount.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
