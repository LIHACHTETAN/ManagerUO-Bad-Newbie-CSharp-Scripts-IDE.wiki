# UO.Name

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's name.

## Exact syntax

```text
UO.Name() -> String
```

## Parameters

No parameters.

## Returns

String is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RegisterCharacterGetterAliases

Reads the character's name.

Registered forms:
```text
UO.Name() -> String
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");

            foreach (string name in new[] { "UO.GetResist" })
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

String is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.


## Examples

### Show text after login

```vb
# Show text after login
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or
# absence of object. This is not serial and not the profile path. Game name/title is not translated by language
# IDE.

SUB Main()
    # There are no parameters: read self.
    # The empty string is handled explicitly; this is not the text "0".

    VAR text = UO.Name()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no parameters: read self.
- The empty string is handled explicitly; this is not the text "0".

### Add text to log message

```vb
# Add text to log message
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or
# absence of object. This is not serial and not the profile path. Game name/title is not translated by language
# IDE.

SUB Main()
    # Your character is read, the value is stored as a line.
    # The + operator joins strings; STR is not needed for this result.

    VAR text = UO.Name()
    UO.Print('Player имя: ' + text)
END SUB
```

**Parameter and execution notes:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; STR is not needed for this result.

### Compare two photos

```vb
# Compare two photos
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or
# absence of object. This is not serial and not the profile path. Game name/title is not translated by language
# IDE.

SUB Main()
    # Both calls refer to self; WAIT sets the pause 1000 ms.
    # The difference may mean updating data or leaving the world. The example does not change the name or title.

    VAR previous = UO.Name()
    WAIT(1000)
    VAR current = UO.Name()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls refer to self; WAIT sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

---

[ru](API-UO-Name) · [en](API-UO-Name-en) · [uk](API-UO-Name-uk) · [de](API-UO-Name-de) · [fr](API-UO-Name-fr) · [it](API-UO-Name-it) · [es](API-UO-Name-es) · [zh-tw](API-UO-Name-zh-tw) · [ja](API-UO-Name-ja) · [ko](API-UO-Name-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
