# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the passed value to the legacy list `AddRecall` of the BASIC runtime state. In the current implementation, the call does not use the book and does not trigger teleportation.

## Exact syntax

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Parameters

- `bookSerial` — an identifier value that a compatible script saves as a legacy list entry. Runtime serializes the passed value into a string.

## Returns

`Unit`. The call does not return a result and does not confirm the presence of the book.

## Behavior

- The value is added to the list `AddRecall` of the current state runtime. In ClassicUO, this compatibility-list itself does not send game commands and does not have a documented public getter to read.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Adds the passed value to the legacy list `AddRecall` of the BASIC runtime state. In the current implementation, the call does not use the book and does not trigger teleportation. The value is added to the list `AddRecall` of the current state runtime. In ClassicUO, this compatibility-list does not itself send game commands and does not have a documented public getter to read.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

External command result: `Unit`. The call does not return a result and does not confirm the presence of the book.


## Examples

### Save value as compatibility data, do not run Recall.

```vb
# Save value as compatibility data, do not run Recall.
#
# Adds the passed value to the legacy list `AddRecall` of the BASIC runtime state. In the
# current implementation, the call does not use the book and does not trigger teleportation.
#
# `Unit`. The call does not return a result and does not confirm the presence of the book.

SUB Main()
    # Save value as compatibility data, do not run Recall.

    # Save value as compatibility data, do not run Recall.
    UO.AddRecall('0x40012345')
END SUB
```

**Parameter and execution notes:**

- Save value as compatibility data, do not run Recall.

### Pass the identifier via a string variable.

```vb
# Pass the identifier via a string variable.
#
# Adds the passed value to the legacy list `AddRecall` of the BASIC runtime state. In the
# current implementation, the call does not use the book and does not trigger teleportation.
#
# `Unit`. The call does not return a result and does not confirm the presence of the book.

SUB Main()
    # Pass the identifier via a string variable.

    # Pass the identifier via a string variable.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Parameter and execution notes:**

- Pass the identifier via a string variable.

### Each call adds a separate entry to AddRecall of the current runtime.

```vb
# Each call adds a separate entry to AddRecall of the current runtime.
#
# Adds the passed value to the legacy list `AddRecall` of the BASIC runtime state. In the
# current implementation, the call does not use the book and does not trigger teleportation.
#
# `Unit`. The call does not return a result and does not confirm the presence of the book.

SUB Main()
    # Each call adds a separate entry to AddRecall of the current runtime.

    # Each call adds a separate entry to AddRecall of the current runtime.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Parameter and execution notes:**

- Each call adds a separate entry to AddRecall of the current runtime.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
