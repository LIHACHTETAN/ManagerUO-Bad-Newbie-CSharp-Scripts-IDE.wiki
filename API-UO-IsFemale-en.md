# UO.IsFemale

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the sign of female gender mobile.

## Exact syntax

```text
UO.IsFemale(ObjID:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the IsFemale attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Does not determine the race, name, age, or type of the object's owner.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- Does not determine the race, name, age, or type of the object's owner.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the female gender trait mobile.

Registered forms:
```text
UO.IsFemale(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsFemale

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsFemale`.

Integer 1 - loaded mobile has the IsFemale attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Does not determine the race, name, age, or type of the object's owner.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the sign of female gender mobile.
#
# Integer 1 - loaded mobile has the IsFemale attribute. Integer 0 - no sign, object
# is not mobile, unknown or deleted. Does not determine race, name, age or type of owner
# object.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # Does not determine the race, name, age, or type of the object's owner.

    VAR state = UO.IsFemale('self')
    IF state THEN
        UO.Print('Female flag is set')
    ELSE
        UO.Print('Female flag is not set')
    END IF
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- Does not determine the race, name, age, or type of the object's owner.

### Check selected mobile

```vb
# Check selected mobile
#
# Checks the sign of female gender mobile.
#
# Integer 1 - loaded mobile has the IsFemale attribute. Integer 0 - no sign, object
# is not mobile, unknown or deleted. Does not determine race, name, age or type of owner
# object.

SUB Main()
    # IsNpc excludes item and unknown object. target saves one serial, not a live link
    # to the changing lasttarget.
    # The result refers to the field IsFemale. Data is updated only after receiving
    # corresponding state by the client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsFemale(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field IsFemale. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks the sign of female gender mobile.
#
# Integer 1 - loaded mobile has the IsFemale attribute. Integer 0 - no sign, object
# is not mobile, unknown or deleted. Does not determine race, name, age or type of owner
# object.

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    # Two photographs are compared. Intermediate changes may be missed and it is not continuous
    # subscription to server events.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsFemale(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsFemale(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

---

[ru](API-UO-IsFemale) · [en](API-UO-IsFemale-en) · [uk](API-UO-IsFemale-uk) · [de](API-UO-IsFemale-de) · [fr](API-UO-IsFemale-fr) · [it](API-UO-IsFemale-it) · [es](API-UO-IsFemale-es) · [zh-tw](API-UO-IsFemale-zh-tw) · [ja](API-UO-IsFemale-ja) · [ko](API-UO-IsFemale-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
