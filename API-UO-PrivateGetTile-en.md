# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for the first graphic in the given range in the local cell.

## Exact syntax

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Parameters

- `x` — Integer world coordinates of the current map.
- `y` — Integer world coordinates of the current map.
- `unknown` — The Legacy parameter of Integer is retained in the syntax, but bridge does not use it.
- `minTile` — Integer inclusive boundaries of graphic. The order does not change automatically; minTile>maxTile does not give a match.
- `maxTile` — Integer inclusive boundaries of graphic. The order does not change automatically; minTile>maxTile does not give a match.

## Returns

String "0xXXXX" of the first suitable graphic; "0x0000" - no match or map not loaded. The real graphic=0 also has this idea.

## Behavior

- PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.
- No Pathfinder/server request. For precise structured geometry use GetWorldCell/ReadStaticsXY. Guard of the missing card returns the former no-match sentinel.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. PrivateGetTile

Searches for the first graphic in the given range in the local cell.

PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.

String "0xXXXX" of the first suitable graphic; "0x0000" - no match or map not loaded. The real graphic=0 also has this idea.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PrivateGetTile`.

No Pathfinder/server request. For precise structured geometry use GetWorldCell/ReadStaticsXY. Guard of the missing card returns the former no-match sentinel.


## Examples

### Direct call

```vb
# Direct call
#
# Searches for the first graphic in the given range in the local cell.
#
# String "0xXXXX" of the first suitable graphic; "0x0000" - no match or map not loaded.
# The real graphic=0 also has this idea.

Sub Main()
    # Searches for the first graphic in the given range in the local cell.

    # Searches for the first graphic in the given range in the local cell.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Parameter and execution notes:**

- Searches for the first graphic in the given range in the local cell.

### Explicit option

```vb
# Explicit option
#
# Searches for the first graphic in the given range in the local cell.
#
# String "0xXXXX" of the first suitable graphic; "0x0000" - no match or map not loaded.
# The real graphic=0 also has this idea.

Sub Main()
    # PrivateGetTile traverses the TNext chain of all cell objects in map order and compares
    # graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.

    # PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Parameter and execution notes:**

- PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Does not filter only Static and does not take into account hue/height.

### Complete helper function

```vb
# Complete helper function
#
# Searches for the first graphic in the given range in the local cell.
#
# String "0xXXXX" of the first suitable graphic; "0x0000" - no match or map not loaded.
# The real graphic=0 also has this idea.

Sub Main()
    # No Pathfinder/server request. For precise structured geometry use
    # GetWorldCell/ReadStaticsXY. Guard of the missing card returns the former no-match sentinel.

    # No Pathfinder/server request. For precise structured geometry use GetWorldCell/ReadStaticsXY. Guard of the missing card returns the former no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Parameter and execution notes:**

- No Pathfinder/server request. For precise structured geometry use GetWorldCell/ReadStaticsXY. Guard of the missing card returns the former no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
