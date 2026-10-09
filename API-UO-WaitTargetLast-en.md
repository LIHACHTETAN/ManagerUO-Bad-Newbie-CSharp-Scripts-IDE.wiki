# UO.WaitTargetLast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares a response to the next server target via the alias lasttarget.

## Exact syntax

```text
UO.WaitTargetLast() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitTargetLast

Prepares a response to the next server target via the alias lasttarget.

Registered forms:
```text
UO.WaitTargetLast() -> Unit
```

The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.

Tested fragment C#:
```csharp
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetLast`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Prepare the target

```vb
# Prepare the target
#
# Prepares a response to the next server target via the alias lasttarget.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # There are no arguments; lasttarget is used.
    # The command does not open the sight and perform the action itself.

    UO.WaitTargetLast()
END SUB
```

**Parameter and execution notes:**

- There are no arguments; lasttarget is used.
- The command does not open the sight and perform the action itself.

### Check the presence of the selected object

```vb
# Check the presence of the selected object
#
# Prepares a response to the next server target via the alias lasttarget.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # lasttarget must resolve to the loaded character for this skill.
    # The Exists check eliminates the unknown object; selecting object type and skill validity
    # remain script conditions.

    IF UO.Exists('lasttarget') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetLast()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**Parameter and execution notes:**

- lasttarget must resolve to the loaded character for this skill.
- The Exists check eliminates the unknown object; the choice of object type and skill validity remain script conditions.

### Cancel a prepared target

```vb
# Cancel a prepared target
#
# Prepares a response to the next server target via the alias lasttarget.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # IsWaitTargetActive checks the response queue.
    # CancelWaitTarget removes preparation without closing the already open custom scope.

    UO.WaitTargetLast()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Parameter and execution notes:**

- IsWaitTargetActive checks the response queue.
- CancelWaitTarget removes preparation without closing the already open custom scope.

---

[ru](API-UO-WaitTargetLast) · [en](API-UO-WaitTargetLast-en) · [uk](API-UO-WaitTargetLast-uk) · [de](API-UO-WaitTargetLast-de) · [fr](API-UO-WaitTargetLast-fr) · [it](API-UO-WaitTargetLast-it) · [es](API-UO-WaitTargetLast-es) · [zh-tw](API-UO-WaitTargetLast-zh-tw) · [ja](API-UO-WaitTargetLast-ja) · [ko](API-UO-WaitTargetLast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
