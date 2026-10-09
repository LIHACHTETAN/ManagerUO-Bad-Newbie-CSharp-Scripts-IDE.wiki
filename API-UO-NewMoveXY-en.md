# UO.NewMoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Moves the character to X/Y, waits for the end and checks the achievement of the goal; supports additional restrictions and callback.

## Exact syntax

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

## Parameters

- `Xdst` — Destination world coordinate X, 0..65535. This is not serial and not a position inside a gump.
- `x` — Destination world coordinate X, 0..65535. This is not serial and not a position inside a gump.
- `Ydst` — Destination world coordinate Y, 0..65535.
- `y` — Destination world coordinate Y, 0..65535.
- `Optimized` — TRUE - normal mode of searching and checking the path forward; FALSE - reduced heuristics and closest step checking. FALSE does not disable obstacle avoidance.
- `Accuracy` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires exact X/Y.
- `Running` — TRUE/1 - run request, FALSE/0 - step. Server motion delays persist; It's not a speed multiplier.
- `StepCallback` — Optional SUB/function name as a string. Receives actual x,y,z as three Integer after a noticed position change; You can immediately perform arithmetic on them. 0 or an empty string disconnects the call. Unit or a non-zero numeric result continues to move; 0 stops. Another non-zero number instead of a name is an error.
- `timeout` — Optional timeout limit in milliseconds; a missing argument, 0, and a negative value indicate the absence of this additional limit.
- `maxSteps` — An optional limit on observed position changes, not network packets. 0/negative/absent - without this limit. There may be several steps between polls, so this is not an accurate cell counter.
- `maxDistance` — An optional limit on the initial distance max(abs(dx),abs(dy)) to the target. 0/absence disables it. This is not the allowed deviation during the traversal and not the length of the found path.
- `AccuracyZ` — Height tolerance: abs(actual Z - required Z), limited by 0..255. Zero requires a precise altitude; 255 essentially disables the Z limitation. For NewMoveXY, the target Z is equal to the character's Z when summoned; default tolerance is 255.
- `avoidMobiles` — Optional flag: TRUE prohibits passing through counted characters; FALSE allows the attempt. Without an argument, moveThroughNPC is used. The server may still deny access.
- `openDoors` — Optional flag for opening doors along the way. Without an argument, moveOpenDoor is used; TRUE does not provide access to locked doors.
- `stopOnStuck` — TRUE ends movement with 0 if X/Y/Z have not changed for about 1000 ms after planning. Active search/recalculation chunks reset this timer; the separate timeout still applies. Default FALSE.

## Returns

Integer 1 - at the end of the check, the character is in the given tolerance X/Y/Z, including when he was already there before the challenge. Integer 0 - invalid coordinates, launch failure, unreached point or triggered stop condition. This is not the number of steps or serial; In case of emergency cancellation, the procedure is aborted instead of returning 0 normally.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The complete route A* is built before the first step, in short portions between client updates. When Optimized=TRUE the following 4 cells of the path are checked; at FALSE - the nearest step. This is a check of the already calculated path, and not the distance of the entire route and not the detour sliders when moving the mouse.
- A DenyWalk server failure or a new obstacle requests a recalculation from the current position after completing the queue of steps. The number of repetitions and frequency of recalculation are limited; lack of path can end the movement with 0.
- The route belongs to the procedure that started it: its emergency stop cancels the remaining automatic path. If another run or user has already replaced the route, canceling the previous owner does not affect the new route. Steps already sent are not recalled.
- SetBadLocation and SetBadObject are applied as a snapshot of the current runtime's prohibitions when the route is started. They are saved during its internal recalculation. Changing or clearing lists affects the next route, rather than overwriting one already in progress.
- After accepting the request, the call waits on the script thread. The initial search and recalculation are performed on the game stream in portions: a maximum of 32 node expansion and a soft budget of about 1 ms per portion. One complex cell check or card reading can exceed this budget. Between portions, the client continues to update; the full search limit remains 10000 nodes.
- timeout is counted after the request is accepted and includes subsequent portions of search and recalculation. stopOnStuck does not consider a working search to be a stuck character; After planning is completed, no position changes are taken into account again. The final 1/0 checks the actual coordinates, and not just the readiness of the path.
- The result takes into account the local position of the client; subsequent server correction is still possible. Running competing movement commands from different routines changes the character's overall route.
- The settings moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost and moveBetweenTwoCorners affect the performance. Explicit avoidMobiles/openDoors override the corresponding values ​​for this call.
- The result 0 does not indicate the exact cause. Check coordinates, connection, stamina and log; do not repeat the movement endlessly without WAIT and a limit of attempts.
- The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.
- The shared Pathfinder keeps at most 8 temporary directed X/Y/Z edge exclusions for 2000 ms, learned only from a denied translating step belonging to the active request. Turns, unknown sequences, resynchronization and stale or foreign requests do not create such a hint. New external requests and map/player context invalidation clear them. Search over loaded geometry tries another edge; this is not knowledge of every server obstacle. Without player X/Y/Z progress, at most 8 internal replans are allowed, separated by at least 40 ms. No complete route or an exhausted budget ends the route. The coordinate task then ends after sent steps settle; mobile Follow may retry after its delay.

