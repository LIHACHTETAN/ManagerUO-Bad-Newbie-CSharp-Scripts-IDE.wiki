# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the passed value to the legacy list `AddStep` of the BASIC runtime state. In the current implementation, the call does not move the character or change direction.

## Exact syntax

```text
UO.AddStep(directions:Any) -> Unit
```

## Parameters

- `directions` — a value that runtime converts to text and adds to the compatibility list `AddStep`. The direction itself is not interpretable.

## Returns

`Unit`. The call does not return a value and does not confirm the move.

## Behavior

- Each call adds a string representation of the argument to the list `AddStep` of the current state runtime. This legacy entry does not send a motion command and does not have a public getter in the current implementation.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Adds the passed value to the legacy list `AddStep` of the BASIC runtime state. In the current implementation, the call does not move the character or change direction. Each call adds a string representation of the argument to the list `AddStep` of the current state runtime. This legacy entry does not send a motion command and does not have a public getter in the current implementation.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

External command result: `Unit`. The call does not return a value and does not confirm the move.


## Examples

### Write the value to the legacy list; the character does not move.

```vb
# Write the value to the legacy list; the character does not move.
#
# Adds the passed value to the legacy list `AddStep` of the BASIC runtime state. In the current
# implementation, the call does not move the character or change direction.
#
# `Unit`. The call does not return a value and does not confirm the move.

SUB Main()
    # Write the value to the legacy list; the character does not move.

    # Write the value to the legacy list; the character does not move.
    UO.AddStep(2)
END SUB
```

**Parameter and execution notes:**

- Write the value to the legacy list; the character does not move.

### Pass text value: it is stored as a record rather than executed as a direction.

```vb
# Pass text value: it is stored as a record rather than executed as a direction.
#
# Adds the passed value to the legacy list `AddStep` of the BASIC runtime state. In the current
# implementation, the call does not move the character or change direction.
#
# `Unit`. The call does not return a value and does not confirm the move.

SUB Main()
    # Pass text value: it is stored as a record rather than executed as a direction.

    # Pass text value: it is stored as a record rather than executed as a direction.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**Parameter and execution notes:**

- Pass text value: it is stored as a record rather than executed as a direction.

### Each call adds a separate entry to AddStep of the current runtime.

```vb
# Each call adds a separate entry to AddStep of the current runtime.
#
# Adds the passed value to the legacy list `AddStep` of the BASIC runtime state. In the current
# implementation, the call does not move the character or change direction.
#
# `Unit`. The call does not return a value and does not confirm the move.

SUB Main()
    # Each call adds a separate entry to AddStep of the current runtime.

    # Each call adds a separate entry to AddStep of the current runtime.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**Parameter and execution notes:**

- Each call adds a separate entry to AddStep of the current runtime.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
