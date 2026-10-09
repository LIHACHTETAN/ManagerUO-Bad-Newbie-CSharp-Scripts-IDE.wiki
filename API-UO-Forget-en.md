# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Without a message, deletes the stored name from runtime Objects.

## Exact syntax

```text
UO.Forget(name:Any) -> Unit
```

## Parameters

- `name` — The record name that converts to String.

## Returns

Unit - There is no return value.

## Behavior

- The thread calls state.Objects.Remove. Unlike DeleteObject, this form does not print a confirmation or report a missing name. The game world object is not deleted.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Without a message, deletes the stored name from runtime Objects. The status of `Objects` is read or changed. The thread calls state.Objects.Remove. Unlike DeleteObject, this form does not print a confirmation or report a missing name. The game world object is not deleted.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Result of the external command: Unit - no return value.


## Examples

### Remove temporary name

```vb
# Remove temporary name
#
# Without a message, deletes the stored name from runtime Objects.
#
# Unit - There is no return value.

SUB Main()
    # Only the name's association with serial is removed.

    # Only the name's association with serial is removed.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Parameter and execution notes:**

- Only the name's association with serial is removed.

### Missing name

```vb
# Missing name
#
# Without a message, deletes the stored name from runtime Objects.
#
# Unit - There is no return value.

SUB Main()
    # A missing name is allowed without a message.

    # A missing name is allowed without a message.
    UO.Forget('missing-example-name')
END SUB
```

**Parameter and execution notes:**

- A missing name is allowed without a message.

### Name from variable

```vb
# Name from variable
#
# Without a message, deletes the stored name from runtime Objects.
#
# Unit - There is no return value.

SUB Main()
    # The deletion applies to the exact line name.

    # The deletion applies to the exact line name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Parameter and execution notes:**

- The deletion applies to the exact line name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
