# UO.MoveXY · Quellcode des Befehls und seiner Hilfsmethoden

## Aufruf aus einem Skript

Übergeben Sie X und Y eines begehbaren Felds. Das erste true aktiviert die optimierte Suche, 1 ist die Toleranz in Feldern, das letzte true aktiviert das Rennen.

```csharp
if (Args.Length < 2 || !int.TryParse(Args[0], out int x) ||
    !int.TryParse(Args[1], out int y))
{
    UO.Print("X Y");
    return;
}

int result = UO.MoveXY(x, y, true, 1, true);
UO.Print(result == 1 ? "OK" : "MoveXY: 0");
```

Wählen Sie eine Methode, um ihren Quellcode und Rückgabewert zu lesen.

## Implementierungsschritte

- [MoveToCanonical](DE-Runtime-Rev3-MoveXY#move-to-canonical)
- [ClassicUOInjectionApiBridge.MoveTo](DE-Runtime-Rev3-MoveXY#client-move-to)
- [Pathfinder.WalkTo](DE-Runtime-Rev3-MoveXY#walk-to)
- [AdvancePathSearchSlice](DE-Runtime-Rev3-MoveXY#advance-path-search-slice)
- [GetClosedNode](DE-Runtime-Rev3-MoveXY#get-closed-node)
- [OpenNeighbours](DE-Runtime-Rev3-MoveXY#open-neighbours)
- [CanWalk](DE-Runtime-Rev3-MoveXY#can-walk)
- [EnqueueNeighbour](DE-Runtime-Rev3-MoveXY#enqueue-neighbour)

<a name="move-to-canonical"></a>

## MoveToCanonical

Prüft das Ziel und die Einstellungen und wählt den Bewegungszweig. Gibt bei Ankunft 1, bei einem Fehlschlag 0 zurück. [ClassicUOInjectionApiBridge.MoveTo](DE-Runtime-Rev3-MoveXY#client-move-to)

```csharp INTERNALIMPLEMENTATION
private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,
    bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,
    int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)
{
    if (!PortablePathSearch.ValidPoint(x, y, z)) return 0;
    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
        return 0;
    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
        return 0;

    int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
    int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
    var ownership = bridge as IApiMovementOwnershipBridge;
    (int X, int Y, int Z) ReadPosition() => ReadMovementPosition(ownership);
    var (currentX, currentY, currentZ) = ReadPosition();
    if (!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)) return 0;
    int startX = currentX;
    int startY = currentY;
    int requestedDistance = Math.Max(Math.Abs(x - startX), Math.Abs(y - startY));
    if (state.LimitMove > 0 && requestedDistance > state.LimitMove)
        return 0;
    if (maxDistance > 0 && requestedDistance > maxDistance)
        return 0;
    if (requestedDistance <= safeAccuracy && Math.Abs(z - currentZ) <= safeAccuracyZ)
        return 1;

    bool openDoors = openDoorsOverride ?? (state.MoveOpenDoor != 0);
    // Stealth's moveThroughNPC is a stamina threshold, including zero
    // (always attempt a push), rather than an on/off flag.
    bool throughNpcs = avoidMobiles.HasValue ? !avoidMobiles.Value : bridge.Stamina >= state.MoveThroughNpc;
    int started = bridge.MoveTo(
        x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors,
        state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier),
        Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ,
        optimized, state.MoveBetweenTwoCorners != 0);
    if (started == 0)
        return 0;

    long requestId = ownership?.LastMovementRequestId ?? 0;
    bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
    void StopOwnRequest()
    {
        if (ownership == null) bridge.StopMoving();
        else ownership.StopMovementRequest(requestId);
    }

    DateTime startedAt = timeSource.Now;
    DateTime lastProgressAt = startedAt;
    int lastX = currentX;
    int lastY = currentY;
    int lastZ = currentZ;
    int observedSteps = 0;
    while (ownership?.IsMovementRequestActive(requestId) ?? (bridge.Move() != 0))
    {
        if (!IsCurrentRequest()) return 0;
        if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
        {
            StopOwnRequest();
            return 0;
        }
        if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
        {
            StopOwnRequest();
            return 0;
        }
        if (timeoutMs > 0 && (timeSource.Now - startedAt).TotalMilliseconds >= timeoutMs)
        {
            StopOwnRequest();
            return 0;
        }

        (currentX, currentY, currentZ) = ReadPosition();
        bool moved = currentX != lastX || currentY != lastY || currentZ != lastZ;
        if (moved)
        {
            observedSteps++;
            lastProgressAt = timeSource.Now;
            if (!string.IsNullOrWhiteSpace(stepCallback)
                && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
            {
                StopOwnRequest();
                return 0;
            }
            if (maxSteps > 0 && observedSteps >= maxSteps
                && (Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) > safeAccuracy
                    || Math.Abs(z - currentZ) > safeAccuracyZ))
            {
                StopOwnRequest();
                return 0;
            }
        }
        else if (stopOnStuck && bridge is IApiPathPlanningState planning && planning.IsPathPlanning())
        {
            // A bounded A* search can span frames without moving. Its
            // explicit timeout still applies, but it is not a blocked step.
            lastProgressAt = timeSource.Now;
        }
        else if (stopOnStuck && (timeSource.Now - lastProgressAt).TotalMilliseconds >= 1000d)
        {
            StopOwnRequest();
            return 0;
        }
        lastX = currentX;
        lastY = currentY;
        lastZ = currentZ;
        bridge.Wait(5);
    }

    if (!IsCurrentRequest()) return 0;
    (currentX, currentY, currentZ) = ReadPosition();
    if ((currentX != lastX || currentY != lastY || currentZ != lastZ)
        && !string.IsNullOrWhiteSpace(stepCallback)
        && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
        return 0;

    return IsCurrentRequest() && Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) <= safeAccuracy
        && Math.Abs(z - currentZ) <= safeAccuracyZ ? 1 : 0;
}
```

<a name="client-move-to"></a>

## ClassicUOInjectionApiBridge.MoveTo

Übergibt Toleranzen und Bewegungsregeln an Pathfinder und gibt den Startstatus zurück. [Pathfinder.WalkTo](DE-Runtime-Rev3-MoveXY#walk-to)

```csharp INTERNALIMPLEMENTATION
public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,
    bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,
    int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,
    bool betweenTwoCorners = false) => Invoke(() =>
{
    if (_world.Player == null) return 0;
    _manager.StopFollowing();
    Pathfinder pathfinder = _world.Player.Pathfinder;
    bool started = pathfinder.WalkTo(
        x,
        y,
        z,
        Math.Clamp(accuracy, 0, 20),
        running,
        Math.Max(0, staminaThreshold),
        openDoor,
        throughCorner,
        throughNpcs,
        Math.Max(1, heuristicMultiplier),
        Math.Max(0, turnCost),
        exitOnDisconnect,
        Math.Clamp(accuracyZ, 0, 255),
        optimized,
        betweenTwoCorners,
        ScriptPathObstacles.Create(_csharpState, this), incremental: true, moveLimit: MovementDistanceLimit,
        scriptState: _csharpState, retryBlocked: true);
    if (started)
    {
        _lastMovementPathfinder = pathfinder;
        _lastMovementPlayer = _world.Player;
        _lastMovementMap = _world.Map;
        _lastMovementMapIndex = _world.MapIndex;
        Interlocked.Exchange(ref _lastMovementRequestId, pathfinder.AutoWalkRequestGeneration);
        _pathCancellation.Unregister();
        long generation = pathfinder.AutoWalkGeneration;
        if (pathfinder.AutoWalking)
            _pathCancellation = _cancellationToken.Register(() => _manager.ReleaseScriptMovement(pathfinder, generation));
    }
    return started ? 1 : 0;
});
```

<a name="walk-to"></a>

## Pathfinder.WalkTo

Prüft die Startbedingungen und nimmt die Anfrage an. Bei true kann die Suche noch laufen. [AdvancePathSearchSlice](DE-Runtime-Rev3-MoveXY#advance-path-search-slice)

```csharp INTERNALIMPLEMENTATION
public bool WalkTo(int x, int y, int z, int distance, bool? running = null,
    int staminaThreshold = 0, bool openDoor = false, bool throughCorner = false,
    bool throughNpcs = false, int heuristicMultiplier = 120, int turnCost = 0,
    bool exitOnDisconnect = true, int zDistance = int.MaxValue, bool optimized = true,
    bool betweenTwoCorners = false, Func<int, int, bool> forbiddenCell = null,
    bool incremental = true, int? moveLimit = null, InjectionRuntimeState scriptState = null, bool retryBlocked = false)
{
    int maximumDistance = moveLimit ?? _world.BadNewbieScripts?.MovementDistanceLimit ?? 2000;
    if (x < 0 || y < 0 || x > ushort.MaxValue || y > ushort.MaxValue
        || maximumDistance < 0 || _world.Player == null
        || maximumDistance > 0 && Math.Max(Math.Abs(x - _world.Player.X), Math.Abs(y - _world.Player.Y)) > maximumDistance)
        return false;
    if (_world.Player.IsParalyzed && (!retryBlocked || scriptState == null)
        || staminaThreshold > 0 && _world.Player.Stamina < staminaThreshold
        || retryBlocked && !CanStartBlockedRetryRoute(x, y, z))
    {
        return false;
    }

    bool sameScript = scriptState != null && ReferenceEquals(_scriptState, scriptState)
        && ReferenceEquals(_routePlayer, _world.Player) && ReferenceEquals(_routeMap, _world.Map);
    bool continuesScriptFollow = _continueFollowRequest && sameScript && retryBlocked;
    // A replan for the same Follow owner can still reach the rejected edge.
    var corrections = continuesScriptFollow ? _adjacentCorrections : null;
    var bypassCells = continuesScriptFollow ? _bypassCells : null;
    bool relaxTurns = false;
    if (corrections != null)
    {
        long now = Time.Ticks;
        for (int i = corrections.Count - 1; i >= 0; i--)
        {
            var correction = corrections.GetAt(i).Value;
            if (correction.Until <= now) corrections.RemoveAt(i);
            else if (correction.Avoid) relaxTurns = _relaxAdjacentTurns;
        }
    }
    StopAutoWalk(sameScript || _continueFollowRequest && scriptState == null);
    _adjacentCorrections = corrections?.Count > 0 ? corrections : null;
    _bypassCells = bypassCells;
    _relaxAdjacentTurns = relaxTurns;
    _routePlayer = _world.Player;
    _routeMap = _world.Map;
    LastWalkOutcome = WalkOutcome.Active;
    ResetSearchNodes();
    SetSearchStart();
    _endPoint.X = x;
    _endPoint.Y = y;
    _endZ = z;
    _pathfindZDistance = zDistance == int.MaxValue ? int.MaxValue : Math.Clamp(zDistance, 0, 255);
    _pathfindDistance = Math.Max(0, distance);
    _pathSize = 0;
    PathindingCanBeCancelled = true;
    _scriptMovementOptions = running.HasValue;
    _scriptState = scriptState;
    _scriptForbiddenCell = forbiddenCell;
    _runExplicit = running.HasValue;
    _run = running ?? false;
    _staminaThreshold = Math.Max(0, staminaThreshold);
    _openDoor = openDoor;
    _throughCorner = throughCorner;
    _betweenTwoCorners = betweenTwoCorners;
    _throughNpcs = throughNpcs;
    _heuristicMultiplier = optimized ? Math.Max(1, heuristicMultiplier) : 1;
    // Costs use long because routes are not capped at 10,000 edges.
    _turnCost = Math.Clamp(turnCost, 0, 100000);
    _exitOnDisconnect = exitOnDisconnect;
    _optimized = optimized;
    _incrementalSearch = incremental;
    _retryBlocked = retryBlocked;
    _blockedRetryDistanceLimit = maximumDistance;
    _replanRequested = false;
    _replanAttempts = 0;
    _nextReplanAt = 0;
    _lastProgressX = _world.Player.X;
    _lastProgressY = _world.Player.Y;
    _lastProgressZ = _world.Player.Z;
    _lastProgressAt = Time.Ticks;

    // Preserve the established mouse behavior of stopping beside a blocked
    // object. Script accuracy is explicit and must not be silently widened.
    if (!_scriptMovementOptions && _pathfindDistance == 0 && IsBlocked(x, y, z))
        _pathfindDistance = 1;
    AutoWalking = true;

    if (_world.Player.Walker.WalkingFailed)
    {
        _walkResyncStartedAt = Time.Ticks;
        _replanRequested = true;
        return true;
    }

    bool accepted;
    if (_incrementalSearch)
    {
        BeginPathSearch();
        if (_searchPending) AdvancePathSearch();
        accepted = _searchPending || _searchSucceeded;
    }
    else accepted = FindPath();

    if (accepted)
    {
        _pointIndex = 1;
        if (_pathSize == 1 && !HasUnsettledWalkSteps)
        {
            FinishAutoWalk(WalkOutcome.Completed);
            return true;
        }
        if (!_searchPending) ProcessAutoWalk();
        return true;
    }
    return BlockAutoWalk();
}
```

<a name="advance-path-search-slice"></a>

## AdvancePathSearchSlice

Berechnet einen Suchabschnitt und behält den Zustand bei. Rückgabetyp void. [GetClosedNode](DE-Runtime-Rev3-MoveXY#get-closed-node) · [OpenNeighbours](DE-Runtime-Rev3-MoveXY#open-neighbours)

```csharp INTERNALIMPLEMENTATION
private void AdvancePathSearchSlice(double milliseconds)
{
    long started = Stopwatch.GetTimestamp();
    // Finish the current collision expansion before yielding to the game thread.
    while (_searchPending && AutoWalking && CanContinueSearchSlice(
        LastSearchSliceExpansions, Stopwatch.GetTimestamp() - started, milliseconds))
    {
        LastSearchSliceExpansions++;
        OpenNeighbours(GetClosedNode(_searchNode).Point);

        if (!TryCloseCheapestNode())
        {
            _searchPending = false;
            return;
        }

        // Accept only a goal popped from the queue, as in the original A*.
        if (!ReachedGoal(GetClosedNode(_searchNode).Point, out int rejoinIndex))
            continue;

        SavePath(_searchNode, rejoinIndex);
        _searchPending = false;
        _searchSucceeded = true;
        ReleaseOversizedSearchBuffers();
        ScheduleSearchBufferTrim();
    }
    // A search that yielded may have seen a different map snapshot in each slice.
    if (_searchPending) _localRepairMayGrow = true;
}
```

<a name="get-closed-node"></a>

## GetClosedNode

Gibt eine schreibgeschützte Referenz auf den Knoten am angegebenen Index zurück. [OpenNeighbours](DE-Runtime-Rev3-MoveXY#open-neighbours)

```csharp INTERNALIMPLEMENTATION
private ref readonly ClosedNode GetClosedNode(int index)
    => ref _closedNodes[index / CLOSED_NODES_PER_BLOCK][index % CLOSED_NODES_PER_BLOCK];
```

<a name="open-neighbours"></a>

## OpenNeighbours

Prüft acht Nachbarn und stellt begehbare Kandidaten in die Warteschlange. Rückgabetyp void. [CanWalk](DE-Runtime-Rev3-MoveXY#can-walk) · [EnqueueNeighbour](DE-Runtime-Rev3-MoveXY#enqueue-neighbour)

```csharp INTERNALIMPLEMENTATION
private void OpenNeighbours(PathStep point)
{
    // A diagonal may inspect the same straight edge as another diagonal
    // or as its own neighbour. Reuse it within this node's expansion.
    Span<short> cardinalHeights = stackalloc short[4];
    cardinalHeights.Fill(short.MinValue);
    for (int i = 0; i < 8; i++)
    {
        if (_localRepairRadius != 0 &&
            LocalDistance(point.X + _offsetX[i], point.Y + _offsetY[i]) > _localRepairRadius)
        {
            _localRepairMayGrow = true;
            continue;
        }

        Direction direction = (Direction)i;
        int x = point.X;
        int y = point.Y;
        sbyte z = point.Z;
        if (!CanWalk(ref direction, ref x, ref y, ref z, false, cardinalHeights))
            continue;

        EnqueueNeighbour(new PathStep(x, y, z, direction), point.Direction, (i & 1) != 0);
    }
}
```

<a name="can-walk"></a>

## CanWalk

Gibt an, ob der Schritt möglich ist, und aktualisiert X/Y/Z über ref. [OpenNeighbours](DE-Runtime-Rev3-MoveXY#open-neighbours)

```csharp INTERNALIMPLEMENTATION
private bool CanWalk(ref Direction direction, ref int x, ref int y, ref sbyte z,
    bool allowAlternateDirection, Span<short> cardinalHeights)
{
    int newX = x;
    int newY = y;
    sbyte newZ = z;
    byte newDirection = (byte) direction;
    GetNewXY((byte) direction, ref newX, ref newY);
    bool passed = CalculateCachedNewZ(newX, newY, ref newZ, newDirection, cardinalHeights);

    if ((sbyte) direction % 2 != 0)
    {
        if (passed)
        {
            int blockedSides = 0;
            for (int i = 0; i < 2; i++)
            {
                int testX = x;
                int testY = y;
                sbyte testZ = z;
                byte testDir = (byte) (((byte) direction + _dirOffset[i]) % 8);
                GetNewXY(testDir, ref testX, ref testY);
                if (!CalculateCachedNewZ(testX, testY, ref testZ, testDir, cardinalHeights))
                    blockedSides++;
            }

            if (blockedSides == 1 && !_throughCorner)
                passed = false;
            else if (blockedSides == 2 && !_betweenTwoCorners)
                passed = false;
        }

        if (!passed && allowAlternateDirection)
        {
            for (int i = 0; i < 2 && !passed; i++)
            {
                newX = x;
                newY = y;
                newZ = z;
                newDirection = (byte) (((byte) direction + _dirOffset[i]) % 8);
                GetNewXY(newDirection, ref newX, ref newY);
                passed = CalculateCachedNewZ(newX, newY, ref newZ, newDirection, cardinalHeights);
            }
        }
    }

    if (passed)
    {
        if (AutoWalking && !_ignoreRejectedEdges && IsRejectedEdge(x, y, z, newX, newY, newZ))
            return false;
        x = newX;
        y = newY;
        z = newZ;
        direction = (Direction) newDirection;
    }

    return passed;
}
```

<a name="enqueue-neighbour"></a>

## EnqueueNeighbour

Bewertet einen Nachbarn und fügt ihn der Suchwarteschlange hinzu. Rückgabetyp void. [OpenNeighbours](DE-Runtime-Rev3-MoveXY#open-neighbours)

```csharp INTERNALIMPLEMENTATION
private void EnqueueNeighbour(PathStep point, Direction previous, bool diagonal)
{
    ulong position = PositionKey(point.X, point.Y, point.Z);
    ulong key = NodeKey(position, point.Direction);
    if (_closedNodeKeys.Contains(key))
        return;

    long startCost = _costFromStart + MovementCost(previous, point.Direction, diagonal);
    if (_scriptMovementOptions && _searchTurnCost > 0)
    {
        if (_bestPositionCosts.TryGetValue(position, out long bestCost))
        {
            // Another arrival can match this heading with at most one extra turn.
            if (startCost >= bestCost + _searchTurnCost)
                return;
            if (startCost < bestCost)
                _bestPositionCosts[position] = startCost;
        }
        else
            _bestPositionCosts.Add(position, startCost);
    }

    if (_openNodeIndices.TryGetValue(key, out int index))
    {
        if (_openList[index].CostFromStart <= startCost)
            return;
    }
    else
    {
        if (!_freeOpenSlots.TryPop(out index))
        {
            index = _nextOpenSlot;
            EnsureNodeCapacity(ref _openList, ++_nextOpenSlot);
        }
        _openNodeIndices.Add(key, index);
        _openList[index].CostToGoal = GetGoalDistCost(point.X, point.Y);
        _openList[index].Used = true;
    }

    ref OpenNode node = ref _openList[index];
    node.Point = point;
    node.ParentIndex = _searchNode;
    node.CostFromStart = startCost;
    _openNodeQueue.Enqueue(index, (node.Cost, node.CostToGoal));
}
```
