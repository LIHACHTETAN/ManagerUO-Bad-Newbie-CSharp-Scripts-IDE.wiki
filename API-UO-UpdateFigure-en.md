# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Replaces the description of an existing local map figure.

## Exact syntax

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## Parameters

- `FigureID` — Integer ID to state.MapFigures, resulting from AddFigure. Unknown ID gives 0.
- `figure` — Array or a string with |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Minimum first 9 numeric fields; worldNum is the current card by default, text is empty by default.
- `figure[0] (kind)` — kind must be 0..4 and coord 0..1; FigureID must be positive. WorldMapGump.SetYokoMapFigure returns 0 if these bounds fail.
- `figure[1] (coord)` — kind must be 0..4 and coord 0..1; FigureID must be positive. WorldMapGump.SetYokoMapFigure returns 0 if these bounds fail.

## Returns

Integer Boolean: 1 - parsing was successful and bridge.SetMapFigure returned a non-zero result, after which the record was updated; 0 - no ID, structure/numeric text field error or bridge failed.

## Behavior

- TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may interrupt the script.
- If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.
- kind: 0 line, 1 ellipse (32 outline segments), 2 rectangle outline, 3 arrow, 4 text. coord=0 uses world coordinates transformed into the map; coord=1 uses pixels relative to the map drawing area. x1/y1 and x2/y2 are endpoints/bounds; for world arrows, x2=y2=0 uses Player as the start and x1/y1 as the destination. color is 0x00BBGGRR (low byte red), used for outlines. brushColor/brushStyle are stored but have no rendering consumer; shapes are not filled. worldNum<0 shows on any map, otherwise only that map. Text is drawn at the first point (plus 3 pixels for nontext shapes), using the map font rather than the outline color.
- WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Replaces the description of an existing local map figure.

TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may interrupt the script.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may interrupt the script.

If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TryMapFigureArg`.

#### 3. SetMapFigure

If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.

Integer Boolean: 1 - parsing was successful and bridge.SetMapFigure returned a non-zero result, after which the record was updated; 0 - no ID, structure/numeric text field error or bridge failed.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind: 0 line, 1 ellipse (32 outline segments), 2 rectangle outline, 3 arrow, 4 text. coord=0 uses world coordinates transformed into the map; coord=1 uses pixels relative to the map drawing area. x1/y1 and x2/y2 are endpoints/bounds; for world arrows, x2=y2=0 uses Player as the start and x1/y1 as the destination. color is 0x00BBGGRR (low byte red), used for outlines. brushColor/brushStyle are stored but have no rendering consumer; shapes are not filled. worldNum<0 shows on any map, otherwise only that map. Text is drawn at the first point (plus 3 pixels for nontext shapes), using the map font rather than the outline color.

kind: 0 line, 1 ellipse (32 outline segments), 2 rectangle outline, 3 arrow, 4 text. coord=0 uses world coordinates transformed into the map; coord=1 uses pixels relative to the map drawing area. x1/y1 and x2/y2 are endpoints/bounds; for world arrows, x2=y2=0 uses Player as the start and x1/y1 as the destination. color is 0x00BBGGRR (low byte red), used for outlines. brushColor/brushStyle are stored but have no rendering consumer; shapes are not filled. worldNum<0 shows on any map, otherwise only that map. Text is drawn at the first point (plus 3 pixels for nontext shapes), using the map font rather than the outline color.

Project source: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; function `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind: 0 line, 1 ellipse (32 outline segments), 2 rectangle outline, 3 arrow, 4 text. coord=0 uses world coordinates transformed into the map; coord=1 uses pixels relative to the map drawing area. x1/y1 and x2/y2 are endpoints/bounds; for world arrows, x2=y2=0 uses Player as the start and x1/y1 as the destination. color is 0x00BBGGRR (low byte red), used for outlines. brushColor/brushStyle are stored but have no rendering consumer; shapes are not filled. worldNum<0 shows on any map, otherwise only that map. Text is drawn at the first point (plus 3 pixels for nontext shapes), using the map font rather than the outline color.

kind: 0 line, 1 ellipse (32 outline segments), 2 rectangle outline, 3 arrow, 4 text. coord=0 uses world coordinates transformed into the map; coord=1 uses pixels relative to the map drawing area. x1/y1 and x2/y2 are endpoints/bounds; for world arrows, x2=y2=0 uses Player as the start and x1/y1 as the destination. color is 0x00BBGGRR (low byte red), used for outlines. brushColor/brushStyle are stored but have no rendering consumer; shapes are not filled. worldNum<0 shows on any map, otherwise only that map. Text is drawn at the first point (plus 3 pixels for nontext shapes), using the map font rather than the outline color.

Project source: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; function `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `GetPersistentState`.

#### 7. SetYokoMapFigure

kind must be 0..4 and coord 0..1; FigureID must be positive. WorldMapGump.SetYokoMapFigure returns 0 if these bounds fail.

kind must be 0..4 and coord 0..1; FigureID must be positive. WorldMapGump.SetYokoMapFigure returns 0 if these bounds fail.

Project source: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; function `SetYokoMapFigure`.

If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.


## Examples

### Direct call

```vb
# Direct call
#
# Replaces the description of an existing local map figure.
#
# Integer Boolean: 1 - parsing was successful and bridge.SetMapFigure returned a non-zero result, after
# why the entry has been updated; 0 - no ID, structure/numeric text field error or bridge
# refused.

Sub Main()
    # Replaces the description of an existing local map figure.

    # Replaces the description of an existing local map figure.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Parameter and execution notes:**

- Replaces the description of an existing local map figure.

### Explicit option

```vb
# Explicit option
#
# Replaces the description of an existing local map figure.
#
# Integer Boolean: 1 - parsing was successful and bridge.SetMapFigure returned a non-zero result, after
# why the entry has been updated; 0 - no ID, structure/numeric text field error or bridge
# refused.

Sub Main()
    # TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text
    # TryStr2Int is checked. Unsupported view/short entry - 0, conversion errors
    # other types can interrupt the script.

    # TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may interrupt the script.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**Parameter and execution notes:**

- TryMapFigureArg accepts Array or |String. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may interrupt the script.

### Complete helper function

```vb
# Complete helper function
#
# Replaces the description of an existing local map figure.
#
# Integer Boolean: 1 - parsing was successful and bridge.SetMapFigure returned a non-zero result, after
# why the entry has been updated; 0 - no ID, structure/numeric text field error or bridge
# refused.

Sub Main()
    # If bridge fails, the existing runtime record is not replaced. If successful, saved
    # SerializeMapFigure with 10 numeric fields and text. The figure is local only, not server-side
    # subject.

    # If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Parameter and execution notes:**

- If bridge fails, the existing runtime record is not replaced. If successful, SerializeMapFigure is saved with 10 numeric fields and text. The figure is local only, not a server item.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