### Internal functions: from call to result

Below is the actual client chain. This is a description of the internal C# functions, and not the additional BASIC commands. The example trigger functions, including GoToPoint and AfterStep, are declared in their entirety in the Examples section.

#### 1. CompactNewMoveXY

Parses 5..13 positional arguments. Takes the target Z from the current position, checks the name callback; missing limits are 0, accuracyZ default 255.

Transfers prepared values to MoveToCanonical. This is an internal C# method; its name cannot be called as a UO command.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactNewMoveXY`.

#### 2. MoveToCanonical

MoveToCanonical reads LastMovementRequestId after MoveTo accepts. IsMovementRequestCurrent checks the stamp and captured context; active recovery and Completed are valid, terminal Blocked/Cancelled/Invalidated are not. StopMovementRequest checks stamp/context before StopAutoWalkIfRequestGeneration. An already-reached goal creates no new request.

The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Passes parameters from the script thread to the game thread via Invoke. Creates a snapshot SetBadLocation/SetBadObject, calls Pathfinder.WalkTo and remembers the route generation for owner cancellation.

Returns 1 if WalkTo accepted the route, otherwise 0. This is an intermediate result: the team itself is still waiting for completion and checking the goal.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

Accepts target, tolerance, walking/running, door/corner/character rules, cost and prohibitions. Rejects missing character, paralysis and insufficient stamina. Stops the previous route, clears the search, selects the start, saves the parameters.

Calls from the script, interface, follower and server request include incremental: BeginPathSearch prepares the search, AdvancePathSearch performs the first portion. true may indicate an accepted pending search; movement begins only after a full journey. The old synchronous mode C# is retained for compatibility with the native PluginHost.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

There are no arguments. Resets used nodes, open/closed state indexes, priority queue, free slots, and path length.

There is no return value. Already allocated node objects are reused; this reduces memory re-allocations but does not change throughput.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

There are no arguments. Gets GetEndPosition - the position after the steps already queued and the current direction.

Saves start X/Y/Z/direction and map. When recalculating ProcessAutoWalk, it first waits for the queue to become free; if the starting position or map changes between portions, the search starts again from the current point.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

Accepts maxNodes. Synchronous Compatible Wrapper: Calls BeginPathSearch, then AdvancePathSearch until completion. Basic client calls use chunks through ProcessAutoWalk and do not call this wrapper.

true - the full path is built; false - path not found within limits. This C# mode can take up the entire search in one call and is saved for the existing native plugin contract.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

Accepts general maxNodes. Clears the result flag, creates a starting node with X/Y/Z/direction, sets the score and saves the current search position.

There is no return value: the status becomes pending. If the start is already within the X/Y/Z tolerances, it immediately saves the one-point path and the success state. No motion packets are sent here.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

No arguments: continues the saved search. Expands the node's maximum 32 through OpenNodes/FindCheapestNode. After about 1 ms it returns between expansions, leaving the queue, parents, and current node for the next update.

