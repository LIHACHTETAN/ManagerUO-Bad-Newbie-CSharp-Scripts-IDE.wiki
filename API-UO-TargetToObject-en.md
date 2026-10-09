# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Immediately responds to an already active server target serial.

## Exact syntax

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Parameters

- `ObjID` — Serial/ID of an item or character, a number or hex/decimal string, self/backpack/lasttarget/lastobject, or the saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Local ClientRequest* and other callback sights are not processed by this command.
- The server determines whether the target is valid. For serial not in memory, ID is sent with zero graphics/coordinate fields.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Immediately responds to an already active server target serial.

Registered forms:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Tested fragment C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Local ClientRequest* and other callback sights are not processed by this command.

Tested fragment C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TargetToObject`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Reply to open sight

```vb
# Reply to open sight
#
# Immediately responds to an already active server target serial.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # The parameters define the character itself.
    # Nothing is added to the future scope queue.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Parameter and execution notes:**

- The parameters define the character itself.
- Nothing is added to the future scope queue.

### First wait for the sight

```vb
# First wait for the sight
#
# Immediately responds to an already active server target serial.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # 3000 — maximum wait in milliseconds; the action requested by the sight must be performed
    # earlier.
    # The command is called only after the sight appears; the game action can then end
    # server failure.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Parameter and execution notes:**

- 3000 — maximum wait in milliseconds; The action that requested the sight must be performed previously.
- The command is called only after the sight appears; the game action may then end in server failure.

### Check if there is a deferred response

```vb
# Check if there is a deferred response
#
# Immediately responds to an already active server target serial.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # CancelTarget closes the old scope and clears the queue.
    # In the absence of a new scope, the challenge does not create anticipation. The queue output remains 0 if different
    # The script didn't change it.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Parameter and execution notes:**

- CancelTarget closes the old scope and clears the queue.
- In the absence of a new scope, the challenge does not create anticipation. The queue output remains 0 unless another script has changed it.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
