# UO.GetMultiPartsAtPosition

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the components of houses in the specified world cell.

## Exact syntax

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```

## Parameters

- `X` — World coordinate X of the current map cell, not the offset inside the house.
- `Y` — World coordinate Y of the cell. The components of all loaded houses in this cell, at all heights Z, are returned.

## Returns

Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components - empty Array. Graphic is not ID; The individual static components do not have their own serial here.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The known, non-deleted components HouseManager are returned. Separate static cards and land are not included in this list. Rows are a snapshot; fixed order or sorting by Z is not promised.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the components of houses in the specified world cell. At this stage `GetMultiPartsAtPosition` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. Known, non-deleted HouseManager components are returned. Separate static cards and land are not included in this list. Rows are a snapshot; fixed order or sorting by Z is not promised.

```csharp
case "getmultipartsatposition":
                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetMultiPartsAtPosition

The `GetMultiPartsAtPosition` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>
            _world.HouseManager.Houses
                .SelectMany(house => house.GetMultiAt(x, y)
                    .Where(component => component != null && !component.IsDestroyed)
                    .Select(component => new[]
                    {
                        (int)component.Graphic,
                        (int)component.Hue,
                        (int)component.X,
                        (int)component.Y,
                        (int)component.Z,
                        component.MultiOffsetX,
                        component.MultiOffsetY,
                        component.MultiOffsetZ,
                        unchecked((int)house.Serial)
                    }))
                .ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMultiPartsAtPosition`.

Result of the external command: Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components - empty Array. Graphic is not ID; The individual static components do not have their own serial here.


## Examples

### Count components

```vb
# Count components
#
# Reads the components of houses in the specified world cell.
#
# Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2]
# world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY
# - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components
# - empty Array. Graphic is not ID; The individual static components do not have their own
# serial here.

SUB Main()
    # X/Y - the character's current position.
    # Length is the number of components, not their height or the number of houses.

    # X/Y - the character's current position.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Parameter and execution notes:**

- X/Y - the character's current position.
- Length is the number of components, not their height or the number of houses.

### Read graphic and the position of the first component

```vb
# Read graphic and the position of the first component
#
# Reads the components of houses in the specified world cell.
#
# Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2]
# world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY
# - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components
# - empty Array. Graphic is not ID; The individual static components do not have their own
# serial here.

SUB Main()
    # parts[0] is the first row of the array. Her [0] - type, [2]/[3]/[4] - world X/Y/Z.
    # The indexes [5]/[6]/[7] contain relative offsets instead.

    # parts[0] is the first row of the array. Her [0] - type, [2]/[3]/[4] - world X/Y/Z.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Parameter and execution notes:**

- parts[0] is the first row of the array. Her [0] - type, [2]/[3]/[4] - world X/Y/Z.
- The indexes [5]/[6]/[7] contain relative offsets instead.

### Bypass components and deduce owners

```vb
# Bypass components and deduce owners
#
# Reads the components of houses in the specified world cell.
#
# Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2]
# world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY
# - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components
# - empty Array. Graphic is not ID; The individual static components do not have their own
# serial here.

SUB Main()
    # [8] - serial at home, [7] - offset Z components.
    # Do not pass part[0] to a command expecting serial at home: this is graphic of a separate
    # component.

    # [8] - serial at home, [7] - offset Z components.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- [8] - serial at home, [7] - offset Z components.
- Do not pass part[0] to a command expecting serial at home: this is graphic of a separate component.

---

[ru](API-UO-GetMultiPartsAtPosition) · [en](API-UO-GetMultiPartsAtPosition-en) · [uk](API-UO-GetMultiPartsAtPosition-uk) · [de](API-UO-GetMultiPartsAtPosition-de) · [fr](API-UO-GetMultiPartsAtPosition-fr) · [it](API-UO-GetMultiPartsAtPosition-it) · [es](API-UO-GetMultiPartsAtPosition-es) · [zh-tw](API-UO-GetMultiPartsAtPosition-zh-tw) · [ja](API-UO-GetMultiPartsAtPosition-ja) · [ko](API-UO-GetMultiPartsAtPosition-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
