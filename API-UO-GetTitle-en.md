# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's title known to the client: for example, profession or signature after the name.

## Exact syntax

```text
UO.GetTitle(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Mandatory serial/ID object, not type and not cliloc. Allowed are Integer, decimal/hex-string, self, backpack, lasttarget, finditem, or the name AddObject. 0 means no object.

## Returns

String — text of the Title field of Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, nor a full name, nor an array of properties. GetAltName uses the same field as GetTitle.

## Behavior

- The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject separately; the response comes asynchronously.
- An empty string is also acceptable for an existing character. The Exists check answers another question - whether the object is loaded.
- Primary directory:  In this implementation, the alternate name is mapped to the character's Title field.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the character's title known to the client: for example, profession or signature after the name.

Registered forms:
```text
UO.GetTitle(ObjID:Any) -> Any
```

The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject separately; the response comes asynchronously.

Tested fragment C#:
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetTitle

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

An empty string is also acceptable for an existing character. The Exists check answers another question - whether the object is loaded.

Tested fragment C#:
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTitle`.

String — text of the Title field of Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, nor a full name, nor an array of properties. GetAltName uses the same field as GetTitle.


## Examples

### Your character's title

```vb
# Your character's title
#
# Reads the character's title known to the client: for example, profession or signature after the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, object is not
# character or ID is missing. It is not serial, nor is it a full name, nor is it an array of properties. GetAltName
# uses the same field as GetTitle.

SUB Main()
    # ObjID=self is the character of the current client.
    # title contains only the title; an empty field does not mean a script error.

    VAR title = UO.GetTitle('self')
    UO.Print(title)
END SUB
```

**Parameter and execution notes:**

- ObjID=self is the character of the current client.
- title contains only the title; an empty field does not mean a script error.

### Check the selected character

```vb
# Check the selected character
#
# Reads the character's title known to the client: for example, profession or signature after the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, object is not
# character or ID is missing. It is not serial, nor is it a full name, nor is it an array of properties. GetAltName
# uses the same field as GetTitle.

SUB Main()
    # ObjID=id — serial of the last target. GetName and the title are read separately.
    # The item target does not have a Title field and will give an empty string.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID=id — serial of the last target. GetName and the title are read separately.
- The item target does not have a Title field and will give an empty string.

### Request name before reading

```vb
# Request name before reading
#
# Reads the character's title known to the client: for example, profession or signature after the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, object is not
# character or ID is missing. It is not serial, nor is it a full name, nor is it an array of properties. GetAltName
# uses the same field as GetTitle.

SUB Main()
    # 350 — example of a pause in milliseconds after a single click; this is not the getter parameter.
    # The server may respond later or may not transfer the title. Preserve handling of empty string.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**Parameter and execution notes:**

- 350 — example of a pause in milliseconds after a single click; this is not the getter parameter.
- The server may respond later or may not transfer the title. Preserve handling of empty string.

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
