# UO.GetDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character direction from the client model.

## Exact syntax

```text
UO.GetDir() -> Integer
UO.GetDir(id:Integer) -> Integer
UO.GetDir(id:String) -> Integer
```

## Parameters

- `id` — Optional object only in the specified single-parameter forms: serial number/hex string, "self", "lasttarget", or name AddObject. This is not graphic/type. Without argument, one's own character is read. Check UO.Exists before reading another object; an unknown name does not open the scope.

## Returns

Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For the unknown mobile the return is 0, which also means north.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetDir

Reads the character direction from the client model. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

```csharp
public int GetDir() => GetDir("self");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDir`.

#### 2. GetDir

The `GetDir` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetDir(string id) => GetDir(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDir`.

#### 3. GetDir

The `GetDir` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetDir` are called.

```csharp
public int GetDir(int id) => bridge.GetDir(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetDir`.

#### 4. GetDir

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
    VAR value = UO.GetDir()
    UO.Print('GetDir: ' + STR(value))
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
    VAR value = UO.GetDir()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### Read property of selected object

```vb
# Read property of selected object
#
# Reads the character direction from the client model.
#
# Integer - mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# For the unknown mobile the return is 0, which also means north.

SUB Main()
    # The single argument selects the object lasttarget; its serial must be known to the client.
    # Graphic/type is not transmitted here.
    # The data of another object may be unknown even if Exists is positive. For the coordinates of
    # an item in a bag, the position of the container is obtained, not the world point.

    # The single argument selects the object lasttarget; its serial must be known to the client. Graphic/type is not transmitted here.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDir('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Parameter and execution notes:**

- The single argument selects the object lasttarget; its serial must be known to the client. Graphic/type is not transmitted here.
- The data of another object may be unknown even if Exists is positive. For the coordinates of an item in a bag, the position of the container is obtained, not the world point.

---

[ru](API-UO-GetDir) · [en](API-UO-GetDir-en) · [uk](API-UO-GetDir-uk) · [de](API-UO-GetDir-de) · [fr](API-UO-GetDir-fr) · [it](API-UO-GetDir-it) · [es](API-UO-GetDir-es) · [zh-tw](API-UO-GetDir-zh-tw) · [ja](API-UO-GetDir-ja) · [ko](API-UO-GetDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
