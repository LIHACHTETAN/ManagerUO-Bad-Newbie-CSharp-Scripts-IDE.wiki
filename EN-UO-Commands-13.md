# UO commands 13

<a name="entry-api-uo-getstaticart"></a>

[Українська](UO-Commands-16#entry-api-uo-getstaticart) · [Русский](RU-UO-Commands-16#entry-api-uo-getstaticart) · [English](EN-UO-Commands-13#entry-api-uo-getstaticart) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstaticart) · [Français](FR-UO-Commands-14#entry-api-uo-getstaticart) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstaticart) · [Español](ES-UO-Commands-13#entry-api-uo-getstaticart) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) · [日本語](JA-UO-Commands-15#entry-api-uo-getstaticart) · [한국어](KO-UO-Commands-14#entry-api-uo-getstaticart)

<a name="entry-api-uo-getstaticart-uogetstaticart"></a>
## UO.GetStaticArt

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstaticart-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

Gets a single Graphic image from the installed Ultima Online graphics files and returns it in memory in BMP format. Useful for checking your game resources, icon sizes, reading pixel color and comparing colored versions of an item. The command itself does not open a window, save a file, or search for items in the world.

<a name="entry-api-uo-getstaticart-parameters"></a>
### Parameters

- `objType` — Mandatory Graphic/type from the static art section: integer 0..65535, string with the same number, or saved name AddType. For example, 0x0EED is an art for a stack of gold. This is not the serial of the item, not the map/tile coordinate, and not the animation number of the body. To get the art of a loaded item, pass UO.GetType(item), where item is its serial. If the numeric type is out of range, the result is an empty array; an unknown string name causes a conversion error.
- `hue` — Mandatory integer color value: 0 — original colors of the art; a positive value is hue from the client files. Numeric strings are acceptable, including the result UO.GetColor(item). The value is limited to the range 0..65535: negative becomes 0, too large becomes 65535. Here -1 does NOT mean any color. The PartialHue flag art uses partial coloring; for others - complete. The result of a particular hue depends on the loaded color table.

<a name="entry-api-uo-getstaticart-return-value"></a>
### Return value

Array is a one-dimensional int array, each element 0..255 represents one byte of the complete BMP file, starting with the header. Indexing with 0. It is not a bool, not ID, not a path, not a Bitmap object, and not a color array RGB. An empty array means the numeric type is not valid, the art is missing, or the required game files are not loaded. Before reading the title, check ArrayLength; the empty array is not equal to the number 0.

<a name="entry-api-uo-getstaticart-behavior"></a>
### Behavior

- Exactly two arguments are required. Reading is performed from the client's local resources, without a request to the server. The existence of an object in the world is not required. For mobile, the number from GetType means body; here the same number addresses a different resource section and does not provide an image of the character animation.
- Result format: uncompressed 24-bit BMP. Bytes [0]=66 and [1]=77 - BM; [2..5] - size of the entire file; [10..13] - the beginning of the pixels, now 54; [14..17] - size of DIB-header, now 40; [18..21] - width; [22..25] - positive height; [26..27] - 1 plane; [28..29] - 24 bit. Multibyte numbers are written little-endian.
- Each pixel occupies three bytes in the order B, G, R. The lines go from bottom to top and are padded with zero bytes up to a multiple of 4. String length = Int((width * 3 + 3) / 4) * 4. For x,y coordinates from the top left corner, offset = 54 + (height - 1 - y) * stride + x * 3. Check the bounds and size of the array before accessing.
- The transparency of the original art is not preserved: BMP does not contain alpha here. The transparent background becomes black, and it is impossible to distinguish it from the original black pixel by the result. Screenshot, game window scaling, light, visibility range and object coordinates are not involved.
- For each call, an image array is generated. If you need art many times, save the result to a variable and process it again. Don't call loading/coloring for every pixel inside the loop. The same parameters and unchanged files give the same result; different hue are not required to change every pixel, especially with PartialHue.
- A real .bmp needs binary output of the exact bytes without text encoding. A regular File.WriteLine or JsonSave does not create BMP. The examples below process the array in memory and do not promise the presence of a non-existent File.WriteBytes.

<a name="entry-api-uo-getstaticart-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstaticart-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstaticart-1-check-icon-size-before-processing-it-yourself---direct-script"></a>
#### 1. Check icon size before processing it yourself - direct script

**Parameters and execution flow:**

- ObjType=0x0EED selects the resource, Hue=0 leaves the original colors. The array is checked before reading offsets 18 and 22. 64 is the example's own limit, not a command limit.
- ArtSizeField is a user-defined function C#, not a UO command. Adds four bytes with weights 1, 256, 65536, 16777216. The script helps you choose the size of your cell; Doesn't create a gump automatically.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-2-calculate-rgb-of-a-pixel-taking-into-account-the-inverted-lines-bmp---script-function"></a>
#### 2. Calculate RGB of a pixel taking into account the inverted lines BMP - script function

**Parameters and execution flow:**

- GetStaticArt returns BMP; ArtPixelRGB is a separate example function for this format. x=0,y=0 means the top left pixel of the image, not the world coordinates. The replacement height-1-y is required due to the order of the lines from bottom to top.
- The function returns RGB int 0..16777215, and uses -1 only as its indicator of the absence of a pixel. Black 0 is a valid color, not false and not an error. Therefore, the test for if rgb < 0 is separate from if rgb = 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-3-compare-original-and-colored-versions-of-the-same-art---script-class"></a>
#### 3. Compare original and colored versions of the same art - script class

**Parameters and execution flow:**

- 0x1F03 — Graphic robes; 0 and 0x0044 are the original and selected hue. The same Graphic gives the same dimensions. If the result is empty, the comparison does not begin.
- changed counts different bytes of color channels, not objects or number of pixels. One pixel can change up to three bytes. PartialHue, color table and original colors may leave part or all of the image the same; this is not evidence of a team error.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstaticart-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**Parameters:** `objType` (Any), `hue` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-bcd5ce84ba1f03d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](EN-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictileat"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictileat) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictileat) · [English](EN-UO-Commands-13#entry-api-uo-getstatictileat) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictileat) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictileat) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictileat) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictileat) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictileat) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictileat)

<a name="entry-api-uo-getstatictileat-uogetstatictileat"></a>
## UO.GetStaticTileAt

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatictileat-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

Returns an extended record of one record above the ground of the selected cell.

<a name="entry-api-uo-getstatictileat-parameters"></a>
### Parameters

- `x` — X cell of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cell of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.
- `index` — The sequence number of the record in the results GetStaticTiles, starting with 0. This is not a graphic, not a Z, and not an equipment layer. In the form of 3 arguments, index comes third; in the form of 4 arguments map third, index fourth.

<a name="entry-api-uo-getstatictileat-return-value"></a>
### Return value

Array of 11 fields of one record; indices start with 0:

- `[0] kind` — string: "land", "static", or "object".
- `[1] serial` — int: serial of a dynamic item; for land/static is 0.
- `[2] graphic` — int: graphics type.
- `[3] x`, `[4] y` - int: world coordinates of the cell.
- `[5] z` - int: the height of the base in the world.
- `[6] hue` - int: color, near the ground 0.
- `[7] flags` - int: low 32 bits of tiledata flags.
- `[8] name` — string: name from tiledata.
- `[9] layer` - int: layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - int: graphic height from tiledata, near the ground 0; not the Z coordinate.

An empty array `[]` means no entry or an inaccessible card/cell. For GetStaticTileAt, a negative/too large index also produces `[]`; index overflow does not select someone else's entry.

<a name="entry-api-uo-getstatictileat-behavior"></a>
### Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check ArrayLength before reading the field. Z stands for world altitude; layer is the equipment property from tiledata, and index is the serial number of the cell entry.

<a name="entry-api-uo-getstatictileat-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatictileat-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictileat-1-read-type-z-and-layer-separately---direct-script"></a>
#### 1. Read type, Z and layer separately - direct script

**Parameters and execution flow:**

- x/y — character position; the card is lowered and selected automatically. For GetStaticTileAt index=0 means the first entry.
- The fields [2], [5], [9] have different meanings; all are read only after checking the length of 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-2-get-graphic-name-and-height---script-function"></a>
#### 2. Get graphic name and height - script function

**Parameters and execution flow:**

- The same coordinates are used; GetStaticTileAt reads index=0.
- tile[8] is the title string, tile[10] is the height dimension from tiledata, not the Z base.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-3-prepare-target-by-type-and-coordinates---script-class"></a>
#### 3. Prepare target by type and coordinates - script class

**Parameters and execution flow:**

- WaitTargetTile gets graphic, x, y, z from fields 2…5.
- This is just preparation for the next target. The example does not trigger a tool or spell. serial=0 for statics should not be passed as ID of the item.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictileat-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `index` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](EN-Runtime-Helpers-1#helper-152c28cc9470f65f).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](EN-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](EN-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](EN-Runtime-Helpers-4#helper-46d993294172dfa2).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](EN-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](EN-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiledata"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiledata) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiledata) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiledata) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictiledata) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiledata) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiledata) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiledata) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiledata)

<a name="entry-api-uo-getstatictiledata-uogetstatictiledata"></a>
## UO.GetStaticTileData

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatictiledata-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

Reads the static graphic extended help entry from tiledata.

<a name="entry-api-uo-getstatictiledata-parameters"></a>
### Parameters

- `tile` — Graphic/type of record, not serial and not an index inside the cell. The static table is selected by the command name itself.

<a name="entry-api-uo-getstatictiledata-return-value"></a>
### Return value

Array of 17 fields for a valid graphic. All fields are int except name (string):

- `[0] graphic` — graphic/type of entry.
- `[1] flags` — low-order 32 flag bits.
- `[2] name` — name from tiledata (string).
- `[3] weight` — weight from tiledata.
- `[4] layer` — equipment layer number.
- `[5] count` is the Count field from tiledata, not the number of items in the world.
- `[6] animId` - ID animations.
- `[7] hue` - hue from tiledata.
- `[8] lightIndex` — index of the light source.
- `[9] height` — graphic height, not world Z.
- `[10] wet` — 1 if wet is installed, otherwise 0.
- `[11] impassable` — 1 if impassable, otherwise 0.
- `[12] surface` — 1 if surface, otherwise 0.
- `[13] foliage` — 1 if foliage, otherwise 0.
- `[14] door` — 1 if door, otherwise 0.
- `[15] wall` — 1 if wall, otherwise 0.
- `[16] container` — 1 if container, otherwise 0.

For an invalid graphic, there are no reference properties: the short array `[переданный graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not a Pascal record or a list of objects.

<a name="entry-api-uo-getstatictiledata-behavior"></a>
### Behavior

- The command reads tiledata and does not require an item with this graphic in the world. Flags describe the resource; the result does not replace a full route check.

<a name="entry-api-uo-getstatictiledata-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatictiledata-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiledata-1-read-entry-name---direct-script"></a>
#### 1. Read entry name - direct script

**Parameters and execution flow:**

- Tile — numeric graphic of the selected table.
- data[2] contains the name. Length check separates a full entry from a short entry of invalid graphic.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-2-check-individual-boolean-flag---script-function"></a>
#### 2. Check Individual Boolean Flag - Script Function

**Parameters and execution flow:**

- data[11] is a separate impassable field: 1 (condition met), 0 (condition not met).
- This check does not take into account other objects in the cell or the character's abilities.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-3-output-graphic-and-general-flag-mask---script-class"></a>
#### 3. Output graphic and general flag mask - script class

**Parameters and execution flow:**

- data[0] repeats the transmitted graphic, data[1] is a general flag mask.
- The mask can contain several bits at the same time; its numeric value is not serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiledata-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**Parameters:** `tile` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-ab74fdfd527bab1a).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](EN-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatictiles-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Reads entries above the ground in one cell of the current map.

<a name="entry-api-uo-getstatictiles-parameters"></a>
### Parameters

- `x` — X cell of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cell of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.

<a name="entry-api-uo-getstatictiles-return-value"></a>
### Return value

Array is a flat sequence of int-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The number of entries is equal to the length of the array / 3. For writing, i graphic is in `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an inaccessible card/cell. Serial and layer number are not returned here.

<a name="entry-api-uo-getstatictiles-behavior"></a>
### Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check ArrayLength before reading the field. Z stands for world altitude; layer is the equipment property from tiledata, and index is the serial number of the cell entry.
- The current bridge lists Static, Multi and world Items in the cell chain. The name of the command does not limit the result solely to statics.mul entries. The chain order does not guarantee Z sort.

<a name="entry-api-uo-getstatictiles-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatictiles-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1-count-cell-records---direct-script"></a>
#### 1. Count cell records - direct script

**Parameters and execution flow:**

- x/y/map selects the current cell.
- The length of the array is the number of fields. Dividing by 3 gives the number of entries.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-iterate-through-the-graphic-and-height-of-all-posts---script-function"></a>
#### 2. Iterate through the graphic and height of all posts - script function

**Parameters and execution flow:**

- offset is the index of the first field of the next triple, increased by 3.
- The offset+2 check protects the entire record from being read.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3-read-hue-of-first-entry---script-class"></a>
#### 3. Read hue of first entry - script class

**Parameters and execution flow:**

- x+1 selects an adjacent cell.
- tiles[2] — color of the first entry; This is not the third tile.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `map` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](EN-Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](EN-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](EN-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatictilesarray-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Searches for Static/Multi/Item entries by graphic/type in a rectangle.

<a name="entry-api-uo-getstatictilesarray-parameters"></a>
### Parameters

- `xmin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `ymin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `xmax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `ymax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `worldNum` — Map/facet 0..255; use UO.WorldNum(). Another map gives an empty Array. If the map changes between chunks, the partial result is discarded.
- `tileType` — One graphic/type of tile, usually 0..65535; this is not serial. 0 is the exact graphic 0, -1 does not mean any type. A mismatched type gives an empty result.

<a name="entry-api-uo-getstatictilesarray-return-value"></a>
### Return value

Array of entries [graphic, X, Y, Z, hue]; all fields are int. graphic - type, Z - base, hue - color. Multiple cell entries remain separate. No matches: empty Array. The quantity is ArrayLength(result), not the result itself. The indices start with 0. This is not a bool, serial or Pascal record; there is no seventh output parameter.

<a name="entry-api-uo-getstatictilesarray-behavior"></a>
### Behavior

- Local data is read. Search does not change FindItem/FindCount and does not perform a move, target, or network command.
- Order: X ascending, within X - Y ascending. Records of one cell preserve the order of bridge; it is not sorted by distance or height.
- The search is processed in chunks of up to 32 cells with a soft budget of about 1 ms. Cancellation is checked between servings. A complex cell or cold read may go over budget. It is better to divide a large area; the world can change while reading.
- The current client's Static branch includes Static, Multi and Item from the cell, including loaded items on the ground; Land and Mobile are not included. It is wider than the classic selection of only static files.

<a name="entry-api-uo-getstatictilesarray-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatictilesarray-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-search-near-a-character---direct-script"></a>
#### 1. Search near a character - direct script

**Parameters and execution flow:**

- x/y — position self, map — current map. The region 3×3 includes the boundaries. In Ex two type are transmitted, in normal form one. Change the samples to suit your resources; this is a graphic, not a ID object.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-rearranged-angles-and-output-of-all-fields---script-function"></a>
#### 2. Rearranged angles and output of all fields - script function

**Parameters and execution flow:**

- The region 2×2 is transferred from the larger angle to the smaller one. The algorithm itself normalizes the boundaries. row - one record; PrintTile is declared in its entirety and only formats numbers, without moving anything. graphic - type, x/y - coordinates, z - height, hue - color. For land, a conditional hue=0 is passed: there is no color field in the land record.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-re-poll-with-retry-limit---script-class"></a>
#### 3. Re-Poll with Retry Limit - Script Class

**Parameters and execution flow:**

- No more than three searches for one cell; between attempts WaitAsync(250). Each call creates a new result. Zero length means there are no matches now, rather than the object being permanently missing from the server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Parameters:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](EN-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatictilesarrayex-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Searches for Static/Multi/Item entries by graphic/type in a rectangle.

<a name="entry-api-uo-getstatictilesarrayex-parameters"></a>
### Parameters

- `xmin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `ymin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `xmax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `ymax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `worldNum` — Map/facet 0..255; use UO.WorldNum(). Another map gives an empty Array. If the map changes between chunks, the partial result is discarded.
- `tileTypes` — Array of numeric graphic/type; every matching type is included. Repeating type does not duplicate entries. A scalar is also accepted as one type. An empty Array means all type; an array of one 0 searches only 0.

<a name="entry-api-uo-getstatictilesarrayex-return-value"></a>
### Return value

Array of entries [graphic, X, Y, Z, hue]; all fields are int. graphic - type, Z - base, hue - color. Multiple cell entries remain separate. No matches: empty Array. The quantity is ArrayLength(result), not the result itself. The indices start with 0. This is not a bool, serial or Pascal record; there is no seventh output parameter.

<a name="entry-api-uo-getstatictilesarrayex-behavior"></a>
### Behavior

- Local data is read. Search does not change FindItem/FindCount and does not perform a move, target, or network command.
- Order: X ascending, within X - Y ascending. Records of one cell preserve the order of bridge; it is not sorted by distance or height.
- The search is processed in chunks of up to 32 cells with a soft budget of about 1 ms. Cancellation is checked between servings. A complex cell or cold read may go over budget. It is better to divide a large area; the world can change while reading.
- The current client's Static branch includes Static, Multi and Item from the cell, including loaded items on the ground; Land and Mobile are not included. It is wider than the classic selection of only static files.

<a name="entry-api-uo-getstatictilesarrayex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatictilesarrayex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-search-near-a-character---direct-script"></a>
#### 1. Search near a character - direct script

**Parameters and execution flow:**

- x/y — position self, map — current map. The region 3×3 includes the boundaries. In Ex two type are transmitted, in normal form one. Change the samples to suit your resources; this is a graphic, not a ID object.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-rearranged-angles-and-output-of-all-fields---script-function"></a>
#### 2. Rearranged angles and output of all fields - script function

**Parameters and execution flow:**

- The region 2×2 is transferred from the larger angle to the smaller one. The algorithm itself normalizes the boundaries. row - one record; PrintTile is declared in its entirety and only formats numbers, without moving anything. graphic - type, x/y - coordinates, z - height, hue - color. For land, a conditional hue=0 is passed: there is no color field in the land record.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-re-poll-with-retry-limit---script-class"></a>
#### 3. Re-Poll with Retry Limit - Script Class

**Parameters and execution flow:**

- No more than three searches for one cell; between attempts WaitAsync(250). Each call creates a new result. Zero length means there are no matches now, rather than the object being permanently missing from the server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parameters:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](EN-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstatus-c-signatures"></a>
### C# signatures

```csharp
void UO.GetStatus(object? id);
```

Sends a server request for the status of the specified mobile.

<a name="entry-api-uo-getstatus-parameters"></a>
### Parameters

- `id` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

<a name="entry-api-uo-getstatus-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-getstatus-behavior"></a>
### Behavior

- string-form resolves name via GetObject; The int-form renders serial directly. Bridge calls GameActions.RequestMobileStatus(world,serial,true). The command does not return data and does not wait for a response. Read GetHP/GetMaxHP and other getters separately after the world update.

<a name="entry-api-uo-getstatus-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstatus-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-requesting-self-status---direct-script"></a>
#### 1. Requesting self status - direct script

**Parameters and execution flow:**

- A status request is sent without waiting for a response.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-query-by-serial--script-function"></a>
#### 2. Query by serial — script function

**Parameters and execution flow:**

- The int form sends the same request.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-reading-after-a-pause---script-class"></a>
#### 3. Reading after a pause - script class

**Parameters and execution flow:**

- A pause does not guarantee a new answer; getters return the current local model.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Parameters:** `id` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](EN-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](EN-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Parameters:** `id` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](EN-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](EN-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstr-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

Reads the current power (Strength, Str) of the character.

<a name="entry-api-uo-getstr-parameters"></a>
### Parameters

- `objID` — ObjID only in the form shown with one argument: serial character number, decimal/0x hex string, "self", "lasttarget" or name AddObject. Selects an object, not a graphic/type. Without an argument, the current character is read.

<a name="entry-api-uo-getstr-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="entry-api-uo-getstr-behavior"></a>
### Behavior

- Supported are () for self and (ObjID) for an explicit object. There are no other optional arguments.
- Reads Player.Strength if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg first resolves the object name, then converts the number. An unknown non-numeric string causes a conversion error, not a target. double is converted to int, Array/void is converted to 0. To select a character, use the correct serial, not such transformations.

<a name="entry-api-uo-getstr-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstr-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-select-character-by-serial-and-object-name---direct-script"></a>
#### 4. Select character by serial and object name - direct script

**Parameters and execution flow:**

- id is the result of UO.Self(), not type. AddObject stores ID as statSubject without target cursor because the second argument is specified. Both calls select the same character, but the readings are not atomic.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](EN-Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](EN-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getstrength-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStrength();
```

Reads the current power (Strength, Str) of the character.

<a name="entry-api-uo-getstrength-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getstrength-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="entry-api-uo-getstrength-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Strength if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getstrength-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](EN-Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsurfacez"></a>

[Українська](UO-Commands-17#entry-api-uo-getsurfacez) · [Русский](RU-UO-Commands-17#entry-api-uo-getsurfacez) · [English](EN-UO-Commands-13#entry-api-uo-getsurfacez) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getsurfacez) · [Français](FR-UO-Commands-14#entry-api-uo-getsurfacez) · [Italiano](IT-UO-Commands-14#entry-api-uo-getsurfacez) · [Español](ES-UO-Commands-14#entry-api-uo-getsurfacez) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) · [日本語](JA-UO-Commands-15#entry-api-uo-getsurfacez) · [한국어](KO-UO-Commands-14#entry-api-uo-getsurfacez)

<a name="entry-api-uo-getsurfacez-uogetsurfacez"></a>
## UO.GetSurfaceZ

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getsurfacez-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

Reads the average height of the ground surface in a cell.

<a name="entry-api-uo-getsurfacez-parameters"></a>
### Parameters

- `x` — World coordinate X of the cell of the current map, not the position in the gump.
- `y` — World Y coordinate of the current map cell.
- `worldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.

<a name="entry-api-uo-getsurfacez-return-value"></a>
### Return value

int — Land.AverageZ, including negative height and 0. If there is no map/ground or a map mismatch, 0 is returned, so this value does not distinguish missing data from the true height 0. This is not bool, the floor or the height of the nearest static.

<a name="entry-api-uo-getsurfacez-behavior"></a>
### Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- Z height, graphic/type, hue color, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.

<a name="entry-api-uo-getsurfacez-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getsurfacez-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getsurfacez-1-average-height-under-character---direct-script"></a>
#### 1. Average height under character - direct script

**Parameters and execution flow:**

- All three parameters relate to the current cell of the map. z is a numerical height, not the result of movement.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="entry-api-uo-getsurfacez-2-check-ground-availability-before-reading---script-function"></a>
#### 2. Check ground availability before reading - script function

**Parameters and execution flow:**

- GetMapCell is needed to distinguish missing data from height 0. The map may still change between two calls.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsurfacez-3-show-change-in-average-height-to-east---scenario-class"></a>
#### 3. Show Change in Average Height to East - Scenario Class

**Parameters and execution flow:**

- The difference shows the slope of the earth. This example does not move anything and does not calculate the route.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsurfacez-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `worldNum` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-dd8d0b18b0a64089).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](EN-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileflags"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileflags) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileflags) · [English](EN-UO-Commands-13#entry-api-uo-gettileflags) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileflags) · [Français](FR-UO-Commands-14#entry-api-uo-gettileflags) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileflags) · [Español](ES-UO-Commands-14#entry-api-uo-gettileflags) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileflags) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileflags)

<a name="entry-api-uo-gettileflags-uogettileflags"></a>
## UO.GetTileFlags

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettileflags-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

Reads the bitmask of the graphic properties from the tiledata entry.

<a name="entry-api-uo-gettileflags-parameters"></a>
### Parameters

- `group` - 0 - land table; 1 - table of static graphic. The implementation considers any non-null group to be a second table; use 0 or 1.
- `tileId` — Graphic/type of entry in tiledata, usually an integer 0…65535. This is not a serial of an object and not an index of statics inside a cell.

<a name="entry-api-uo-gettileflags-return-value"></a>
### Return value

int — low 32 bits of tiledata flags. The most significant bit set results in a negative sign number. 0 means the absence of these flags or invalid tileId; This is not an independent sign of an error and is not a bool. Multiple properties can be set at the same time.

<a name="entry-api-uo-gettileflags-behavior"></a>
### Behavior

- This command reads the graphic help entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, not from the current state of a particular item.

<a name="entry-api-uo-gettileflags-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettileflags-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettileflags-1-read-the-property-of-a-known-static-graphic---direct-script"></a>
#### 1. Read the property of a known static graphic - direct script

**Parameters and execution flow:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-2-read-the-graphic-property-of-the-found-item---script-function"></a>
#### 2. Read the graphic property of the found item - script function

**Parameters and execution flow:**

- FindType returns serial. GetType turns it into a numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-3-read-the-property-of-the-ground-under-the-character---scenario-class"></a>
#### 3. Read the property of the ground under the character - scenario class

**Parameters and execution flow:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains a graphic of land. group=0 selects land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileflags-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**Parameters:** `group` (Any), `tileId` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](EN-Runtime-Helpers-5#helper-5d7a996621ce497d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](EN-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileheight"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileheight) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileheight) · [English](EN-UO-Commands-13#entry-api-uo-gettileheight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileheight) · [Français](FR-UO-Commands-14#entry-api-uo-gettileheight) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileheight) · [Español](ES-UO-Commands-14#entry-api-uo-gettileheight) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileheight) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileheight)

<a name="entry-api-uo-gettileheight-uogettileheight"></a>
## UO.GetTileHeight

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettileheight-c-signatures"></a>
### C# signatures

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

Reads the height of graphic from the tiledata entry.

<a name="entry-api-uo-gettileheight-parameters"></a>
### Parameters

- `group` - 0 - land table; 1 - table of static graphic. The implementation considers any non-null group to be a second table; use 0 or 1.
- `tileId` — Graphic/type of entry in tiledata, usually an integer 0…65535. This is not a serial of an object and not an index of statics inside a cell.

<a name="entry-api-uo-gettileheight-return-value"></a>
### Return value

int is the height of the graphic in Z units from tiledata. This is the height size of the graphic, not the world coordinate of its base Z. For ground, missing entry, or zero height, 0 is returned. Height in itself does not prove cross-country ability.

<a name="entry-api-uo-gettileheight-behavior"></a>
### Behavior

- This command reads the graphic help entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, not from the current state of a particular item.

<a name="entry-api-uo-gettileheight-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettileheight-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettileheight-1-read-the-property-of-a-known-static-graphic---direct-script"></a>
#### 1. Read the property of a known static graphic - direct script

**Parameters and execution flow:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="entry-api-uo-gettileheight-2-read-the-graphic-property-of-the-found-item---script-function"></a>
#### 2. Read the graphic property of the found item - script function

**Parameters and execution flow:**

- FindType returns serial. GetType turns it into a numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileheight-3-read-the-property-of-the-ground-under-the-character---scenario-class"></a>
#### 3. Read the property of the ground under the character - scenario class

**Parameters and execution flow:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains a graphic of land. group=0 selects land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileheight-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**Parameters:** `group` (Any), `tileId` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](EN-Runtime-Helpers-9#helper-9984bfa7393e8b91).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](EN-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilelayer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilelayer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilelayer) · [English](EN-UO-Commands-13#entry-api-uo-gettilelayer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilelayer) · [Français](FR-UO-Commands-14#entry-api-uo-gettilelayer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilelayer) · [Español](ES-UO-Commands-14#entry-api-uo-gettilelayer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilelayer) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilelayer)

<a name="entry-api-uo-gettilelayer-uogettilelayer"></a>
## UO.GetTileLayer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettilelayer-c-signatures"></a>
### C# signatures

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

Reads the equipment layer number from the tiledata entry.

<a name="entry-api-uo-gettilelayer-parameters"></a>
### Parameters

- `group` - 0 - land table; 1 - table of static graphic. The implementation considers any non-null group to be a second table; use 0 or 1.
- `tileId` — Graphic/type of entry in tiledata, usually an integer 0…65535. This is not a serial of an object and not an index of statics inside a cell.

<a name="entry-api-uo-gettilelayer-return-value"></a>
### Return value

int — graphic equipment layer number: for example 1=Rhand, 2=Lhand, 21=Backpack. For a ground, missing entry, or null layer, 0 is returned. This is not the order of statics in a cell, not a floor, and not Z.

<a name="entry-api-uo-gettilelayer-behavior"></a>
### Behavior

- This command reads the graphic help entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, not from the current state of a particular item.

<a name="entry-api-uo-gettilelayer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettilelayer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilelayer-1-read-the-property-of-a-known-static-graphic---direct-script"></a>
#### 1. Read the property of a known static graphic - direct script

**Parameters and execution flow:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-2-read-the-graphic-property-of-the-found-item---script-function"></a>
#### 2. Read the graphic property of the found item - script function

**Parameters and execution flow:**

- FindType returns serial. GetType turns it into a numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-3-read-the-property-of-the-ground-under-the-character---scenario-class"></a>
#### 3. Read the property of the ground under the character - scenario class

**Parameters and execution flow:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains a graphic of land. group=0 selects land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilelayer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**Parameters:** `group` (Any), `tileId` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](EN-Runtime-Helpers-E#helper-e8ae529f01cd0d22).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](EN-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilename"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilename) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilename) · [English](EN-UO-Commands-13#entry-api-uo-gettilename) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilename) · [Français](FR-UO-Commands-14#entry-api-uo-gettilename) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilename) · [Español](ES-UO-Commands-14#entry-api-uo-gettilename) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilename) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilename)

<a name="entry-api-uo-gettilename-uogettilename"></a>
## UO.GetTileName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettilename-c-signatures"></a>
### C# signatures

```csharp
string UO.GetTileName(object? group, object? tileId);
```

Reads the title graphic from the tiledata entry.

<a name="entry-api-uo-gettilename-parameters"></a>
### Parameters

- `group` - 0 - land table; 1 - table of static graphic. The implementation considers any non-null group to be a second table; use 0 or 1.
- `tileId` — Graphic/type of entry in tiledata, usually an integer 0…65535. This is not a serial of an object and not an index of statics inside a cell.

<a name="entry-api-uo-gettilename-return-value"></a>
### Return value

string - name from game tiledata files. An empty string means an empty name or an invalid tileId. The name is taken from the game resources and is not automatically translated into the interface language IDE. This is not the name of a specific item from the server.

<a name="entry-api-uo-gettilename-behavior"></a>
### Behavior

- This command reads the graphic help entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, not from the current state of a particular item.

<a name="entry-api-uo-gettilename-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettilename-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilename-1-read-the-property-of-a-known-static-graphic---direct-script"></a>
#### 1. Read the property of a known static graphic - direct script

**Parameters and execution flow:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-2-read-the-graphic-property-of-the-found-item---script-function"></a>
#### 2. Read the graphic property of the found item - script function

**Parameters and execution flow:**

- FindType returns serial. GetType turns it into a numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-3-read-the-property-of-the-ground-under-the-character---scenario-class"></a>
#### 3. Read the property of the ground under the character - scenario class

**Parameters and execution flow:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains a graphic of land. group=0 selects land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilename-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**Parameters:** `group` (Any), `tileId` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](EN-Runtime-Helpers-6#helper-63c78b4a32419299).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](EN-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilexym"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilexym) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilexym) · [English](EN-UO-Commands-13#entry-api-uo-gettilexym) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilexym) · [Français](FR-UO-Commands-14#entry-api-uo-gettilexym) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilexym) · [Español](ES-UO-Commands-14#entry-api-uo-gettilexym) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilexym) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilexym)

<a name="entry-api-uo-gettilexym-uogettilexym"></a>
## UO.GetTileXYM

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettilexym-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

Reads the matching graphic ID from the object chain of the cell of the currently loaded game card.

<a name="entry-api-uo-gettilexym-parameters"></a>
### Parameters

- `x` — X cell coordinate, int.
- `y` — Y cell coordinate, int.
- `map` — Card number; must match World.MapIndex, and World.Map must exist.
- `tileStart` — Lower enabled Graphic border.
- `tileEnd` — The upper included border of the Graphic. The reverse range is not rearranged and does not produce matches.
- `uoPath` - The compatibility parameter is converted to string, but the current bridge does not use it and does not load the other file folder UO.

<a name="entry-api-uo-gettilexym-return-value"></a>
### Return value

Array int with flat quads [graphic,x,y,z,graphic,x,y,z,...]. The map error gives an empty array and a message; no matches also results in an empty array.

<a name="entry-api-uo-gettilexym-behavior"></a>
### Behavior

- Follows World.Map.GetTile(x,y).TNext and checks tileStart<=Graphic<=tileEnd. Object types are not filtered separately: it's a chain of cells, not just statics.
- The command reads the client's loaded geometry. Data from another map/facet is not loaded. The uoPath parameter is not used to download files; the number of entries is equal to the length of the array/4.

<a name="entry-api-uo-gettilexym-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettilexym-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettilexym-1-all-graphs-of-the-current-cell-are-a-direct-script"></a>
#### 1. All graphs of the current cell are a direct script

**Parameters and execution flow:**

- Each entry takes up four int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-2-print-graphic-and-height---script-function"></a>
#### 2. Print graphic and height - script function

**Parameters and execution flow:**

- The indices i and i+3 correspond to graphic and z of the same record.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-3-reverse-range---script-class"></a>
#### 3. Reverse Range - Script Class

**Parameters and execution flow:**

- The range 100..99 does not contain any graphic and gives an empty array.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilexym-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**Parameters:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](EN-Runtime-Helpers-E#helper-e5ba7598b36efea2).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](EN-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](EN-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettitle"></a>

[Українська](UO-Commands-17#entry-api-uo-gettitle) · [Русский](RU-UO-Commands-17#entry-api-uo-gettitle) · [English](EN-UO-Commands-13#entry-api-uo-gettitle) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettitle) · [Français](FR-UO-Commands-14#entry-api-uo-gettitle) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettitle) · [Español](ES-UO-Commands-14#entry-api-uo-gettitle) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) · [日本語](JA-UO-Commands-15#entry-api-uo-gettitle) · [한국어](KO-UO-Commands-14#entry-api-uo-gettitle)

<a name="entry-api-uo-gettitle-uogettitle"></a>
## UO.GetTitle

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettitle-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTitle(object? objID);
```

Reads the character's title known to the client: for example, profession or signature after the name.

<a name="entry-api-uo-gettitle-parameters"></a>
### Parameters

- `objID` — Required serial/ID object, not type and not cliloc. Allows int, decimal/hex string, self, backpack, lasttarget, finditem or name AddObject. 0 means no object.

<a name="entry-api-uo-gettitle-return-value"></a>
### Return value

string — text of the Title field for Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, a full name, or an array of properties. GetAltName uses the same field as GetTitle.

<a name="entry-api-uo-gettitle-behavior"></a>
### Behavior

- The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject alone; the response comes asynchronously.
- An empty string is also acceptable for an existing character. The Exists check answers another question: whether the object is loaded.
- In this implementation, the alternate name is mapped to the character's Title field.

<a name="entry-api-uo-gettitle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettitle-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTitle("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettitle-1-title-of-your-character---direct-script"></a>
#### 1. Title of your character - direct script

**Parameters and execution flow:**

- ObjID=self — character of the current client.
- title contains only the title; an empty field does not mean a script error.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="entry-api-uo-gettitle-2-check-selected-character---script-function"></a>
#### 2. Check selected character - script function

**Parameters and execution flow:**

- ObjID=id — serial of the last target. GetName and title are read separately.
- The item target does not have a Title field and will give an empty string.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettitle-3-prompt-for-name-before-reading---script-class"></a>
#### 3. Prompt for name before reading - script class

**Parameters and execution flow:**

- 350 — example of a pause in milliseconds after a single click; this is not a getter parameter.
- The server may respond later or may not transfer the title. Preserve handling of empty string.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettitle-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettitle-uogettitleobjid--uogettitleany"></a>
#### `UO.GetTitle(objID)` — `UO.GetTitle(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-360b98374ee0570c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](EN-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltip"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltip) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltip) · [English](EN-UO-Commands-13#entry-api-uo-gettooltip) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltip) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltip) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltip) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltip) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltip) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltip)

<a name="entry-api-uo-gettooltip-uogettooltip"></a>
## UO.GetTooltip

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettooltip-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTooltip(object? objID);
```

Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.

<a name="entry-api-uo-gettooltip-parameters"></a>
### Parameters

- `objID` — Required serial/ID object, not type and not cliloc. Allows int, decimal/hex string, self, backpack, lasttarget, finditem or name AddObject. 0 means no object.

<a name="entry-api-uo-gettooltip-return-value"></a>
### Return value

string — name and text of properties, separated by line feed, or only the non-empty part. Empty string if ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and parameters are returned by GetTooltipRec.

<a name="entry-api-uo-gettooltip-behavior"></a>
### Behavior

- If the entry already exists in OPL, its text is returned immediately. If there is no entry, a property request is sent and a response is expected up to 200 ms with a check every 10 ms. A pause does not guarantee a response.
- We need an accessible object and support for properties by the server. An empty result is not proof that the object does not exist: use Exists separately.
- The text may contain server markup. Don't parse numeric properties by line position; use GetTooltipRec for this.

<a name="entry-api-uo-gettooltip-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettooltip-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltip-1-properties-of-an-item-in-a-backpack---direct-script"></a>
#### 1. Properties of an item in a backpack - direct script

**Parameters and execution flow:**

- FindType: gold 0x0EED, any hue=-1, direct contents of the backpack. ObjID=item — found serial.
- The getter result is text, not the amount of gold. For quantity use FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-2-handle-no-response---script-function"></a>
#### 2. Handle No Response - Script Function

**Parameters and execution flow:**

- ObjID=lasttarget must point to the desired object.
- An empty string is processed separately; There is no need to automatically repeat the request in an endless loop.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-3-save-text-until-next-action---script-class"></a>
#### 3. Save text until next action - script class

**Parameters and execution flow:**

- id and saved are separate variables: the unique ID of the object and a snapshot of its text.
- saved will not change automatically if the properties on the server later change.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltip-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](EN-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltiprec"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltiprec) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltiprec) · [English](EN-UO-Commands-13#entry-api-uo-gettooltiprec) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltiprec) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltiprec) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltiprec) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltiprec) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltiprec)

<a name="entry-api-uo-gettooltiprec-uogettooltiprec"></a>
## UO.GetTooltipRec

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettooltiprec-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Reads structured properties: cliloc ID and parameters of each entry OPL.

<a name="entry-api-uo-gettooltiprec-parameters"></a>
### Parameters

- `objID` — Required serial/ID object, not type and not cliloc. Allows int, decimal/hex string, self, backpack, lasttarget, finditem or name AddObject. 0 means no object.

<a name="entry-api-uo-gettooltiprec-return-value"></a>
### Return value

Array<Array> is a single snapshot of property rows. Each line is equal to [clilocID:int, parameters:Array<string>]. rows[i][0] is the number of the localized message, rows[i][1] is an array of parameters. ArrayLength(rows) — number of properties; ArrayLength(parameters) — the number of parameters for one property. An empty array if ObjID=0 or no records received. This is not a list of ID items or a finished text.

<a name="entry-api-uo-gettooltiprec-behavior"></a>
### Behavior

- The cache entry is returned immediately. If OPL is missing, properties are queried with a wait of up to 120 ms; canceling the procedure interrupts the wait. The known empty OPL does not cause anticipation.
- Initial service tabs are skipped as in ClilocLoader. Empty internal parameters save positions; #The number is saved as a string for subsequent localization. Unknown parameters produce an empty array.
- Changing the returned array does not change the client's cache. For text use GetTooltip/GetCliloc; to translate one line - GetClilocByID(clilocID, parameters).

<a name="entry-api-uo-gettooltiprec-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettooltiprec-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltiprec-1-view-all-property-numbers---direct-script"></a>
#### 1. View all property numbers - direct script

**Parameters and execution flow:**

- ObjID=lasttarget - object. rows contains properties, i is the index from 0. row[0] is cliloc, not serial.
- The loop does not run for an empty array. Each entry is processed once.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-2-translate-each-record-with-its-parameters---script-function"></a>
#### 2. Translate each record with its parameters - script function

**Parameters and execution flow:**

- GetClilocByID receives clilocID=row[0] and substitution array=row[1].
- The parameters are kept in order. Don't pass the entire row instead of an array of parameters.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-3-get-the-numeric-parameter-of-a-known-property---script-class"></a>
#### 3. Get the numeric parameter of a known property - script class

**Parameters and execution flow:**

- wanted - example of ID properties; replace with the desired cliloc. args[0] is the first parameter, initially a string.
- The number of parameters and the number format are checked before Val. The parameter can be text or a #cliloc link.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltiprec-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Array`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](EN-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradecontainer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradecontainer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradecontainer) · [English](EN-UO-Commands-13#entry-api-uo-gettradecontainer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradecontainer) · [Français](FR-UO-Commands-15#entry-api-uo-gettradecontainer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradecontainer) · [Español](ES-UO-Commands-14#entry-api-uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradecontainer) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradecontainer)

<a name="entry-api-uo-gettradecontainer-uogettradecontainer"></a>
## UO.GetTradeContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettradecontainer-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

Returns the numeric serial of one of the two exchange containers.

<a name="entry-api-uo-gettradecontainer-parameters"></a>
### Parameters

- `tradeNum` — Integer: current window number from 1 to TradeCount(). 0 and negative values ​​are not allowed. This is not serial.
- `num` - 1 - own container, 2 - partner’s container. The remaining values ​​return 0.

<a name="entry-api-uo-gettradecontainer-return-value"></a>
### Return value

int: 32 bit serial container; 0 if there is no window or incorrect Num. This is not type. The most significant bit is preserved: check != 0, not > 0 or == true.

<a name="entry-api-uo-gettradecontainer-behavior"></a>
### Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

<a name="entry-api-uo-gettradecontainer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettradecontainer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradecontainer-1-direct-reading-or-action---direct-script"></a>
#### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-2-other-script-and-options---script-function"></a>
#### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- total — snapshot of the number of windows; index - current index/number. The enumeration example does not confirm anything. In GetTradeContainer two calls read their container (1) and someone else's (2) of the first window (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-3-complete-helper-with-all-features---script-class"></a>
#### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradecontainer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**Parameters:** `tradeNum` (Any), `num` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](EN-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponent"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponent) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponent) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponent) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponent) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponent) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponent) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponent) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponent)

<a name="entry-api-uo-gettradeopponent-uogettradeopponent"></a>
## UO.GetTradeOpponent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettradeopponent-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

Returns the numeric serial of the partner character.

<a name="entry-api-uo-gettradeopponent-parameters"></a>
### Parameters

- `tradeNum` — Integer: current window number from 1 to TradeCount(). 0 and negative values ​​are not allowed. This is not serial.

<a name="entry-api-uo-gettradeopponent-return-value"></a>
### Return value

int: serial character from LocalSerial window; 0 if there is no window. Not a container and not a bool; check != 0.

<a name="entry-api-uo-gettradeopponent-behavior"></a>
### Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

<a name="entry-api-uo-gettradeopponent-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettradeopponent-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponent-1-direct-reading-or-action---direct-script"></a>
#### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-2-other-script-and-options---script-function"></a>
#### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- total — snapshot of the number of windows; index - current index/number. The enumeration example does not confirm anything. In GetTradeContainer two calls read their container (1) and someone else's (2) of the first window (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-3-complete-helper-with-all-features---script-class"></a>
#### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponent-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**Parameters:** `tradeNum` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](EN-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponentname"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponentname) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponentname)

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentname"></a>
## UO.GetTradeOpponentName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettradeopponentname-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

Returns the partner name received along with the exchange window.

<a name="entry-api-uo-gettradeopponentname-parameters"></a>
### Parameters

- `tradeNum` — Integer: current window number from 1 to TradeCount(). 0 and negative values ​​are not allowed. This is not serial.

<a name="entry-api-uo-gettradeopponentname-return-value"></a>
### Return value

string: name from the exchange opening package; empty string if there is no window or name. Doesn't ask for the name again.

<a name="entry-api-uo-gettradeopponentname-behavior"></a>
### Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

<a name="entry-api-uo-gettradeopponentname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettradeopponentname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponentname-1-direct-reading-or-action---direct-script"></a>
#### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-gettradeopponentname-2-other-script-and-options---script-function"></a>
#### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- total — snapshot of the number of windows; index - current index/number. The enumeration example does not confirm anything. In GetTradeContainer two calls read their container (1) and someone else's (2) of the first window (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-gettradeopponentname-3-complete-helper-with-all-features---script-class"></a>
#### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponentname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**Parameters:** `tradeNum` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](EN-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettype"></a>

[Українська](UO-Commands-17#entry-api-uo-gettype) · [Русский](RU-UO-Commands-17#entry-api-uo-gettype) · [English](EN-UO-Commands-13#entry-api-uo-gettype) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettype) · [Français](FR-UO-Commands-15#entry-api-uo-gettype) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettype) · [Español](ES-UO-Commands-14#entry-api-uo-gettype) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettype) · [日本語](JA-UO-Commands-15#entry-api-uo-gettype) · [한국어](KO-UO-Commands-15#entry-api-uo-gettype)

<a name="entry-api-uo-gettype-uogettype"></a>
## UO.GetType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-gettype-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetType(object? objID);
```

Reads the numeric graphic of an item or character's body.

<a name="entry-api-uo-gettype-parameters"></a>
### Parameters

<a name="entry-api-uo-gettype-return-value"></a>
### Return value

int — graphic/type of an item or character's body, for example 0x0EED (3821) for gold. The value 0 is returned if the object is not found. GetType does not return serial or the text "0x..."; the string form is given by GetGraphic.

<a name="entry-api-uo-gettype-behavior"></a>
### Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

<a name="entry-api-uo-gettype-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-gettype-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettype-1-compare-numeric-type-with-constant---direct-script"></a>
#### 1. Compare numeric type with constant - direct script

**Parameters and execution flow:**

- ObjID="lastobject" - alias of a specific object.
- 0x0EED is the number graphic; The comparison does not look for an object with this serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettype-2-get-the-type-of-your-own-backpack---script-function"></a>
#### 2. Get the type of your own backpack - script function

**Parameters and execution flow:**

- ObjID="backpack" - current backpack.
- Convert.ToString formats the returned number for output.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="entry-api-uo-gettype-3-check-the-existence-of-an-object-before-reading-type---script-class"></a>
#### 3. Check the existence of an object before reading type - script class

**Parameters and execution flow:**

- The empty string FindType is checked before Exists.
- Exists returns the boolean 1/0; GetType returns the number of the graphic.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettype-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](EN-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getusercodepage"></a>

[Українська](UO-Commands-17#entry-api-uo-getusercodepage) · [Русский](RU-UO-Commands-17#entry-api-uo-getusercodepage) · [English](EN-UO-Commands-13#entry-api-uo-getusercodepage) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getusercodepage) · [Français](FR-UO-Commands-15#entry-api-uo-getusercodepage) · [Italiano](IT-UO-Commands-14#entry-api-uo-getusercodepage) · [Español](ES-UO-Commands-14#entry-api-uo-getusercodepage) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) · [日本語](JA-UO-Commands-15#entry-api-uo-getusercodepage) · [한국어](KO-UO-Commands-15#entry-api-uo-getusercodepage)

<a name="entry-api-uo-getusercodepage-uogetusercodepage"></a>
## UO.GetUserCodepage

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getusercodepage-c-signatures"></a>
### C# signatures

```csharp
int UO.GetUserCodepage();
```

Returns Encoding.Default.CodePage without reading profile settings.

<a name="entry-api-uo-getusercodepage-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getusercodepage-return-value"></a>
### Return value

int — Encoding.Default.CodePage of the current process. This is the .NET encoding, not the selected speech encoding UO.

<a name="entry-api-uo-getusercodepage-behavior"></a>
### Behavior

- Returns Encoding.Default.CodePage without reading profile settings. Value depends on environment .NET; it cannot be considered guaranteed Windows ANSI.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="entry-api-uo-getusercodepage-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getusercodepage-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="entry-api-uo-getusercodepage-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Returns Encoding.Default.CodePage without reading profile settings.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="entry-api-uo-getusercodepage-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Returns Encoding.Default.CodePage without reading profile settings. Value depends on environment .NET; it cannot be considered guaranteed Windows ANSI.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getusercodepage-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getusercodepage-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](EN-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatic"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatic) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatic) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatic) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatic) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatic) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatic) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatic) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) · [日本語](JA-UO-Commands-15#entry-api-uo-getuserstatic) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatic)

<a name="entry-api-uo-getuserstatic-uogetuserstatic"></a>
## UO.GetUserStatic

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getuserstatic-c-signatures"></a>
### C# signatures

```csharp
string UO.GetUserStatic(object? id);
```

Reads a saved user static record.

<a name="entry-api-uo-getuserstatic-parameters"></a>
### Parameters

- `id` - int ID received by AddUserStatic; not graphic/type and not serial of the world.

<a name="entry-api-uo-getuserstatic-return-value"></a>
### Return value

string — saved serialized record; unknown ID gives an empty string.

<a name="entry-api-uo-getuserstatic-behavior"></a>
### Behavior

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-getuserstatic-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getuserstatic-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatic-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads a saved user static record.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="entry-api-uo-getuserstatic-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatic-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatic-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**Parameters:** `id` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](EN-Runtime-Helpers-6#helper-6ca2648abc52b697).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatics"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatics) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatics) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatics) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatics) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatics) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatics) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatics) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) · [日本語](JA-UO-Commands-16#entry-api-uo-getuserstatics) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatics)

<a name="entry-api-uo-getuserstatics-uogetuserstatics"></a>
## UO.GetUserStatics

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getuserstatics-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetUserStatics();
```

Reads state.UserStatics.

<a name="entry-api-uo-getuserstatics-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getuserstatics-return-value"></a>
### Return value

Array of strings [id, serializedText], sorted by id. Each id is int, serializedText is string; an empty dictionary gives an empty array.

<a name="entry-api-uo-getuserstatics-behavior"></a>
### Behavior

- Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; older text entries AddUserStatic may have a different format. These are local user entries, not all static maps.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-getuserstatics-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getuserstatics-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatics-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads state.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="entry-api-uo-getuserstatics-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; older text entries AddUserStatic may have a different format. These are local user entries, not all static maps.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatics-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatics-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](EN-Runtime-Helpers-A#helper-a0bf85e9c2a4a7d5).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwalkmounttimer"></a>

<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-c-signatures"></a>
<a name="entry-api-uo-getwalkmounttimer-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWalkMountTimer();
```

Shows the configured interval of one step of horseback walking in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-parameters"></a>
<a name="entry-api-uo-getwalkmounttimer-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-return-value"></a>
<a name="entry-api-uo-getwalkmounttimer-return-value"></a>
### Return value

int from 200 to 2000 inclusive - configured interval in milliseconds. Default is 200. This is the number of times, not true/false, not ID, and not the number of cells passed.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-behavior"></a>
<a name="entry-api-uo-getwalkmounttimer-behavior"></a>
### Behavior

- The setting applies to the riding mode. The standard and minimum allowed value is 200 ms; the upper limit is 2000 ms. The other three modes have separate settings.
- This is the character's local movement interval, not ping, FPS, pathfinding timeout, or measured server step duration. Increasing the number slows down the movement; decreasing below the standard interval does not speed up the sending of packets.
- The team itself does not start moving, does not mount the mount and does not change the walking/running mode. The mode is selected while driving; the speed mode and flight specified by the server are also taken into account by the client.
- The setting is general for the movement of this client: it can be used by manual control, map route and other scripts. Temporarily changing it, keep the previous value and restore it after the operation; do not change one mode at the same time from several procedures.
- Turning and deviating steps are different from normal moves. Server confirmation, communication delays and obstacles may increase the actual time. The client does not send a series of accelerated steps to catch up on missing frames.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-standalone-c-scripts"></a>
<a name="entry-api-uo-getwalkmounttimer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-simple-example"></a>
<a name="entry-api-uo-getwalkmounttimer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-1-check-current-interval---direct-script"></a>
<a name="entry-api-uo-getwalkmounttimer-1-check-current-interval---direct-script"></a>
#### 1. Check current interval - direct script

**Parameters and execution flow:**

- UO.GetWalkMountTimer() is called without arguments. delayMs — interval of walking on horseback; other modes are not measured here.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-2-estimate-the-contribution-of-delays-to-a-short-route---scenario-function"></a>
<a name="entry-api-uo-getwalkmounttimer-2-estimate-the-contribution-of-delays-to-a-short-route---scenario-function"></a>
#### 2. Estimate the contribution of delays to a short route - scenario function

**Parameters and execution flow:**

- steps=5 is the number of steps to evaluate, not a command parameter. Multiplication gives only the contribution of the configured delays; it is not a promise of arrival time or a route timeout.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-3-remove-previously-added-slowdown---script-class"></a>
<a name="entry-api-uo-getwalkmounttimer-3-remove-previously-added-slowdown---script-class"></a>
#### 3. Remove previously added slowdown - script class

**Parameters and execution flow:**

- previous is compared to 200 ms. The standard interval is set, the other three modes are saved. The character doesn't move anywhere from the challenge itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-command-implementation"></a>
<a name="entry-api-uo-getwalkmounttimer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-94b3a30973f11448).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkunmounttimer"></a>


<a name="entry-api-uo-getwalkunmounttimer"></a>

<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-c-signatures"></a>
<a name="entry-api-uo-getwalkunmounttimer-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-parameters"></a>
<a name="entry-api-uo-getwalkunmounttimer-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-return-value"></a>
<a name="entry-api-uo-getwalkunmounttimer-return-value"></a>
### Return value

int from 400 to 2000 inclusive - configured interval in milliseconds. Default is 400. This is the number of times, not true/false, not ID, and not the number of cells passed.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-behavior"></a>
<a name="entry-api-uo-getwalkunmounttimer-behavior"></a>
### Behavior

- The setting applies to walking mode. The standard and minimum allowed value is 400 ms; the upper limit is 2000 ms. The other three modes have separate settings.
- This is the character's local movement interval, not ping, FPS, pathfinding timeout, or measured server step duration. Increasing the number slows down the movement; decreasing below the standard interval does not speed up the sending of packets.
- The team itself does not start moving, does not mount the mount and does not change the walking/running mode. The mode is selected while driving; the speed mode and flight specified by the server are also taken into account by the client.
- The setting is general for the movement of this client: it can be used by manual control, map route and other scripts. Temporarily changing it, keep the previous value and restore it after the operation; do not change one mode at the same time from several procedures.
- Turning and deviating steps are different from normal moves. Server confirmation, communication delays and obstacles may increase the actual time. The client does not send a series of accelerated steps to catch up on missing frames.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-standalone-c-scripts"></a>
<a name="entry-api-uo-getwalkunmounttimer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-simple-example"></a>
<a name="entry-api-uo-getwalkunmounttimer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-1-check-current-interval---direct-script"></a>
<a name="entry-api-uo-getwalkunmounttimer-1-check-current-interval---direct-script"></a>
#### 1. Check current interval - direct script

**Parameters and execution flow:**

- UO.GetWalkUnmountTimer() is called without arguments. delayMs — walking interval; other modes are not measured here.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-2-estimate-the-contribution-of-delays-to-a-short-route---scenario-function"></a>
<a name="entry-api-uo-getwalkunmounttimer-2-estimate-the-contribution-of-delays-to-a-short-route---scenario-function"></a>
#### 2. Estimate the contribution of delays to a short route - scenario function

**Parameters and execution flow:**

- steps=5 is the number of steps to evaluate, not a command parameter. Multiplication gives only the contribution of the configured delays; it is not a promise of arrival time or a route timeout.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-3-remove-previously-added-slowdown---script-class"></a>
<a name="entry-api-uo-getwalkunmounttimer-3-remove-previously-added-slowdown---script-class"></a>
#### 3. Remove previously added slowdown - script class

**Parameters and execution flow:**

- previous is compared to 400 ms. The standard interval is set, the other three modes are saved. The character doesn't move anywhere from the challenge itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-command-implementation"></a>
<a name="entry-api-uo-getwalkunmounttimer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkunmounttimer-uo-ismoving"></a>


<a name="entry-api-uo-getweaponabilities"></a>

[Українська](UO-Commands-17#entry-api-uo-getweaponabilities) · [Русский](RU-UO-Commands-17#entry-api-uo-getweaponabilities) · [English](EN-UO-Commands-13#entry-api-uo-getweaponabilities) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweaponabilities) · [Français](FR-UO-Commands-15#entry-api-uo-getweaponabilities) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweaponabilities) · [Español](ES-UO-Commands-14#entry-api-uo-getweaponabilities) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) · [日本語](JA-UO-Commands-16#entry-api-uo-getweaponabilities) · [한국어](KO-UO-Commands-15#entry-api-uo-getweaponabilities)

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities"></a>
## UO.GetWeaponAbilities

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getweaponabilities-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

<a name="entry-api-uo-getweaponabilities-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getweaponabilities-return-value"></a>
### Return value

Array of positive int ID abilities of the current weapon. The high flag 0x80 is removed; zero values ​​are excluded. Without Player - an empty array.

<a name="entry-api-uo-getweaponabilities-behavior"></a>
### Behavior

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="entry-api-uo-getweaponabilities-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getweaponabilities-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getweaponabilities-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="entry-api-uo-getweaponabilities-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getweaponabilities-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweaponabilities-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](EN-Runtime-Helpers-A#helper-a8c34f17abe1edec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](EN-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getweight"></a>

[Українська](UO-Commands-17#entry-api-uo-getweight) · [Русский](RU-UO-Commands-17#entry-api-uo-getweight) · [English](EN-UO-Commands-13#entry-api-uo-getweight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweight) · [Français](FR-UO-Commands-15#entry-api-uo-getweight) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweight) · [Español](ES-UO-Commands-14#entry-api-uo-getweight) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweight) · [日本語](JA-UO-Commands-16#entry-api-uo-getweight) · [한국어](KO-UO-Commands-15#entry-api-uo-getweight)

<a name="entry-api-uo-getweight-uogetweight"></a>
## UO.GetWeight

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-getweight-c-signatures"></a>
### C# signatures

```csharp
int UO.GetWeight();
```

Reads your character's status counter: current weight in stones.

<a name="entry-api-uo-getweight-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-getweight-return-value"></a>
### Return value

int — current weight in stones, 0..65535 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

<a name="entry-api-uo-getweight-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.Weight if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Weight reads the total weight reported by the server, in stones. What weights of the body, equipment and enclosed bags are included in the amount are determined by the rules of the shard. The team does not walk through containers, add up item weights, or update closed bags. This is not the Weight property of an individual item, nor is it the number of items.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="entry-api-uo-getweight-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-getweight-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetWeight();
UO.Print("GetWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getweight-1-display-saved-counter---direct-script"></a>
#### 1. Display saved counter - direct script

**Parameters and execution flow:**

- value stores one no-argument call to its own character; Convert.ToString formats the number for the log without changing its meaning.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-getweight-2-observe-change---script-function"></a>
#### 2. Observe Change - Script Function

**Parameters and execution flow:**

- UO.Wait(500) separates before and after by 500 milliseconds. difference can be positive, zero or negative; Interim updates and character changes may be skipped. Pause is an example.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getweight-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- CanCarry(extra) gets extra weight in stones; 10 is an example, not the number of stacks. Rejects negative extra, no Player, or maximum <= 0, reads the current weight and limit, then returns bool: true or false by extra <= maximum - current. Subtraction avoids current + extra overflow. When overloaded, the result is false even for extra=0. This is a local assessment, not a server resolution; reads are not atomic, and the zero weight may be unknown.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweight-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-getweight-uogetweight--uogetweight"></a>
#### `UO.GetWeight()` — `UO.GetWeight()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Weight`](EN-Runtime-Helpers-C#helper-c7580d9a1421cf06).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](EN-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


