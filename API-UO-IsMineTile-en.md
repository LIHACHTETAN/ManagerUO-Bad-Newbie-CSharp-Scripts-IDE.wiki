# UO.IsMineTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the characteristics of a cell against local map data.

## Exact syntax

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```

## Parameters

- `x` — Integer X cells of the current card; world coordinate, not a screen pixel.
- `y` — Integer Y cells of the current card; world coordinate, not a screen pixel.

## Returns

Integer Boolean: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

## Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. IsMineTile

Checks the characteristics of a cell against local map data.

AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IsMineTile`.

#### 2. IsMineTile

AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.

The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsMineTile`.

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
    UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with
    # StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.

    # AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsMineTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Parameter and execution notes:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock is case insensitive.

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
    Dim before = UO.IsMineTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsMineTile(x, y))
End Sub
```

**Parameter and execution notes:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

---

[ru](API-UO-IsMineTile) · [en](API-UO-IsMineTile-en) · [uk](API-UO-IsMineTile-uk) · [de](API-UO-IsMineTile-de) · [fr](API-UO-IsMineTile-fr) · [it](API-UO-IsMineTile-it) · [es](API-UO-IsMineTile-es) · [zh-tw](API-UO-IsMineTile-zh-tw) · [ja](API-UO-IsMineTile-ja) · [ko](API-UO-IsMineTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
