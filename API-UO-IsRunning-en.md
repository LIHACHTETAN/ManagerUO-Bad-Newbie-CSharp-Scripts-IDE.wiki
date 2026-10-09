# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the run flag in the last known direction mobile.

## Exact syntax

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the run flag in the last known direction mobile.

Registered forms:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetRun

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetRun`.

Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the run flag in the last known direction mobile.
#
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - sign
# missing, object is not mobile, unknown or deleted. The last flag of the run may
# save after stopping. This is not route activity, not speed or quantity
# remaining steps. To move self also use Moving().

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # The last running flag may be retained after stopping. This is not route activity, not speed
    # and not the number of steps remaining. To move self also use Moving().

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

### Check selected mobile

```vb
# Check selected mobile
#
# Checks the run flag in the last known direction mobile.
#
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - sign
# missing, object is not mobile, unknown or deleted. The last flag of the run may
# save after stopping. This is not route activity, not speed or quantity
# remaining steps. To move self also use Moving().

SUB Main()
    # IsNpc excludes item and unknown object. target saves one serial, not a live link
    # to the changing lasttarget.
    # The result refers to the field Direction.Running. Data is updated only after receiving
    # corresponding state by the client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field Direction.Running. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks the run flag in the last known direction mobile.
#
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - sign
# missing, object is not mobile, unknown or deleted. The last flag of the run may
# save after stopping. This is not route activity, not speed or quantity
# remaining steps. To move self also use Moving().

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    # Two photographs are compared. Intermediate changes may be missed and it is not continuous
    # subscription to server events.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

---

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
