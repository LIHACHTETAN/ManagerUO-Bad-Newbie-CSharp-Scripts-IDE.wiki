# UO.CanChangeName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the client's known sign of the ability to rename mobile.

## Exact syntax

```text
UO.CanChangeName(id:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. CanChangeName

Checks the client's known sign of the ability to rename mobile. At this stage `CanChangeName` are called. The local client model is read; There are no requests to the server, no waiting or moving. The result refers to the moment of reading. After WAIT or another action, the object and its flags may change. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

```csharp
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CanChangeName`.

#### 2. CanChangeName

The `CanChangeName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CanChangeName`.

Result of the external command: Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the client's known sign of the ability to rename mobile.
#
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent
# request will be accepted by the server.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # This is the last server permission, for example for a pet. The command does not rename the
    # object and does not guarantee that a subsequent request will be accepted by the server.

    # The self argument clearly chooses its character. state - only 1/0.
    VAR state = UO.CanChangeName('self')
    IF state THEN
        UO.Print('Rename permission flag is present')
    ELSE
        UO.Print('Rename permission flag is absent')
    END IF
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

### Check selected mobile

```vb
# Check selected mobile
#
# Checks the client's known sign of the ability to rename mobile.
#
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent
# request will be accepted by the server.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a
    # changing lasttarget.
    # The result refers to the field IsRenamable. The data is updated only after the client receives
    # the appropriate state.

    # IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.CanChangeName(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field IsRenamable. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks the client's known sign of the ability to rename mobile.
#
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent
# request will be accepted by the server.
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
        VAR before = UO.CanChangeName(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.CanChangeName(target)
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

[ru](API-UO-CanChangeName) · [en](API-UO-CanChangeName-en) · [uk](API-UO-CanChangeName-uk) · [de](API-UO-CanChangeName-de) · [fr](API-UO-CanChangeName-fr) · [it](API-UO-CanChangeName-it) · [es](API-UO-CanChangeName-es) · [zh-tw](API-UO-CanChangeName-zh-tw) · [ja](API-UO-CanChangeName-ja) · [ko](API-UO-CanChangeName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
