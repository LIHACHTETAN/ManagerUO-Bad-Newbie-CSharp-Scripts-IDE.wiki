# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the calendar timestamp of the last successful entry into the game world. Use it to detect a changed connection after a wait or script pause before continuing a batch.

## Exact syntax

```text
UO.ConnectedTime() -> Any
```

## Parameters

No parameters.

## Returns

Decimal days since 1899-12-30; the fractional part is time of day (OLE Automation date). 0 means this session owner has never entered the world. The last login timestamp remains after disconnect. Not Boolean or elapsed seconds.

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

Decimal days since 1899-12-30; the fractional part is time of day (OLE Automation date). 0 means this session owner has never entered the world. The last login timestamp remains after disconnect. Not Boolean or elapsed seconds.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UpdateConnectionState`.

Timestamps use the computer’s local clock. Multiply their difference by 86400 for calendar seconds; clock or time-zone changes can distort it. Use monotonic Timer() for deadlines. Separate calls are not one atomic snapshot; a timestamp is not a unique connection ID.


## Examples

### Request the very first login

```vb
# Request the very first login
#
# Returns the calendar timestamp of the last successful entry into the game world. Use it to
# detect a changed connection after a wait or script pause before continuing a batch.
#
# Decimal days since 1899-12-30; the fractional part is time of day (OLE Automation date). 0
# means this session owner has never entered the world. The last login timestamp remains after
# disconnect. Not Boolean or elapsed seconds.

SUB Main()
    # 0 tests for no login in this owner process. Connect only requests login using the saved
    # profile. This example deliberately does not reconnect a previously completed connection.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Parameter and execution notes:**

- 0 tests for no login in this owner process. Connect only requests login using the saved profile. This example deliberately does not reconnect a previously completed connection.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Cancel a queued target after a new login

```vb
# Cancel a queued target after a new login
#
# Returns the calendar timestamp of the last successful entry into the game world. Use it to
# detect a changed connection after a wait or script pause before continuing a batch.
#
# Decimal days since 1899-12-30; the fractional part is time of day (OLE Automation date). 0
# means this session owner has never entered the world. The last login timestamp remains after
# disconnect. Not Boolean or elapsed seconds.

SUB Main()
    # 30.0 is the Timer observation budget in seconds; 250 is the WAIT interval in ms. A changed
    # login timestamp triggers CancelWaitTarget to clear the old queued target. Without a new login
    # the loop ends without that action.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Parameter and execution notes:**

- 30.0 is the Timer observation budget in seconds; 250 is the WAIT interval in ms. A changed login timestamp triggers CancelWaitTarget to clear the old queued target. Without a new login the loop ends without that action.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Check the connection before continuing

```vb
# Check the connection before continuing
#
# Returns the calendar timestamp of the last successful entry into the game world. Use it to
# detect a changed connection after a wait or script pause before continuing a batch.
#
# Decimal days since 1899-12-30; the fractional part is time of day (OLE Automation date). 0
# means this session owner has never entered the world. The last login timestamp remains after
# disconnect. Not Boolean or elapsed seconds.

SUB Main()
    # SameConnection(login) returns Boolean. Save the timestamp, wait 500 ms, then prevent
    # continuation if offline or the login changed. This is a recheck, not a promise of future
    # server availability.
    # WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples:
    # timeout checks continue only when execution resumes. These getters neither resume scripts nor
    # enable reconnect.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**Parameter and execution notes:**

- SameConnection(login) returns Boolean. Save the timestamp, wait 500 ms, then prevent continuation if offline or the login changed. This is a recheck, not a promise of future server availability.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
