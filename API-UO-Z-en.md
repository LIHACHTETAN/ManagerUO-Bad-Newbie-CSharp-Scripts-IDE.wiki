# UO.Z

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the height of Z from the client model.

## Exact syntax

```text
UO.Z() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - object height in world units, usually -128..127. This is not a floor number or a layer of equipment. 0 may be a real height or the result of a missing object.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RegisterCharacterGetterAliases

Reads the height of Z from the client model.

Registered forms:
```text
UO.Z() -> Integer
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
            AddInteger(() => bridge.GetY(bridge.Self), "Y", "GetY");
            AddInteger(() => bridge.GetZ(bridge.Self), "Z", "GetZ");
            AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
            AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
            AddState(IsDeadState, "Dead", "IsDead", "GetDead");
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

Integer - object height in world units, usually -128..127. This is not a floor number or a layer of equipment. 0 may be a real height or the result of a missing object.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the height of Z from the client model.
#
# Integer is the height of the object in world units, usually -128..127. This is not a floor number or a layer
# equipment. 0 may be a real height or the result of a missing object.

SUB Main()
    # The call without arguments refers to self. The height of z is stored in value.
    # STR converts the number for output and does not change the meaning of the result.

    VAR value = UO.Z()
    UO.Print('Z: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The height of z is stored in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the height of Z from the client model.
#
# Integer is the height of the object in world units, usually -128..127. This is not a floor number or a layer
# equipment. 0 may be a real height or the result of a missing object.

SUB Main()
    # The value is read once without any arguments. The height z is used in the calculation shown or
    # condition.
    # Numeric thresholds are examples of script conditions and not new client limits. The field saves server
    # units and limitations described above.

    VAR value = UO.Z()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Height above land: ' + STR(value - land[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The height z is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the height of Z from the client model.
#
# Integer is the height of the object in world units, usually -128..127. This is not a floor number or a layer
# equipment. 0 may be a real height or the result of a missing object.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds
    # between pictures.
    # The change compared is: height Z. An example does not change anything in the world and does not wait endlessly.
    # Events within this second may be missed.

    VAR before = UO.Z()
    WAIT(1000)
    VAR after = UO.Z()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- The change compared is: height Z. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-Z) · [en](API-UO-Z-en) · [uk](API-UO-Z-uk) · [de](API-UO-Z-de) · [fr](API-UO-Z-fr) · [it](API-UO-Z-it) · [es](API-UO-Z-es) · [zh-tw](API-UO-Z-zh-tw) · [ja](API-UO-Z-ja) · [ko](API-UO-Z-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
