# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables background following of the loaded character/NPC or movement to the point X, Y, Z. While driving, the client checks the transmitted stopping conditions; the script continues execution immediately after the call.

## Exact syntax

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## Parameters

- `target` — Serial character/NPC: Integer, hex/decimal string, lasttarget or a name previously saved via AddObject. These are not graphic/type and not coordinates. You cannot follow yourself or an object. 0 stops following. Without arguments, Follow() also stops it; the sight does not appear.
- `distance` — Tolerance for X/Y in cells: maximum |dx| and |dy|. For character Integer 1..18, default 1; the difference Z to 16 is acceptable. For point Integer 0..18, the argument is required: 0 requires exact X/Y, 2 allows stopping within two cells; Z should match exactly. An invalid value does not replace the previous behavior.
- `running` — Boolean-compatible value: true/1 - running, false/0 - walking; default true. Server speed limits, stamina, paralysis and obstacles remain. The flag does not speed up server steps.
- `stopConditions` — Optional array of stopping conditions: fourth argument for character, sixth for coordinates. Each element is an array of exactly three values ​​[field, comparison, threshold]. field and comparison - lines, threshold - Integer/Decimal; true/false (1/0) are suitable for flags. Triggering of ANY condition is terminated by Follow (OR). An empty array does not add conditions. The number of elements is not limited by fixed 3/5/10 items, but is limited by memory; Large lists are checked in chunks. Allowed fields and units are listed below; an unknown field, operator, or invalid array form causes an error before replacing the former Follow.
- `x` — Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window coordinates/gump and not serial. There is no transfer to another card.
- `y` — Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window coordinates/gump and not serial. There is no transfer to another card.
- `z` — Only forms with 5/6 arguments: integer world height -128..127. This height is required for completion, so specify Z of the available surface of the desired floor. There are no separate values ​​“any Z” or automatic height selection.

## Returns

Integer 1 (true) — the following mode has been accepted by the client, or a stop request has been completed; Integer 0 (false) - there is no suitable character loaded, the player is unavailable/dead, the target is out of sight, the distance is incorrect, or the client does not support the team. This is not the result of arrival, not serial, and not the number of steps. Allowed IF result = 1 and IF result = true. Type errors/unknown object name can cause a script error. For coordinates, 0 also means invalid X/Y/Z or tolerance. 1 means only accepting the background task; arrival and future occupancy are yet to be confirmed.

## Behavior

