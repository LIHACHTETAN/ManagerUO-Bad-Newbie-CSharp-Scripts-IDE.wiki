# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Waits for the active target cursor to appear within the timeout.

## Exact syntax

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Parameters

- `MaxWaitTimeMS` — Maximum wait in milliseconds. Zero and negative values ​​give one immediate check; It's not an endless wait.

## Returns

Integer 1 — the cursor was active during verification; 0 - timeout without cursor. The local callback sight also satisfies this test. This is not a confirmation of the use of the prepared WaitTarget: the automatic response may already use up the cursor before checking.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The check is performed with pauses of up to 25 ms in the script thread and can be interrupted by stopping it.
- The method itself does not create a crosshair or select a target.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Waits for the active target cursor to appear within the timeout.

Registered forms:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

The check is performed with pauses of up to 25 ms in the script thread and can be interrupted by stopping it.

Tested fragment C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The method itself does not create a crosshair or select a target.

Tested fragment C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitUntilTargeting`.

Integer 1 — the cursor was active during verification; 0 - timeout without cursor. The local callback sight also satisfies this test. This is not a confirmation of the use of the prepared WaitTarget: the automatic response may already use up the cursor before checking.


## Examples

### Expect skill sight

```vb
# Expect skill sight
#
# Waits for the active target cursor to appear within the timeout.
#
# Integer 1 — the cursor was active during testing; 0 - timeout without cursor. Local
# The callback sight also satisfies this test. This is not proof of use
# prepared by WaitTarget: the automatic response may already use up the cursor before checking.

SUB Main()
    # MaxWaitTimeMS=3000, then self is selected.
    # WaitTargetSelf is not preset: this example answers explicitly.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Parameter and execution notes:**

- MaxWaitTimeMS=3000, then self is selected.
- WaitTargetSelf is not preset: this example answers explicitly.

### One check

```vb
# One check
#
# Waits for the active target cursor to appear within the timeout.
#
# Integer 1 — the cursor was active during testing; 0 - timeout without cursor. Local
# The callback sight also satisfies this test. This is not proof of use
# prepared by WaitTarget: the automatic response may already use up the cursor before checking.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 or 0; There is no long pause.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Parameter and execution notes:**

- MaxWaitTimeMS=0.
- ready - 1 or 0; There is no long pause.

### Handle timeout

```vb
# Handle timeout
#
# Waits for the active target cursor to appear within the timeout.
#
# Integer 1 — the cursor was active during testing; 0 - timeout without cursor. Local
# The callback sight also satisfies this test. This is not proof of use
# prepared by WaitTarget: the automatic response may already use up the cursor before checking.

SUB Main()
    # 500 - half a second.
    # The absence of a sight may mean a failure of the action or its automatic processing: check
    # gaming magazine.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Parameter and execution notes:**

- 500 - half a second.
- The absence of a sight may mean that the action has failed or is being processed automatically: check the game log.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
