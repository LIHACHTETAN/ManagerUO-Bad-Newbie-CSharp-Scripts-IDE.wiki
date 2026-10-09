# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the Z field of the loaded object or current character.

## Exact syntax

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## Parameters

- `id` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.
- `ObjID` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Returns

Integer — height of Z. For an unknown object, 0 is returned. Zero is also a valid coordinate. Height can be negative; This is not an equipment layer or a static index.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.
- For a character or object on the ground, this is the world coordinate. The item inside the container X/Y is given a position inside the gump; the command does not translate them into the owner's world coordinates.
- The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetZ

Reads the Z field of the loaded object or current character.

Registered forms:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

The latest data already known to the client is read; the update request is not sent to the server.

Tested fragment C#:
```csharp
public int GetZ() => GetZ("self");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetZ`.

#### 2. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

Tested fragment C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetZ`.

#### 3. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For a character or object on the ground, this is the world coordinate. The item inside the container X/Y is given a position inside the gump; the command does not translate them into the owner's world coordinates.

Tested fragment C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetZ`.

#### 4. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

Tested fragment C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 5. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

Tested fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

Integer — height of Z. For an unknown object, 0 is returned. Zero is also a valid coordinate. Height can be negative; This is not an equipment layer or a static index.


## Examples

### Read your coordinate

```vb
# Read your coordinate
#
# Reads the Z field of the loaded object or current character.
#
# Integer — height of Z. For an unknown object, 0 is returned. Zero is also acceptable
# coordinate. Height can be negative; This is not an equipment layer or a static index.

SUB Main()
    # The form without an argument selects self, the current character.
    # position contains the height of Z, not serial.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Parameter and execution notes:**

- The form without an argument selects self, the current character.
- position contains the height of Z, not serial.

### Compare with selected character

```vb
# Compare with selected character
#
# Reads the Z field of the loaded object or current character.
#
# Integer — height of Z. For an unknown object, 0 is returned. Zero is also acceptable
# coordinate. Height can be negative; This is not an equipment layer or a static index.

SUB Main()
    # lasttarget should point to a loaded character or item on the ground.
    # delta - difference along one axis. It is not the length of the route; the value may be
    # negative.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Parameter and execution notes:**

- lasttarget should point to a loaded character or item on the ground.
- delta - difference along one axis. It is not the length of the route; the value may be negative.

### Remember the point and compare later

```vb
# Remember the point and compare later
#
# Reads the Z field of the loaded object or current character.
#
# Integer — height of Z. For an unknown object, 0 is returned. Zero is also acceptable
# coordinate. Height can be negative; This is not an equipment layer or a static index.

SUB Main()
    # id="self" is an explicit form of character selection. WAIT=500 milliseconds.
    # The comparison shows the change in the Z axis only. Changing another axis or rotating here is not
    # are taken into account.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Parameter and execution notes:**

- id="self" is an explicit form of character selection. WAIT=500 milliseconds.
- The comparison shows the change in the Z axis only. Changing another axis or rotating is not taken into account here.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
