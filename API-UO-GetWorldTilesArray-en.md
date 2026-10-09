# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads extended ground records, above ground records, and loaded world items in the selected area.

## Exact syntax

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Parameters

- `minX` — The first border X of the rectangle, included; 0…65535.
- `minY` — The first border Y of the rectangle, included; 0…65535.
- `maxX` — Second included border X; the smaller/larger of the two X is selected automatically.
- `maxY` — Second included border Y; the smaller/larger of the two Y is selected automatically.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.

## Returns

Array records. Each result[i] element has the following format:

Array from 11 fields of one record; indices start with 0:

- `[0] kind` - String: "land", "static" or "object".
- `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
- `[2] graphic` - Integer: type graphics.
- `[3] x`, `[4] y` - Integer: world coordinates of the cell.
- `[5] z` - Integer: world base height.
- `[6] hue` - Integer: color, near the ground 0.
- `[7] flags` - Integer: low-order 32 flag bits tiledata.
- `[8] name` - String: name from tiledata.
- `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - Integer: height graphic from tiledata, near the ground 0; not coordinate Z.

GetArrayLength(result) - the number of records, not the number of cells and not the number of route steps. The result may be empty. One x/y can have several entries with different Z. The entry "object" has serial; entry "static" does not have a suitable serial.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.
- The static part uses GetStaticTiles: its current selection also includes Multi/Item. World Item may additionally be present as "object" with serial; Don't treat each entry as a unique item.
- GetWorldTilesArray limits the region of 1 000 000 cells. Exceeding or coordinates outside 0...65535/map outside 0...255 cause a command error rather than a partial array. For frequent polling, choose a small area.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetWorldTilesArray

Reads extended ground records, above ground records, and loaded world items in the selected area.

Registered forms:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.

Tested fragment C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetWorldTilesArray`.

#### 2. GetWorldItems

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.

Tested fragment C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWorldItems`.

#### 3. GetX

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The static part uses GetStaticTiles: its current selection also includes Multi/Item. World Item may additionally be present as "object" with serial; Don't treat each entry as a unique item.

Tested fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 4. GetY

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

GetWorldTilesArray limits the region of 1 000 000 cells. Exceeding or coordinates outside 0...65535/map outside 0...255 cause a command error rather than a partial array. For frequent polling, choose a small area.

Tested fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 5. GetGraphics

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

GetWorldTilesArray limits the region of 1 000 000 cells. Exceeding or coordinates outside 0...65535/map outside 0...255 cause a command error rather than a partial array. For frequent polling, choose a small area.

Tested fragment C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGraphics`.

#### 6. GetZ

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

GetWorldTilesArray limits the region of 1 000 000 cells. Exceeding or coordinates outside 0...65535/map outside 0...255 cause a command error rather than a partial array. For frequent polling, choose a small area.

Tested fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 7. GetColor

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

GetWorldTilesArray limits the region of 1 000 000 cells. Exceeding or coordinates outside 0...65535/map outside 0...255 cause a command error rather than a partial array. For frequent polling, choose a small area.

Tested fragment C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetColor`.

Array records. Each result[i] element has the following format:

Array from 11 fields of one record; indices start with 0:

- `[0] kind` - String: "land", "static" or "object".
- `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
- `[2] graphic` - Integer: type graphics.
- `[3] x`, `[4] y` - Integer: world coordinates of the cell.
- `[5] z` - Integer: world base height.
- `[6] hue` - Integer: color, near the ground 0.
- `[7] flags` - Integer: low-order 32 flag bits tiledata.
- `[8] name` - String: name from tiledata.
- `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - Integer: height graphic from tiledata, near the ground 0; not coordinate Z.

GetArrayLength(result) - the number of records, not the number of cells and not the number of route steps. The result may be empty. One x/y can have several entries with different Z. The entry "object" has serial; entry "static" does not have a suitable serial.


## Examples

### Count and list records

```vb
# Count and list records
#
# Reads extended ground records, above ground records, and loaded world items in
# selected area.
#
# Array records. Each element of result[i] has the following format:
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: height of the base in the world.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 bits of tiledata flags.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
# - `[10] height` - Integer: height graphic from tiledata, near the ground 0; not the coordinate Z.
#
# GetArrayLength(result) - the number of records, not the number of cells and not the number of route steps. Result
# may be empty. One x/y can have several records with different Z. Entry "object"
# has serial; entry "static" does not have a suitable serial.

SUB Main()
    # GetWorldCell reads one cell; GetWorldTilesArray in this example reads the square 3×3 with
    # included boundaries.
    # cells[i] is a nested array. tile[0] - category, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- GetWorldCell reads one cell; GetWorldTilesArray in this example reads the square 3×3 with borders enabled.
- cells[i] is a nested array. tile[0] - category, [2] - graphic, [5] - Z.

### Show only entries with serial item

```vb
# Show only entries with serial item
#
# Reads extended ground records, above ground records, and loaded world items in
# selected area.
#
# Array records. Each element of result[i] has the following format:
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: height of the base in the world.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 bits of tiledata flags.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
# - `[10] height` - Integer: height graphic from tiledata, near the ground 0; not the coordinate Z.
#
# GetArrayLength(result) - the number of records, not the number of cells and not the number of route steps. Result
# may be empty. One x/y can have several records with different Z. Entry "object"
# has serial; entry "static" does not have a suitable serial.

SUB Main()
    # The area is selected by coordinates, not by container.
    # Checking kind="object" separates serial items from ground/static; [1] contains serial.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- The area is selected by coordinates, not by container.
- Checking kind="object" separates serial items from ground/static; [1] contains serial.

### Select entries at character height

```vb
# Select entries at character height
#
# Reads extended ground records, above ground records, and loaded world items in
# selected area.
#
# Array records. Each element of result[i] has the following format:
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: height of the base in the world.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 bits of tiledata flags.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
# - `[10] height` - Integer: height graphic from tiledata, near the ground 0; not the coordinate Z.
#
# GetArrayLength(result) - the number of records, not the number of cells and not the number of route steps. Result
# may be empty. One x/y can have several records with different Z. Entry "object"
# has serial; entry "static" does not have a suitable serial.

SUB Main()
    # tile[5] and GetZ() are compared in the same world height units.
    # The equality Z filters the base, but does not mean that the entire floor is passable or matches.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- tile[5] and GetZ() are compared in the same world height units.
- The equality Z filters the base, but does not mean that the entire floor is passable or matches.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
