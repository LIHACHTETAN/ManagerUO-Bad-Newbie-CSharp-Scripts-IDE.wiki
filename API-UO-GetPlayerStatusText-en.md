# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Generates a short text of the object's name and health.

## Exact syntax

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type.

## Returns

String in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object, usually " 0/0" with a leading space. This is text, not structure, Boolean or an open status gump.

## Behavior

- Read GetName/GetHP/GetMaxHP without requesting an update. Do not parse text by space to get ID or HP: the name may contain spaces, use separate getter commands for numbers.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Generates a short text of the object's name and health. At this stage, `GetName`, `GetHP`, `GetMaxHP` are called. Read GetName/GetHP/GetMaxHP without requesting an update. Do not parse text by space to get ID or HP: the name may contain spaces, use separate getter commands for numbers.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

#### 3. GetHP

The `GetHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetHP`.

#### 4. GetMaxHP

The `GetMaxHP` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMaxHP`.

Result of the external command: String in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object, usually " 0/0" with a leading space. This is text, not structure, Boolean or an open status gump.


## Examples

### Show your health

```vb
# Show your health
#
# Generates a short text of the object's name and health.
#
# String in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object,
# usually " 0/0" with a leading space. This is text, not structure, Boolean or an open status
# gump.

SUB Main()
    # ObjID=self - current character.
    # Print shows the finished text in the journal.

    # ObjID=self - current character.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Parameter and execution notes:**

- ObjID=self - current character.
- Print shows the finished text in the journal.

### Check target before showing

```vb
# Check target before showing
#
# Generates a short text of the object's name and health.
#
# String in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object,
# usually " 0/0" with a leading space. This is text, not structure, Boolean or an open status
# gump.

SUB Main()
    # ObjID=serial of the last target.
    # Exists prevents the output of an unknown object as 0/0.

    # ObjID=serial of the last target.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID=serial of the last target.
- Exists prevents the output of an unknown object as 0/0.

### Save two pictures

```vb
# Save two pictures
#
# Generates a short text of the object's name and health.
#
# String in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object,
# usually " 0/0" with a leading space. This is text, not structure, Boolean or an open status
# gump.

SUB Main()
    # 500 - milliseconds between readings.
    # The text of the name/HP is compared, not all characteristics of the character.

    # 500 - milliseconds between readings.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Parameter and execution notes:**

- 500 - milliseconds between readings.
- The text of the name/HP is compared, not all characteristics of the character.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
