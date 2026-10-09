# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks for an active target selection cursor in the client.

## Exact syntax

```text
UO.TargetPresent() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 — TargetManager.IsTargeting installed; 0 - there is no active cursor. The local callback sight is also taken into account. This is not serial or the queue state WaitTarget.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Reads the state once; does not wait for the cursor to appear.
- To wait for a server crosshair after a game action, use WaitForTarget. For the local result ClientRequest* - WaitForClientTargetResponse.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks for an active target selection cursor in the client.

Registered forms:
```text
UO.TargetPresent() -> Any
```

Reads the state once; does not wait for the cursor to appear.

Tested fragment C#:
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

To wait for a server crosshair after a game action, use WaitForTarget. For the local result ClientRequest* - WaitForClientTargetResponse.

Tested fragment C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsTargeting`.

#### 3. IsTargeting

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

To wait for a server crosshair after a game action, use WaitForTarget. For the local result ClientRequest* - WaitForClientTargetResponse.

Tested fragment C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsTargeting`.

Integer 1 — TargetManager.IsTargeting installed; 0 - there is no active cursor. The local callback sight is also taken into account. This is not serial or the queue state WaitTarget.


## Examples

### Show status

```vb
# Show status
#
# Checks for an active target selection cursor in the client.
#
# Integer 1 — TargetManager.IsTargeting installed; 0 - there is no active cursor. It is also taken into account
# local callback sight. This is not serial or the queue state WaitTarget.

SUB Main()
    # There are no arguments.
    # Outputs 1 or 0.

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- Outputs 1 or 0.

### Cancel open cursor

```vb
# Cancel open cursor
#
# Checks for an active target selection cursor in the client.
#
# Integer 1 — TargetManager.IsTargeting installed; 0 - there is no active cursor. It is also taken into account
# local callback sight. This is not serial or the queue state WaitTarget.

SUB Main()
    # The condition is checked by the active cursor.
    # CancelTarget in this client also clears prepared responses.

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Parameter and execution notes:**

- The condition is checked by the active cursor.
- CancelTarget in this client also clears prepared responses.

### After requesting a game action

```vb
# After requesting a game action
#
# Checks for an active target selection cursor in the client.
#
# Integer 1 — TargetManager.IsTargeting installed; 0 - there is no active cursor. It is also taken into account
# local callback sight. This is not serial or the queue state WaitTarget.

SUB Main()
    # UseSkill requests a skill, WaitForTarget waits until 3000 ms.
    # TargetToObject responds only to the active server target; when timeout the branch does not
    # is running.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- UseSkill requests a skill, WaitForTarget waits until 3000 ms.
- TargetToObject responds only to the active server target; If there is a timeout, the branch is not executed.

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
