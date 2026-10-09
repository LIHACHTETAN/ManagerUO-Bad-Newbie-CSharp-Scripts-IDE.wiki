# UO.Moving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the movement of your character.

## Exact syntax

```text
UO.Moving() -> Integer
```

## Parameters

No parameters.

## Returns

Integer Boolean (1/0): 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both are missing or the character is not loaded. This is not a confirmation of achieving a goal or the number of steps.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RegisterCharacterGetterAliases

Checks the movement of your character.

Registered forms:
```text
UO.Moving() -> Integer
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
            AddInteger(() => bridge.IsMoving(), "Moving", "IsMoving");
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. Dead

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Dead`.

#### 3. IsDead

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsDead`.

#### 4. GetHP

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetHP`.

#### 5. GetMaxHP

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMaxHP`.

#### 6. GetX

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 7. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 8. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 9. GetDir

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDir`.

#### 10. GetNotoriety

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetNotoriety`.

#### 11. Exists

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Exists`.

#### 12. Hidden

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Hidden`.

#### 13. Poisoned

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Poisoned`.

#### 14. GetLocked

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLocked`.

#### 15. Flying

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Flying`.

#### 16. IsMoving

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsMoving`.

#### 17. IsOnline

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsOnline`.

#### 18. GetName

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

Tested fragment C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

Integer Boolean (1/0): 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both are missing or the character is not loaded. This is not a confirmation of achieving a goal or the number of steps.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the movement of your character.
#
# Integer Boolean (1/0): 1 - automatic Pathfinder is active or there is still a character in the queue
# steps; 0 - both are missing or the character is not loaded. This is not confirmation of goal achievement and does not
# number of steps.

SUB Main()
    # Empty parentheses read self. active - number 1 or 0; the message text serves as an example of processing
    # branches.
    # 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both
    # are missing or the character is not loaded. This is not confirmation of goal achievement or quantity
    # steps.

    VAR active = UO.Moving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- Empty parentheses read self. active - number 1 or 0; The message text serves as an example of branch processing.
- 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both are missing or the character is not loaded. This is not a confirmation of achieving a goal or the number of steps.

### Check based on character availability

```vb
# Check based on character availability
#
# Checks the movement of your character.
#
# Integer Boolean (1/0): 1 - automatic Pathfinder is active or there is still a character in the queue
# steps; 0 - both are missing or the character is not loaded. This is not confirmation of goal achievement and does not
# number of steps.

SUB Main()
    # The command has no object argument: even after Exists(self) it only reads its own
    # condition.
    # Exists(self) checks the player's workload separately from the requested flag. Between checks
    # the world can change.

    IF UO.Exists('self') THEN
        VAR state = UO.Moving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**Parameter and execution notes:**

- The command has no object argument: even after Exists(self) it only reads its own state.
- Exists(self) checks the player's workload separately from the requested flag. The world can change between checks.

### Notice the change in state without endless waiting

```vb
# Notice the change in state without endless waiting
#
# Checks the movement of your character.
#
# Integer Boolean (1/0): 1 - automatic Pathfinder is active or there is still a character in the queue
# steps; 0 - both are missing or the character is not loaded. This is not confirmation of goal achievement and does not
# number of steps.

SUB Main()
    # Two calls with no arguments read self; WAIT(500) - pause for half a second.
    # Two flag snapshots are compared. Transitions between shots may be skipped; this is not a subscription
    # for all server events.

    VAR before = UO.Moving()
    WAIT(500)
    VAR after = UO.Moving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Two calls with no arguments read self; WAIT(500) - pause for half a second.
- Two flag snapshots are compared. Transitions between shots may be skipped; it is not a subscription to all server events.

---

[ru](API-UO-Moving) · [en](API-UO-Moving-en) · [uk](API-UO-Moving-uk) · [de](API-UO-Moving-de) · [fr](API-UO-Moving-fr) · [it](API-UO-Moving-it) · [es](API-UO-Moving-es) · [zh-tw](API-UO-Moving-zh-tw) · [ja](API-UO-Moving-ja) · [ko](API-UO-Moving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
