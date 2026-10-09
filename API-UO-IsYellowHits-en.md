# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the yellow health bar flag mobile.

## Exact syntax

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the IsYellowHits attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is a server/compatible flag, not a IDE theme color or a HP quantity. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- This is a server/compatible flag, not IDE theme color or HP quantity. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the yellow health bar flag mobile.

Registered forms:
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetYellowBar`.

Integer 1 - loaded mobile has the IsYellowHits attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is a server/compatible flag, not a IDE theme color or a HP quantity. The absence of a flag does not prove vulnerability: the server may indicate protection differently.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks the yellow health bar flag mobile.
#
# Integer 1 - loaded mobile has the IsYellowHits attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is a server/compatible flag, not a color
# topics IDE and not quantity HP. The absence of a flag does not prove vulnerability: the server can
# designate protection differently.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # This is a server/compatible flag, not IDE theme color or HP quantity. No flag
    # proves vulnerability: the server may indicate protection differently.

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- This is a server/compatible flag, not IDE theme color or HP quantity. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

### Check selected mobile

```vb
# Check selected mobile
#
# Checks the yellow health bar flag mobile.
#
# Integer 1 - loaded mobile has the IsYellowHits attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is a server/compatible flag, not a color
# topics IDE and not quantity HP. The absence of a flag does not prove vulnerability: the server can
# designate protection differently.

SUB Main()
    # IsNpc excludes item and unknown object. target saves one serial, not a live link
    # to the changing lasttarget.
    # The result refers to the field IsYellowHits. Data is updated only after receiving
    # corresponding state by the client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field IsYellowHits. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks the yellow health bar flag mobile.
#
# Integer 1 - loaded mobile has the IsYellowHits attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. This is a server/compatible flag, not a color
# topics IDE and not quantity HP. The absence of a flag does not prove vulnerability: the server can
# designate protection differently.

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    # Two photographs are compared. Intermediate changes may be missed and it is not continuous
    # subscription to server events.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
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

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
