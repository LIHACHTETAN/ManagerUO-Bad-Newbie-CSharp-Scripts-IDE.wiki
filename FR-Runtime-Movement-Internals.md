# Du déclenchement du mouvement au pas

[Українська](Runtime-Movement-Internals) · [Русский](RU-Runtime-Movement-Internals) · [English](EN-Runtime-Movement-Internals) · [Deutsch](DE-Runtime-Movement-Internals) · [Français](FR-Runtime-Movement-Internals) · [Italiano](IT-Runtime-Movement-Internals) · [Español](ES-Runtime-Movement-Internals) · [繁體中文](ZH-TW-Runtime-Movement-Internals) · [日本語](JA-Runtime-Movement-Internals) · [한국어](KO-Runtime-Movement-Internals)

[UO.Follow](FR-UO-Topic-movement#uo-follow) · [UO.FollowState](FR-API-UO-FollowState) · [UO.MoveXY](FR-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz) · [UO.moveHiddenObstacleRadius](FR-API-UO-moveHiddenObstacleRadius)

- [ClassicUOInjectionApiBridge.Follow / FollowPoint](FR-Runtime-Movement-Internals#follow-request) · [NativeFollowController.GetState](FR-Runtime-Movement-Internals#follow-state)
- [Pathfinder.WalkTo](FR-Runtime-Movement-Internals#search-route) · [Pathfinder.OpenNeighbours](FR-Runtime-Movement-Internals#search-neighbours) · [Pathfinder.GetClosedNode](FR-Runtime-Movement-Internals#closed-node)
- [Pathfinder.IssueAutoStep](FR-Runtime-Movement-Internals#issue-step) · [PlayerMobile.WalkCore](FR-Runtime-Movement-Internals#queue-step) · [Pathfinder.RecordStepDispatch](FR-Runtime-Movement-Internals#record-dispatch)
- [Pathfinder.WalkAcknowledgementExpired](FR-Runtime-Movement-Internals#wait-acknowledgement) · [Pathfinder.RecoverOverdueStep](FR-Runtime-Movement-Internals#recover-unsent-step)
- [Pathfinder.CreateHiddenRecovery](FR-Runtime-Movement-Internals#hidden-obstacle) · [Pathfinder.GetHiddenRecoveryRadius](FR-Runtime-Movement-Internals#hidden-radius)

Les scripts appellent les commandes UO publiques. Le code interne du moteur figure ci-dessous.

<a name="follow-request"></a>

## ClassicUOInjectionApiBridge.Follow / FollowPoint

UO.Follow lance un trajet en arrière-plan. UO.MoveXY et UO.MoveXYZ attendent le résultat de leur demande. L’acceptation de la demande ne confirme pas l’arrivée.

[Pathfinder.WalkFollowTo](FR-Runtime-Movement-Internals#follow-path) · [NativeFollowController.GetState](FR-Runtime-Movement-Internals#follow-state)

`Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1779`

```csharp INTERNALIMPLEMENTATION
public int Follow(int target, int distance, bool running) => Follow(target, distance, running, null);
public int Follow(int target, int distance, bool running, FollowStopCondition[] conditions) => Invoke(() =>
{
    if (!_manager.IsRuntimeEnabled) return 0;
    if (!_manager.FollowController.Start(unchecked((uint)target), distance, running, _cancellationToken, conditions,
            moveLimit: MovementDistanceLimit, scriptState: _csharpState, obstacleWorld: this))
        return 0;
    Client.Game?.GetScene<GameScene>()?.StopFollowing(stopScript: false);
    return 1;
});
public int FollowPoint(int x, int y, int? z, int distance, bool running, FollowStopCondition[] conditions) => Invoke(() =>
{
    if (!_manager.IsRuntimeEnabled) return 0;
    if (!_manager.FollowController.StartAt(x, y, z, distance, running, _cancellationToken, conditions,
            moveLimit: MovementDistanceLimit, scriptState: _csharpState, obstacleWorld: this))
        return 0;
    Client.Game?.GetScene<GameScene>()?.StopFollowing(stopScript: false);
    return 1;
});
```

<a name="follow-bridge"></a>

## ClassicUOInjectionApiBridge.FollowState

GetState vérifie le propriétaire, la carte et le trajet. 0 indique l’absence de trajet actif pour cette exécution. 1 couvre la recherche, le déplacement, l’attente de confirmation et la reprise après reconnexion. 2 indique un détour autour d’un obstacle invisible. À 0, vérifiez X/Y/Z et les tolérances pour confirmer l’arrivée.

[BadNewbieInjectionManager.GetFollowState](FR-Runtime-Movement-Internals#follow-manager)

`Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1777`

```csharp INTERNALIMPLEMENTATION
public int FollowState() => Invoke(() => _manager.IsRuntimeEnabled
    ? _manager.GetFollowState(_csharpState, _cancellationToken) : 0);
```

<a name="follow-manager"></a>

## BadNewbieInjectionManager.GetFollowState

[NativeFollowController.GetState](FR-Runtime-Movement-Internals#follow-state)

`Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:407`

```csharp INTERNALIMPLEMENTATION
internal int GetFollowState(InjectionRuntimeState scriptState, CancellationToken owner)
    => _follow?.GetState(scriptState, owner) ?? 0;
```

<a name="follow-state"></a>

## NativeFollowController.GetState

[Pathfinder.RecoverOverdueStep](FR-Runtime-Movement-Internals#recover-unsent-step) · [Pathfinder.CreateHiddenRecovery](FR-Runtime-Movement-Internals#hidden-obstacle)

`Project_Full/src/ClassicUO.Client/Game/Managers/NativeFollowController.cs:64`

```csharp INTERNALIMPLEMENTATION
internal int GetState(InjectionRuntimeState scriptState, CancellationToken owner)
{
    if (scriptState == null || !ReferenceEquals(_scriptState, scriptState) || owner != _owner
        || _owner.IsCancellationRequested || _startedVersion != Volatile.Read(ref _cancelVersion))
        return 0;
    if (_reconnectPlayer != 0) return 1;

    if (!ReferenceEquals(_world.Map, _ownedMap) || !IsCurrentFollow()
        || _movement.Generation != _ownershipGeneration || PathTimedOut)
        return 0;

    if (_movement is Movement { RecoveringHiddenObstacle: true })
        return 2;

    if (_pointMode && _pathGeneration >= 0 && !_movement.Walking && !_movement.Planning && !HasQueuedSteps)
        return 0;

    return 1;
}
```

<a name="script-move"></a>

## ClassicUOInjectionApiBridge.MoveTo

[Pathfinder.WalkTo](FR-Runtime-Movement-Internals#search-route) · [Pathfinder.RecoverOverdueStep](FR-Runtime-Movement-Internals#recover-unsent-step)

`Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1798`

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
        scriptState: _csharpState, retryBlocked: true, stepDispatchWatch: Pathfinder.StepDispatchWatch.ScriptMove);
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

<a name="follow-path"></a>

## Pathfinder.WalkFollowTo

[Pathfinder.WalkTo](FR-Runtime-Movement-Internals#search-route)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:2060`

```csharp INTERNALIMPLEMENTATION
internal bool WalkFollowTo(int x, int y, int z, int distance, bool running, int zDistance,
    long previousRequest, bool nativeMovement, int? moveLimit = null,
    InjectionRuntimeState scriptState = null, Func<int,int,bool> forbiddenCell = null, bool retryBlocked = false)
{
    _continueFollowRequest = previousRequest == AutoWalkRequestGeneration
        && ReferenceEquals(_routePlayer, _world.Player) && ReferenceEquals(_routeMap, _world.Map);
    try
    {
        return WalkTo(x, y, z, distance, nativeMovement ? null : running,
            staminaThreshold: scriptState?.MoveCheckStamina ?? 0,
            openDoor: scriptState?.MoveOpenDoor != 0 && scriptState != null,
            throughCorner: scriptState?.MoveThroughCorner != 0 && scriptState != null,
            throughNpcs: scriptState != null && _world.Player.Stamina >= scriptState.MoveThroughNpc,
            heuristicMultiplier: scriptState?.MoveHeuristicMultiplier ?? 120,
            turnCost: scriptState?.MoveTurnCost ?? 0,
            exitOnDisconnect: scriptState?.MoveExitOnDisconnect != 0,
            zDistance: zDistance, betweenTwoCorners: scriptState?.MoveBetweenTwoCorners != 0 && scriptState != null,
            forbiddenCell: forbiddenCell, incremental: true, moveLimit: moveLimit, scriptState: scriptState,
             retryBlocked: retryBlocked, stepDispatchWatch: StepDispatchWatch.Follow);
    }
    finally { _continueFollowRequest = false; }
}
```

<a name="search-route"></a>

## Pathfinder.WalkTo

WalkTo reçoit les coordonnées, les tolérances horizontale et verticale et les options de déplacement. OpenNeighbours place les voisins franchissables dans la file de recherche. GetClosedNode renvoie une référence en lecture seule vers un nœud fermé.

[Pathfinder.OpenNeighbours](FR-Runtime-Movement-Internals#search-neighbours) · [Pathfinder.GetClosedNode](FR-Runtime-Movement-Internals#closed-node) · [Pathfinder.IssueAutoStep](FR-Runtime-Movement-Internals#issue-step)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:1248`

```csharp INTERNALIMPLEMENTATION
public bool WalkTo(int x, int y, int z, int distance, bool? running = null,
    int staminaThreshold = 0, bool openDoor = false, bool throughCorner = false,
    bool throughNpcs = false, int heuristicMultiplier = 120, int turnCost = 0,
    bool exitOnDisconnect = true, int zDistance = int.MaxValue, bool optimized = true,
    bool betweenTwoCorners = false, Func<int, int, bool> forbiddenCell = null,
    bool incremental = true, int? moveLimit = null, InjectionRuntimeState scriptState = null, bool retryBlocked = false,
    StepDispatchWatch stepDispatchWatch = StepDispatchWatch.None)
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
    _stepDispatchWatch = stepDispatchWatch;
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

<a name="search-neighbours"></a>

## Pathfinder.OpenNeighbours

[Pathfinder.GetClosedNode](FR-Runtime-Movement-Internals#closed-node)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:991`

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

<a name="closed-node"></a>

## Pathfinder.GetClosedNode

[Pathfinder.OpenNeighbours](FR-Runtime-Movement-Internals#search-neighbours)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:1059`

```csharp INTERNALIMPLEMENTATION
private ref readonly ClosedNode GetClosedNode(int index)
    => ref _closedNodes[index / CLOSED_NODES_PER_BLOCK][index % CLOSED_NODES_PER_BLOCK];
```

<a name="issue-step"></a>

## Pathfinder.IssueAutoStep

IssueAutoStep passe la direction et le mode course à WalkCore. Pour une route surveillée, le pas prédit est enregistré après la mise en file du paquet sortant. RecordStepDispatch actualise les minuteries selon ce résultat.

[PlayerMobile.WalkCore](FR-Runtime-Movement-Internals#queue-step)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:2725`

```csharp INTERNALIMPLEMENTATION
private bool IssueAutoStep(Direction direction, bool exactHiddenStep)
{
    if (_openDoor && !_world.Player.TryOpenDoor(direction, true))
        GameActions.OpenDoor();

    IsIssuingAutoStep = true;
    _issuingExactHiddenStep = exactHiddenStep;
    try
    {
        return UsesScriptBypass ? _world.Player.WalkWithFrozenProbe(direction, _run) : _world.Player.Walk(direction, _run);
    }
    finally
    {
        IsIssuingAutoStep = false;
        _issuingExactHiddenStep = false;
    }
}
```

<a name="queue-step"></a>

## PlayerMobile.WalkCore

[Pathfinder.RecordStepDispatch](FR-Runtime-Movement-Internals#record-dispatch) · [Pathfinder.WalkAcknowledgementExpired](FR-Runtime-Movement-Internals#wait-acknowledgement)

`Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:982`

```csharp INTERNALIMPLEMENTATION
private bool WalkCore(Direction direction, bool run, bool forcePacket, bool allowFrozenProbe)
{
    if (World.ViewWalk is { } relay) return relay(direction, run);
    bool frozenProbe = IsParalyzed && allowFrozenProbe;
    if (Walker.WalkingFailed || Walker.LastStepRequestTime > Time.Ticks || Walker.StepsCount >= Constants.MAX_STEP_COUNT
        || frozenProbe && !CanProbeFrozenMovement
        || IsParalyzed && !allowFrozenProbe && Client.UO.Version >= ClientVersion.CV_60142)
    {
        return false;
    }

    // Run this for every attempted step, including a step that will be
    // rejected by CanWalk while a closed door is still blocking it.
    // OnPositionChanged/OnDirectionChanged alone miss that case when
    // the player is already facing the door.
    TryOpenDoorForCurrentMovement(direction);

    var scriptMovement = CurrentScriptSettings;
    run |= scriptMovement?.AlwaysRun ?? ProfileManager.CurrentProfile.AlwaysRun;

    if (SpeedMode >= CharacterSpeedType.CantRun
        || Stamina <= 1 && !IsDead && (scriptMovement == null || scriptMovement.MoveCheckStamina > 0)
        || IsHidden && (scriptMovement?.AlwaysRunUnlessHidden ?? ProfileManager.CurrentProfile.AlwaysRunUnlessHidden))
    {
        run = false;
    }

    int x = X;
    int y = Y;
    sbyte z = Z;

    if (!_serverDirectionInitialized)
    {
        _serverDirection = Direction;
        _serverDirectionInitialized = true;
    }

    // Use the server-synced direction for walk calculations, not the visual Direction,
    // which may have been updated by coalescing without sending a packet.
    Direction oldDirection = _serverDirection;

    bool emptyStack = Steps.Count == 0;

    if (!emptyStack)
    {
        ref Step walkStep = ref Steps.Back();
        x = walkStep.X;
        y = walkStep.Y;
        z = walkStep.Z;
        oldDirection = (Direction) walkStep.Direction;
    }

    sbyte oldZ = z;
    int fromX = x, fromY = y;
    ushort walkTime = (ushort)MovementSpeed.TurnDelay;

    if ((oldDirection & Direction.Mask) == (direction & Direction.Mask))
    {
        Direction newDir = direction;
        int newX = x;
        int newY = y;
        sbyte newZ = z;

        if (!Pathfinder.CanWalk(ref newDir, ref newX, ref newY, ref newZ))
        {
            return false;
        }

        if ((direction & Direction.Mask) != newDir)
        {
            direction = newDir;
        }
        else
        {
            direction = newDir;
            x = newX;
            y = newY;
            z = newZ;

            walkTime = (ushort) MovementSpeed.TimeToCompleteMovement(run, IsMounted || SpeedMode == CharacterSpeedType.FastUnmount || SpeedMode == CharacterSpeedType.FastUnmountAndCantRun || IsFlying, CurrentScriptSettings);
        }
    }
    else
    {
        Direction newDir = direction;
        int newX = x;
        int newY = y;
        sbyte newZ = z;

        if (!Pathfinder.CanWalk(ref newDir, ref newX, ref newY, ref newZ))
        {
            if ((oldDirection & Direction.Mask) == newDir)
            {
                return false;
            }
        }

        if ((oldDirection & Direction.Mask) == newDir)
        {
            x = newX;
            y = newY;
            z = newZ;

            walkTime = (ushort) MovementSpeed.TimeToCompleteMovement(run, IsMounted || SpeedMode == CharacterSpeedType.FastUnmount || SpeedMode == CharacterSpeedType.FastUnmountAndCantRun || IsFlying, CurrentScriptSettings);
        }

        direction = newDir;
    }

    // Adaptive coalescing: only suppress direction-only packets when the server
    // is falling behind (3+ unconfirmed packets). This allows full-speed spinning
    // when the connection is healthy and automatically backs off under congestion.
    if (!forcePacket && walkTime == (ushort)MovementSpeed.TurnDelay && Walker.UnacceptedPacketsCount >= 3)
    {
        Direction = direction;
        Walker.LastStepRequestTime = Time.Ticks + walkTime;

        return true;
    }

    CloseBank();

    bool watchedStep = Pathfinder.IsSendingWatchedStep;
    if (watchedStep)
    {
        // Create a predicted step only if its packet was actually enqueued.
        uint key = Walker.FastWalkStack.PeekValue(out int keySlot);
        bool dispatched = NetClient.Socket.Send_WalkRequest(direction, Walker.WalkSequence, run, key);
        Pathfinder.RecordStepDispatch(dispatched);
        if (!dispatched) return false;
        Walker.FastWalkStack.SetValue(keySlot, 0);
    }

    if (emptyStack)
    {
        if (!IsWalking)
        {
            SetAnimation(0xFF);
        }

        LastStepTime = Time.Ticks;
    }

    ref StepInfo step = ref Walker.StepInfos[Walker.StepsCount];
    step.Sequence = Walker.WalkSequence;
    step.Accepted = false;
    step.Running = run;
    step.OldDirection = (byte) (oldDirection & Direction.Mask);
    step.Direction = (byte) direction;
    step.Timer = Time.Ticks;
    step.X = (ushort) x;
    step.Y = (ushort) y;
    step.Z = z;
    step.FromX = (ushort)fromX; step.FromY = (ushort)fromY; step.FromZ = oldZ;
    step.PathRequestGeneration = Pathfinder.AutoWalkRequestGeneration;
    step.IsPathMovement = Pathfinder.IsIssuingAutoStep && (fromX != x || fromY != y);
    step.IsFrozenRouteProbe = frozenProbe && Pathfinder.IsIssuingAutoStep;
    step.NoRotation = step.OldDirection == (byte) direction && oldZ - z >= 11;

    Walker.StepsCount++;

    Steps.AddToBack
    (
        new Step
        {
            X = x,
            Y = y,
            Z = z,
            Direction = (byte) direction,
            Run = run
        }
    );


    if (frozenProbe) _lastFrozenProbeAt = Time.Ticks;
    if (!watchedStep)
        NetClient.Socket.Send_WalkRequest(direction, Walker.WalkSequence, run, Walker.FastWalkStack.GetValue());

    _serverDirection = direction;


    if (Walker.WalkSequence == 0xFF)
    {
        Walker.WalkSequence = 1;
    }
    else
    {
        Walker.WalkSequence++;
    }

    Walker.UnacceptedPacketsCount++;

    AddToTile();

    Walker.LastStepRequestTime = Time.Ticks + walkTime;
    if (Client.UO.Animations != null)
        GetGroupForAnimation(this, 0, true);

    return true;
}
```

<a name="record-dispatch"></a>

## Pathfinder.RecordStepDispatch

[Pathfinder.RecoverOverdueStep](FR-Runtime-Movement-Internals#recover-unsent-step)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:2498`

```csharp INTERNALIMPLEMENTATION
internal void RecordStepDispatch(bool dispatched)
{
    if (dispatched)
        _stepDispatchDueAt = null;
    else
        _refusedStepDispatchAt = Time.Ticks;
}
```

<a name="wait-acknowledgement"></a>

## Pathfinder.WalkAcknowledgementExpired

WalkAcknowledgementExpired vérifie l’ancienneté du premier pas non confirmé. Après un refus, le trajet peut attendre avant de réessayer ou commencer un détour.

[PlayerMobile.WalkCore](FR-Runtime-Movement-Internals#queue-step)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:2486`

```csharp INTERNALIMPLEMENTATION
private bool WalkAcknowledgementExpired()
{
    WalkerManager walker = _world.Player.Walker;
    for (int i = 0; i < walker.StepsCount; i++)
    {
        ref readonly StepInfo step = ref walker.StepInfos[i];
        if (!step.Accepted)
            return unchecked(Time.Ticks - (uint)step.Timer) >= WalkerManager.STEP_ACK_TIMEOUT_MS;
    }
    return false;
}
```

<a name="recover-unsent-step"></a>

## Pathfinder.RecoverOverdueStep

RecoverOverdueStep mesure 2 000 ms de disponibilité du pas sans mise en file du paquet. La recherche, une confirmation en attente, la paralysie, le manque d’endurance et les autres conditions réinitialisent ce délai. true indique une tentative de recalcul, même en cas d’échec.

[Pathfinder.WalkTo](FR-Runtime-Movement-Internals#search-route) · [Pathfinder.IssueAutoStep](FR-Runtime-Movement-Internals#issue-step)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:2514`

```csharp INTERNALIMPLEMENTATION
internal bool RecoverOverdueStep(long now)
{
    PlayerMobile player = _world.Player;
    // Only time when this route can submit a step counts as a stall.
    if (_stepDispatchWatch == StepDispatchWatch.None || !AutoWalking || !_world.InGame || IsPathSearchPending || IsWaitingForBlockedRetry
        || _hiddenRecovery != null || _replanRequested || _confirmedCycleLength != 0
        || _pointIndex < 0 || _pointIndex >= _pathSize
        || _world.ViewWalk != null || !NetClient.Socket.IsConnected
        || player == null || !ReferenceEquals(_routePlayer, player) || !ReferenceEquals(_routeMap, _world.Map)
        || player.IsParalyzed || player.Walker.WalkingFailed || HasUnsettledWalkSteps
        || player.Stamina < _staminaThreshold || Time.Ticks < player.Walker.LastStepRequestTime)
    {
        _stepDispatchDueAt = null;
        return false;
    }

    _stepDispatchDueAt ??= now;
    if (now - _stepDispatchDueAt.Value < NO_PROGRESS_REPLAN_MS)
        return false;

    _stepDispatchDueAt = null;
    _refusedStepDispatchAt = null;
    if (!RebuildPathFromCurrentPosition(-1))
        BlockAutoWalk();
    else
        ProcessAutoWalk();
    return true;
}
```

<a name="hidden-obstacle"></a>

## Pathfinder.CreateHiddenRecovery

CreateHiddenRecovery part de l’origine du pas refusé. GetHiddenRecoveryRadius reçoit ses X/Y et renvoie le rayon effectif borné par la carte. UO.moveHiddenObstacleRadius lit le réglage sans argument ou le modifie pour l’exécution en cours avec un nombre positif de cases. Sa valeur initiale est 10.

[Pathfinder.GetHiddenRecoveryRadius](FR-Runtime-Movement-Internals#hidden-radius)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:1760`

```csharp INTERNALIMPLEMENTATION
private HiddenObstacleRecovery CreateHiddenRecovery(in StepInfo step, sbyte originZ, sbyte destinationZ, Direction heading)
{
    int blockedIndex = FindDeniedPathIndex(in step, _path, _pathSize, _pointIndex);
    if (blockedIndex < 0) blockedIndex = _pointIndex;
    return new HiddenObstacleRecovery((step.FromX, step.FromY, originZ), (step.X, step.Y, destinationZ),
        heading, GetHiddenRecoveryRadius(step.FromX, step.FromY), blockedIndex);
}
```

<a name="radius-setting"></a>

## InjectionApiUO.Register · UO.moveHiddenObstacleRadius

[Pathfinder.GetHiddenRecoveryRadius](FR-Runtime-Movement-Internals#hidden-radius)

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:856`

```csharp INTERNALIMPLEMENTATION
metadata.Add(new NativeSubrutineDefinition("UO.moveHiddenObstacleRadius", 0,
    _ => new InjectionValue(state.MoveHiddenObstacleRadius), Array.Empty<string>(),
    new[] { "STATE -> InjectionRuntimeState.MoveHiddenObstacleRadius; default 10" },
    InjectionValueKind.Integer));
metadata.Add(new NativeSubrutineDefinition("UO.moveHiddenObstacleRadius", 1,
    values =>
    {
        int cells = NumberConversions.ToInt(values[0]);
        if (cells <= 0)
            throw new NativeSubrutineException("UO.moveHiddenObstacleRadius requires a positive radius in tiles.");
        state.MoveHiddenObstacleRadius = cells;
        return new InjectionValue(cells);
    }, new[] { "cells" },
    new[] { "STATE -> InjectionRuntimeState.MoveHiddenObstacleRadius; radius from the rejected step's origin" },
    InjectionValueKind.Integer));
```

<a name="hidden-radius"></a>

## Pathfinder.GetHiddenRecoveryRadius

[InjectionApiUO.Register · UO.moveHiddenObstacleRadius](FR-Runtime-Movement-Internals#radius-setting)

`Project_Full/src/ClassicUO.Client/Game/Pathfinder.cs:1806`

```csharp INTERNALIMPLEMENTATION
private int GetHiddenRecoveryRadius(int x, int y)
{
    int requested = Math.Max(1, _scriptState?.MoveHiddenObstacleRadius
        ?? InjectionRuntimeState.DefaultMoveHiddenObstacleRadius);
    int map = _world.Map?.Index ?? -1;
    int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
    int maxX = ushort.MaxValue, maxY = ushort.MaxValue;
    if (blocks != null && (uint)map < blocks.GetLength(0) && blocks.GetLength(1) > 1
        && blocks[map, 0] > 0 && blocks[map, 1] > 0)
    {
        maxX = (int)Math.Min(maxX, (long)blocks[map, 0] * 8 - 1);
        maxY = (int)Math.Min(maxY, (long)blocks[map, 1] * 8 - 1);
    }
    int usableRadius = Math.Max(Math.Max(x, maxX - x), Math.Max(y, maxY - y));
    return Math.Min(requested, Math.Max(1, usableRadius));
}
```
