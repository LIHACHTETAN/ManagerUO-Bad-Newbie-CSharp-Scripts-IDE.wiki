# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stores the object name without an interactive query target.

## Exact syntax

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Parameters

- `name` — The record name is runtime Objects, which converts to String.
- `object` — Optional serial/link. Without it, GetLastObject is saved.

## Returns

Unit - There is no return value.

## Behavior

- State.Objects.Set replaces the name entry. The one-argument form uses the last used object rather than LastTarget. The presence of an object in the world is not separately checked by this branch.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Stores the object name without an interactive query target. At this stage `GetLastObject` are called. The status of `Objects` is read or changed. State.Objects.Set replaces the name entry. The one-argument form uses the last used object rather than LastTarget. The presence of an object in the world is not separately checked by this branch.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

The `GetLastObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLastObject`.

Result of the external command: Unit - no return value.


## Examples

### Save last object

```vb
# Save last object
#
# Stores the object name without an interactive query target.
#
# Unit - There is no return value.

SUB Main()
    # The name is given to the current LastObject.

    # The name is given to the current LastObject.
    UO.EasyObject('last-used')
END SUB
```

**Parameter and execution notes:**

- The name is given to the current LastObject.

### Save yourself

```vb
# Save yourself
#
# Stores the object name without an interactive query target.
#
# Unit - There is no return value.

SUB Main()
    # The two-argument form preserves the passed serial.

    # The two-argument form preserves the passed serial.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Parameter and execution notes:**

- The two-argument form preserves the passed serial.

### Delete temporary entry

```vb
# Delete temporary entry
#
# Stores the object name without an interactive query target.
#
# Unit - There is no return value.

SUB Main()
    # Forget deletes only the saved name association.

    # Forget deletes only the saved name association.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Parameter and execution notes:**

- Forget deletes only the saved name association.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
