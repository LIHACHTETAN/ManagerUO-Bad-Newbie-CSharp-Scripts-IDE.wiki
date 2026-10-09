# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether prepared responses remain in the target queue.

## Exact syntax

```text
UO.IsWaitTargetActive() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 - there is an uncanceled delayed target of an object, tile or cancellation of the next sight; 0 - queue is empty. It's not having an open cursor; for cursor use TargetPresent/Targeting.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The entire client's queue is read. If several procedures are running simultaneously, the responses of each of them are taken into account.
- Zero only means there is no response pending. It does not confirm the successful use of a skill or spell on the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks whether prepared responses remain in the target queue.

Registered forms:
```text
UO.IsWaitTargetActive() -> Any
```

The entire client's queue is read. If several procedures are running simultaneously, the responses of each of them are taken into account.

Tested fragment C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Waiting

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Zero only means there is no response pending. It does not confirm the successful use of a skill or spell on the server.

Tested fragment C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Waiting`.

#### 3. GetWaitTargetQueue

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Zero only means there is no response pending. It does not confirm the successful use of a skill or spell on the server.

Tested fragment C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWaitTargetQueue`.

Integer 1 - there is an uncanceled delayed target of an object, tile or cancellation of the next sight; 0 - queue is empty. It's not having an open cursor; for cursor use TargetPresent/Targeting.


## Examples

### Check preparation

```vb
# Check preparation
#
# Checks whether prepared responses remain in the target queue.
#
# Integer 1 - there is an uncanceled delayed target of an object, tile or cancellation of the next sight; 0
# — the queue is empty. It's not having an open cursor; for cursor use
# TargetPresent/Targeting.

SUB Main()
    # After WaitTargetSelf and before the server target, 1 is expected.
    # CancelWaitTarget removes the queue; the next check will give 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**Parameter and execution notes:**

- After WaitTargetSelf and before the server target, 1 is expected.
- CancelWaitTarget removes the queue; the next check will give 0.

### Bounded to wait for response to be spent

```vb
# Bounded to wait for response to be spent
#
# Checks whether prepared responses remain in the target queue.
#
# Integer 1 - there is an uncanceled delayed target of an object, tile or cancellation of the next sight; 0
# — the queue is empty. It's not having an open cursor; for cursor use
# TargetPresent/Targeting.

SUB Main()
    # The check has no parameters. WAIT=50 ms, maximum 20 expectations.
    # If the answer remains, it is cancelled. Add a check for the result of the server action
    # separately.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Parameter and execution notes:**

- The check has no parameters. WAIT=50 ms, maximum 20 expectations.
- If the answer remains, it is cancelled. Add a check for the result of the server action separately.

### Show the difference between a burst and a sight

```vb
# Show the difference between a burst and a sight
#
# Checks whether prepared responses remain in the target queue.
#
# Integer 1 - there is an uncanceled delayed target of an object, tile or cancellation of the next sight; 0
# — the queue is empty. It's not having an open cursor; for cursor use
# TargetPresent/Targeting.

SUB Main()
    # The first line shows the deferred responses, the second - the state of the sight.
    # A queue without a cursor and a cursor without a queue are possible; these values ​​are not interchangeable.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Parameter and execution notes:**

- The first line shows the deferred responses, the second - the state of the sight.
- A queue without a cursor and a cursor without a queue are possible; these values ​​are not interchangeable.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
