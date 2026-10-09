# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Updates client labels LastTarget and/or LastAttack.

## Exact syntax

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Parameters

- `actionIndex` — Integer: 1 - LastTarget; 2 - LastAttack; 3 - both. Other values ​​print an error.
- `id` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Unit - There is no return value.

## Behavior

- ClientMarkChar modifies saved targets without sending an attack or responding to the server target. Subsequent commands can use the new label.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ClientMarkChar

Updates client labels LastTarget and/or LastAttack. At this stage `ClientMarkChar` are called. ClientMarkChar modifies saved targets without sending an attack or responding to the server target. Subsequent commands can use the new label.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ClientMarkChar`.

#### 2. ClientMarkChar

The `ClientMarkChar` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClientMarkChar`.

Result of the external command: Unit - no return value.


## Examples

### Update LastTarget

```vb
# Update LastTarget
#
# Updates client labels LastTarget and/or LastAttack.
#
# Unit - There is no return value.

SUB Main()
    # The saved target becomes your own character.

    # The saved target becomes your own character.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Parameter and execution notes:**

- The saved target becomes your own character.

### Update both labels

```vb
# Update both labels
#
# Updates client labels LastTarget and/or LastAttack.
#
# Unit - There is no return value.

SUB Main()
    # The latter target is used for both client tags.

    # The latter target is used for both client tags.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Parameter and execution notes:**

- The latter target is used for both client tags.

### Wrong action

```vb
# Wrong action
#
# Updates client labels LastTarget and/or LastAttack.
#
# Unit - There is no return value.

SUB Main()
    # Zero is not part of the action set and results in an error message.

    # Zero is not part of the action set and results in an error message.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Parameter and execution notes:**

- Zero is not part of the action set and results in an error message.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
