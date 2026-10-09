# UO.Online

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether the current session has entered the game world and its game connection is open. Use it before a character action or while waiting for login.

## Exact syntax

```text
UO.Online() -> Integer
```

## Parameters

No parameters.

## Returns

Integer. 1 requires a player, loaded map and active game socket together; otherwise 0. An open client window, character list or TCP socket during login is not enough. Integer Boolean: 1 = TRUE, 0 = FALSE. Compare with numbers or unquoted logical constants.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- No parameters: do not pass serial, type, character name or IP. UO.Online(), UO.Connected() and UO.IsOnline() check the same condition. They refer to this session owner, not another manager profile.
- Reads local state only. Does not ping, connect, resume scripts or test internet reachability. The connection can change after reading; 1 does not guarantee the next action succeeds.
- WAIT takes milliseconds. Automatic disconnect pause and manual pause delay these examples: timeout checks continue only when execution resumes. These getters neither resume scripts nor enable reconnect.

### Internal functions: from call to result

These are actual internal C# stages. ReadState is a fully defined helper in the example, not an undocumented built-in command.

#### 1. RegisterCharacterGetterAliases

Registration binds the three names to IsOnline. The internal AddInteger declares an integer getter without an object argument.

No parameters: do not pass serial, type, character name or IP. UO.Online(), UO.Connected() and UO.IsOnline() check the same condition. They refer to this session owner, not another manager profile.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. IsOnline

IsOnline evaluates World.InGame && NetClient.Socket.IsConnected on the session thread. World.InGame requires Player and Map. The result becomes 1 or 0.

Invoke reads on the game thread; a worker waits for the manager to process the request. Script cancellation interrupts that wait. No extra delay or network query is added.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsOnline`.

Reads local state only. Does not ping, connect, resume scripts or test internet reachability. The connection can change after reading; 1 does not guarantee the next action succeeds.


## Examples

### Do not use a game skill offline

```vb
# Do not use a game skill offline
#
# Checks whether the current session has entered the game world and its game connection is open.
# Use it before a character action or while waiting for login.
#
# Integer. 1 requires a player, loaded map and active game socket together; otherwise 0. An open
# client window, character list or TCP socket during login is not enough. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Compare with numbers or unquoted logical constants.

SUB Main()
    # FALSE equals 0. RETURN leaves Main before UseSkill. Hiding is UseSkill’s only argument, the
    # skill name. With 1, it merely requests the skill; the character and server determine success.
    # Reads local state only. Does not ping, connect, resume scripts or test internet reachability.
    # The connection can change after reading; 1 does not guarantee the next action succeeds.

    If UO.Online() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**Parameter and execution notes:**

- FALSE equals 0. RETURN leaves Main before UseSkill. Hiding is UseSkill’s only argument, the skill name. With 1, it merely requests the skill; the character and server determine success.
- Reads local state only. Does not ping, connect, resume scripts or test internet reachability. The connection can change after reading; 1 does not guarantee the next action succeeds.

### Request connection when offline

```vb
# Request connection when offline
#
# Checks whether the current session has entered the game world and its game connection is open.
# Use it before a character action or while waiting for login.
#
# Integer. 1 requires a player, loaded map and active game socket together; otherwise 0. An open
# client window, character list or TCP socket during login is not enough. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Compare with numbers or unquoted logical constants.

SUB Main()
    # Comparing with 0 checks connection status, not the automatic reconnect setting. Connect
    # without arguments uses saved settings and does not wait for login. A repeated request during
    # an existing login should not create another session.
    # Reads local state only. Does not ping, connect, resume scripts or test internet reachability.
    # The connection can change after reading; 1 does not guarantee the next action succeeds.

    If UO.Online() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Parameter and execution notes:**

- Comparing with 0 checks connection status, not the automatic reconnect setting. Connect without arguments uses saved settings and does not wait for login. A repeated request during an existing login should not create another session.
- Reads local state only. Does not ping, connect, resume scripts or test internet reachability. The connection can change after reading; 1 does not guarantee the next action succeeds.

### Wait for the world with a time budget

```vb
# Wait for the world with a time budget
#
# Checks whether the current session has entered the game world and its game connection is open.
# Use it before a character action or while waiting for login.
#
# Integer. 1 requires a player, loaded map and active game socket together; otherwise 0. An open
# client window, character list or TCP socket during login is not enough. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Compare with numbers or unquoted logical constants.

SUB Main()
    # WaitForWorld(timeoutMs) is a fully defined user helper, not a built-in command. 5000 is the
    # budget in ms; WAIT(50) is the poll interval. Negative values return FALSE; 0 accepts only an
    # already ready world. Timer measures seconds, hence multiplication by 1000. Automatic
    # disconnect pause must be disabled beforehand, otherwise Main returns. The helper does not call
    # Connect or cancel a pending login when time expires.
    # Reads local state only. Does not ping, connect, resume scripts or test internet reachability.
    # The connection can change after reading; 1 does not guarantee the next action succeeds.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Online()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**Parameter and execution notes:**

- WaitForWorld(timeoutMs) is a fully defined user helper, not a built-in command. 5000 is the budget in ms; WAIT(50) is the poll interval. Negative values return FALSE; 0 accepts only an already ready world. Timer measures seconds, hence multiplication by 1000. Automatic disconnect pause must be disabled beforehand, otherwise Main returns. The helper does not call Connect or cancel a pending login when time expires.
- Reads local state only. Does not ping, connect, resume scripts or test internet reachability. The connection can change after reading; 1 does not guarantee the next action succeeds.

---

[ru](API-UO-Online) · [en](API-UO-Online-en) · [uk](API-UO-Online-uk) · [de](API-UO-Online-de) · [fr](API-UO-Online-fr) · [it](API-UO-Online-it) · [es](API-UO-Online-es) · [zh-tw](API-UO-Online-zh-tw) · [ja](API-UO-Online-ja) · [ko](API-UO-Online-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
