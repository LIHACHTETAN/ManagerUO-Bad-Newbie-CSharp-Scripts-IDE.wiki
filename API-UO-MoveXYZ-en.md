# UO.MoveXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Moves the character to a point in the world with separate horizontal and vertical tolerances.

## Exact syntax

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

## Parameters

- `x` — Mandatory Integer: The destination world coordinate X, 0..65535, on the current map. Not the gump coordinate.
- `y` — Mandatory Integer: The destination world coordinate Y, 0..65535, on the current map.
- `z` — Mandatory Integer: target world height -128..127. This is the surface height, not the floor number.
- `accuracyXY` — Mandatory Integer. Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires exact X/Y.
- `accuracyZ` — Mandatory Integer. Height tolerance: abs(actual Z - required Z), limited by 0..255. Zero requires a precise altitude; 255 practically disables the limitation of Z.
- `running` — Mandatory boolean flag. TRUE/1 - run request, FALSE/0 - step. Server motion delays persist; It's not a speed multiplier.
- `timeout` — Optional timeout limit in milliseconds; a missing argument, 0, and a negative value indicate the absence of this additional limit. The countdown begins after the route is accepted for execution; this is not a hard limit on the duration of the entire call along with route preparation.
- `maxSteps` — An optional limit on observed position changes, not network packets. 0/negative/absent - without this limit. There may be several steps between polls, so this is not an accurate cell counter.
- `avoidMobiles` — Optional flag: TRUE prohibits passing through counted characters; FALSE allows the attempt. Without an argument, moveThroughNPC is used. The server may still deny access.
- `openDoors` — Optional flag for opening doors along the way. Without an argument, moveOpenDoor is used; TRUE does not provide access to locked doors.

## Returns

Integer 1 - at the end of the check, the character is in the given tolerance X/Y/Z, including when he was already there before the challenge. Integer 0 - invalid coordinates, launch failure, unreached point or triggered stop condition. This is not the number of steps or serial; In case of emergency cancellation, the procedure is aborted instead of returning 0 normally.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- How it works, step 1: checks coordinates, configured connection and endurance conditions. If the character is already within accuracyXY and accuracyZ, immediately returns 1 without a new route.
- Step 2: builds a route on the current map, taking into account the surface height, obstacles and selected passage conditions. The Optimized mode is enabled inside the command here; There is no need to pass such a parameter to MoveXYZ.
- Step 3: starts walking or running along a route and waits for the result in the current procedure. The line after the call is executed after it completes; the client interface continues to work.
- Step 4: if a step fails or a new obstacle occurs, the client can recalculate the route from the current position. Attempts are limited. When a timeout occurs or the limit of observed movements outside the target is reached, the movement stops with 0.
- Step 5: after the end of the movement, compares the client's actual X/Y/Z with the target. abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY and abs(Z-z)<=accuracyZ. For example, for the purpose 1279/540/20 with tolerances 1 and 2 X=1278..1280, Y=539..541 are suitable, Z=18..22.
- The minimal form contains six arguments: UO.MoveXYZ(1279,540,20,1,2,TRUE). Additional arguments are added to the right in the order timeout, maxSteps, avoidMobiles, openDoors. To specify openDoors, you must also transfer previous positions; blank spaces between commas are not supported.
- Difference from NewMoveXY: MoveXYZ receives the target height as the third argument. NewMoveXY has a third argument of Optimized; You can't transfer altitude there. Callback is missing from MoveXYZ in this runtime.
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

#### 1. CompactMoveXYZ

Parses 6..10 arguments with an explicit target Z. Includes Optimized inside; This form does not have the string callback.

Transfers prepared values to MoveToCanonical. This is an internal C# method; its name cannot be called as a UO command.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactMoveXYZ`.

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

#### 25. StopAutoWalk

Stops the route and unfinished search, changes its generation and clears parameters, bans and recalculation state. Later updates cannot resume the cancelled search.

Does not recall steps already sent to the server. Therefore, stopping the request does not equal an instant rollback of the position.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

Gets the stored route generation number.

Stops the path only if the generation matches. Canceling an old script does not cancel the other owner's new route.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveToCanonical reads LastMovementRequestId after MoveTo accepts. IsMovementRequestCurrent checks the stamp and captured context; active recovery and Completed are valid, terminal Blocked/Cancelled/Invalidated are not. StopMovementRequest checks stamp/context before StopAutoWalkIfRequestGeneration. An already-reached goal creates no new request.

