# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the presence of the current group based on the client's Party status.

## Exact syntax

```text
UO.InParty() -> Integer
```

## Parameters

No parameters.

## Returns

Integer 1 — in Party a non-zero leader serial is known. Integer 0 - there is no leader. This is not the number of participants or the index of your own character in the list.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- This client checks for Party.Leader, not just the number of non-empty list lines. If the invitation is accepted, the status will change after the server update.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the presence of the current group based on the client's Party status.

Registered forms:
```text
UO.InParty() -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. InParty

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `InParty`.

Integer 1 — in Party a non-zero leader serial is known. Integer 0 - there is no leader. This is not the number of participants or the index of your own character in the list.


## Examples

### Branch script based on group availability

```vb
# Branch script based on group availability
#
# Checks the presence of the current group based on the client's Party status.
#
# Integer 1 — in Party a non-zero leader serial is known. Integer 0 - there is no leader. This is not a number
# participants and not the index of your own character in the list.

SUB Main()
    # There are no arguments. The current character's group is checked.
    # The team does not create a group and does not accept the invitation.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no arguments. The current character's group is checked.
- The team does not create a group and does not accept the invitation.

### Save state once

```vb
# Save state once
#
# Checks the presence of the current group based on the client's Party status.
#
# Integer 1 — in Party a non-zero leader serial is known. Integer 0 - there is no leader. This is not a number
# participants and not the index of your own character in the list.

SUB Main()
    # inParty — numeric Boolean, not the number of participants.
    # Reusing a variable does not reread the changed group.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**Parameter and execution notes:**

- inParty — numeric Boolean, not the number of participants.
- Reusing a variable does not reread the changed group.

### Wait for the update no more than a few checks

```vb
# Wait for the update no more than a few checks
#
# Checks the presence of the current group based on the client's Party status.
#
# Integer 1 — in Party a non-zero leader serial is known. Integer 0 - there is no leader. This is not a number
# participants and not the index of your own character in the list.

SUB Main()
    # No more than 10 pauses over 200 ms; The cycle is limited to approximately two seconds plus command execution.
    # Waiting does not send invitations or guarantee membership in the group.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**Parameter and execution notes:**

- No more than 10 pauses over 200 ms; The cycle is limited to approximately two seconds plus command execution.
- Waiting does not send invitations or guarantee membership in the group.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
