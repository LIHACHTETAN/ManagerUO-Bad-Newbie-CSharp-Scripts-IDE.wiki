# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the paralysis flag currently known to the client for a mobile.

## Exact syntax

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## Parameters

- `ObjID` — Optional mobile serial/ID: integer, hexadecimal string, self, lasttarget, another standard object alias or an AddObject name. This is not graphic/type. Omit it to select self. An unresolved alias becomes 0; no target cursor is opened.

## Returns

Integer Boolean: 1 = TRUE when a loaded mobile has IsParalyzed; 0 = FALSE when the flag is absent, the mobile is unknown or destroyed, or the object is an item. It is not the remaining duration and 0 does not guarantee that movement is possible.

## Behavior

- Use Paralyzed to check the paralysis flag. The Is/Get variants, GetParalisa, Frozen and GetLocked read the same flag.
- This is a local query. It neither applies nor cures paralysis, waits for it to end, nor requests a server refresh.
- For this predicate, value = TRUE, value = 1 and IF value are equivalent. Write TRUE/FALSE without quotes. The result represents a flag, not a quantity or an ID.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RegisterCharacterGetterAliases

Checks the character's paralysis flag known to the client.

Registered forms:
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

Use Paralyzed to test the paralysis flag. Variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.

Tested fragment C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.

Tested fragment C#:
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 3. Dead

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Dead`.

#### 4. IsDead

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsDead`.

#### 5. GetHP

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetHP`.

#### 6. GetMaxHP

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMaxHP`.

#### 7. GetX

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 8. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 9. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 10. GetDir

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDir`.

#### 11. GetNotoriety

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetNotoriety`.

#### 12. Exists

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Exists`.

#### 13. Hidden

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Hidden`.

#### 14. Poisoned

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Poisoned`.

#### 15. GetLocked

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLocked`.

#### 16. Flying

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Flying`.

#### 17. IsMoving

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsMoving`.

#### 18. IsOnline

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsOnline`.

#### 19. GetName

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For the result of this check, the conditions value = TRUE, value = 1 and IF value are equivalent. TRUE/FALSE are written without quotes. The value preserves the meaning of the flag, not the quantity or ID.

Verified fragment C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

Integer Boolean: 1 = TRUE - loaded mobile has the IsParalyzed flag; 0 = FALSE - no flag, mobile is unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.


## Examples

### Check self using TRUE

```vb
# Check self using TRUE
#
# Reads the paralysis flag currently known to the client for a mobile.
#
# Integer Boolean: 1 = TRUE when a loaded mobile has IsParalyzed; 0 = FALSE when the flag is
# absent, the mobile is unknown or destroyed, or the object is an item. It is not the remaining
# duration and 0 does not guarantee that movement is possible.

SUB Main()
    # Empty parentheses select self. state stores one flag snapshot; TRUE is the numeric constant 1.
    # FALSE does not rule out a wall, depleted stamina or another cause of blocked movement.

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- Empty parentheses select self. state stores one flag snapshot; TRUE is the numeric constant 1.
- FALSE does not rule out a wall, depleted stamina or another cause of blocked movement.

### Check a selected mobile

```vb
# Check a selected mobile
#
# Reads the paralysis flag currently known to the client for a mobile.
#
# Integer Boolean: 1 = TRUE when a loaded mobile has IsParalyzed; 0 = FALSE when the flag is
# absent, the mobile is unknown or destroyed, or the object is an item. It is not the remaining
# duration and 0 does not guarantee that movement is possible.

SUB Main()
    # target stores the last target serial as a hex string. IsNpc checks for a loaded mobile,
    # including players.
    # The argument selects that saved target. It does not open a cursor or change lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- target stores the last target serial as a hex string. IsNpc checks for a loaded mobile, including players.
- The argument selects that saved target. It does not open a cursor or change lasttarget.

### Wait for recovery with a limit

```vb
# Wait for recovery with a limit
#
# Reads the paralysis flag currently known to the client for a mobile.
#
# Integer Boolean: 1 = TRUE when a loaded mobile has IsParalyzed; 0 = FALSE when the flag is
# absent, the mobile is unknown or destroyed, or the object is an item. It is not the remaining
# duration and 0 does not guarantee that movement is possible.

SUB Main()
    # At most ten waits of 100 ms. Each zero-argument call reads self again.
    # After the loop, self is checked separately. This observes roughly one second plus execution
    # time; it does not guarantee recovery.

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- At most ten waits of 100 ms. Each zero-argument call reads self again.
- After the loop, self is checked separately. This observes roughly one second plus execution time; it does not guarantee recovery.

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
