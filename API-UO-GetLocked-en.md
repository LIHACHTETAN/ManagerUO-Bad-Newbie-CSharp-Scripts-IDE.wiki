# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks mobile's paralysis.

## Exact syntax

```text
UO.GetLocked(id:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the IsParalyzed attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Despite the name Locked, it is not a chest lock, an object being secured, or any reason for the inability to move. The same flag is read as in Paralyzed.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- Despite the name Locked, it is not a chest lock, an object being secured, or any reason for the inability to move. The same flag is read as for Paralyzed.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetLocked

Checks mobile paralysis. At this stage `GetLocked` are called. The local client model is read; There are no requests to the server, no waiting or moving. The result refers to the moment of reading. After WAIT or another action, the object and its flags may change. Despite the name Locked, it is not a chest lock, an object being secured, or any reason for the inability to move. The same flag is read as for Paralyzed.

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetLocked`.

#### 2. GetLocked

The `GetLocked` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLocked`.

Result of the external command: Integer 1 - loaded mobile has the IsParalyzed attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Despite the name Locked, it is not a chest lock, an object being secured, or any reason for the inability to move. The same flag is read as in Paralyzed.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks mobile's paralysis.
#
# Integer 1 - loaded mobile has the IsParalyzed attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. Despite the name Locked, it is not a chest lock,
# an object being secured, or any reason for the inability to move. The same flag is read as in
# Paralyzed.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # Despite the name Locked, it is not a chest lock, an object being secured, or any reason for
    # the inability to move. The same flag is read as for Paralyzed.

    # The self argument clearly chooses its character. state - only 1/0.
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- Despite the name Locked, it is not a chest lock, an object being secured, or any reason for the inability to move. The same flag is read as for Paralyzed.

### Check selected mobile

```vb
# Check selected mobile
#
# Checks mobile's paralysis.
#
# Integer 1 - loaded mobile has the IsParalyzed attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. Despite the name Locked, it is not a chest lock,
# an object being secured, or any reason for the inability to move. The same flag is read as in
# Paralyzed.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a
    # changing lasttarget.
    # The result refers to the field IsParalyzed. The data is updated only after the client receives
    # the appropriate state.

    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field IsParalyzed. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks mobile's paralysis.
#
# Integer 1 - loaded mobile has the IsParalyzed attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. Despite the name Locked, it is not a chest lock,
# an object being secured, or any reason for the inability to move. The same flag is read as in
# Paralyzed.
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
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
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

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
