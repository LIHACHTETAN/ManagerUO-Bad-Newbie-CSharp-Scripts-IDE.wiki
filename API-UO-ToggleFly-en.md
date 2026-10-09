# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests to switch the flight of its own Gargoyle: from ground to flight, from flight to ground. This is an action, and UO.Flying() only checks the state. The command will be useful before a route that requires a certain mode.

## Exact syntax

```text
UO.ToggleFly() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. This is not TRUE/FALSE or a server confirmation. Check the actual result using UO.Flying() after processing the server response.

## Behavior

- The only form is UO.ToggleFly(), without ID, coordinates and parameter TRUE/FALSE. Relates to your character; the flight of another mobile cannot be changed.
- Sends the request 0xBF with the subcommand 0x0032. The call itself does not check race, protocol version, server permissions, or current mode; choose it for your own Gargoyle on a server with flight support.
- The server may fail, and the status update comes later. Do not call ToggleFly in a wait loop: calling again may cancel the previous switch. Send one request and read Flying until timeout.
- The height of Z and the flight sign are different data. UO.Flying() returns Integer 1/TRUE or 0/FALSE; FALSE is also possible if there is no character or the old protocol.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Branch togglefly calls bridge.ToggleFly.

Returns Unit immediately without waiting for mode confirmation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Via Invoke it sends on the game stream.

Does not assign new flag Flying locally.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Generates the package 0xBF / 0x0032.

Acceptance and new status are determined by the server; API does not return an acknowledgment.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight below is the complete function BASIC: checks the initial mode, sends one command and waits for the state for a limited time.


## Examples

### Enable flight if necessary and check the result

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Parameter and execution notes:**

- The example is intended for its Gargoyle on a flight-supporting server. EnsureFlight(timeoutMs) returns 1/TRUE if flight is observed, otherwise 0/FALSE. 2000 — wait limit in milliseconds; checks every 50 ms. If you are already flying, ToggleFly is not called. At most one request is sent, then the response status is checked. Script pause/scheduler delay can increase real time.

### Request boarding only during flight

```vb
SUB Main()
    # We do not change the mode if flight is already turned off or the character is missing.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- Until 40 waits for 50 ms, only one request. The Connected check prevents the shutdown from being accepted as a successful landing. Pausing the script can increase the actual time.

### Manual switch command for hotkey

```vb
SUB Main()
    # Conscious toggle: the state changes in the opposite direction.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Parameter and execution notes:**

- Assign Main to a key for one switch request. This is not EnsureFlight: pressing again during flight requests landing. A key repeat or two parallel scripts can send multiple requests; no limiter is installed here.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
