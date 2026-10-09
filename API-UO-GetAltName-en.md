# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's title known to the client: for example, profession or signature after the name.

## Exact syntax

```text
UO.GetAltName(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Mandatory serial/ID object, not type and not cliloc. Allowed are Integer, decimal/hex-string, self, backpack, lasttarget, finditem, or the name AddObject. 0 means no object.

## Returns

String — text of the Title field of Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, nor a full name, nor an array of properties. GetAltName uses the same field as GetTitle.

## Behavior

- The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject separately; the response comes asynchronously.
- An empty string is also acceptable for an existing character. The Exists check answers another question - whether the object is loaded.
- Primary directory:  In this implementation, the alternate name is mapped to the character's Title field.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the character's title known to the client: for example, profession or signature after the name. At this stage `GetAltName` are called. The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject separately; the response comes asynchronously. An empty string is also acceptable for an existing character. The Exists check answers another question - whether the object is loaded. Primary directory:  In this implementation, the alternate name is mapped to the character's Title field.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetAltName

The `GetAltName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetAltName`.

Result of the external command: String - text of the Title field of Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, nor a full name, nor an array of properties. GetAltName uses the same field as GetTitle.


## Examples

### Your character's title

```vb
# Your character's title
#
# Reads the character's title known to the client: for example, profession or signature after
# the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, the object is
# not a character, or ID is missing. It is not serial, nor a full name, nor an array of
# properties. GetAltName uses the same field as GetTitle.

SUB Main()
    # ObjID=self is the character of the current client.
    # title contains only the title; an empty field does not mean a script error.

    # ObjID=self is the character of the current client.
    VAR title = UO.GetAltName('self')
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
# Reads the character's title known to the client: for example, profession or signature after
# the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, the object is
# not a character, or ID is missing. It is not serial, nor a full name, nor an array of
# properties. GetAltName uses the same field as GetTitle.

SUB Main()
    # ObjID=id — serial of the last target. GetName and the title are read separately.
    # The item target does not have a Title field and will give an empty string.

    # ObjID=id — serial of the last target. GetName and the title are read separately.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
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
# Reads the character's title known to the client: for example, profession or signature after
# the name.
#
# String — text of the Title field of Mobile. Empty string if title is unknown, the object is
# not a character, or ID is missing. It is not serial, nor a full name, nor an array of
# properties. GetAltName uses the same field as GetTitle.

SUB Main()
    # 350 — example of a pause in milliseconds after a single click; this is not the getter
    # parameter.
    # The server may respond later or may not transfer the title. Preserve handling of empty string.

    # 350 — example of a pause in milliseconds after a single click; this is not the getter parameter.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**Parameter and execution notes:**

- 350 — example of a pause in milliseconds after a single click; this is not the getter parameter.
- The server may respond later or may not transfer the title. Preserve handling of empty string.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
