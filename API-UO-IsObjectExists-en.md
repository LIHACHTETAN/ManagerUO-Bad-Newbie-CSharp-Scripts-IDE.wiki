# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the presence of a non-deleted object in the client's local world.

## Exact syntax

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. Unspecified name resolves to 0; the command does not open any new target.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. Unspecified name resolves to 0; the command does not open any new target.

## Returns

Integer 1 - serial now resolves to a loaded item or mobile. Integer 0 - the object is unknown to the client, deleted or the alias is not set. This is not a server response about the existence of an object: an item outside the visible area may exist on the server and give 0 here.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the presence of a non-deleted object in the client's local world.

Registered forms:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Exists

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Exists`.

Integer 1 - serial now resolves to a loaded item or mobile. Integer 0 - the object is unknown to the client, deleted or the alias is not set. This is not a server response about the existence of an object: an item outside the visible area may exist on the server and give 0 here.


## Examples

### Check if backpack is available

```vb
# Check if backpack is available
#
# Checks the presence of a non-deleted object in the client's local world.
#
# Integer 1 - serial now resolves to a loaded item or mobile. Integer 0 - object
# unknown to the client, deleted or alias not installed. This is not a server response about the existence
# object: an object outside the visible area can exist on the server and give 0 here.

SUB Main()
    # The argument backpack is an alias for your own character's backpack serial.
    # 1 does not mean that the contents of the backpack have already been fully received or that it has been opened.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- The argument backpack is an alias for your own character's backpack serial.
- 1 does not mean that the contents of the backpack have already been fully received or that it has been opened.

### Re-check the saved serial

```vb
# Re-check the saved serial
#
# Checks the presence of a non-deleted object in the client's local world.
#
# Integer 1 - serial now resolves to a loaded item or mobile. Integer 0 - object
# unknown to the client, deleted or alias not installed. This is not a server response about the existence
# object: an object outside the visible area can exist on the server and give 0 here.

SUB Main()
    # target stores the specific serial. The new value lasttarget will not replace it.
    # After a pause of 500 ms, the object could go out of visibility, so the check is performed again.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Parameter and execution notes:**

- target stores the specific serial. The new value lasttarget will not replace it.
- After a pause of 500 ms, the object could go out of visibility, so the check is performed again.

### Distinguish ID formatting from the presence of an object

```vb
# Distinguish ID formatting from the presence of an object
#
# Checks the presence of a non-deleted object in the client's local world.
#
# Integer 1 - serial now resolves to a loaded item or mobile. Integer 0 - object
# unknown to the client, deleted or alias not installed. This is not a server response about the existence
# object: an object outside the visible area can exist on the server and give 0 here.

SUB Main()
    # GetSerial formats the number 1073746484 as 0x40001234 even if there is no object.
    # Only the next check reports the presence of this serial in the current local world.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Parameter and execution notes:**

- GetSerial formats the number 1073746484 as 0x40001234 even if there is no object.
- Only the next check reports the presence of this serial in the current local world.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
