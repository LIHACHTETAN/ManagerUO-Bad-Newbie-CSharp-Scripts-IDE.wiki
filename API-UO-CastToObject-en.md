# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Places a waiting object target and sends a spell by name or number ID.

## Exact syntax

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Parameters

- `SpellName` — String with the spell name, including underscore instead of a space, or the numeric ID for bridge.Cast.
- `ObjID` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Integer/logical result 1 - the client accepted the request Cast; 0 - request rejected. The success of the spell is not confirmed by the server.

## Behavior

- The string form goes through CastAtTarget; the numerical form puts WaitTargetObject, then bridge.Cast. If Cast fails, the pending target is canceled. Upon acceptance, ticksSpell is updated.
- Bridge rejects non-positive spellId, no connection and dead character. The timer marks the sending, not the end of the cast; the result of the impact on the object depends on the server.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Places a waiting object target and sends a spell by name or number ID. At this stage, `Cast`, `CancelTarget` are called. The string form goes through CastAtTarget; the numerical form puts WaitTargetObject, then bridge.Cast. If Cast fails, the pending target is canceled. Upon acceptance, ticksSpell is updated. Bridge rejects non-positive spellId, no connection and dead character. The timer marks the sending, not the end of the cast; the result of the impact on the object depends on the server.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

The `CastAtTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Cast` are called.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CastAtTarget`.

#### 3. CastAtTarget

The `CastAtTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `Cast`, `CancelTarget` are called.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CastAtTarget`.

#### 4. Timer

The `Timer` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

#### 5. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 6. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `WaitTargetObject` are called.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 7. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 8. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `WaitTargetObject` are called.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 9. Cast

The `Cast` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Cast`.

#### 10. CancelTarget

The `CancelTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `ClearPendingTargets` are called.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelTarget`.

#### 11. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `QueueTarget` are called.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

#### 12. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `QueueTarget` are called.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

Result of the external command: Integer/logical result 1 - the client accepted the request Cast; 0 - request rejected. The success of the spell is not confirmed by the server.


## Examples

### Treat yourself

```vb
# Treat yourself
#
# Places a waiting object target and sends a spell by name or number ID.
#
# Integer/logical result 1 - the client accepted the request Cast; 0 - request rejected. The
# success of the spell is not confirmed by the server.

SUB Main()
    # Heal makes self the target of the next server cursor.

    # Heal makes self the target of the next server cursor.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Parameter and execution notes:**

- Heal makes self the target of the next server cursor.

### Numeric ID

```vb
# Numeric ID
#
# Places a waiting object target and sends a spell by name or number ID.
#
# Integer/logical result 1 - the client accepted the request Cast; 0 - request rejected. The
# success of the spell is not confirmed by the server.

SUB Main()
    # The numeric form passes ID 4 to the client; 1 means sending a request.

    # The numeric form passes ID 4 to the client; 1 means sending a request.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Parameter and execution notes:**

- The numeric form passes ID 4 to the client; 1 means sending a request.

### Check selected object

```vb
# Check selected object
#
# Places a waiting object target and sends a spell by name or number ID.
#
# Integer/logical result 1 - the client accepted the request Cast; 0 - request rejected. The
# success of the spell is not confirmed by the server.

SUB Main()
    # Local existence check helps avoid using missing lasttarget.

    # Local existence check helps avoid using missing lasttarget.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Parameter and execution notes:**

- Local existence check helps avoid using missing lasttarget.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
