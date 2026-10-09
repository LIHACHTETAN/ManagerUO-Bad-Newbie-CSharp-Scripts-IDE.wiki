# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads records of a component of one house.

## Exact syntax

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Parameters

- `MultiID` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type. There must be ID loaded at home in HouseManager.

## Returns

Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components - empty Array. Graphic is not ID; The individual static components do not have their own serial here.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The known, non-deleted components HouseManager are returned. Separate static cards and land are not included in this list. Rows are a snapshot; fixed order or sorting by Z is not promised.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads records of a component of one house. At this stage `GetMultiAllParts` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. Known, non-deleted HouseManager components are returned. Separate static cards and land are not included in this list. Rows are a snapshot; fixed order or sorting by Z is not promised.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

The `GetMultiAllParts` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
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
                    multiId
                })
                .ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMultiAllParts`.

Result of the external command: Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components - empty Array. Graphic is not ID; The individual static components do not have their own serial here.


## Examples

### Count components

```vb
# Count components
#
# Reads records of a component of one house.
#
# Array<Array<Integer>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2]
# world X, [3] world Y, [4] world Z, [5] multiOffsetX - offset of X from multi, [6] multiOffsetY
# - offset of Y, [7] multiOffsetZ - offset of Z, [8] multiSerial - serial at home. No components
# - empty Array. Graphic is not ID; The individual static components do not have their own
# serial here.

SUB Main()
    # First, a loaded house is selected.
    # Length is the number of components, not their height or the number of houses.

    # First, a loaded house is selected.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Parameter and execution notes:**

- First, a loaded house is selected.
- Length is the number of components, not their height or the number of houses.

### Read graphic and the position of the first component

```vb
# Read graphic and the position of the first component
#
# Reads records of a component of one house.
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
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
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
# Reads records of a component of one house.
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
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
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

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
