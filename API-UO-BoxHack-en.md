# UO.BoxHack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints a notice that the legacy native client patch BoxHack is no longer required ClassicUO.

## Exact syntax

```text
UO.BoxHack() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- The ExecuteLegacyManualAlias branch only calls SystemMessage. It does not correct motion, speech, containers, or network protocol.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Prints a notice that the legacy native client patch BoxHack is no longer required ClassicUO. The ExecuteLegacyManualAlias branch only calls SystemMessage. It does not correct motion, speech, containers, or network protocol.

```csharp
case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Result of the external command: Unit - no return value.


## Examples

### Compatibility Notice

```vb
# Compatibility Notice
#
# Prints a notice that the legacy native client patch BoxHack is no longer required ClassicUO.
#
# Unit - There is no return value.

SUB Main()
    # The message describes the lack of need for the old patch.

    # The message describes the lack of need for the old patch.
    UO.BoxHack()
END SUB
```

**Parameter and execution notes:**

- The message describes the lack of need for the old patch.

### Call in procedure

```vb
# Call in procedure
#
# Prints a notice that the legacy native client patch BoxHack is no longer required ClassicUO.
#
# Unit - There is no return value.

SUB CompatibilityNotice()
    # A compatible call only prints a message.
    UO.BoxHack()
END SUB

SUB Main()
    # The compatibility procedure does not change the game world.

    CompatibilityNotice()
END SUB
```

**Parameter and execution notes:**

- The compatibility procedure does not change the game world.

### Continuation of the script

```vb
# Continuation of the script
#
# Prints a notice that the legacy native client patch BoxHack is no longer required ClassicUO.
#
# Unit - There is no return value.

SUB Main()
    # After the diagnostic message, execution continues.

    # After the diagnostic message, execution continues.
    UO.BoxHack()
    UO.Print('continued')
END SUB
```

**Parameter and execution notes:**

- After the diagnostic message, execution continues.

---

[ru](API-UO-BoxHack) · [en](API-UO-BoxHack-en) · [uk](API-UO-BoxHack-uk) · [de](API-UO-BoxHack-de) · [fr](API-UO-BoxHack-fr) · [it](API-UO-BoxHack-it) · [es](API-UO-BoxHack-es) · [zh-tw](API-UO-BoxHack-zh-tw) · [ja](API-UO-BoxHack-ja) · [ko](API-UO-BoxHack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
