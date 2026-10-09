# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds a string entry to the legacy list `AddDir` of the BASIC runtime state. In the current implementation, this is not a move command or a change in character direction.

## Exact syntax

```text
UO.AddDir(directions:Any) -> Unit
```

## Parameters

- `directions` — a string stored in the legacy list. The meaning and format of the value depend on the compatible script that uses it.

## Returns

`Unit`. The added entry is not confirmation of the movement.

## Behavior

- The value is added to the list `AddDir` of the current state runtime. The call itself does not transmit a motion packet, does not move the character, and does not have a documented public getter for reading this list.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Adds a string entry to the legacy list `AddDir` of the BASIC runtime state. In the current implementation, this is not a move command or a change in character direction. The value is added to the list `AddDir` of the current state runtime. The call itself does not transmit a motion packet, does not move the character, and does not have a documented public getter for reading this list.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

External command result: `Unit`. The added entry is not confirmation of the movement.


## Examples

### Save the direction as a compatible legacy entry without moving the character.

```vb
# Save the direction as a compatible legacy entry without moving the character.
#
# Adds a string entry to the legacy list `AddDir` of the BASIC runtime state. In the current
# implementation, this is not a move command or a change in character direction.
#
# `Unit`. The added entry is not confirmation of the movement.

SUB Main()
    # Save the direction as a compatible legacy entry without moving the character.

    # Save the direction as a compatible legacy entry without moving the character.
    UO.AddDir('E')
END SUB
```

**Parameter and execution notes:**

- Save the direction as a compatible legacy entry without moving the character.

### Pass the value from the variable to the legacy list AddDir.

```vb
# Pass the value from the variable to the legacy list AddDir.
#
# Adds a string entry to the legacy list `AddDir` of the BASIC runtime state. In the current
# implementation, this is not a move command or a change in character direction.
#
# `Unit`. The added entry is not confirmation of the movement.

SUB Main()
    # Pass the value from the variable to the legacy list AddDir.

    # Pass the value from the variable to the legacy list AddDir.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**Parameter and execution notes:**

- Pass the value from the variable to the legacy list AddDir.

### Each call adds another string entry to the runtime state.

```vb
# Each call adds another string entry to the runtime state.
#
# Adds a string entry to the legacy list `AddDir` of the BASIC runtime state. In the current
# implementation, this is not a move command or a change in character direction.
#
# `Unit`. The added entry is not confirmation of the movement.

SUB AddLegacyDirection(entry AS String)
    # Each call adds another string entry to the runtime state.
    UO.AddDir(entry)
END SUB

SUB Main()
    # Each call adds another string entry to the runtime state.
    # The auxiliary procedure also does not send a motion command.

    # The auxiliary procedure also does not send a motion command.
    AddLegacyDirection('W')
END SUB
```

**Parameter and execution notes:**

- Each call adds another string entry to the runtime state.
- The auxiliary procedure also does not send a motion command.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
