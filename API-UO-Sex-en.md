# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the gender and race code from the client model.

## Exact syntax

```text
UO.Sex() -> Any
```

## Parameters

No parameters.

## Returns

Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability. This is not a simple Boolean female.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the gender and race code from the client model.

Registered forms:
```text
UO.Sex() -> Any
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability. This is not a simple Boolean female.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the gender and race code from the client model.
#
# Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability.
# This is not a simple Boolean female.

SUB Main()
    # The call without arguments refers to self. The gender and race code is stored in value.
    # STR converts the number for output and does not change the meaning of the result.

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The gender and race code is stored in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the gender and race code from the client model.
#
# Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability.
# This is not a simple Boolean female.

SUB Main()
    # The value is read once without any arguments. Gender and race code used in calculation shown
    # or condition.
    # Numeric thresholds are examples of script conditions and not new client limits. The field saves server
    # units and limitations described above.

    VAR value = UO.Sex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The gender and race code is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the gender and race code from the client model.
#
# Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability.
# This is not a simple Boolean female.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds
    # between pictures.
    # Change is compared: gender and race code. An example does not change anything in the world and does not wait
    # infinitely. Events within this second may be missed.

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- Change is compared: gender and race code. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
