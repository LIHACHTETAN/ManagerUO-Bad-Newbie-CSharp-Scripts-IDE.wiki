# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Gets an image of one Graphic from the installed graphics files Ultima Online and returns it in memory in BMP format. Useful for checking your game resources, icon sizes, reading pixel color and comparing colored versions of an item. The command itself does not open a window, save a file, or search for items in the world.

## Exact syntax

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Parameters

- `ObjType` — Mandatory Graphic/type from section static art: integer 0..65535, string with the same number or stored name AddType. For example, 0x0EED is an art of a stack of gold. This is not the serial of the item, not the map/tile coordinate, and not the animation number of the body. To get the art of a loaded item, pass UO.GetType(item), where item is its serial. When numeric type is out of range, an empty array is obtained; an unknown string name causes a conversion error.
- `Hue` — Mandatory integer color value: 0 — original colors of the art; a positive value is hue from the client files. Numeric strings are acceptable, including the result UO.GetColor(item). The value is limited to the range 0..65535: negative turns into 0, too large - into 65535. Here -1 does NOT mean any color. The PartialHue flag art uses partial coloring; for others - complete. The result of a particular hue depends on the loaded color table.

## Returns

Array is a one-dimensional array Integer, each element 0..255 represents one byte of the complete BMP file, starting with the header. Indexing with 0. It is not Boolean, not ID, not a path, not a Bitmap object, and not a RGB color array. An empty array means the numeric type is not valid, the art is missing, or the required game files are not loaded. Check GetArrayLength before reading the title; an empty array is not equal to the number 0.

## Behavior

- Exactly two arguments are required. Reading is performed from the client's local resources, without a request to the server. The existence of an object in the world is not required. For mobile, a number from GetType means body; here the same number addresses a different resource section and does not provide an image of the character animation.
- Result format: uncompressed 24-bit BMP. Bytes [0]=66 and [1]=77 - BM; [2..5] - size of the entire file; [10..13] - the beginning of the pixels, now 54; [14..17] - size of DIB header, now 40; [18..21] - width; [22..25] - positive height; [26..27] - 1 plane; [28..29] - 24 bit. Multibyte numbers are written little-endian.
- Each pixel occupies three bytes in the order B, G, R. The lines go from bottom to top and are padded with zero bytes up to a multiple of 4. String length = Int((width * 3 + 3) / 4) * 4. For coordinates x,y from the upper left corner, offset = 54 + (height - 1 - y) * stride + x * 3. Check the bounds and size of the array before accessing.
- The transparency of the original art is not preserved: BMP does not contain alpha here. The transparent background becomes black, and it is impossible to distinguish it from the original black pixel by the result. Screenshot, game window scaling, light, visibility range and object coordinates are not involved.
- For each call, an image array is generated. If you need art many times, save the result to a variable and process it again. Don't call loading/coloring for every pixel inside the loop. The same parameters and unchanged files give the same result; different hue are not required to change every pixel, especially with PartialHue.
- A real .bmp requires binary output of exact bytes without text encoding. A regular File.WriteLine or JsonSave does not create a BMP. The examples below process the array in memory and do not promise the presence of the non-existent File.WriteBytes.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Converts ObjType through ResolveType, Hue by numeric conversion. Calls bridge.GetStaticArt.

Each byte result turns into a Integer inside a BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

On the game stream it checks type and resource loading. Adds partition offset static art, then reads ArtInfo.

If there are no pixels, returns an empty int[]. Positive width/height are used for the BMP header.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Forms headers for 54 bytes; limits hue, takes into account PartialHue. It goes through the lines in reverse order and writes BGR with alignment.

Returns the full 24-bit BMP as int[]; pixel transparency is not transferred to the output format.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

This is a local conversion of a resource to a byte array. Neither displaying the window nor saving to disk is part of the command.


## Examples

### Check icon size before processing it yourself

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; call only for the checked header.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic gold; 0 - original color.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # For example, your grid is designed to accommodate images up to 64x64.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Parameter and execution notes:**

- ObjType=0x0EED selects the resource, Hue=0 leaves the original colors. The array is checked before reading offsets 18 and 22. 64 is the example's own limit, not a command limit.
- ArtSizeField is a user function BASIC, not a command UO. Adds four bytes with weights 1, 256, 65536, 16777216. The script helps you choose the size of your cell; Doesn't create a gump automatically.

### Calculate RGB pixel taking into account the inverted rows BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int rounds down; the line is padded to a multiple of 4 bytes.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # In BMP the order is BGR, and the result of the function is the number 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Parameter and execution notes:**

- GetStaticArt returns BMP; ArtPixelRGB is a separate example function for this format. x=0,y=0 means the top left pixel of the image, not the world coordinates. The replacement height-1-y is required due to the order of the lines from bottom to top.
- The function returns RGB Integer 0..16777215, and uses -1 only as its indicator of the absence of a pixel. Black 0 is a valid color, not False and not an error. Therefore, the check IF rgb < 0 is separated from IF rgb = 0.

### Compare the original and painted version of the same art

```vb
SUB Main()
    # We load two arrays once, and not inside a loop.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # We skip the title; compare image data.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x1F03 - Graphic robes; 0 and 0x0044 - original and selected hue. The same Graphic gives the same dimensions. If the result is empty, the comparison does not begin.
- changed counts different bytes of color channels, not objects or the number of pixels. One pixel can change up to three bytes. PartialHue, color table and original colors may leave part or all of the image the same; this is not evidence of a team error.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
