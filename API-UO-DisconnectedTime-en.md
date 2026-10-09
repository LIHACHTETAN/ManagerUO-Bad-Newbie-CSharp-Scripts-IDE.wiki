# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the calendar timestamp of the last game disconnection. Use it to diagnose a loss or estimate a completed connection duration, not to count login attempts.

## Exact syntax

```text
UO.DisconnectedTime() -> Any
```

## Parameters

No parameters.

## Returns

Decimal days since 1899-12-30, including a fractional day. After a loss it records when the client observed disconnection; before any loss it is the session owner creation time. Not an offline flag or milliseconds.

## Behavior

- No arguments. All scripts in one session owner share the history: late starts, pauses and closing IDE do not change it. A new owner process starts new history; this is not a log of every connection.
- A failed login without entering the world is not a successful connection. Repeated offline checks do not change the loss time. Use UO.Connected() for current status, not a nonzero date.
- Timestamps use the computer’s local clock. Multiply their difference by 86400 for calendar seconds; clock or time-zone changes can distort it. Use monotonic Timer() for deadlines. Separate calls are not one atomic snapshot; a timestamp is not a unique connection ID.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Internal functions: from call to result

Actual internal C# stages. User functions below are fully defined in the examples.

#### 1. EnterWorld

EnterWorld records successful entry; Update detects transport loss; Clear records exit before clearing world data, retaining the history.

No arguments. All scripts in one session owner share the history: late starts, pauses and closing IDE do not change it. A new owner process starts new history; this is not a log of every connection.

Project source: `src/ClassicUO.Client/Network/PacketHandlers.cs`; function `EnterWorld`.

#### 2. Update

EnterWorld records successful entry; Update detects transport loss; Clear records exit before clearing world data, retaining the history.

No arguments. All scripts in one session owner share the history: late starts, pauses and closing IDE do not change it. A new owner process starts new history; this is not a log of every connection.

Project source: `src/ClassicUO.Client/Game/World.cs`; function `Update`.

#### 3. Clear

EnterWorld records successful entry; Update detects transport loss; Clear records exit before clearing world data, retaining the history.

A failed login without entering the world is not a successful connection. Repeated offline checks do not change the loss time. Use UO.Connected() for current status, not a nonzero date.

Project source: `src/ClassicUO.Client/Game/World.cs`; function `Clear`.

#### 4. Observe

Observe changes a date only on an online/offline transition. The constructor initializes the loss date and leaves the login date empty.

A failed login without entering the world is not a successful connection. Repeated offline checks do not change the loss time. Use UO.Connected() for current status, not a nonzero date.

Project source: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; function `Observe`.

#### 5. GetConnectionTimes

The bridge reads both dates on the session thread. Runtime uses this history instead of stale restored script state and converts DateTime with ToOADate.

No arguments. All scripts in one session owner share the history: late starts, pauses and closing IDE do not change it. A new owner process starts new history; this is not a log of every connection.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetConnectionTimes`.

#### 6. UpdateConnectionState

The bridge reads both dates on the session thread. Runtime uses this history instead of stale restored script state and converts DateTime with ToOADate.

Decimal days since 1899-12-30, including a fractional day. After a loss it records when the client observed disconnection; before any loss it is the session owner creation time. Not an offline flag or milliseconds.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UpdateConnectionState`.

Timestamps use the computer’s local clock. Multiply their difference by 86400 for calendar seconds; clock or time-zone changes can distort it. Use monotonic Timer() for deadlines. Separate calls are not one atomic snapshot; a timestamp is not a unique connection ID.


## Examples

### Estimate a completed connection duration

```vb
# Estimate a completed connection duration
#
# Returns the calendar timestamp of the last game disconnection. Use it to diagnose a loss or
# estimate a completed connection duration, not to count login attempts.
#
# Decimal days since 1899-12-30, including a fractional day. After a loss it records when the
# client observed disconnection; before any loss it is the session owner creation time. Not an
# offline flag or milliseconds.

SUB Main()
    # CompletedConnectionSeconds() returns seconds or -1 if no completed connection exists or login
    # changed between reads. 86400 is seconds per day. It uses only the latest login/loss pair, not
    # accumulated session history.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**Parameter and execution notes:**

- CompletedConnectionSeconds() returns seconds or -1 if no completed connection exists or login changed between reads. 86400 is seconds per day. It uses only the latest login/loss pair, not accumulated session history.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Request login after a short offline wait

```vb
# Request login after a short offline wait
#
# Returns the calendar timestamp of the last game disconnection. Use it to diagnose a loss or
# estimate a completed connection duration, not to count login attempts.
#
# Decimal days since 1899-12-30, including a fractional day. After a loss it records when the
# client observed disconnection; before any loss it is the session owner creation time. Not an
# offline flag or milliseconds.

SUB Main()
    # This controller exits if automatic disconnect pause is enabled; disable that setting
    # beforehand to execute offline. After WAIT(1000), it rechecks offline status and the same loss
    # timestamp. Connect does not guarantee success or replace the reconnect setting.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**Parameter and execution notes:**

- This controller exits if automatic disconnect pause is enabled; disable that setting beforehand to execute offline. After WAIT(1000), it rechecks offline status and the same loss timestamp. Connect does not guarantee success or replace the reconnect setting.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Notice a loss between checks

```vb
# Notice a loss between checks
#
# Returns the calendar timestamp of the last game disconnection. Use it to diagnose a loss or
# estimate a completed connection duration, not to count login attempts.
#
# Decimal days since 1899-12-30, including a fractional day. After a loss it records when the
# client observed disconnection; before any loss it is the session owner creation time. Not an
# offline flag or milliseconds.

SUB Main()
    # Comparing previousLoss detects a loss even after a subsequent login. The 30-second observation
    # budget applies while execution can proceed; WAIT(250) yields between checks. Several losses
    # may produce a single notification.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Parameter and execution notes:**

- Comparing previousLoss detects a loss even after a subsequent login. The 30-second observation budget applies while execution can proceed; WAIT(250) yields between checks. Several losses may produce a single notification.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
