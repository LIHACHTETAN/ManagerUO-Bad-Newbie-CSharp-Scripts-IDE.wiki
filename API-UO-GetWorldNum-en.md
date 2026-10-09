# UO.GetWorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the current card number from the client model.

## Exact syntax

```text
UO.GetWorldNum() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 is a full-fledged card, not a sign of an error.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RegisterCharacterGetterAliases

Reads the current card number from the client model.

Registered forms:
```text
UO.GetWorldNum() -> Integer
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
            AddInteger(() => bridge.Sex, "Sex", "GetSex");
            AddInteger(() => bridge.WorldNumber, "WorldNum", "GetWorldNum");
            AddInteger(() => bridge.GetX(bridge.Self), "X", "GetX");
            AddInteger(() => bridge.GetY(bridge.Self), "Y", "GetY");
            AddInteger(() => bridge.GetZ(bridge.Self), "Z", "GetZ");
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

Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 is a full-fledged card, not a sign of an error.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # The call without arguments refers to self. The current card number is stored in value.
    # STR converts the number for output and does not change the meaning of the result.

    VAR value = UO.GetWorldNum()
    UO.Print('GetWorldNum: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The current card number is stored in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # The value is read once without any arguments. The current card number is used in the shown
    # calculation or condition.
    # Numeric thresholds are examples of script conditions and not new client limits. The field saves server
    # units and limitations described above.

    VAR value = UO.GetWorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The current card number is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds
    # between pictures.
    # The change compared is the number of the current card. An example does not change anything in the world and does not wait
    # infinitely. Events within this second may be missed.

    VAR before = UO.GetWorldNum()
    WAIT(1000)
    VAR after = UO.GetWorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- The change compared is the number of the current card. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-GetWorldNum) · [en](API-UO-GetWorldNum-en) · [uk](API-UO-GetWorldNum-uk) · [de](API-UO-GetWorldNum-de) · [fr](API-UO-GetWorldNum-fr) · [it](API-UO-GetWorldNum-it) · [es](API-UO-GetWorldNum-es) · [zh-tw](API-UO-GetWorldNum-zh-tw) · [ja](API-UO-GetWorldNum-ja) · [ko](API-UO-GetWorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
