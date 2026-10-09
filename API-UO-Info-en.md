# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Shows information about the loaded item or character: serial, graphic/type, color, coordinates and properties of the object.

## Exact syntax

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding. In no-argument form, the normal procedure uses lasttarget; The interactive command prompts you to select an object with the mouse.

## Returns

Unit - There is no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

## Behavior

- At the command line/command macro, info opens the crosshair without an argument, then the Basic Object Information window and message. info serial immediately opens a window and displays information without a sight.
- In normal SUB/FUNCTION, including from AutoLoad, Info outputs text to the log and does not create a window or manual sight. To programmatically read individual values, use GetSerial/GetGraphic/GetX/GetQuantity and other getters.
- The object type determines additional fields: the object has Container, Layer, Amount; the character has HP/Mana/Stamina, notoriety and other states. An inaccessible object gives a message, not information about another object.
- Info refers to objects; InfoGump/InfoGumps - to server windows, InfoTile - to ground/static.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Shows information about the loaded item or character: serial, graphic/type, color, coordinates and properties of the object.

Registered forms:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

On the command line/command macro info opens the crosshair without an argument, then the Basic Object Information window and message. info serial immediately opens a window and displays information without a sight.

Tested fragment C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

In normal SUB/FUNCTION, including from AutoLoad, Info outputs text to the log and does not create a window or manual sight. To programmatically read individual values, use GetSerial/GetGraphic/GetX/GetQuantity and other getters.

Tested fragment C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The object type determines additional fields: the object has Container, Layer, Amount; the character has HP/Mana/Stamina, notoriety and other states. An inaccessible object gives a message, not information about another object.

Tested fragment C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetObjectInfoText`.

Unit - There is no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.


## Examples

### Information about yourself from the script

```vb
# Information about yourself from the script
#
# Shows information about the loaded item or character: serial, graphic/type, color,
# object coordinates and properties.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # object=self - own character.
    # The text is output to the journal. Info does not have a return string.

    UO.Info('self')
END SUB
```

**Parameter and execution notes:**

- object=self - own character.
- The text is output to the journal. Info does not have a return string.

### Check a named object

```vb
# Check a named object
#
# Shows information about the loaded item or character: serial, graphic/type, color,
# object coordinates and properties.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # chest must be specified via AddObject; this is serial of the chest.
    # Exists prevents requesting information about a missing object.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Parameter and execution notes:**

- chest must be specified via AddObject; this is serial of the chest.
- Exists prevents requesting information about a missing object.

### Last target and separate reading type

```vb
# Last target and separate reading type
#
# Shows information about the loaded item or character: serial, graphic/type, color,
# object coordinates and properties.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # Info() in this procedure selects lasttarget.
    # GetGraphic separately returns the numeric graphic/type. Info itself does not return anything.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Parameter and execution notes:**

- Info() in this procedure selects lasttarget.
- GetGraphic separately returns the numeric graphic/type. Info itself does not return anything.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
