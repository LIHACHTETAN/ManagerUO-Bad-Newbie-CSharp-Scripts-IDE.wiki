# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the passed value to the legacy list `AddGate` of the BASIC runtime state. In the current implementation, the call does not open the gate or trigger teleportation.

## Exact syntax

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## Parameters

- `bookSerial` — an identifier value that a compatible script saves as a legacy list entry. In the current runtime, the value is serialized to a string; The command does not check for the existence of an object in the world.

## Returns

`Unit`. The team does not confirm the availability of the book or the creation of the game portal.

## Behavior

- The value is added to the list `AddGate` of the current state runtime. In ClassicUO, this compatibility-list does not trigger a game action and does not have a documented public getter to read.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Adds the passed value to the legacy list `AddGate` of the BASIC runtime state. In the current implementation, the call does not open the gate or trigger teleportation. The value is added to the list `AddGate` of the current state runtime. In ClassicUO, this compatibility-list does not trigger game action and does not have a documented public getter to read.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

External command result: `Unit`. The team does not confirm the availability of the book or the creation of the game portal.


## Examples

### Save the ID as legacy data without opening the gate.

```vb
# Save the ID as legacy data without opening the gate.
#
# Adds the passed value to the legacy list `AddGate` of the BASIC runtime state. In the current
# implementation, the call does not open the gate or trigger teleportation.
#
# `Unit`. The team does not confirm the availability of the book or the creation of the game
# portal.

SUB Main()
    # Save the ID as legacy data without opening the gate.

    # Save the ID as legacy data without opening the gate.
    UO.AddGate('0x40012345')
END SUB
```

**Parameter and execution notes:**

- Save the ID as legacy data without opening the gate.

### Use the value from the string passed to a compatible script.

```vb
# Use the value from the string passed to a compatible script.
#
# Adds the passed value to the legacy list `AddGate` of the BASIC runtime state. In the current
# implementation, the call does not open the gate or trigger teleportation.
#
# `Unit`. The team does not confirm the availability of the book or the creation of the game
# portal.

SUB Main()
    # Use the value from the string passed to a compatible script.

    # Use the value from the string passed to a compatible script.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**Parameter and execution notes:**

- Use the value from the string passed to a compatible script.

### Write the value to the runtime list AddGate.

```vb
# Write the value to the runtime list AddGate.
#
# Adds the passed value to the legacy list `AddGate` of the BASIC runtime state. In the current
# implementation, the call does not open the gate or trigger teleportation.
#
# `Unit`. The team does not confirm the availability of the book or the creation of the game
# portal.

SUB RememberGateBook(bookSerial AS String)
    # Write the value to the runtime list AddGate.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # Write the value to the runtime list AddGate.
    # The call stores compatibility data; he doesn't use the book in the world.

    # The call stores compatibility data; he doesn't use the book in the world.
    RememberGateBook('0x40012345')
END SUB
```

**Parameter and execution notes:**

- Write the value to the runtime list AddGate.
- The call stores compatibility data; he doesn't use the book in the world.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
