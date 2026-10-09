# UO.MobileCanBeRenamed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the client's known sign of the ability to rename mobile.

## Exact syntax

```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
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

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the client's known sign of the ability to rename mobile.

Registered forms:
```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CanChangeName

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CanChangeName`.

Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the client's known sign of the ability to rename mobile.
#
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent request will
# accepted by the server.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # This is the last server permission, for example for a pet. The command does not rename the object and
    # does not guarantee that a subsequent request will be accepted by the server.

    VAR state = UO.MobileCanBeRenamed('self')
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
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent request will
# accepted by the server.

SUB Main()
    # IsNpc excludes item and unknown object. target saves one serial, not a live link
    # to the changing lasttarget.
    # The result refers to the field IsRenamable. Data is updated only after receiving
    # corresponding state by the client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.MobileCanBeRenamed(target)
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
# Integer 1 - loaded mobile has the IsRenamable attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is the last server permission, for example
# for a pet. The command does not rename the object and does not guarantee that a subsequent request will
# accepted by the server.

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    # Two photographs are compared. Intermediate changes may be missed and it is not continuous
    # subscription to server events.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.MobileCanBeRenamed(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.MobileCanBeRenamed(target)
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

[ru](API-UO-MobileCanBeRenamed) · [en](API-UO-MobileCanBeRenamed-en) · [uk](API-UO-MobileCanBeRenamed-uk) · [de](API-UO-MobileCanBeRenamed-de) · [fr](API-UO-MobileCanBeRenamed-fr) · [it](API-UO-MobileCanBeRenamed-it) · [es](API-UO-MobileCanBeRenamed-es) · [zh-tw](API-UO-MobileCanBeRenamed-zh-tw) · [ja](API-UO-MobileCanBeRenamed-ja) · [ko](API-UO-MobileCanBeRenamed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
