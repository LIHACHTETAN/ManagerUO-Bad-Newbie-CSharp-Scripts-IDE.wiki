# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether the object is mobile: NPC, a monster, or a player character including self.

## Exact syntax

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. Only IsNpc also has a form without arguments registered: self is used.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. Only IsNpc also has a form without arguments registered: self is used.

## Returns

Integer 1 - loaded, not deleted mobile. Integer 0 is an item unknown to serial or a remote object. The name IsNPC does not mean "non-player character only": your own character and other players also give 1.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- IsNpc and IsNPC are the same name, case insensitive. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. IsNpc

Checks whether the object is mobile: NPC, a monster, or a player character including self.

Registered forms:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsNpc`.

#### 2. IsNpc

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsNpc`.

#### 3. IsNpc

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

IsNpc and IsNPC are the same name, not case sensitive. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

Tested fragment C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsNpc`.

#### 4. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

IsNpc and IsNPC are the same name, not case sensitive. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

Tested fragment C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 5. IsNpc

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

IsNpc and IsNPC are the same name, not case sensitive. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

Tested fragment C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsNpc`.

Integer 1 - loaded, not deleted mobile. Integer 0 is an item unknown to serial or a remote object. The name IsNPC does not mean "non-player character only": your own character and other players also give 1.


## Examples

### Check your own character

```vb
# Check your own character
#
# Checks whether the object is mobile: NPC, a monster, or a player character including self.
#
# Integer 1 - loaded, not deleted mobile. Integer 0 - item unknown to serial or
# remote object. The name IsNPC does not mean "non-player character only": own character
# and other players also give 1.

SUB Main()
    # Empty parentheses select self. mobile is 1/0, not serial character.
    # This team does not exclude its character.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Parameter and execution notes:**

- Empty parentheses select self. mobile is 1/0, not serial character.
- This team does not exclude its character.

### Distinguish between mobile, an object and an unknown target

```vb
# Distinguish between mobile, an object and an unknown target
#
# Checks whether the object is mobile: NPC, a monster, or a player character including self.
#
# Integer 1 - loaded, not deleted mobile. Integer 0 - item unknown to serial or
# remote object. The name IsNPC does not mean "non-player character only": own character
# and other players also give 1.

SUB Main()
    # lasttarget must be selected in advance. Exists first separates the unknown object.
    # The second check gets serial target. It does not classify the player as an enemy.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- lasttarget must be selected in advance. Exists first separates the unknown object.
- The second check gets serial target. It does not classify the player as an enemy.

### Read hits only from mobile

```vb
# Read hits only from mobile
#
# Checks whether the object is mobile: NPC, a monster, or a player character including self.
#
# Integer 1 - loaded, not deleted mobile. Integer 0 - item unknown to serial or
# remote object. The name IsNPC does not mean "non-player character only": own character
# and other players also give 1.

SUB Main()
    # First, the object type is checked, then the fields HP known to the client are read.
    # Other people's hits can be normalized by the server. IsNpc does not request full status.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Parameter and execution notes:**

- First, the object type is checked, then the fields HP known to the client are read.
- Other people's hits can be normalized by the server. IsNpc does not request full status.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
