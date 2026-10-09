# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Selects a shard-list entry and character for a later login. Useful when a script must reconnect as a particular character on the same account.

## Exact syntax

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## Parameters

- `ShardName` — Optional display name from the login server list, not an IP or port. Empty or omitted uses the current ShardName. Surrounding whitespace is trimmed.
- `CharName` — Optional existing account character name. Empty or omitted uses self’s name when known. A name, not a slot or serial; a nonempty name overrides the profile slot.
- `UseAtEveryConnect` — Optional flag: FALSE/0 by default selects once; TRUE/1 or another nonzero integer retains the choice for later logins in this session.

## Returns

Unit: no value. Configures a future login; does not confirm connection or character existence.

## Behavior

- In the manager, one-shot names survive failed network attempts and are consumed only after entering the world. The next connection reverts to profile settings. A persistent choice lasts until replaced or the session owner exits; the saved manager profile is not rewritten. A change during login targets the next login and is not lost when the current one finishes.
- In the standalone graphical client, the server is saved as LastServerName and the character uses LastCharacterManager. Successful login also makes that character the last used: one-shot does not automatically restore the previous character. A persistent override lasts for the process.
- Does not enable automatic reconnect or disconnect. Use SetARStatus, Connect and Disconnect separately. Names must occur in the server lists and are compared case-insensitively. Disabling automatic character entry in the manager still requires manual selection. Offline self may be unknown: supply names explicitly. Does not change account, password, IP, port or Encryption; empty values without a known current name do not clear earlier selections.

### Internal functions: from call to result

Selects a shard-list entry and character for a later login. Useful when a script must reconnect as a particular character on the same account.

#### 1. ExecuteClientApiCompatibility

Optional display name from the login server list, not an IP or port. Empty or omitted uses the current ShardName. Surrounding whitespace is trimmed. Optional existing account character name. Empty or omitted uses self’s name when known. A name, not a slot or serial; a nonempty name overrides the profile slot. Optional flag: FALSE/0 by default selects once; TRUE/1 or another nonzero integer retains the choice for later logins in this session.

Unit: no value. Configures a future login; does not confirm connection or character existence.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

In the manager, one-shot names survive failed network attempts and are consumed only after entering the world. The next connection reverts to profile settings. A persistent choice lasts until replaced or the session owner exits; the saved manager profile is not rewritten. A change during login targets the next login and is not lost when the current one finishes. In the standalone graphical client, the server is saved as LastServerName and the character uses LastCharacterManager. Successful login also makes that character the last used: one-shot does not automatically restore the previous character. A persistent override lasts for the process.

Does not enable automatic reconnect or disconnect. Use SetARStatus, Connect and Disconnect separately. Names must occur in the server lists and are compared case-insensitively. Disabling automatic character entry in the manager still requires manual selection. Offline self may be unknown: supply names explicitly. Does not change account, password, IP, port or Encryption; empty values without a known current name do not clear earlier selections.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetReconnectSelection`.

#### 3. BeginAttempt

In the manager, one-shot names survive failed network attempts and are consumed only after entering the world. The next connection reverts to profile settings. A persistent choice lasts until replaced or the session owner exits; the saved manager profile is not rewritten. A change during login targets the next login and is not lost when the current one finishes.

Optional existing account character name. Empty or omitted uses self’s name when known. A name, not a slot or serial; a nonempty name overrides the profile slot.

Project source: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; function `BeginAttempt`.

#### 4. CompleteLogin

In the manager, one-shot names survive failed network attempts and are consumed only after entering the world. The next connection reverts to profile settings. A persistent choice lasts until replaced or the session owner exits; the saved manager profile is not rewritten. A change during login targets the next login and is not lost when the current one finishes.

Unit: no value. Configures a future login; does not confirm connection or character existence.

Project source: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; function `CompleteLogin`.

Does not enable automatic reconnect or disconnect. Use SetARStatus, Connect and Disconnect separately. Names must occur in the server lists and are compared case-insensitively. Disabling automatic character entry in the manager still requires manual selection. Offline self may be unknown: supply names explicitly. Does not change account, password, IP, port or Encryption; empty values without a known current name do not clear earlier selections.


## Examples

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# Selects a shard-list entry and character for a later login. Useful when a script must
# reconnect as a particular character on the same account.
#
# Unit: no value. Configures a future login; does not confirm connection or character existence.

SUB Main()
    # The first example requires an online session. Empty strings select current names; TRUE retains
    # them and SetARStatus(TRUE) enables automatic reconnect. It does not reconnect immediately.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**Parameter and execution notes:**

- The first example requires an online session. Empty strings select current names; TRUE retains them and SetARStatus(TRUE) enables automatic reconnect. It does not reconnect immediately.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# Selects a shard-list entry and character for a later login. Useful when a script must
# reconnect as a particular character on the same account.
#
# Unit: no value. Configures a future login; does not confirm connection or character existence.

SUB Main()
    # The second example selects Example Character only if present in the actual
    # GetCharsListForShard array. Indexing starts at 0; LCase compares names without case. FALSE
    # applies to one successful login, then automatic reconnect is enabled and Disconnect is
    # requested. Replace the name. A missing name leaves the connection intact. Automatic pause may
    # delay RETURN until reconnection.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**Parameter and execution notes:**

- The second example selects Example Character only if present in the actual GetCharsListForShard array. Indexing starts at 0; LCase compares names without case. FALSE applies to one successful login, then automatic reconnect is enabled and Disconnect is requested. Replace the name. A missing name leaves the connection intact. Automatic pause may delay RETURN until reconnection.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# Selects a shard-list entry and character for a later login. Useful when a script must
# reconnect as a particular character on the same account.
#
# Unit: no value. Configures a future login; does not confirm connection or character existence.

SUB Main()
    # Run the third example in an executing offline script. Replace Example Shard and Example
    # Character with real names. TRUE retains the selection; FALSE in SetARStatus disables automatic
    # retries; Connect requests one login using saved credentials. It does not wait for the world.
    # An automatically paused script cannot reach these statements until resumed.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**Parameter and execution notes:**

- Run the third example in an executing offline script. Replace Example Shard and Example Character with real names. TRUE retains the selection; FALSE in SetARStatus disables automatic retries; Connect requests one login using saved credentials. It does not wait for the world. An automatically paused script cannot reach these statements until resumed.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
