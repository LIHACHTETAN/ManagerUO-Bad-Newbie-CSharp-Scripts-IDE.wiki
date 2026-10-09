# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares one or two consecutive serial responses to server sights.

## Exact syntax

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## Parameters

- `id` — Serial/ID of an item or character, a number or hex/decimal string, self/backpack/lasttarget/lastobject, or the saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. A single argument specifies one goal. The numeric and string forms update TicksTarget in the same way.
- `ObjID` — Serial/ID of an item or character, a number or hex/decimal string, self/backpack/lasttarget/lastobject, or the saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. A single argument specifies one goal. The numeric and string forms update TicksTarget in the same way.
- `id1` — Serial/ID of an item or character, a number or hex/decimal string, self/backpack/lasttarget/lastobject, or the saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. The first goal of the form is with two lines.
- `id2` — Serial/ID of an item or character, a number or hex/decimal string, self/backpack/lasttarget/lastobject, or the saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. The second purpose of the form is with two lines; applies to the next individual scope.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitTargetObject

Prepares one or two consecutive serial responses to server sights.

Registered forms:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.

Tested fragment C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 2. WaitTargetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.

Tested fragment C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 3. WaitTargetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.

Tested fragment C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 4. WaitTargetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

#### 7. WaitTargetObject

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Pre-select yourself for a skill

```vb
# Pre-select yourself for a skill
#
# Prepares one or two consecutive serial responses to server sights.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # id="self" - serial of your character. CancelWaitTarget removes previously prepared answers.
    # UseSkill requests a skill; his server sight receives a prepared target.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**Parameter and execution notes:**

- id="self" - serial of your character. CancelWaitTarget removes previously prepared answers.
- UseSkill requests a skill; his server sight receives a prepared target.

### Select a known object by numeric serial

```vb
# Select a known object by numeric serial
#
# Prepares one or two consecutive serial responses to server sights.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # objectId - example serial: replace with yours. This is not graphic/type.
    # Here the target has just been prepared. The next step of the script should call an action that
    # really expecting target.

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**Parameter and execution notes:**

- objectId - example serial: replace with yours. This is not graphic/type.
- Here the target has just been prepared. The next step in the script should call the action that actually expects target.

### Two sights: first object and second object

```vb
# Two sights: first object and second object
#
# Prepares one or two consecutive serial responses to server sights.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # source and destination are predefined names of AddObject. GetSerial returns the rows
    # suitable for shape id1/id2.
    # The first server sight uses first, the second - second. Only suitable for action with two
    # sequential sights; Clear an unnecessary second target before taking another action.

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**Parameter and execution notes:**

- source and destination are predefined names of AddObject. GetSerial returns rows suitable for the form id1/id2.
- The first server sight uses first, the second - second. Only suitable for action with two sequential sights; Clear an unnecessary second target before taking another action.

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