When retrieving a target, it restores the full path along Parent, including the start, and marks success. When the queue or total limit is exhausted, it marks a failure. Leaves pending until completion. The time budget is soft: the current expansion and reading of the geometry ends first.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

Accepts the current PathNode. Tries eight directions through CanWalk. If the check changes direction instead of the requested one, such a neighbor is not added.

For a valid neighbor, calls AddNodeToList; true means that at least one add did not report an overflow. This is not a sign of achieving the final goal.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

Accepts the direction and X/Y/Z via the link. GetNewXY selects an adjacent cell; CalculateNewZ checks heights and objects, then takes into account diagonal angle rules.

Returns bool patency and can change direction/coordinates. Therefore, OpenNodes and ValidatePathLookahead check not only true, but also coincidence with the required direction and point.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

Accepts numeric direction, X and Y by reference. According to the direction table, adds an offset by one cell.

Changes X/Y; does not send anything to the server and does not check for heights or obstacles.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

Accepts destination X/Y, source Z by reference and direction. Takes into account the applied cell ban and character mode: normal, dead/GM, flying or seahorse. CalculateMinMaxZ calculates lift boundaries, CreateItemList collects surfaces and obstacles.

Checks the allowable clearance and surface, if successful, writes the appropriate Z and returns true. false means no local pass allowed; the server may have additional rules.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

Gets the reference height bounds, coordinates/height, direction and motion mode. Based on the initial cell, surfaces and bridges, it clarifies the lower and upper boundaries of the step.

Returns the calculated upper bound and updates the arguments minZ/maxZ; if there is no source geometry, returns 0. This is an auxiliary geometry calculation, not a floor number or a ready-made motion command.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

Gets the reusable list PathObject, cell and movement mode. Collects ground, static and loaded items/characters with height and passage, surface, bridge and diagonal flags.

false — the source cell was not obtained from the map; true - collection is completed, the content of the list is checked separately. Filters depend on character flags, tiledata, passage settings and door openings; the function does not load the entire unknown server world.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

Receives X/Y/Z and direction. Generates a state key for a dictionary and a set.

If the turn price is non-zero, turns on the direction; otherwise the direction in the key is 0. This way, identical coordinates with different future rotation penalties are not mistakenly combined.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

Gets the parent node, the new step direction, and the edge type. For scripts, the direct step is 10, the diagonal step is 14. If the direction has changed, adds moveTurnCost, limited inside WalkTo to 100000.

Returns the cost of one edge. These are internal weight units, not milliseconds, not the number of steps already taken, and not running speed.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

Gets a candidate point. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). For scripts h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 with integer division and upper limit.

When Optimized=TRUE, moveHeuristicMult is taken (default 93, minimum 1); with FALSE, 1 is used. Height is checked when selecting a target and passability, rather than being added to this heuristic. If the value is higher than 100, optimal cost is no longer guaranteed.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

Gets the list type, direction, X/Y/Z, parent, and edge type. Closed states are not re-added. For the open state, it leaves a lower cost g; for a new one, allocates or reuses a slot. When closed, transfers data to a stable closed node.

Saves Parent and f=g+h, adds priority to the queue. Returns the index, -1 if there is not enough space. Dictionary/set replaces linear search over 10000 cells.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

Retrieves the minimum priority from the queue, skipping stale entries after a slot has been devalued or reused. Checks the current status index.

Closes the node and only then records that the goal was reached. Returns the closed-node index or -1. Finding the goal among neighbors is not sufficient to select the best route.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

Takes the path index and predicted X/Y/Z. Checks up to 4 following cells when Optimized=TRUE, or one when FALSE, by calling CanWalk in sequence.

true - all checked directions and X/Y/Z coincided with the plan; false - needs recalculation. This is testing part of an already built path, rather than limiting the range of the entire target.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

Receives the saved StepInfo before the queue is cleared. Only a denied translating step of the current request and same player/map adds a directed XYZ edge to the at-most-8-entry list for 2000 ms. Marks _replanRequested when AutoWalking; search and step sending happen later.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

Rejects a missing player or 8 attempts without player X/Y/Z progress. Keeps the goal/rules, resets search, updates the start, increments the counter and delays the next replan by at least 40 ms. true accepts a chunked search rather than proving a full route; false rejects rebuilding or synchronous search.

