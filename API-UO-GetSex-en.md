# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the gender and race code from the client model.

## Exact syntax

```text
UO.GetSex() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability. This is not a simple Boolean female.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. RegisterCharacterGetterAliases

Reads the gender and race code from the client model. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. Invoke

Reads the gender and race code from the client model. Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability. This is not a simple Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Invoke`.

External command summary: Integer - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without character also 0, so check Exists(self) for availability. This is not a simple Boolean female.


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

    # The call without arguments refers to self. The gender and race code is stored in value.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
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
    # The value is read once without any arguments. The gender and race code is used in the
    # calculation or condition shown.
    # Numeric thresholds are examples of script conditions and not new client limits. The field
    # stores the server units and restrictions described above.

    # The value is read once without any arguments. The gender and race code is used in the calculation or condition shown.
    VAR value = UO.GetSex()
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
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in
    # milliseconds between snapshots.
    # Change is compared: gender and race code. An example does not change anything in the world and
    # does not wait endlessly. Events within this second may be missed.

    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- Change is compared: gender and race code. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
