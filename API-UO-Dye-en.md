# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses the transferred coloring item; with the second argument, presets the object wait-target.

## Exact syntax

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Parameters

- `dyeObject` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.
- `target` — Optional object/serial of the next target. Without the second argument, a new goal is not set.

## Returns

Unit - There is no return value.

## Behavior

- The two-argument form first calls WaitTargetObject(target), then UseObject(dyeObject). The one-argument form only uses the subject. This is sending actions; color, coloring right and total are determined by the server.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Uses the transferred coloring item; with the second argument, presets the object wait-target. At this stage, `WaitTargetObject`, `UseObject`, `GetLastObject` are called. The two-argument form first calls WaitTargetObject(target), then UseObject(dyeObject). The one-argument form only uses the subject. This is sending actions; color, coloring right and total are determined by the server.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `QueueTarget` are called.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

#### 3. WaitTargetObject

The `WaitTargetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `QueueTarget` are called.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

#### 4. UseObject

The `UseObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

#### 5. GetLastObject

The `GetLastObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLastObject`.

Result of the external command: Unit - no return value.


## Examples

### Use coloring item

```vb
# Use coloring item
#
# Uses the transferred coloring item; with the second argument, presets the object wait-target.
#
# Unit - There is no return value.

SUB Main()
    # A one-argument call does not specify a target.

    # A one-argument call does not specify a target.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Parameter and execution notes:**

- A one-argument call does not specify a target.

### Color the selected target

```vb
# Color the selected target
#
# Uses the transferred coloring item; with the second argument, presets the object wait-target.
#
# Unit - There is no return value.

SUB Main()
    # Target is placed before double clicking dye.

    # Target is placed before double clicking dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Parameter and execution notes:**

- Target is placed before double clicking dye.

### Saved names

```vb
# Saved names
#
# Uses the transferred coloring item; with the second argument, presets the object wait-target.
#
# Unit - There is no return value.

SUB Main()
    # The example uses the previously saved names dye and cloth.

    # The example uses the previously saved names dye and cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Parameter and execution notes:**

- The example uses the previously saved names dye and cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
