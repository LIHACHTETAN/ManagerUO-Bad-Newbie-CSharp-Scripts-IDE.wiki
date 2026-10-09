# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves a snapshot of the client's graphics window.

## Exact syntax

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Parameters

- `name` — Optional file name. .jpg/.jpeg selects JPEG, other/none – PNG. Directories from the name are removed; Only the base name is used.
- `file` — Optional file name. .jpg/.jpeg selects JPEG, other/none – PNG. Directories from the name are removed; Only the base name is used.
- `quality` — Optional Integer, default 100, limited to 1..100. Affects JPEG; PNG does not use lossy quality.
- `includeUI` — Optional Boolean, default TRUE. FALSE draws world/lighting without UI.

## Returns

Integer Boolean: 1 - image file saved, 0 - capture/write error. Without a graphics window, RequireGameView throws an error before TakeScreenshot.

## Behavior

- TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.
- From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Snap

Saves a snapshot of the client's graphics window.

TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Snap`.

#### 2. Snap

TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.

From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Snap`.

#### 3. TakeScreenshot

From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

Integer Boolean: 1 - image file saved, 0 - capture/write error. Without a graphics window, RequireGameView throws an error before TakeScreenshot.

Project source: `src/ClassicUO.Client/GameController.cs`; function `TakeScreenshot`.

From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.


## Examples

### Direct call

```vb
# Direct call
#
# Saves a snapshot of the client's graphics window.
#
# Integer Boolean: 1 - image file saved, 0 - capture/write error. Without graphics window
# RequireGameView throws an error before TakeScreenshot.

Sub Main()
    # Saves a snapshot of the client's graphics window.

    # Saves a snapshot of the client's graphics window.
    UO.Print(UO.Snap())
End Sub
```

**Parameter and execution notes:**

- Saves a snapshot of the client's graphics window.

### Explicit option

```vb
# Explicit option
#
# Saves a snapshot of the client's graphics window.
#
# Integer Boolean: 1 - image file saved, 0 - capture/write error. Without graphics window
# RequireGameView throws an error before TakeScreenshot.

Sub Main()
    # TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid characters
    # name, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file.
    # An arbitrary absolute path is not used.

    # TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Parameter and execution notes:**

- TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects a name by date if it is empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.

### Complete helper function

```vb
# Complete helper function
#
# Saves a snapshot of the client's graphics window.
#
# Integer Boolean: 1 - image file saved, 0 - capture/write error. Without graphics window
# RequireGameView throws an error before TakeScreenshot.

Sub Main()
    # From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY with restoration; PNG SaveAsPng. Errors inside TakeScreenshot
    # log and give 0.

    # From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Parameter and execution notes:**

- From UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with recovery; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