true accepts a chunked search rather than proving a full route; false rejects rebuilding or synchronous search.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

Checks the player, connection/stamina, current start and map; recalculation waits for the queue to drain and for cooldown. Runs one unfinished-search chunk. No steps are sent until the full path is ready. Then respects the Walker limit, aligns the index with GetEndPosition and calls ValidatePathLookahead.

With openDoors, tries the adjacent door through TryOpenDoor before Player.Walk. A failed local step requests recalculation. The client calls this procedure during updates; it does not run an unlimited packet-send loop.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. InvokeStepCallback

Gets the string name of the script function and the noticed X/Y/Z. Summons runtime.CallSubrutineValues with three Integer; coordinates preserve numeric type, so x-startX and height comparison work without string conversion.

Unit or a non-zero numeric result means continue; 0 - stop. Callback is called after a change is noticed, and is not guaranteed to be called after every network packet. The complete code for AfterStep is given in the example command.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `InvokeStepCallback`.

#### 26. StopAutoWalk

Stops the route and unfinished search, changes its generation and clears parameters, bans and recalculation state. Later updates cannot resume the cancelled search.

Does not recall steps already sent to the server. Therefore, stopping the request does not equal an instant rollback of the position.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 27. StopAutoWalkIfGeneration

Gets the stored route generation number.

Stops the path only if the generation matches. Canceling an old script does not cancel the other owner's new route.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 28. IsMovementRequestCurrent

MoveToCanonical reads LastMovementRequestId after MoveTo accepts. IsMovementRequestCurrent checks the stamp and captured context; active recovery and Completed are valid, terminal Blocked/Cancelled/Invalidated are not. StopMovementRequest checks stamp/context before StopAutoWalkIfRequestGeneration. An already-reached goal creates no new request.

The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 29. StopMovementRequest

MoveToCanonical reads LastMovementRequestId after MoveTo accepts. IsMovementRequestCurrent checks the stamp and captured context; active recovery and Completed are valid, terminal Blocked/Cancelled/Invalidated are not. StopMovementRequest checks stamp/context before StopAutoWalkIfRequestGeneration. An already-reached goal creates no new request.

The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

The optimizations here have a specific meaning: priority queue, state indexes, node reuse, checking nearby cells, and limited recalculation. They do not increase the speed allowed by the server. The traversal sliders for manual mouse movement are a different mechanism; Optimized and moveHeuristicMult do not replace these sliders.


## Examples

### Go to the next point and check the result

```vb
# Go to the next point and check the result
#
# Moves the character to X/Y, waits for the end and checks the achievement of the goal; supports
# additional restrictions and callback.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB Main()
    # x/y - world target; Optimized=TRUE, Accuracy=0 require exact X/Y, Running=FALSE sets
    # walking.
    # ok - Integer 1 or 0, and not the number of cells passed. The target must be available on the current
    # map.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Parameter and execution notes:**

- x/y - world target; Optimized=TRUE, Accuracy=0 require exact X/Y, Running=FALSE sets walking.
- ok - Integer 1 or 0, and not the number of cells passed. The target must be available on the current map.

### Running with time and distance limits

```vb
# Running with time and distance limits
#
# Moves the character to X/Y, waits for the end and checks the achievement of the goal; supports
# additional restrictions and callback.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB Main()
    # 1445/1690 is an example of a target; Accuracy=1 allows stopping nearby. Running=TRUE. StepCallback=0
    # disables callback.
    # timeout=5000 ms; maxSteps=100 observed movements; maxDistance=30 is checked from the original
    # points.
    # AccuracyZ=255 does not require a floor; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE include
    # these conditions.

    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Parameter and execution notes:**

- 1445/1690 is an example of a target; Accuracy=1 allows stopping nearby. Running=TRUE. StepCallback=0 disables callback.
- timeout=5000 ms; maxSteps=100 observed movements; maxDistance=30 is checked from the starting point.
- AccuracyZ=255 does not require a floor; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE include these conditions.

### Test your stamina in callback

