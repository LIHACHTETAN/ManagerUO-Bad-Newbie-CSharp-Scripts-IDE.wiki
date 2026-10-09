# UO.GetRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the run flag in the last known direction mobile.

## Exact syntax

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. GetRun also has a form GetRun() for self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. GetRun also has a form GetRun() for self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. GetRun also has a form GetRun() for self.

## Returns

Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetRun

Checks the run flag in the last known direction mobile. At this stage `GetRun` are called. The local client model is read; There are no requests to the server, no waiting or moving. The result refers to the moment of reading. After WAIT or another action, the object and its flags may change. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().

```csharp
public int GetRun() => bridge.GetRun(bridge.Self);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetRun`.

#### 2. GetRun

The `GetRun` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetRun` are called.

```csharp
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetRun`.

#### 3. GetRun

The `GetRun` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetRun`.

Result of the external command: Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self also use Moving().


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the run flag in the last known direction mobile.
#
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is
# missing, the object is not mobile, unknown or deleted. The last running flag may be retained
# after stopping. This is not the activity of the route, not the speed or the number of steps
# remaining. To move self also use Moving().
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # The last running flag may be retained after stopping. This is not the activity of the route,
    # not the speed or the number of steps remaining. To move self also use Moving().

    # The self argument clearly chooses its character. state - only 1/0.
    VAR state = UO.GetRun('self')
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
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is
# missing, the object is not mobile, unknown or deleted. The last running flag may be retained
# after stopping. This is not the activity of the route, not the speed or the number of steps
# remaining. To move self also use Moving().
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a
    # changing lasttarget.
    # The result refers to the field Direction.Running. The data is updated only after the client
    # receives the appropriate state.

    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetRun(target)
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
# Integer 1 - loaded mobile has the Direction.Running attribute. Integer 0 - the attribute is
# missing, the object is not mobile, unknown or deleted. The last running flag may be retained
# after stopping. This is not the activity of the route, not the speed or the number of steps
# remaining. To move self also use Moving().
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still
    # exists.
    # Two photographs are compared. Intermediate changes may be missed, and this is not a continuous
    # subscription to server events.

    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetRun(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetRun(target)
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

[ru](API-UO-GetRun) · [en](API-UO-GetRun-en) · [uk](API-UO-GetRun-uk) · [de](API-UO-GetRun-de) · [fr](API-UO-GetRun-fr) · [it](API-UO-GetRun-it) · [es](API-UO-GetRun-es) · [zh-tw](API-UO-GetRun-zh-tw) · [ja](API-UO-GetRun-ja) · [ko](API-UO-GetRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
