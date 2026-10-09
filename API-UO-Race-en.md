# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's race from the client model.

## Exact syntax

```text
UO.Race() -> Any
```

## Parameters

No parameters.

## Returns

Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the character's race from the client model.

Registered forms:
```text
UO.Race() -> Any
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
case "race": return new InjectionValue(bridge.Race);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the character's race from the client model.
#
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no loaded
# character. This is not body/graphic and not serial.

SUB Main()
    # The call without arguments refers to self. The character's race is saved in value.
    # STR converts the number for output and does not change the meaning of the result.

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The character's race is saved in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the character's race from the client model.
#
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no loaded
# character. This is not body/graphic and not serial.

SUB Main()
    # The value is read once without any arguments. The character's race is used in the calculation shown
    # or condition.
    # Numeric thresholds are examples of script conditions and not new client limits. The field saves server
    # units and limitations described above.

    VAR value = UO.Race()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The character's race is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the character's race from the client model.
#
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no loaded
# character. This is not body/graphic and not serial.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds
    # between pictures.
    # Change compared: character race. An example does not change anything in the world and does not wait endlessly.
    # Events within this second may be missed.

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- Change compared: character race. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