```vb
# Test your stamina in callback
#
# Moves the character to X/Y, waits for the end and checks the achievement of the goal; supports
# additional restrictions and callback.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    # StepCallback="AfterStep" receives three coordinates. RETURN 0 at Stamina<=10 stops
    # movement; a non-zero value continues.
    # timeout=5000 ms limits the wait. Callback is called after a change is noticed, not
    # guaranteed for every network step; Do not do a long wait or a new route in it.

    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Parameter and execution notes:**

- StepCallback="AfterStep" receives three coordinates. RETURN 0 at Stamina<=10 stops moving; a non-zero value continues.
- timeout=5000 ms limits the wait. Callback is called after a change is noticed, and is not guaranteed at every network step; Do not do a long wait or a new route in it.

### GoToPoint: complete helper function code and Main

```vb
# GoToPoint is declared in this script; this is not a built-in command UO.
# Copy the ENTIRE example to .sc: the function and Main are needed together.
# Call chain: Main -> GoToPoint -> built-in UO.NewMoveXY.
# There are no other hidden functions or Include files in this example.

# x, y: world coordinates of the target, 0..65535.
# accuracy: tolerance according to X/Y in cells; NewMoveXY limits it to 0..20.
# running: TRUE - running, FALSE - walking.
# Return: 1 = TRUE - target in tolerance; 0 = FALSE - the goal was not achieved.
FUNCTION GoToPoint(x, y, accuracy, running)
    # 1. We prepare additional parameters NewMoveXY.
    VAR optimized = TRUE
    # callback=0: The user function is not called after the steps.
    VAR callback = 0
    # timeout — 8000 ms wait after accepting the route.
    VAR timeout = 8000
    # Limit of observed position changes, not accurate cell counter.
    VAR maxSteps = 100

    # 2. The built-in command builds and executes the route.
    # If there is an obstacle, she can recalculate it from the current position.
    # This call is awaiting a result. The entire A* is not rewritten here.
    VAR reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps)

    # 3. We transfer the received 1/0 back to Main without repeated movement.
    RETURN reached
END FUNCTION

SUB Main()
    # Training objective: three cells to the east on the current map.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    # accuracy=0 requires exact X/Y, TRUE requests running.
    VAR reached = GoToPoint(x, y, 0, TRUE)

    # = TRUE is equivalent to = 1. For negation: = FALSE or = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Parameter and execution notes:**

- GoToPoint is a helper function for this example only. Its four parameters x/y/accuracy/running are described above FUNCTION; the complete body of the function is in the same copied block.
- Main calculates the target and calls GoToPoint. It adds optimized=TRUE, callback=0, timeout=8000 and maxSteps=100, calls NewMoveXY once and passes the returned Integer back to Main.
- NewMoveXY is a built-in client command. Its search for A*, patency check and processing of server steps are implemented in the client, and not in additional hidden procedures of this script.
- In this example, callback is disabled. If another example specifies the name callback or calls an additional script function, its definition must also be given in its entirety.
- IF reached = TRUE and IF reached = 1 check success equally. FALSE and 0 - negative result. Abort aborts execution and is not required to return FALSE.

### How admission and cost are calculated: complete training script

