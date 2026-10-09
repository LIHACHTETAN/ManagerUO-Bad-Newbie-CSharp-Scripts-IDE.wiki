# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the characteristics of a cell against local map data.

## Exact syntax

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Parameters

- `x` — Integer X cells of the current card; world coordinate, not a screen pixel.
- `y` — Integer Y cells of the current card; world coordinate, not a screen pixel.

## Returns

Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

## Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and the IsWet flag.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. IsWaterTile

Checks the characteristics of a cell against local map data.

AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and the IsWet flag.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and the IsWet flag.

The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsWaterTile`.

#### 3. AnyTileAt

The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AnyTileAt`.

The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.


## Examples

### Direct call

```vb
# Direct call
#
# Checks the characteristics of a cell against local map data.
#
# Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or
# cell/card not available.

Sub Main()
    # Checks the characteristics of a cell against local map data.

    # Checks the characteristics of a cell against local map data.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**Parameter and execution notes:**

- Checks the characteristics of a cell against local map data.

### Explicit option

```vb
# Explicit option
#
# Checks the characteristics of a cell against local map data.
#
# Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or
# cell/card not available.

Sub Main()
    # AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet
    # or an object with a valid static graphic and flag IsWet.

    # AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and the IsWet flag.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Parameter and execution notes:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and the IsWet flag.

### Complete helper function

```vb
# Complete helper function
#
# Checks the characteristics of a cell against local map data.
#
# Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or
# cell/card not available.

Sub Main()
    # The check describes local tiledata/filters. It does not promise the availability of a mined resource,
    # passability, range or server permission for mining.

    # The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Parameter and execution notes:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
