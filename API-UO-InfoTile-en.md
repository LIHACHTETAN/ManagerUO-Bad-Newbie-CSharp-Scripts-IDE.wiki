# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Shows information about the current map's land/static object.

## Exact syntax

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Parameters

- `x` — World coordinate X. In single argument form, Y is taken from the character.
- `y` — World coordinate Y. Two arguments specify X/Y; This command does not have the Z or map parameters.

## Returns

Unit - There is no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

## Behavior

- An interactive command without arguments opens the scope for ground/static; The item or character selection is rejected. The selected tile is shown in the window and journal.
- A regular script without arguments reads X/Y of a character without a scope. Coordinate shapes look specifically for the ground (Land) of the specified cell: they do not select the static layer at Z.
- In command mode, the found land is also shown in the window. In a normal script, information is output to the log. To read static records in an array, use GetStaticTileData/GetWorldCell.
- The map must be loaded. If there is no land, there is no returned object - a message is displayed.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Shows information about the current map's land/static object.

Registered forms:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

An interactive command without arguments opens the scope for ground/static; The item or character selection is rejected. The selected tile is shown in the window and journal.

Tested fragment C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

A regular script without arguments reads X/Y of a character without a scope. Coordinate forms look specifically for the ground (Land) of the specified cell: they do not select the static layer at Z.

Tested fragment C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

In command mode, the found land is also shown in the window. In a normal script, information is output to the log. To read static records in an array, use GetStaticTileData/GetWorldCell.

Tested fragment C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTileInfoText`.

#### 4. GetX

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The map must be loaded. If there is no land, there is no returned object - a message is displayed.

Tested fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 5. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The map must be loaded. If there is no land, there is no returned object - a message is displayed.

Tested fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

Unit - There is no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.


## Examples

### The ground under the character

```vb
# The ground under the character
#
# Shows information about the current map's land/static object.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # There are no arguments; in the procedure X/Y are taken from the character.
    # This is information output, not Array or layer number.

    UO.InfoTile()
END SUB
```

**Parameter and execution notes:**

- There are no arguments; in the procedure X/Y are taken from the character.
- This is information output, not Array or layer number.

### Specified cell

```vb
# Specified cell
#
# Shows information about the current map's land/static object.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # x=1445, y=1690 — cell of the current card.
    # The command describes the ground of this cell; for a static object you need an interactive selection either
    # API reading static.

    UO.InfoTile(1445, 1690)
END SUB
```

**Parameter and execution notes:**

- x=1445, y=1690 — cell of the current card.
- The command describes the ground of this cell; for a static object you need an interactive selection or API reading statics.

### Neighboring cell along X

```vb
# Neighboring cell along X
#
# Shows information about the current map's land/static object.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # Only x was transmitted; Y remains the character's coordinate.
    # Height and map are not specified as arguments.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Parameter and execution notes:**

- Only x was transmitted; Y remains the character's coordinate.
- Height and map are not specified as arguments.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