```vb
# manual-check: movement-cost
# These are training calculations based on the client's formulas, not the second A*.
# The functions below do NOT move the character or check the map.
# They explain the individual actions within the built-in NewMoveXY.

# Tolerance check from MoveToCanonical.
# x/y/z — observed point; goalX/goalY/goalZ - target.
# accuracy: 0..20, accuracyZ: 0..255; here they are already prepared.
# Return: 1=TRUE only if all three restrictions are met.
FUNCTION DestinationReached(x, y, z, goalX, goalY, goalZ, accuracy, accuracyZ)
    RETURN ABS(goalX-x) <= accuracy AND ABS(goalY-y) <= accuracy AND ABS(goalZ-z) <= accuracyZ
END FUNCTION

# Formula Pathfinder.GetGoalDistCost for scripted movement.
# multiplier: minimum 1; Optimized=TRUE takes moveHeuristicMult,
# default 93. Optimized=FALSE transmits 1 here.
# The refund is an entire estimate of the remaining cost, NOT the number of steps.
FUNCTION GoalEstimate(x, y, goalX, goalY, accuracy, multiplier)
    VAR dx = ABS(goalX-x)-accuracy
    VAR dy = ABS(goalY-y)-accuracy
    IF dx < 0 THEN
        dx = 0
    END IF
    IF dy < 0 THEN
        dy = 0
    END IF
    VAR larger = dx
    VAR smaller = dy
    IF dy > dx THEN
        larger = dy
        smaller = dx
    END IF
    # Straight step: 10; diagonal: 14, hence the addition 4.
    # 10.0 and 4.0 prevent the 32-bit integer from multiplying from overflowing.
    VAR estimate = (10.0*larger + 4.0*smaller)*multiplier/100.0
    # The same limitation of evaluation from above as inside the client.
    # Limit Decimal TO FIX: FIX returns Integer and checks for overflow.
    IF estimate > 1073741823 THEN
        RETURN 1073741823
    END IF
    # After the constraint, FIX safely discards the fractional part.
    RETURN FIX(estimate)
END FUNCTION

# Formula Pathfinder.MovementCost for one edge of the route.
# Directions: 0..7; diagonal: TRUE/FALSE; turnCost: 0..100000.
# Return - cost of the rib. Running does not speed up this formula.
FUNCTION EdgeCost(previousDirection, nextDirection, diagonal, turnCost)
    VAR cost = 10
    IF diagonal THEN
        cost = 14
    END IF
    IF previousDirection <> nextDirection THEN
        cost = cost + turnCost
    END IF
    RETURN cost
END FUNCTION

SUB Main()
    # (10,10) -> (15,13), accuracy=1: dx=4, dy=2.
    # h = FIX((10*4+4*2)*93/100) = 44.
    VAR estimate = GoalEstimate(10, 10, 15, 13, 1, 93)
    # Rotation 0->1, diagonal and penalty 10: 14+10=24.
    VAR edge = EdgeCost(0, 1, TRUE, 10)
    # Cell (14,12,20) in target tolerance (15,13,20).
    VAR reached = DestinationReached(14, 12, 20, 15, 13, 20, 1, 0)
    UO.Print('Estimate=44: ' + STR(estimate))
    UO.Print('Edge cost=24: ' + STR(edge))
    UO.Print('Reached=1: ' + STR(reached))
END SUB
```

**Parameter and execution notes:**

- The entire example is self-contained: DestinationReached, GoalEstimate, EdgeCost and Main are declared in one block. ABS/FIX/STR and UO.Print are registered functions of runtime.
- DestinationReached receives eight parameters and shows an accurate tolerance check. The coincidence of X/Y with another Z does not give TRUE if the height deviation exceeds accuracyZ.
- GoalEstimate receives X/Y candidate, X/Y targets, prepared tolerance and multiplier. Removes the already allowed tolerance, calculates the cost estimate in Decimal, limits it to 1073741823 and only then discards the fraction through FIX. The order is important: FIX before the limit may cause a Integer overflow error. This is a h heuristic, not a full path calculation: there are no real obstacles here.
- EdgeCost receives two directions, a diagonal sign and a prepared turn price. When changing direction, a penalty is added. In the client, the total cost of the candidate is f = g + h, where g is the sum of the traversed edges.
- Main uses conditional numbers, so the example can be studied without a route and server objects. The output should show 44, 24 and 1. It doesn't open anything or send movement commands.
- The simplification is clearly limited to three formulas. There is no card reading, A* queue, server confirmation or recalculation. Their actual internal functions are discussed in the behavior section; complete the route itself via NewMoveXY.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-NewMoveXY) · [en](API-UO-NewMoveXY-en) · [uk](API-UO-NewMoveXY-uk) · [de](API-UO-NewMoveXY-de) · [fr](API-UO-NewMoveXY-fr) · [it](API-UO-NewMoveXY-it) · [es](API-UO-NewMoveXY-es) · [zh-tw](API-UO-NewMoveXY-zh-tw) · [ja](API-UO-NewMoveXY-ja) · [ko](API-UO-NewMoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