- Exactly one Follow mode per client: character or coordinates. A successful call again replaces the target and parameters. An unsuccessful challenge does not cancel the previous goal. To follow a character, he must already be in the loaded list Mobiles within ClientViewRange; the coordinate point may be further than the view.
- When reaching distance near the character, walking stops, but the mode remains enabled and resumes movement when the target moves away. Near the coordinate point, the task is completely completed if the tolerance X/Y and the exact tolerance Z are met. The command does not report guaranteed reachability of the route at startup.
- Follow(), Follow(0), MoverStop(), manual mouse/arrow movement, a new script route, or standard client following will stop this mode. TerminateAll/Terminate("all") also stops him. Canceling the owner script that is still running stops it Follow.
- Both modes end when the map or character changes, the player dies, or the connection is disconnected. Following the character additionally stops when the target disappears from memory/view. The appearance of a target later does not automatically trigger the mode: a new Follow is needed.
- Closing IDE does not stop the mode. Normal completion of the running script leaves Follow enabled. A script pause is not itself a pause for that client mode; before pausing, use Follow(0) when the movement needs to be stopped.
- Pathfinder searches in chunks on the game thread; a pending search is not restarted. Normal mobile route updates are limited to 500 ms. After rejection or a route ending without closing the gap, the first three retry delays are 1000 ms, followed by 2000, 4000 and at most 5000 ms. Player or goal X/Y/Z changes reset the failure counter; a goal change may shorten the wait to 500 ms. There is no total retry-count limit for a valid mobile target: the mode can remain active without movement, so use elapsed or stop it explicitly. A coordinate task ends on terminal route failure.
- Follow does not initiate a search for a missing target, does not teleport or open doors on its own. Steps already sent to the server may end after a stop command. In the Classic option without Basic IDE the script command is not available.
- Distance/time fields: distance — current distance to the target in cells max(abs(dx),abs(dy)); height is the absolute difference Z in world units; elapsed - milliseconds from the adoption of this Follow. distance > 12 stops when moving further than 12 cells, elapsed >= 30000 - after 30 seconds. Repeated successful Follow starts counting again.
- Your character's state: self.hp / self.mana / self.stam - current values; self.hppercent / self.manapercent / self.stampercent - percentages of 0..100 from the corresponding maximum. Unknown maximum (<=0) means unknown value: the condition for this characteristic does not work, and does not receive the fictitious 0.
- Logical fields of your character: self.poisoned (poisoned), self.paralyzed (paralyzed), self.hidden (hidden). Values ​​1/0. For example, self.paralyzed = true stops following when paralyzed.
- Target fields: target.dead - dead mobile, target.hidden - hidden, target.visible - visible to the client (not CheckLOS), target.hp / target.hppercent - loaded HP/interest. If HP max is unknown, the HP condition does not fire. The server can send the relative scale HP of someone else's character, so hppercent is more convenient for her.
- Additional target fields: target.notoriety - status 0..7 (0 unknown, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — numeric graphic of the body. This is not type clothing. For example, target.notoriety <> 2 stops support when Ally status is lost.
- Operators: "=", "<>", "<", "<=", ">", ">=". The equality is exact; for interest you usually need a threshold of <= or >=. The fields are case insensitive. Conditions are data, not executable by BASIC lines: arbitrary commands or function names in field are not called.
- A copy of the conditions is captured when called, including numeric thresholds. Changing the source array/variable does not update the mode; repeat Follow with the new array. A canceled mode does not itself resume when the condition is no longer met.
- Conditions are checked both during movement and when the character is already standing near the target. A regular list of up to 64 elements is checked in one game frame, the next check is not earlier than after 250 ms. The larger list contains 64 elements per frame, then a pause of 250 ms. The elapsed field may stop later than the threshold for the duration of the check/frame: it is not an accurate timer.
- Until the first check of the entire list is completed, a new route does not begin. If the condition is already met, Follow will return 1 for the accepted request, then stop at updating without the first step. Packets of steps from the previous movement may have already been sent.
- The new conditions do not disable mandatory stop reasons: loss of target/player/card/connection, player death, owner cancellation, Terminate all and manual/other movement. Script code is not executed on the game thread; Only listed local values ​​are checked.
- Coordinate forms: Follow(x,y,z,distance,running) and Follow(x,y,z,distance,running,stopConditions). The first five arguments are required. Follow(x,y,z) is not a shorthand coordinate notation: the three arguments still mean target,distance,running.
- In coordinate mode, distance in the condition means the remaining distance along X/Y to the point, height is the absolute difference from its Z; elapsed and all self.* work as usual. The target.* fields are invalid: the point does not have a HP, body, or status. Trying to pass them causes a script error until the old mode is replaced.
- Conditions are checked before the first route, during its calculation and while the character is moving. Triggering of any condition removes the task and cancels the path belonging to it. The frequency and processing of large lists is the same as following a character; steps already sent to the server may complete.
- The coordinate task ends when the point is reached or the search and movement fails/ends without reaching it. Infinite retries to an unreachable point are not triggered. The usual internal recalculations of Pathfinder in case of obstacles are preserved. Once completed, leaving the location does not resume the task.
- If Pathfinder has already sent the last steps and completed the path, but these steps are still executing/waiting for confirmation, the task continues to check the conditions. The queue of sent steps itself is not erased: it must be processed by the normal server movement and confirmation mechanism.
- The list can be assembled via List.Add into DO...LOOP or FOR, and then passed once to checks.ToArray() as the last argument of the appropriate form. There is no need to call Follow again on each iteration: this replaces the mode and resets elapsed. The number of rows is not limited to a small number, but the set of field supported is limited to the fields listed above.
- For your own calculations and AND/OR combinations, use the usual BASIC loop: LOOP UNTIL (condition1) OrElse (condition2), and for simultaneous execution - AndAlso and parentheses. LOOP only terminates the loop, so after it explicitly call UO.Follow(0), preferably on Finally. This loop and its checks exist while the script is running; the stopConditions array is checked by the client itself even after the normal completion of the script.
- After 2000 ms without player X/Y/Z progress, mobile Follow can request a fresh route to an unchanged target. This check runs only when the next attempt is due, outside a search, after both Player.Steps and the Walker queue settle, and when step cadence allows another request. Slow movement and pending acknowledgements are respected; sent steps are not erased. Coordinate Follow does not start this outer indefinite retry; its route recovery belongs to the bounded Pathfinder.
- The shared Pathfinder keeps at most 8 temporary directed X/Y/Z edge exclusions for 2000 ms, learned only from a denied translating step belonging to the active request. Turns, unknown sequences, resynchronization and stale or foreign requests do not create such a hint. New external requests and map/player context invalidation clear them. Search over loaded geometry tries another edge; this is not knowledge of every server obstacle. Without player X/Y/Z progress, at most 8 internal replans are allowed, separated by at least 40 ms. No complete route or an exhausted budget ends the route. The coordinate task then ends after sent steps settle; mobile Follow may retry after its delay.
- The controller compares its owned movement-request stamp, not merely AutoWalking: natural route completion is not treated as a foreign command. StopOwnedPath passes the saved stamp to StopAutoWalkIfRequestGeneration. A new external request ends the old Follow; stopping it does not cancel the newer foreign route.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. InjectionApiUO

The constructor registers seven forms of UO.Follow: 0..4 argument for character/stop, 5/6 for point. In 4/6 forms, checks an array of conditions.

Through IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge it transmits a request to the client and returns Integer 1 / 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

On the game thread, it checks the availability of Basic and launches the controller.

Disables the previous default following after accepting a new goal.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

Checks target and distance, remembers card, player and owner.

Replaces the previous mode only after successful verification.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder searches in chunks on the game thread; a pending search is not restarted. Normal mobile route updates are limited to 500 ms. After rejection or a route ending without closing the gap, the first three retry delays are 1000 ms, followed by 2000, 4000 and at most 5000 ms. Player or goal X/Y/Z changes reset the failure counter; a goal change may shorten the wait to 500 ms. There is no total retry-count limit for a valid mobile target: the mode can remain active without movement, so use elapsed or stop it explicitly. A coordinate task ends on terminal route failure.

After 2000 ms without player X/Y/Z progress, mobile Follow can request a fresh route to an unchanged target. This check runs only when the next attempt is due, outside a search, after both Player.Steps and the Walker queue settle, and when step cadence allows another request. Slow movement and pending acknowledgements are respected; sent steps are not erased. Coordinate Follow does not start this outer indefinite retry; its route recovery belongs to the bounded Pathfinder.

Near the target, it stops the path and waits for its next movement, maintaining the mode.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

Summons StopOwnedPath and purifies the target/owner.

The controller compares its owned movement-request stamp, not merely AutoWalking: natural route completion is not treated as a foreign command. StopOwnedPath passes the saved stamp to StopAutoWalkIfRequestGeneration. A new external request ends the old Follow; stopping it does not cancel the newer foreign route.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

On the script thread, it checks an array of strings, field names, operators, and numeric thresholds.

Creates unchangeable conditions; the error does not replace the previous mode.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

Before planning the movement, it checks no more than 64 conditions per frame; after a complete pass, waits for 250 ms.

The first match calls Stop; large lists are not processed entirely in one frame.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

Checks coordinates, tolerance, player condition and compatibility of conditions; saves a point on the current map.

Returns a sign of acceptance of the task; this is not yet arrival at the point.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

Checks conditions before planning and during active travel. Transmits Pathfinder exact Z and tolerance X/Y.

When a path is reached, stopped, or fails, it clears the task; the track number protects the new movement.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

Increments _failedPlans up to 32, a counter bound rather than a retry limit. Uses 1000 ms for the first three failures, then 2000, 4000 and 5000 ms. Stores _nextPlan = now + delay; does not search or send a step itself.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

Receives the saved StepInfo before the queue is cleared. Only a denied translating step of the current request and same player/map adds a directed XYZ edge to the at-most-8-entry list for 2000 ms. Marks _replanRequested when AutoWalking; search and step sending happen later.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

Rejects a missing player or 8 attempts without player X/Y/Z progress. Keeps the goal/rules, resets search, updates the start, increments the counter and delays the next replan by at least 40 ms. true accepts a chunked search rather than proving a full route; false rejects rebuilding or synchronous search.

true accepts a chunked search rather than proving a full route; false rejects rebuilding or synchronous search.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

No new threads or wait loops are created for each Follow. The controller is updated along with the script manager, regardless of the open IDE window.


## Examples

### Run after the last target

```vb
SUB Main()
    # First, select the character/NPC with a normal game target.
    VAR leader = UO.GetSerial("lasttarget")
    # Only target: distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Parameter and execution notes:**

- leader - serial of the last target. The unit confirms acceptance of the regime, not arrival. After END SUB the mode continues to work until the target stops/loss.

### Walk for three squares, then stop

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader, distance=3 cells, running=false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # The script is free to do other work. Here we wait for 10 seconds.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT is measured in milliseconds. Follow(0) turns off the general following mode; subsequent movements of the target no longer cause movement.

### Limit the travel time and guarantee to turn it off

```vb
SUB Main()
    # The name leader is previously stored through AddObject.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # We don’t re-release Follow in a cycle - the mode is already observing the target.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # Without arguments - stop. This is not choosing a new goal.
        UO.Follow()
    END TRY
END SUB
```

**Parameter and execution notes:**

- distance=2, running=true; maximum 20 expectations for 500 ms. Exists checks for the presence of an object, but not for the reachability of the path. FINALLY stops mode on normal exit/error; emergency owner cancellation is additionally handled by the client.

### Stop by distance, your HP or time

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # Three conditions: indices 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 here is the tracking distance, not the limit 12 is higher.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # The script ends, the client continues support and checks.
END SUB
```

**Parameter and execution notes:**

- Stopping for ANY condition: the target is further than 12 cells OR our HP is not more than 40% OR 30 seconds have passed. This is not AND. StopWhen is given in full, it can be moved to Include. One means acceptance, not arrival.

### Add conditions via a list without a predefined size

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # You can add checks.Add(...) for other conditions/thresholds.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**Parameter and execution notes:**

- We stop if the target has disappeared/died/is no longer Ally, there is no more than 5 stamina left, or the difference in Z has exceeded 16. false means to walk. ToArray passes a list of condition lines; the size is not specified in advance. If the target is no longer Ally, movement will not begin.

### Follow until approaching, then turn off mode completely

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # The regular Follow near the target remains active. Condition distance<=3
    # completely turns off the mode: we no longer follow the target’s further departure.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**Parameter and execution notes:**

- Maintained distance 1, stopping condition <=3; checking every 250 ms may notice the achievement with a delay. The 15000 ms timeout does not allow support indefinitely. Returning Follow still means acceptance, not reaching three squares.

### Collect conditions in DO ... LOOP: stop at status 5 or 6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # Edit the list: there are two statuses here, but you can add others.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # We add conditions of another type to the constructed list.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # One call sets the entire list, not just the last line.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Parameter and execution notes:**

- DO WHILE collects a separate condition for each element of statuses. Stop at status 5 OR 6, own HP <=40% OR after 30000 ms. An empty statuses will skip the loop, but the next two conditions will remain. Add new lines up to Follow; a subsequent change to List does not change the already installed copy. For background checks, the loop body does not need to be repeated.

### Own expressions in LOOP UNTIL and a mandatory stop in Finally

```vb
FUNCTION StopEscort(leader, startedAt)
    # Script function, not field string stopConditions.
    # HP here is in health units, not as a percentage.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # Milliseconds; not UO.Timer().
    # We also check before the first step/waiting.
    # GetSerial returns the hex string, so we compare it with string zero.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # We do not poll the game continuously without waiting.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # Exiting LOOP does not in itself turn off background following.
        UO.Follow(0)
    END TRY
END SUB
```

**Parameter and execution notes:**

- StopEscort(leader, startedAt) returns Boolean-compatible 1/0: the target is further than 12 cells OR its own HP <=30 OR 30 seconds have passed. Add OrElse (another_condition); for a mandatory combination of two checks, use (conditionA AndAlso conditionB). Unknown HP can be read as 0; the example then refuses to start. While the script is running, it checks expressions approximately every 250 ms; pausing the script pauses these checks. Finally sends a stop on normal exit/error; Owner cancellation is additionally tracked by the client. If the target has disappeared and the client has already stopped Follow, this cycle will end according to its conditions, no later than the timeout check. To work after END SUB, use the fourth argument as in the previous examples.

### Run to the exact X, Y, Z

```vb
SUB Main()
    # Replace the coordinates and Z with an accessible point on your map.
    # distance=0: exact X/Y; running=true: running.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**Parameter and execution notes:**

- Five arguments: X=1445, Y=1690, Z=0, tolerance X/Y=0, run. Return of 1 indicates acceptance and not completed arrival. Once there, the task will turn off completely. To manually stop early, call UO.Follow(0).

### To the point with a stop according to your HP, paralysis or time

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # One challenge: point, admission two cells, run, the entire array of conditions.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB does not disable client checks during travel.
END SUB
```

**Parameter and execution notes:**

- At HP <=40%, paralysis, or after 30 seconds, the client stops the current path. Otherwise, the task will end within two cells X/Y from (1445,1690), strictly at Z=0. Checks continue both during pathfinding and while moving; This is not a one-time check before the start. target.* does not apply here.

### Go to the point, but end the escort three cells before it

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Custom Function: Creates a single condition row.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # The point is ten cells east of the current position.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**Parameter and execution notes:**

- distance=0 in the call specifies an exact arrival, but the condition distance<=3 terminates the task earlier, when the next check notices such a distance. false means walking. The difference Z>16 or 20000 ms also stops the task. Direction does not guarantee passability; replace the offset with your route point.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
