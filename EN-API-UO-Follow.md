# UO.Follow

[Internal functions and their source](EN-Runtime-Movement-Internals#follow-request)

Follow applies UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners and a snapshot of SetBadLocation/SetBadObject. Approach distance 0 is valid for mobiles too; this is separate from the destination limit UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-signatures"></a>
## C# signatures

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Enables background tracking of the loaded character/NPC or movement to point X, Y, Z. During movement, the client checks the transmitted stopping conditions; the script continues execution immediately after the call.

<a name="uo-follow-parameters"></a>
## Parameters

- `target` — Character Serial/NPC: int, hex/decimal string, lasttarget or name previously saved via AddObject. This is not a graphic/type and not coordinates. You cannot follow yourself or an object. 0 stops following. Without arguments, Follow() also stops it; the sight does not appear.
- `distance` — X/Y tolerance in cells: maximum |dx| and |dy|. For character int 0..18, default 1; [UO.FollowAccuracyZ](EN-API-UO-FollowAccuracyZ) sets the allowed Z difference, which defaults to 16. For point int 0..18, the argument is required: 0 requires exact X/Y, 2 allows stopping within two cells; Z must match exactly. An invalid value does not replace the previous behavior.
- `running` — bool-compatible value: true/1 — running, false/0 — walking; default is true. Server speed limits, stamina, paralysis and obstacles remain. The flag does not speed up server steps.
- `stopConditions` — Optional array of stopping conditions: fourth argument for character, sixth for coordinates. Each element is an array of exactly three values ​​[field, comparison, threshold]. field and comparison are strings, threshold is int/double; true/false (1/0) are suitable for flags. Triggering of ANY condition is terminated by Follow (OR). An empty array does not add conditions. The number of elements is not limited to fixed 3/5/10 items, but is limited by memory; Large lists are checked in chunks. Allowed fields and units are listed below; an unknown field, operator, or invalid array form causes an error before the former Follow is replaced.
- `x` - Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window/gump coordinates and not serial. There is no transfer to another card.
- `y` - Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window/gump coordinates and not serial. There is no transfer to another card.
- `z` — Pass `"all"` as `z` to let the pathfinder accept any reachable elevation within the requested distance of X and Y. A numeric Z targets a specific elevation. The optional `height` tolerance applies to numeric Z only.

<a name="uo-follow-return-value"></a>
## Return value

int 1 (true) — the following mode has been accepted by the client, or a stop request has been completed; int 0 (false) - there is no suitable character loaded, the player is unavailable/dead, the target is out of sight, the distance is incorrect, or the client does not support the team. This is not the result of arrival, not serial, and not the number of steps. In C# use if (result != 0) or if (result == 1); result is of type int, not bool. Type errors/unknown object name can cause a script error. For coordinates, 0 also means invalid X/Y/Z or tolerance. 1 means accepting the background task only; arrival and future occupancy are yet to be confirmed.

<a name="uo-follow-behavior"></a>
## Behavior

- Exactly one Follow mode per client: character or coordinates. A successful call again replaces the target and parameters. An unsuccessful challenge does not cancel the previous goal. To follow a character, he must already be in the loaded Mobiles list within ClientViewRange; the coordinate point may be further than the view.
- When reaching distance near the character, walking stops, but the mode remains turned on and resumes movement when the target moves away. Near the fiducial point, the task completes if the X/Y tolerance and exact Z are met. The command does not report a guaranteed reachability of the route when launched.
- One call to `UO.Follow()` or `UO.Follow(0)` stops the current task. The obstacle snapshot is prepared when a route starts. Steps already sent to the server may still complete.
- Follow(), Follow(0), MoverStop(), manual mouse/arrow movement, a new script route, or standard client following will stop this mode. TerminateAll/Terminate("all") also stops it. Canceling an owner script that is still running stops it Follow.
- Changing the map or character, or dying, ends either mode. A connection loss suspends script-owned `Follow`. It can resume on the same map with the same living character if the owner script is still running and a newer movement request has not taken over. After login, the client checks for a missing ID target about every 250 ms for up to 5 seconds. Once loaded, the target must be within view range. If the target disappears while connected, call `Follow` again.
- Normal completion or cancellation of the owner script stops its `Follow`. Movement can continue when the IDE closes or the script is paused. To stop moving before pausing, call `UO.Follow(0)`.
- Pathfinder calculates the path in chunks on the game thread; an incomplete search is not restarted. For mobile, the normal route update is limited to 500 ms. After a failure or termination of a route without approach, the first three retry delays are 1000 ms, then 2000, 4000, and a maximum of 5000 ms. The bounce counter is reset when the X/Y/Z of the player or target changes; changing the target can reduce the wait to 500 ms. There is no general limit on the number of retries for an available mobile target: the mode can remain active without movement, so set it to elapsed or explicitly stop it. The coordinate task ends when the path fails completely.
- Distance/time fields: distance — current distance to the target in cells max(abs(dx),abs(dy)); height — absolute difference Z in world units; elapsed - milliseconds since accepting this Follow. distance > 12 stops when moving further than 12 cells, elapsed >= 30000 - after 30 seconds. A repeated successful Follow starts the countdown again.
- Your character's state: self.hp / self.mana / self.stam - current values; self.hppercent / self.manapercent / self.stampercent - percentages 0..100 from the corresponding maximum. Unknown maximum (<=0) means unknown value: the condition for this characteristic is not triggered, rather than receiving the fictitious 0.
- Logical fields for your character: self.poisoned (poisoned), self.paralyzed (paralyzed), self.hidden (hidden). Values ​​1/0. In the condition array Follow, the rule for the field "self.paralyzed" with the operator "=" and the value true stops following when paralyzed. This is the string name of the rule field, not the C# variable self.
- Target fields: target.dead - dead mobile, target.hidden - hidden, target.visible - visible to the client (not CheckLOS), target.hp / target.hppercent - loaded HP/percent. If HP max is unknown, the HP condition fails. The server can send the relative scale HP of someone else's character, so hppercent is more convenient for it.
- Additional target fields: target.notoriety - status 0..7 (0 unknown, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — numeric graphic of the body. These are not type clothes. For example target.notoriety != 2 stops tracking when Ally status is lost.
- A copy of the conditions is captured when called, including numeric thresholds. Changing the source array/variable does not update the mode; repeat Follow with the new array. The canceled mode does not itself resume when the condition is no longer met.
- Conditions are checked both during movement and when the character is already standing near the target. A regular list of up to 64 elements is checked in one game frame, the next check is not earlier than after 250 ms. A larger list - 64 elements per frame, then a pause 250 ms. The elapsed field may stop later than the threshold for the duration of the check/frame: it is not an accurate timer.
- Until the first check of the entire list is completed, a new route does not begin. If the condition is already met, Follow will return 1 for the accepted request, then stop at updating without the first step. Packets of steps from the previous movement may have already been sent.
- The new conditions do not disable mandatory stop reasons: loss of target/player/map, player death, owner cancellation, Terminate all, and manual/other movement. Script code is not executed on the game thread; Only listed local values ​​are checked.
- Coordinate forms: Follow(x,y,z,distance,running) and Follow(x,y,z,distance,running,stopConditions). The first five arguments are required. Follow(x,y,z) is not a shorthand for coordinates: the three arguments still mean target,distance,running.
- In coordinate mode, distance in the condition means the remaining X/Y distance to the point, height is the absolute difference from its Z; elapsed and all self.* work as usual. The target.* fields are not valid: the point has no HP, body, or status. Trying to pass them causes a script error until the old mode is replaced.
- Conditions are checked before the first route, during its calculation and while the character is moving. Triggering of any condition removes the task and cancels the path belonging to it. The frequency and processing of large lists is the same as following a character; steps already sent to the server may complete.
- The coordinate task ends when the point is reached or the search and movement fails/ends without reaching it. Infinite retries to an unreachable point are not triggered. Pathfinder's normal internal recalculations for obstacles are retained. Once completed, leaving the location does not resume the task.
- If Pathfinder has already sent the last steps and completed the path, but those steps are still executing/waiting for confirmation, the task continues to check conditions. The queue of sent steps itself is not erased: it must be processed by the normal server movement and confirmation mechanism.
- The list can be assembled via List.Add at DO ... end of loop or FOR and then passed once to checks.ToArray() as the last argument of the appropriate form. There is no need to call Follow again on each iteration: this replaces the mode and resets elapsed. The number of rows is not limited to a small number, but the set of supported fields is limited to the fields listed above.
- After 2000 ms without changing the player's X/Y/Z, mobile-Follow can re-request the path to the stationary target. The check is performed only when the next deadline occurs, outside of search, after Player.Steps and the Walker queue are released, and when the next step is allowed. There is no cost to moving at a slow pace and waiting for confirmations; Sent steps are not erased. Coordinate Follow does not trigger such an external endless repeat: the restoration of its path is handled by the limited Pathfinder.
- When a route to a character or an X/Y/Z point has steps left and the destination is still ahead, the client tracks how long it is ready to send a step. If no step enters the outgoing queue for 2 seconds of readiness, the client rebuilds the route from its current position to the same destination. Time counts when movement cadence allows a step and there is no pause, resynchronization, path search, outstanding movement request or step animation. The client handles server rejection of a step separately.
- The general Pathfinder stores up to 8 temporary X/Y/Z directional prohibitions for 2000 ms, only on rejected movement of the corresponding active request. Rotation, unknown sequence, resynchronization and old/foreign request do not create such a prohibition. A new external request and loss of map/player context clears them. Loaded geometry search attempts to bypass the transition; it's not knowing all the server obstacles. Without changing the player's X/Y/Z, up to 8 internal recalculations are allowed with a pause of at least 40 ms. There is no complete path or this budget has been exhausted - the route ends. The coordinate task then completes after processing the submitted steps; mobile-Follow may try again due to its delay.
- The controller compares the number of its own motion request, not the fact AutoWalking: the natural end of the path is not considered a foreign command. StopOwnedPath transfers the stored number to StopAutoWalkIfRequestGeneration. The new external request terminates the old Follow; stopping it does not cancel someone else's new route.

<a name="uo-follow-standalone-c-scripts"></a>
## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-follow-simple-example"></a>
### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-run-after-the-last-target---direct-script"></a>
### 1. Run after the last target - direct script

**Parameters and execution flow:**

- leader — serial of the last target. The unit confirms acceptance of the regime, not arrival. After the end of the method, the mode continues to work until the target stops/loss.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-walk-three-squares-away-then-stop---script-function"></a>
### 2. Walk three squares away, then stop - script function

**Parameters and execution flow:**

- UO.Wait is measured in milliseconds. Follow(0) turns off general follow mode; subsequent movements of the target no longer cause movement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-limit-the-travel-time-and-guarantee-to-turn-it-off---scenario-class"></a>
### 3. Limit the travel time and guarantee to turn it off - scenario class

**Parameters and execution flow:**

- distance=2, running=true; maximum 20 expectations over 500 ms. Exists checks for the presence of an object, but not for the reachability of the path. `finally` stops the mode during normal exit/error; emergency owner cancellation is additionally handled by the client.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-stop-by-distance-your-hp-or-time---direct-script"></a>
### 4. Stop by distance, your HP or time - direct script

**Parameters and execution flow:**

- Stopping for ANY condition: the target is further than 12 cells OR our HP no more than 40% OR 30 seconds have passed. This is not AND. StopWhen is given in full, it can be included in Include. One means acceptance, not arrival.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-add-conditions-via-a-list-without-a-predefined-size---script-function"></a>
### 5. Add conditions via a list without a predefined size - script function

**Parameters and execution flow:**

- We stop if the target has disappeared/died/is no longer Ally, there is no more than 5 stamina left, or the Z difference has exceeded 16. false means walk. ToArray passes a list of condition lines; the size is not specified in advance. If the target is no longer Ally, movement will not begin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-follow-until-approaching-then-turn-off-mode-completely---scenario-class"></a>
### 6. Follow until approaching, then turn off mode completely - scenario class

**Parameters and execution flow:**

- Maintained distance 1, stopping condition <=3; checking every 250 ms may notice a delayed achievement. Timeout 15000 ms does not allow tracking indefinitely. Returning Follow still means accepting, not reaching three squares.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-collect-conditions-in-do--end-of-cycle-stop-at-status-5-or-6---direct-script"></a>
### 7. Collect conditions in DO ... end of cycle: stop at status 5 or 6 - direct script

**Parameters and execution flow:**

- while collects a separate condition for each statuses element. Stop at status 5 OR 6, own HP <=40% OR after 30000 ms. Empty statuses will skip the loop, but the next two conditions will remain. Add new lines up to Follow; a subsequent change to List does not change the already installed copy. For background checks, the loop body does not need to be repeated.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-own-expressions-at-the-end-of-the-loop-until-and-a-mandatory-stop-at-finally---script-function"></a>
### 8. Own expressions at the end of the loop UNTIL and a mandatory stop at Finally - script function

**Parameters and execution flow:**

- StopEscort(leader, startedAt) returns bool-compatible 1/0: target beyond 12 cells OR own HP <=30 OR 30 seconds have passed. Add || (another_condition); For a mandatory combination of two checks, use (conditionA && conditionB). Unknown HP can be read as 0; the example then refuses to start. While the script is running, it checks expressions approximately every 250 ms; pausing the script pauses these checks. Finally dispatches a stop on normal exit/error; Owner cancellation is additionally tracked by the client. If the target has disappeared and the client has already stopped Follow, this loop will end on its own terms, no later than the timeout check. To work after the end of the method, use the fourth argument, as in the previous examples.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-run-to-exact-x-y-z---script-class"></a>
### 9. Run to Exact X, Y, Z - Script Class

**Parameters and execution flow:**

- Five arguments: X=1445, Y=1690, Z=0, tolerance X/Y=0, run. Return 1 means acceptance, not arrival already completed. Once there, the task will turn off completely. To manually stop early, call UO.Follow(0).

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-to-a-point-with-a-stop-according-to-your-hp-paralysis-or-time---direct-script"></a>
### 10. To a point with a stop according to your HP, paralysis or time - direct script

**Parameters and execution flow:**

- At HP <=40%, paralysis, or after 30 seconds, the client stops its current path. Otherwise, the task will end within two X/Y cells of (1445,1690), strictly at Z=0. Checks continue both during pathfinding and while moving; This is not a one-time check before the start. target.* does not apply here.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-going-to-the-point-but-ending-the-escort-three-cells-before-it-is-a-function-of-the-script"></a>
### 11. Going to the point, but ending the escort three cells before it is a function of the script

**Parameters and execution flow:**

- distance=0 in the call specifies an exact arrival, but the distance<=3 condition terminates the task earlier, when the next check notices such a distance. false means walking. A difference Z>16 or 20000 ms also stops the task. The direction does not guarantee passability; replace the offset with your route point.

<a name="uo-follow-standard-driving-speed"></a>
## Standard driving speed

Minimum step interval: walking - walking 400 ms, running 200 ms; riding - walking 200 ms, running 100 ms.

These are standard client limits, not automatically defined settings for your shard. Server speed and flight modes are counted separately. Script timers can slow down movement, but do not reduce these limits.

Steps, Routes, Follow, Mouse/Key Controls, and Map all use the character's shared queue. Replacing the route, turning, or adjusting the position by the server does not cancel the remaining pause after the step request. After the delay, there is no fast burst to compensate for the dropped frames. Waiting for confirmation, obstacles and poor communication can slow down the movement.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-command-implementation"></a>
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**Parameters:** `target` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Parameters:** `target` (Any), `distance` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Parameters:** `target` (Any), `distance` (Any), `running` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Parameters:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](EN-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](EN-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](EN-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](EN-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## Automatic elevation

Pass `"all"` as `z` to let the pathfinder accept any reachable elevation within the requested distance of X and Y. A numeric Z targets a specific elevation. The optional `height` tolerance applies to numeric Z only.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
