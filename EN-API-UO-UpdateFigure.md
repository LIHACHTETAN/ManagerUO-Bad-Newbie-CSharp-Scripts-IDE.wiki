[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Replaces the description of an existing local map figure.

## Parameters

- `FigureID` - int ID in state. MapFigures received by AddFigure. Unknown ID gives 0.
- `figure` — Array or string with |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Minimum first 9 numeric fields; worldNum is the current map by default, text is empty by default.
- `figure[0] (kind)` - kind should be 0..4, coord - 0..1, FigureID - positive. WorldMapGump.SetYokoMapFigure returns 0 when these boundaries are violated.
- `figure[1] (coord)` - kind should be 0..4, coord - 0..1, FigureID - positive. WorldMapGump.SetYokoMapFigure returns 0 when these boundaries are violated.

## Return value

Numeric flag int: 1 - parsing was successful and bridge. SetMapFigure returned a non-zero result, after which the record was updated; 0 - no ID, structure/numeric text field error or bridge failed.

## Behavior

- TryMapFigureArg accepts Array or |string. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may break the script.
- If the bridge fails, the existing runtime entry is not replaced. On success, saves SerializeMapFigure with 10 numeric fields and text. The figure is local only, not a server item.
- kind: 0 line, 1 ellipse (32 contour segment), 2 rectangle contour, 3 arrow, 4 text. coord=0 — world coordinates with conversion to the map, coord=1 — pixels relative to the map drawing area. x1/y1 and x2/y2 - ends/boundaries; for the world arrow x2=y2=0 sets the beginning of the Player and the goal of x1/y1. color — 0x00BBGGRR (low byte red), outline color. brushColor/brushStyle are saved, but the render does not read them: there is no fill. worldNum<0 shows on any map, otherwise only the specified one. The text is drawn at the first point (+3 pixels for non-text shapes) in the map font, not the outline color.
- WorldMapGump stores pictures in the process's static dictionary. Regular scripts/chat/macros of one world/profile use a common GetPersistentState and a counter ID; Individual Manager processes do not share drawings. World.Clear/YokoScripts.Clear and loading profile state do not clear or restore this dictionary (loader only restores UserStatics). Therefore, drawings can survive a world/profile change in the same process, taking into account worldNum; the new state can re-emphasize an already existing ID drawing. ClearFigures explicitly clears drawings and current state records. Success - writing/deleting data, not proof of display.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Replaces the description of an existing local map figure.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- TryMapFigureArg accepts Array or |string. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may break the script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If the bridge fails, the existing runtime entry is not replaced. On success, saves SerializeMapFigure with 10 numeric fields and text. The figure is local only, not a server item.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