The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveToCanonical reads LastMovementRequestId after MoveTo accepts. IsMovementRequestCurrent checks the stamp and captured context; active recovery and Completed are valid, terminal Blocked/Cancelled/Invalidated are not. StopMovementRequest checks stamp/context before StopAutoWalkIfRequestGeneration. An already-reached goal creates no new request.

The real bridge captures the request stamp, player/Pathfinder/map instances and map index. A new request, context change or terminal failure returns 0; ownership is checked again after coordinate reads and the final callback. Timeout, maxSteps and callback=0 stop only the captured request, never a newer foreign route. Transient Blocked while recovery is still active retains ownership and keeps waiting. External legacy bridges without IApiMovementOwnershipBridge retain their compatible mechanism.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

The optimizations here have a specific meaning: priority queue, state indexes, node reuse, checking nearby cells, and limited recalculation. They do not increase the speed allowed by the server. The traversal sliders for manual mouse movement are a different mechanism; Optimized and moveHeuristicMult do not replace these sliders.


## Examples

### Neighboring cell at the same height

```vb
# Neighboring cell at the same height
#
# Moves the character to a point in the world with separate horizontal and vertical tolerances.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB Main()
    # x/y/z - target point. accuracyXY=0 and accuracyZ=0 require precise position.
    # running=FALSE - walking. If the adjacent surface has a different height, the result may be 0.

    VAR ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- x/y/z - target point. accuracyXY=0 and accuracyZ=0 require precise position.
- running=FALSE - walking. If the adjacent surface has a different height, the result may be 0.

### Approach the point at the desired height and check the result

```vb
# Approach the point at the desired height and check the result
#
# Moves the character to a point in the world with separate horizontal and vertical tolerances.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB Main()
    # Preparation: the character must be in the game, and the point must exist on the current map.
    # 1279/540/20 - training coordinates: replace them with your accessible point, including real altitude
    # surfaces.
    # 1. destinationX=1279 — the first argument, the world coordinate X of the target.
    # 2. destinationY=540 — second argument, world coordinate Y of the target.
    # 3. destinationZ=20 - third argument, height. The team must find a passage or staircase;
    # the value 20 by itself does not transfer to the floor.
    # 4. accuracyXY=1 allows you to finish within one cell along each horizontal
    # coordinate. The diagonally adjacent cell is also suitable.
    # 5. accuracyZ=2 allows heights from 18 to 22 inclusive. Match X/Y on another floor
    # not enough for success.
    # 6. running=TRUE requests running. For walking, replace TRUE with FALSE.
    # 7. timeout=8000 limits the wait after starting a route to eight seconds. After
    # During this time, while the movement is still in progress, the command stops it and returns 0.
    # 8. maxSteps=100 limits the number of position changes noticed. This is not an exact number
    # cells passed: several steps can be performed between polls.
    # 9. avoidMobiles=TRUE prohibits passage through the characters taken into account when calculating the route.
    # 10. openDoors=TRUE allows attempts to open doors along the way. A locked door or restrictions
    # This flag does not bypass the server.
    # reached receives Integer 1 or 0 after the call ends. IF reached = 1 executes the branch
    # success; ELSE handles failure to reach the target without endlessly repeating the command.
    # The last line prints the current X/Y/Z for checking. In case of emergency stop of the procedure
    # further lines, including this output, are not executed.

    VAR destinationX = 1279
    VAR destinationY = 540
    VAR destinationZ = 20
    VAR accuracyXY = 1
    VAR accuracyZ = 2
    VAR running = TRUE
    VAR timeout = 8000
    VAR maxSteps = 100
    VAR avoidMobiles = TRUE
    VAR openDoors = TRUE
    VAR reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)
    IF reached = 1 THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached; check the path and limits')
    END IF
    UO.Print('Position: ' + STR(UO.GetX()) + ',' + STR(UO.GetY()) + ',' + STR(UO.GetZ()))
