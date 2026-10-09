# UO.Direction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character direction from the client model.

## Exact syntax

```text
UO.Direction() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For the unknown mobile the return is 0, which also means north.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. RegisterCharacterGetterAliases

Reads the character direction from the client model. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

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

AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. GetDir

The `GetDir` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDir`.

Result of external command: Integer - direction mobile without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For the unknown mobile the return is 0, which also means north.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the character direction from the client model.
#
# Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# For the unknown mobile the return is 0, which also means north.

SUB Main()
    # The call without arguments refers to self. The character's direction is saved in value.
    # STR converts the number for output and does not change the meaning of the result.

    # The call without arguments refers to self. The character's direction is saved in value.
    VAR value = UO.Direction()
    UO.Print('Direction: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The character's direction is saved in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the character direction from the client model.
#
# Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# For the unknown mobile the return is 0, which also means north.

SUB Main()
    # The value is read once without any arguments. The character's direction is used in the
    # calculation or condition shown.
    # Numeric thresholds are examples of script conditions and not new client limits. The field
    # stores the server units and restrictions described above.

    # The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
    VAR value = UO.Direction()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### See change in one second

```vb
# See change in one second
#
# Reads the character direction from the client model.
#
# Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# For the unknown mobile the return is 0, which also means north.

SUB Main()
    # Both calls without an argument read their current value. WAIT(1000) gives a pause in
    # milliseconds between snapshots.
    # Change compared: character direction. An example does not change anything in the world and
    # does not wait endlessly. Events within this second may be missed.

    # Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
    VAR before = UO.Direction()
    WAIT(1000)
    VAR after = UO.Direction()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls without an argument read their current value. WAIT(1000) gives a pause in milliseconds between snapshots.
- Change compared: character direction. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

---

[ru](API-UO-Direction) · [en](API-UO-Direction-en) · [uk](API-UO-Direction-uk) · [de](API-UO-Direction-de) · [fr](API-UO-Direction-fr) · [it](API-UO-Direction-it) · [es](API-UO-Direction-es) · [zh-tw](API-UO-Direction-zh-tw) · [ja](API-UO-Direction-ja) · [ko](API-UO-Direction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
