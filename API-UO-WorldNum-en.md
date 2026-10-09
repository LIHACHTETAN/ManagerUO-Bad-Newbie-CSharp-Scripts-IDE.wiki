# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the current card number from the client model.

## Exact syntax

```text
UO.WorldNum() -> Any
```

## Parameters

No parameters.

## Returns

Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 is a full-fledged card, not a sign of an error.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the current card number from the client model.

Registered forms:
```text
UO.WorldNum() -> Any
```

Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.

Tested fragment C#:
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 is a full-fledged card, not a sign of an error.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # The call without arguments refers to self. The current card number is stored in value.
    # STR converts the number for output and does not change the meaning of the result.

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The current card number is stored in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # The value is read once without any arguments. The current card number is used in the shown
    # calculation or condition.
    # Numeric thresholds are examples of script conditions and not new client limits. The field saves server
    # units and limitations described above.

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The current card number is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the current card number from the client model.
#
# Integer - index of the client's current card, usually 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. The user server may use a different set of cards. 0 —
# A complete map, not a sign of an error.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds
    # between pictures.
    # The change compared is the number of the current card. An example does not change anything in the world and does not wait
    # infinitely. Events within this second may be missed.

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- The change compared is the number of the current card. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
