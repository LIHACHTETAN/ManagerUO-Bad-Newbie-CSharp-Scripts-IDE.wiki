# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's race from the client model.

## Exact syntax

```text
UO.GetRace() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. RegisterCharacterGetterAliases

Reads the character's race from the client model. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. Invoke

Reads the character's race from the client model. Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Invoke`.

Result of the external command: Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the character's race from the client model.
#
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character
# loaded. This is not body/graphic and not serial.

SUB Main()
    # The call without arguments refers to self. The character's race is saved in value.
    # STR converts the number for output and does not change the meaning of the result.

    # The call without arguments refers to self. The character's race is saved in value.
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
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
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character
# loaded. This is not body/graphic and not serial.

SUB Main()
    # The value is read once without any arguments. The character's race is used in the calculation
    # or condition shown.
    # Numeric thresholds are examples of script conditions and not new client limits. The field
    # stores the server units and restrictions described above.

    # The value is read once without any arguments. The character's race is used in the calculation or condition shown.
    VAR value = UO.GetRace()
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
# Integer - 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character
# loaded. This is not body/graphic and not serial.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in
    # milliseconds between snapshots.
    # Change compared: character race. An example does not change anything in the world and does not
    # wait endlessly. Events within this second may be missed.

    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- Change compared: character race. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
