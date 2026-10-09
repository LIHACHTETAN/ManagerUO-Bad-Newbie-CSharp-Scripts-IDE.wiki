# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Cancels the active cursor and clears prepared crosshair responses.

## Exact syntax

```text
UO.CancelTarget() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- Replies already sent to the server are not recalled.
- Local callback scope is cancelled; For an active server target, a target cancellation is sent.
- The queue is common to the client: its clearing applies to the prepared responses of all procedures.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. CancelTarget

Cancels the active cursor and clears prepared crosshair responses. Error branches throw NativeSubrutineException: conditions are given in the code. Replies already sent to the server are not recalled. Local callback sight gets cancelled; For an active server target, a target cancellation is sent. The queue is common to the client: its clearing applies to the prepared responses of all procedures.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CancelTarget`.

#### 2. CancelTarget

The `CancelTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetWaitTargetQueue`, `IsTargeting`, `CancelTarget` are called.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CancelTarget`.

#### 3. GetWaitTargetQueue

The `GetWaitTargetQueue` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetPendingTargetSerials` are called.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWaitTargetQueue`.

#### 4. IsTargeting

The `IsTargeting` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsTargeting`.

#### 5. CancelTarget

The `CancelTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `ClearPendingTargets` are called.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelTarget`.

Result of the external command: Unit - no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Remove preparation

```vb
# Remove preparation
#
# Cancels the active cursor and clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # There are no arguments.
    # The pending response to self is deleted.

    # There are no arguments.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- The pending response to self is deleted.

### Replace a previously prepared point

```vb
# Replace a previously prepared point
#
# Cancels the active cursor and clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # 1445/1690/0 is an example of a new point in the world.
    # Old answers are removed before setting a new goal.

    # 1445/1690/0 is an example of a new point in the world.
    UO.CancelTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- 1445/1690/0 is an example of a new point in the world.
- Old answers are removed before setting a new goal.

### Refuse after timeout

```vb
# Refuse after timeout
#
# Cancels the active cursor and clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # WAIT=1000 ms is a limitation of this example.
    # The remaining queue is checked, not the success of the skill. If there is no server crosshair,
    # the next foreign command will not receive the old response.

    # WAIT=1000 ms is a limitation of this example.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT=1000 ms is a limitation of this example.
- The remaining queue is checked, not the success of the skill. If there is no server crosshair, the next foreign command will not receive the old response.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
