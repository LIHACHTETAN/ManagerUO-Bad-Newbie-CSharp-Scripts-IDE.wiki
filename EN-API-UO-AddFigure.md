[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.AddFigure(object? arg0);
```

Adds a local figure to the ClassicUO world map and returns its ID. The figure is stored on the client side, the game server is not notified.

## Parameters

## Return value

`int` is the positive ID of the added figure. `0` is returned if the figure data is incorrect or the card refuses to add it. Transfer the received ID to `UO.UpdateFigure` or `UO.RemoveFigure`.

## Behavior

- Creates a local figure for `WorldMapGump`. Line, ellipse, rectangle, directional arrow and text are supported. The `fcWorld` coordinates follow the map transformation and scale; `fcScreen` are measured relative to the map window. The shapes for the selected facet are displayed.

Array format: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` line, `1` ellipse, `2` rectangle, `3` directional arrow, `4` text. `coord`: `0` world, `1` screen. `color` uses Delphi `TColor` (`0x00BBGGRR`) byte order. For an arrow with world coordinates and `x2=0,y2=0`, the starting point is the current character. Historical `brushColor` and `brushStyle` are adopted for compatibility; visual shading does not guarantee a complete match with Delphi.

The figure remains in the client collection until it is deleted/purged or the process ends. Changing facet only hides figures belonging to another facet.
- A minimum of 9 fields is accepted. If worldNum is missing, the current card is used; without text, an empty string is taken. kind is limited to 0..4, coord - 0..1; other meanings give 0. Negative worldNum allows display on any facet. The ID counter is incremented before SetYokoMapFigure is checked, so a rejected piece can leave a gap in ID. Collection WorldMapGump static in progress; regular scripts of one manager use a common persistent runtime state.
- brushColor and brushStyle are saved in the entry, but the current renderer does not use them. The line and rectangle are drawn as an outline; the ellipse consists of 32 segments. The text signature is drawn only for kind=4; other kinds don't output it. color specifies the outline in the format COLORREF 0x00BBGGRR.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Red outline of a rectangle on the game map - direct script

**Parameters and execution flow:**

- kind=2 draws a red outline. The text field with the value Area is saved, but for this kind the label is not drawn; the text outputs kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2. An arrow from a character to a point on the game map - a script function

**Parameters and execution flow:**

- With world coordinates and x2=0,y2=0 the beginning of the arrow is taken from the character’s position when drawn. text with the value East for kind=3 is not output.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3. Create a blue line between two points of the current facet. - script class

**Parameters and execution flow:**

- Create a blue line between two points of the current facet.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
