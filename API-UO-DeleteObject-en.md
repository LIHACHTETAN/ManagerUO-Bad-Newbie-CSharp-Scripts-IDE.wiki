# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the stored object name from the runtime table.

## Exact syntax

```text
UO.DeleteObject(name:String) -> Unit
```

## Parameters

- `name` — String name in table Objects; Only this entry is deleted.

## Returns

Unit - There is no return value.

## Behavior

- When a name is found, deletes the entry and prints a confirmation; if the name is missing, prints the message not found. The server object and its contents are not deleted.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. DeleteObject

Removes the stored object name from the runtime table. At this stage, `TryGet`, `Remove` are called. When a name is found, deletes the entry and prints a confirmation; if the name is missing, prints the message not found. The server object and its contents are not deleted.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `DeleteObject`.

Result of the external command: Unit - no return value.


## Examples

### Delete created name

```vb
# Delete created name
#
# Removes the stored object name from the runtime table.
#
# Unit - There is no return value.

SUB Main()
    # Only the connection between temporary and serial of the character is removed.

    # Only the connection between temporary and serial of the character is removed.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Parameter and execution notes:**

- Only the connection between temporary and serial of the character is removed.

### Missing name

```vb
# Missing name
#
# Removes the stored object name from the runtime table.
#
# Unit - There is no return value.

SUB Main()
    # A missing name causes a diagnostic message.

    # A missing name causes a diagnostic message.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Parameter and execution notes:**

- A missing name causes a diagnostic message.

### Store name in variable

```vb
# Store name in variable
#
# Removes the stored object name from the runtime table.
#
# Unit - There is no return value.

SUB Main()
    # The String variable specifies the exact entry to be deleted.

    # The String variable specifies the exact entry to be deleted.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Parameter and execution notes:**

- The String variable specifies the exact entry to be deleted.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
