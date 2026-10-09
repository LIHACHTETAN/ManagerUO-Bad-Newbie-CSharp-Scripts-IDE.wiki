# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the Container flag in the tiledata graphic type of the loaded item.

## Exact syntax

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Parameters

- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. Unspecified name resolves to 0; the command does not open any new target.

## Returns

Integer 1 - a known item has the container attribute in its graphic data. Integer 0 - there is no such sign, the object is mobile, unknown or deleted. This is not the number of things in the container, not a sign of an open gump, and not confirmation of access to the contents.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks the Container flag in the tiledata graphic type of the loaded item.

Registered forms:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsContainer

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsContainer`.

Integer 1 - a known item has the container attribute in its graphic data. Integer 0 - there is no such sign, the object is mobile, unknown or deleted. This is not the number of things in the container, not a sign of an open gump, and not confirmation of access to the contents.


## Examples

### Check last used item

```vb
# Check last used item
#
# Checks the Container flag in the tiledata graphic type of the loaded item.
#
# Integer 1 - a known item has the container attribute in its graphic data. Integer 0 —
# there is no such sign, the object is mobile, unknown or deleted. It's not the number of things in
# container, not a sign of an open gump and not confirmation of access to the contents.

SUB Main()
    # item is the serial of object lastobject, not its type.
    # The command reads only the container attribute and does not open it.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Parameter and execution notes:**

- item is the serial of object lastobject, not its type.
- The command reads only the container attribute and does not open it.

### Select container before searching

```vb
# Select container before searching
#
# Checks the Container flag in the tiledata graphic type of the loaded item.
#
# Integer 1 - a known item has the container attribute in its graphic data. Integer 0 —
# there is no such sign, the object is mobile, unknown or deleted. It's not the number of things in
# container, not a sign of an open gump and not confirmation of access to the contents.

SUB Main()
    # bag must be selected in advance and the contents must be known to the client.
    # FindType receives type gold, any hue and serial container. An empty result does not prove
    # that the server container is empty.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Parameter and execution notes:**

- bag must be selected in advance and the contents must be known to the client.
- FindType receives type gold, any hue and serial container. An empty result does not prove that the server container is empty.

### Separately check availability and classification

```vb
# Separately check availability and classification
#
# Checks the Container flag in the tiledata graphic type of the loaded item.
#
# Integer 1 - a known item has the container attribute in its graphic data. Integer 0 —
# there is no such sign, the object is mobile, unknown or deleted. It's not the number of things in
# container, not a sign of an open gump and not confirmation of access to the contents.

SUB Main()
    # Exists and IsContainer answer different questions about the same serial.
    # If tiledata is unsuitable or not yet available, the classification may differ from expected; not
    # use it as a check for rights to the chest.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Parameter and execution notes:**

- Exists and IsContainer answer different questions about the same serial.
- If tiledata is unsuitable or not yet available, the classification may differ from expected; do not use it as a check for chest rights.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
