# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Collects a compact record of properties one ID.

## Exact syntax

```text
UO.GetMobile(ID:Any) -> Any
```

## Parameters

- `ID` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type.

## Returns

Array from 9 fields: [0] Integer serial, [1] String name, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direction 0..7. For the unknown ID, the array also has 9 fields: the passed ID is saved, the name is empty, unavailable numeric properties are equal to 0. This is not a complete Pascal record TMobile.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- Having nine fields does not confirm the character's existence; use Exists. The command itself does not check that ID belongs to Mobile. The item's name/coordinates and zero character properties may be returned.
- HP/MaxHP of another character depend on the scale sent by the server. Z - height, not a layer of equipment.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Collects a compact record of properties one ID. At this stage, `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. Having nine fields does not confirm the character's existence; use Exists. The team itself does not check that ID belongs to Mobile. The item's name/coordinates and zero character properties may be returned. HP/MaxHP of another character depend on the scale sent by the server. Z - height, not a layer of equipment.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

#### 3. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 4. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 5. GetZ

The `GetZ` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 6. GetHP

The `GetHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetHP`.

#### 7. GetMaxHP

The `GetMaxHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMaxHP`.

#### 8. GetNotoriety

The `GetNotoriety` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetNotoriety`.

#### 9. GetDir

The `GetDir` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDir`.

Result of external command: Array from 9 fields: [0] Integer serial, [1] String name, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direction 0..7. For the unknown ID, the array also has 9 fields: the passed ID is saved, the name is empty, unavailable numeric properties are equal to 0. This is not a complete Pascal record TMobile.


## Examples

### Read your character's name and health

```vb
# Read your character's name and health
#
# Collects a compact record of properties one ID.
#
# Array from 9 fields: [0] Integer serial, [1] String name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direction
# 0..7. For the unknown ID, the array also has 9 fields: the passed ID is saved, the name is
# empty, unavailable numeric properties are equal to 0. This is not a complete Pascal record
# TMobile.

SUB Main()
    # ID=self. [1] is the name, [5]/[6] is the current and maximum HP, not Mana.
    # The array has fixed nine fields. Empty name and 0/0 are possible before entering the world.

    # ID=self. [1] is the name, [5]/[6] is the current and maximum HP, not Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Parameter and execution notes:**

- ID=self. [1] is the name, [5]/[6] is the current and maximum HP, not Mana.
- The array has fixed nine fields. Empty name and 0/0 are possible before entering the world.

### Read the coordinates of the selected character

```vb
# Read the coordinates of the selected character
#
# Collects a compact record of properties one ID.
#
# Array from 9 fields: [0] Integer serial, [1] String name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direction
# 0..7. For the unknown ID, the array also has 9 fields: the passed ID is saved, the name is
# empty, unavailable numeric properties are equal to 0. This is not a complete Pascal record
# TMobile.

SUB Main()
    # lasttarget should point to a character. [2]/[3]/[4] - X/Y/Z of the world.
    # First, the presence of the object is checked. If target is an item in the bag, the coordinates
    # refer to its gump.

    # lasttarget should point to a character. [2]/[3]/[4] - X/Y/Z of the world.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Parameter and execution notes:**

- lasttarget should point to a character. [2]/[3]/[4] - X/Y/Z of the world.
- First, the presence of the object is checked. If target is an item in the bag, the coordinates refer to its gump.

### Check the status of the selected Mobile

```vb
# Check the status of the selected Mobile
#
# Collects a compact record of properties one ID.
#
# Array from 9 fields: [0] Integer serial, [1] String name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direction
# 0..7. For the unknown ID, the array also has 9 fields: the passed ID is saved, the name is
# empty, unavailable numeric properties are equal to 0. This is not a complete Pascal record
# TMobile.

SUB Main()
    # [7] is the value of notoriety, [8] is the direction of 0..7. No field is type.
    # The command reads known data, does not direct the character or switch combat mode.

    # [7] is the value of notoriety, [8] is the direction of 0..7. No field is type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Parameter and execution notes:**

- [7] is the value of notoriety, [8] is the direction of 0..7. No field is type.
- The command reads known data, does not direct the character or switch combat mode.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
