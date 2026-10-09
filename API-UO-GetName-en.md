# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the name of an item or character known to the client.

## Exact syntax

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Parameters

- `id` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.
- `ObjID` — Serial/ID object, not graphic/type. Number, hex-string, standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse or name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Returns

String is the name of the object. An unknown object or a name that has not yet been obtained results in the empty string "". This is not serial, not type, or a complete list of properties from tooltip.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a specific action.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetName

Reads the name of an item or character known to the client. At this stage, `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf` are called. The latest data already known to the client is read; the update request is not sent to the server. An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and the conditions of a particular action.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetName`.

#### 2. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetName() => GetName("self");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetName`.

#### 3. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetName`.

#### 4. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetName` are called.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetName`.

#### 5. ExecuteClientApiCompatibility

The `ExecuteClientApiCompatibility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetName` are called.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 6. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

#### 7. GetGraphics

The `GetGraphics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGraphics`.

#### 8. GetColor

The `GetColor` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetColor`.

#### 9. GetLayer

The `GetLayer` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLayer`.

#### 10. ContainerOf

The `ContainerOf` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ContainerOf`.

Result of the external command: String - object name. An unknown object or a name that has not yet been obtained results in the empty string "". This is not serial, not type, or a complete list of properties from tooltip.


## Examples

### Print character name

```vb
# Print character name
#
# Reads the name of an item or character known to the client.
#
# String is the name of the object. An unknown object or a name that has not yet been obtained
# results in the empty string "". This is not serial, not type, or a complete list of properties
# from tooltip.

SUB Main()
    # Without an argument, self is used.
    # The result is the text of the name, it can be displayed directly.

    # Without an argument, self is used.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Parameter and execution notes:**

- Without an argument, self is used.
- The result is the text of the name, it can be displayed directly.

### Process unknown target name

```vb
# Process unknown target name
#
# Reads the name of an item or character known to the client.
#
# String is the name of the object. An unknown object or a name that has not yet been obtained
# results in the empty string "". This is not serial, not type, or a complete list of properties
# from tooltip.

SUB Main()
    # lasttarget — object alias. GetName does not open a new target.
    # An empty name does not prove the absence of an object: first, information about serial could
    # have come without a name.

    # lasttarget — object alias. GetName does not open a new target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Parameter and execution notes:**

- lasttarget — object alias. GetName does not open a new target.
- An empty name does not prove the absence of an object: first, information about serial could have come without a name.

### Compare name case insensitive

```vb
# Compare name case insensitive
#
# Reads the name of an item or character known to the client.
#
# String is the name of the object. An unknown object or a name that has not yet been obtained
# results in the empty string "". This is not serial, not type, or a complete list of properties
# from tooltip.

SUB Main()
    # LCASE converts the string to lower case for comparison.
    # The name is set by the server and can be localized. To select by graphic type, use
    # FindType/GetGraphic.

    # LCASE converts the string to lower case for comparison.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Parameter and execution notes:**

- LCASE converts the string to lower case for comparison.
- The name is set by the server and can be localized. To select by graphic type, use FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