END SUB
```

**Parameter and execution notes:**

- Preparation: the character must be in the game, and the point must exist on the current map. 1279/540/20 - training coordinates: replace them with your accessible point, including the actual height of the surface.
- 1. destinationX=1279 — the first argument, the world coordinate X of the target.
- 2. destinationY=540 — second argument, world coordinate Y of the target.
- 3. destinationZ=20 - third argument, height. The team must find a passage or staircase; the value 20 in itself does not transfer to the floor.
- 4. accuracyXY=1 allows you to finish within one cell along each horizontal coordinate. The diagonally adjacent cell is also suitable.
- 5. accuracyZ=2 allows heights from 18 to 22 inclusive. A X/Y match on another floor is not enough for success.
- 6. running=TRUE requests running. For walking, replace TRUE with FALSE.
- 7. timeout=8000 limits the wait after starting a route to eight seconds. After this time, while the movement is still in progress, the command stops it and returns 0.
- 8. maxSteps=100 limits the number of position changes noticed. This is not the exact number of squares traversed; multiple steps may occur between polls.
- 9. avoidMobiles=TRUE prohibits passage through the characters taken into account when calculating the route.
- 10. openDoors=TRUE allows attempts to open doors along the way. This flag does not bypass a locked door or server restrictions.
- reached receives Integer 1 or 0 after the call ends. IF reached = 1 executes success branch; ELSE handles goal failure without endlessly repeating the command.
- The last line prints the current X/Y/Z for checking. If the procedure aborts, no further lines, including this output, are executed.

### Running with limits and a ban on opening doors

```vb
# Running with limits and a ban on opening doors
#
# Moves the character to a point in the world with separate horizontal and vertical tolerances.
#
# Integer 1 - at the end of the check the character is within the specified tolerance X/Y/Z, including when
# was already there before the call. Integer 0 - invalid coordinates, launch failure, unreached point
# or a triggered stop condition. This is not the number of steps or serial; upon emergency cancellation
# the procedure is aborted instead of returning 0 normally.

SUB Main()
    # x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
    # timeout=5000, maxSteps=60 observed displacements, avoidMobiles=TRUE and openDoors=FALSE.

    VAR ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, TRUE, 5000, 60, TRUE, FALSE)
    UO.Print('Result: ' + STR(ok))
END SUB
```

**Parameter and execution notes:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
- timeout=5000, maxSteps=60 observed displacements, avoidMobiles=TRUE and openDoors=FALSE.

### Ready-made function with comments inside the script

```vb
# GoToPoint is our auxiliary function, not a separate command API.
# Copy the entire example into one .sc file and run Main.
# Substitute the available coordinates on the character's current map.
#
# x, y - destination world coordinates.
# z - surface height, not floor number.
# accuracyXY is the permissible deviation for X and Y in cells.
# accuracyZ - permissible height deviation.
# running - TRUE: running; FALSE: walking.
# Return: Integer 1 = TRUE - goal achieved, 0 = FALSE - not achieved.
# An emergency stop aborts the procedure instead of returning 0.
FUNCTION GoToPoint(x, y, z, accuracyXY, accuracyZ, running)
    # Additional restrictions for this particular example.
    # timeout - milliseconds to wait after accepting the route.
    VAR timeout = 8000
    # maxSteps — limit of observed position changes, not packets.
    VAR maxSteps = 100
    # TRUE - do not pave the way through counted characters.
    VAR avoidMobiles = TRUE
    # TRUE - allow attempts to open doors along the way.
    VAR openDoors = TRUE

    # Inside MoveXYZ, the client calculates and executes the route.
    # The new obstacle may cause a limited recount.
    # The call waits for the end of movement, then checks X/Y and Z.
    VAR reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)

    # We return the result to the calling procedure Main.
    RETURN reached
END FUNCTION

SUB Main()
    # Target X=1279, Y=540, Z=20; replace with your point.
    # Tolerances: 1 cage according to X/Y, 2 units according to Z; TRUE - running.
    VAR reached = GoToPoint(1279, 540, 20, 1, 2, TRUE)

    # You can continue the action on the target only after success.
    # = TRUE is equivalent to = 1; = FALSE is equivalent to = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        # We don’t loop the repetition: we check the path and restrictions.
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Parameter and execution notes:**

- Lines with # are Basic comments: they are saved during copying and are not executed. The example contains both necessary parts: the function GoToPoint and the run procedure Main.
- All six parameters of GoToPoint are passed to MoveXYZ without modification. Four additional parameters are specified inside the function: 8000 ms, 100 observed position changes, bypassing characters and opening doors.
- For the purpose 1279/540/20 with tolerances 1/2 are suitable X=1278..1280, Y=539..541, Z=18..22. A point at another altitude beyond 18..22 is not considered reached.
- This is a wrapper around the real command, and not a second implementation of pathfinding in the script. It doesn't call an extra GetPathArray and doesn't trigger endless retries. If not achieved, the calling procedure receives 0 and chooses its own further action.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-MoveXYZ) · [en](API-UO-MoveXYZ-en) · [uk](API-UO-MoveXYZ-uk) · [de](API-UO-MoveXYZ-de) · [fr](API-UO-MoveXYZ-fr) · [it](API-UO-MoveXYZ-it) · [es](API-UO-MoveXYZ-es) · [zh-tw](API-UO-MoveXYZ-zh-tw) · [ja](API-UO-MoveXYZ-ja) · [ko](API-UO-MoveXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
