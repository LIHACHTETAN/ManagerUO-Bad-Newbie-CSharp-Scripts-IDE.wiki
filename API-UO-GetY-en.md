# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the Y field of the loaded object or current character.

## Exact syntax

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## Parameters

- `id` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.
- `ObjID` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Returns

Integer — coordinate Y. For an unknown object, 0 is returned. Zero is also a valid coordinate. Measured in cells for world objects; These are not screen pixels.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.
- For a character or object on the ground, this is the world coordinate. The item inside the container X/Y is given a position inside the gump; the command does not translate them into the owner's world coordinates.
- The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetY

Reads the Y field of the loaded object or current character.

Registered forms:
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

The latest data already known to the client is read; the update request is not sent to the server.

Tested fragment C#:
```csharp
public int GetY() => GetY("self");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetY`.

#### 2. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

Tested fragment C#:
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetY`.

#### 3. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For a character or object on the ground, this is the world coordinate. The item inside the container X/Y is given a position inside the gump; the command does not translate them into the owner's world coordinates.

Tested fragment C#:
```csharp
public int GetY(int id) => bridge.GetY(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetY`.

#### 4. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

Tested fragment C#:
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 5. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The current coordinate of the object is read. Steps awaiting confirmation are not converted into route calculations by this command.

Tested fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

Integer — coordinate Y. For an unknown object, 0 is returned. Zero is also a valid coordinate. Measured in cells for world objects; These are not screen pixels.


## Examples

### Read your coordinate

```vb
# Read your coordinate
#
# Reads the Y field of the loaded object or current character.
#
# Integer — coordinate Y. For an unknown object, 0 is returned. Zero is also
# valid coordinate. Measured in cells for world objects; These are not screen pixels.

SUB Main()
    # The form without an argument selects self, the current character.
    # position contains the coordinate Y, not serial.

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Parameter and execution notes:**

- The form without an argument selects self, the current character.
- position contains the coordinate Y, not serial.

### Compare with selected character

```vb
# Compare with selected character
#
# Reads the Y field of the loaded object or current character.
#
# Integer — coordinate Y. For an unknown object, 0 is returned. Zero is also
# valid coordinate. Measured in cells for world objects; These are not screen pixels.

SUB Main()
    # lasttarget should point to a loaded character or item on the ground.
    # delta - difference along one axis. It is not the length of the route; the value may be
    # negative.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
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
# Reads the Y field of the loaded object or current character.
#
# Integer — coordinate Y. For an unknown object, 0 is returned. Zero is also
# valid coordinate. Measured in cells for world objects; These are not screen pixels.

SUB Main()
    # id="self" is an explicit form of character selection. WAIT=500 milliseconds.
    # The comparison shows the change in the Y axis only. Changing another axis or rotating here is not
    # are taken into account.

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Parameter and execution notes:**

- id="self" is an explicit form of character selection. WAIT=500 milliseconds.
- The comparison shows the change in the Y axis only. Changing another axis or rotating is not taken into account here.

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
