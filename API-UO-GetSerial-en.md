# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resolves the object name to its serial and formats serial as a hex string.

## Exact syntax

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## Parameters

- `id` — Optional string: standard alias, name AddObject, or numeric text (decimal/hex). Without an argument, serial of the current character is used.

## Returns

String of the form "0x40001234" is a unique serial/ID object, eight hex digits after 0x. The unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if no such object is loaded; GetSerial does not itself check Exists.

## Behavior

- Alias names are read from the current script/client state. The saved string serial does not change automatically if the alias subsequently points to a different object.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetSerial

Resolves the object name to its serial and formats serial as a hex string. Alias ​​names are read from the current script/client state. The saved string serial does not change automatically if the alias subsequently points to another object.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetSerial`.

#### 2. GetSerial

The `GetSerial` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetSerial`.

Result of the external command: String of the form "0x40001234" - a unique serial/ID object, eight hex digits after 0x. The unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if no such object is loaded; GetSerial does not itself check Exists.


## Examples

### Get ID your character

```vb
# Get ID your character
#
# Resolves the object name to its serial and formats serial as a hex string.
#
# String of the form "0x40001234" is a unique serial/ID object, eight hex digits after 0x. The
# unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if
# no such object is loaded; GetSerial does not itself check Exists.

SUB Main()
    # There are no parameters, self is selected.
    # serial - hex-string. The value 0x00000000 means the absence of a serial character.

    # There are no parameters, self is selected.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**Parameter and execution notes:**

- There are no parameters, self is selected.
- serial - hex-string. The value 0x00000000 means the absence of a serial character.

### It's safe to use the last name you chose

```vb
# It's safe to use the last name you chose
#
# Resolves the object name to its serial and formats serial as a hex string.
#
# String of the form "0x40001234" is a unique serial/ID object, eight hex digits after 0x. The
# unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if
# no such object is loaded; GetSerial does not itself check Exists.

SUB Main()
    # id="lasttarget" resolves to serial of the last target.
    # Exists checks for the presence of the object, GetName reads its name known to the client.

    # id="lasttarget" resolves to serial of the last target.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Parameter and execution notes:**

- id="lasttarget" resolves to serial of the last target.
- Exists checks for the presence of the object, GetName reads its name known to the client.

### Compare numeric representations

```vb
# Compare numeric representations
#
# Resolves the object name to its serial and formats serial as a hex string.
#
# String of the form "0x40001234" is a unique serial/ID object, eight hex digits after 0x. The
# unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if
# no such object is loaded; GetSerial does not itself check Exists.

SUB Main()
    # id is a string with decimal serial 1073746484.
    # The result 0x40001234 shows the formatting. This is an example of a number, it does not create
    # an object and does not guarantee its existence.

    # id is a string with decimal serial 1073746484.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**Parameter and execution notes:**

- id is a string with decimal serial 1073746484.
- The result 0x40001234 shows the formatting. This is an example of a number, it does not create an object and does not guarantee its existence.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
