[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Client UI

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Display messages, service windows, display objects and open IDE. These steps do not replace sending speech to the server.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Print | [UO.Print](EN-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](EN-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](EN-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](EN-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](EN-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](EN-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](EN-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](EN-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](EN-UO-Topic-client-ui#uo-textclose) |
| Simple Gumps | [UO.CloseSimpleGump](EN-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](EN-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](EN-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](EN-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## All theme commands

### Messages

[UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](EN-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](EN-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](EN-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](EN-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](EN-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](EN-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](EN-UO-Topic-client-ui#uo-fontcolor)

### Windows

[UO.ClearInfoWindow](EN-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](EN-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](EN-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](EN-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](EN-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](EN-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](EN-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](EN-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](EN-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](EN-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](EN-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](EN-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](EN-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](EN-UO-Topic-client-ui#uo-snap)

### Object Display

[UO.Hide](EN-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](EN-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](EN-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](EN-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](EN-UO-Topic-client-ui#uo-morph)

### Figures

[UO.AddFigure](EN-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](EN-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](EN-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](EN-UO-Topic-client-ui#uo-clearfigures)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Print

[Parameters, result and all scenarios](EN-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parameters, result and all scenarios](EN-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## Complete command reference

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

<a name="uo-activatehandle-c-signatures"></a>
### C# signatures

```csharp
void UO.ActivateHandle();
```

Requests Windows/SDL to bring the current client window to the front. There are no arguments or results. This is a window command, not an item, skill, or target application; actual focus depends on the window system.

<a name="uo-activatehandle-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-activatehandle-return-value"></a>
### Return value

`void`. The call only requests activation of the window; it doesn't acknowledge that the windowing system brought it to the foreground.

<a name="uo-activatehandle-behavior"></a>
### Behavior

- The client raises the game view window via SDL. The command does not send a game packet or perform an action in the world. A minimized window or limitations of the window system may prevent actual focus.
- RequireGameView requires Client.Game. If the ClassicUO graphics window is not open, bridge throws InvalidOperationException. SDL_RaiseWindow requests that an existing window be raised; The decision about focus is left to the window system.

<a name="uo-activatehandle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-activatehandle-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-request-that-the-client-window-be-brought-to-the-foreground---direct-script"></a>
#### 1. Request that the client window be brought to the foreground. - direct script

**Parameters and execution flow:**

- Request that the client window be brought to the foreground.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-do-not-request-window-focus-before-connecting-to-the-game---script-function"></a>
#### 2. Do not request window focus before connecting to the game. - script function

**Parameters and execution flow:**

- Do not request window focus before connecting to the game.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3-wrap-the-window-action-into-a-reusable-procedure---script-class"></a>
#### 3. Wrap the window action into a reusable procedure. - script class

**Parameters and execution flow:**

- Wrap the window action into a reusable procedure.
- Execute the request through an auxiliary procedure.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-activatehandle-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](EN-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](EN-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.AddFigure(object? figure);
```

Adds a local figure to the ClassicUO world map and returns its ID. The figure is stored on the client side, the game server is not notified.

<a name="uo-addfigure-parameters"></a>
### Parameters

<a name="uo-addfigure-return-value"></a>
### Return value

`int` is the positive ID of the added figure. `0` is returned if the figure data is incorrect or the card refuses to add it. Transfer the received ID to `UO.UpdateFigure` or `UO.RemoveFigure`.

<a name="uo-addfigure-behavior"></a>
### Behavior

- Creates a local figure for `WorldMapGump`. Line, ellipse, rectangle, directional arrow and text are supported. The `fcWorld` coordinates follow the map transformation and scale; `fcScreen` are measured relative to the map window. The shapes for the selected facet are displayed.

Array format: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` line, `1` ellipse, `2` rectangle, `3` directional arrow, `4` text. `coord`: `0` world, `1` screen. `color` uses Delphi `TColor` (`0x00BBGGRR`) byte order. For an arrow with world coordinates and `x2=0,y2=0`, the starting point is the current character. Historical `brushColor` and `brushStyle` are adopted for compatibility; visual shading does not guarantee a complete match with Delphi.

The figure remains in the client collection until it is deleted/purged or the process ends. Changing facet only hides figures belonging to another facet.
- A minimum of 9 fields is accepted. If worldNum is missing, the current card is used; without text, an empty string is taken. kind is limited to 0..4, coord - 0..1; other meanings give 0. Negative worldNum allows display on any facet. The ID counter is incremented before SetYokoMapFigure is checked, so a rejected piece can leave a gap in ID. Collection WorldMapGump static in progress; regular scripts of one manager use a common persistent runtime state.
- brushColor and brushStyle are saved in the entry, but the current renderer does not use them. The line and rectangle are drawn as an outline; the ellipse consists of 32 segments. The text signature is drawn only for kind=4; other kinds don't output it. color specifies the outline in the format COLORREF 0x00BBGGRR.

<a name="uo-addfigure-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addfigure-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-red-outline-of-a-rectangle-on-the-game-map---direct-script"></a>
#### 1. Red outline of a rectangle on the game map - direct script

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

<a name="uo-addfigure-2-an-arrow-from-a-character-to-a-point-on-the-game-map---a-script-function"></a>
#### 2. An arrow from a character to a point on the game map - a script function

**Parameters and execution flow:**

- With world coordinates and x2=0,y2=0 the beginning of the arrow is taken from the character’s position when drawn. text with the value East for kind=3 is not output.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-addfigure-3-create-a-blue-line-between-two-points-of-the-current-facet---script-class"></a>
#### 3. Create a blue line between two points of the current facet. - script class

**Parameters and execution flow:**

- Create a blue line between two points of the current facet.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfigure-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Parameters:** `figure` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](EN-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](EN-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](EN-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-c-signatures"></a>
### C# signatures

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character. This is not the character's speech or the message at the bottom of the game window.

<a name="uo-charprint-parameters"></a>
### Parameters

- `id` — Serial of the object, not graphic/type or coordinate. UO.CharPrint in three-argument form also understands self, lasttarget, and stored object names. For SenderID in UO.ClientPrintEx use a number, such as UO.Hex2Int(UO.GetSerial("self")); string aliases are not resolved as objects there.
- `color` is UO hue, not RGB. The least significant 16 bits of the number are taken; 0x0044 is an example. -1 becomes 0xFFFF rather than meaning "any color". The color ConColor is not used here.

<a name="uo-charprint-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-charprint-behavior"></a>
### Behavior

- The object must exist in the loaded world and not be deleted; empty text or missing target are not drawn. The command does not download the object from the server. The server and other players do not receive this message. Without the game window, the inscription cannot be seen in the world; it is not a replacement for the manager's syslog.
- UO.CharPrint(color, msg) selects his character. UO.CharPrint(id, color, msg) selects the specified object. Both forms use the font 3. UO.ClientPrintEx requires all four arguments in the order SenderID, Color, Font, Text.
- The font number is UO, not the point size or Windows font name. The number is limited to the range 0..255; The availability of a specific font depends on the game files. In the example, 3 is the normal font number.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](EN-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](EN-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-charprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-charprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint---1---direct-script"></a>
#### 1. UO.CharPrint - 1 - direct script

**Parameters and execution flow:**

- The first form CharPrint places Ready above its character. ClientPrintEx receives its serial via UO.Hex2Int(UO.GetSerial("self")) and explicitly passes the font to 3. The inscription does not include any game mode.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--script-function"></a>
#### 2. UO.CharPrint — 2 — script function

**Parameters and execution flow:**

- target — serial of the last target. Zero means that there is no one to tag in this example. Selected target - local signature only: the target is not attacked and the active server target is not filled.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint---3---scenario-class"></a>
#### 3. UO.CharPrint - 3 - scenario class

**Parameters and execution flow:**

- ShowWeightWarning is declared in full below. She compares the weight to a positive known limit and writes over her character only when overloaded; doesn't throw anything away. Convert.ToString turns the weight into text.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Parameters:** `color` (Integer/String), `msg` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Parameters:** `color` (Integer/String), `msg` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Parameters:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Parameters:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](EN-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-c-signatures"></a>
### C# signatures

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Reads or changes the active profile's transparency circle setting.

<a name="uo-circletrans-parameters"></a>
### Parameters

- `enabled` - int: 0 disables, any non-zero value enables. Without an argument, the setting is read only.

<a name="uo-circletrans-return-value"></a>
### Return value

Without argument int 1/0; the form with an argument returns null.

<a name="uo-circletrans-behavior"></a>
### Behavior

- Reading in the absence of a profile gives 0. An entry with no profile prints an error; if there is a profile, changes UseCircleOfTransparency and saves the profile. This is a visual customization of the client.

<a name="uo-circletrans-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-circletrans-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-read-setting---direct-script"></a>
#### 1. Read setting - direct script

**Parameters and execution flow:**

- Reading does not change the profile.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-enable-transparency---script-function"></a>
#### 2. Enable Transparency - Script Function

**Parameters and execution flow:**

- The recording keeps the transparency circle turned on.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-restore-previous-value---script-class"></a>
#### 3. Restore Previous Value - Script Class

**Parameters and execution flow:**

- The saved flag is restored after a temporary change of setting.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](EN-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](EN-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Parameters:** `enabled` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](EN-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](EN-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

<a name="uo-clearfigures-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearFigures();
```

Deletes all custom map shapes and their runtime entries.

<a name="uo-clearfigures-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearfigures-return-value"></a>
### Return value

void - no return value.

<a name="uo-clearfigures-behavior"></a>
### Behavior

- Clears WorldMapGump.ClearYokoMapFigures and state.MapFigures. The base map and UserStatics are not changed.
- ClearYokoMapFigures clears WorldMapGump's static collection in progress, then the command clears MapFigures of its runtime state. This cleanup scope is determined by the overall client collection, not just the name of the calling script.
- Regular custom map labels (userMarkers.usr) are retained.

<a name="uo-clearfigures-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearfigures-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-clear-state---direct-script"></a>
#### 1. Clear state - direct script

**Parameters and execution flow:**

- Deletes all custom map shapes and their runtime entries.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-clear-after-setup---script-function"></a>
#### 2. Clear after setup - script function

**Parameters and execution flow:**

- Create a local shape for the current map, then delete all custom shapes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-re-purge---script-class"></a>
#### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](EN-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

<a name="uo-clearinfowindow-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearInfoWindow();
```

Clears the lines of the client text window.

<a name="uo-clearinfowindow-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearinfowindow-return-value"></a>
### Return value

void - no return value.

<a name="uo-clearinfowindow-behavior"></a>
### Behavior

- TextClear clears the buffer; if the window was open, updates it with empty content. The window does not necessarily close.

<a name="uo-clearinfowindow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearinfowindow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-clear-state---direct-script"></a>
#### 1. Clear state - direct script

**Parameters and execution flow:**

- Clears the lines of the client text window.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-clear-after-setup---script-function"></a>
#### 2. Clear after setup - script function

**Parameters and execution flow:**

- Clear a previously added text window line.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-re-purge---script-class"></a>
#### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](EN-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ClientHide(object? objID);
```

Hides by serial a loaded item or other character only in the ClassicUO display, including containers, paperdoll and equipped items.

<a name="uo-clienthide-parameters"></a>
### Parameters

- `objID` — Serial of the specific loaded object: int or hex/decimal string. This is not a graphic/type. For a saved name, use GetSerial(name). The parameter is required; the sight does not appear.

<a name="uo-clienthide-return-value"></a>
### Return value

int 1 after transmitting the bridge command. The historical result does not confirm the presence of the object: even for an unknown serial or self bridge outputs a failure, and runtime returns 1. Do not use this value as a test for successful hiding. The compatibility metadata shows object?.

<a name="uo-clienthide-behavior"></a>
### Behavior

- Exactly one argument is required. To select with the mouse, use UO.Hide().
- Hide(serial) acts immediately on a known loaded object. Pass serial of a specific stack/item, not graphic/type. The selected stack is hidden entirely, regardless of Amount.
- The item remains in the container: quantity, owner, contents and server state do not change. FindType/GetContent can still find it. Hiding is not a search filter, carryover, deletion, Hiding skill, or server-side invisibility.
- The normal container, trade window and loot grid do not draw the hidden item and do not accept clicks/drags on it. The flag persists when the window is rebuilt and reopened while the same loaded object is in use.
- The equipped item disappears from the paperdoll, from the small slot and from the character image. It remains equipped: the layer, armor and state on the server do not change. The hidden robe no longer overlaps the underwear. The character image in the manager is updated using the same flag; the list of actual equipment remains available.
- Hide does not hide his own character, land and static. A non-existent serial gives a message. Hiding the bag itself does not close the contents window that is already open, nor does it automatically hide each item that is included.
- There is no separate Unhide command in the current API. Hiding belongs to the loaded object instance: removing it from the client world and loading it again (for example, when reconnecting) resets the flag. Simply closing/opening a chest is not a guaranteed way to return an item.

<a name="uo-clienthide-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clienthide-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-hide-item-by-known-id---direct-script"></a>
#### 1. Hide item by known ID - direct script

**Parameters and execution flow:**

- ObjID is a specific item, not its type. It disappears from the display, remaining in its container.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-hide-found-stack---script-function"></a>
#### 2. Hide Found Stack - Script Function

**Parameters and execution flow:**

- FindType searches for graphic 0x0EED of any color in the backpack. The returned serial is transmitted to ClientHide; the entire stack is hidden entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-use-named-object---script-class"></a>
#### 3. Use Named Object - Script Class

**Parameters and execution flow:**

- GetSerial resolves the previously saved decoration name. The item must first be loaded, such as opening its container.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](EN-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-c-signatures"></a>
### C# signatures

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Updates client labels LastTarget and/or LastAttack.

<a name="uo-clientmarkchar-parameters"></a>
### Parameters

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - both. Other values ​​print an error.
- `id` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

<a name="uo-clientmarkchar-return-value"></a>
### Return value

void - no return value.

<a name="uo-clientmarkchar-behavior"></a>
### Behavior

- ClientMarkChar modifies saved targets without sending an attack or responding to the server target. Subsequent commands can use the new label.

<a name="uo-clientmarkchar-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientmarkchar-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-update-lasttarget---direct-script"></a>
#### 1. Update LastTarget - direct script

**Parameters and execution flow:**

- The saved target becomes your own character.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-update-both-labels---script-function"></a>
#### 2. Update both labels - script function

**Parameters and execution flow:**

- The latter target is used for both client tags.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-incorrect-action---script-class"></a>
#### 3. Incorrect Action - Script Class

**Parameters and execution flow:**

- Zero is not part of the action set and results in an error message.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Parameters:** `actionIndex` (Any), `id` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](EN-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](EN-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-c-signatures"></a>
### C# signatures

```csharp
void UO.ClientPrint(object? text);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-clientprint-parameters"></a>
### Parameters

<a name="uo-clientprint-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-clientprint-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- The color of system messages of this script runtime is used: initially 0x0440, changed UO.ConColor. This is a local entry; the command name does not mean sending to the server.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-clientprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-c-signatures"></a>
### C# signatures

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character. This is not the character's speech or the message at the bottom of the game window.

<a name="uo-clientprintex-parameters"></a>
### Parameters

- `senderID` — Serial of the object, not graphic/type or coordinate. UO.CharPrint in three-argument form also understands self, lasttarget, and stored object names. For SenderID in UO.ClientPrintEx use a number, such as UO.Hex2Int(UO.GetSerial("self")); string aliases are not resolved as objects there.
- `color` is UO hue, not RGB. The least significant 16 bits of the number are taken; 0x0044 is an example. -1 becomes 0xFFFF rather than meaning "any color". The color ConColor is not used here.
- `font` — Font number UO, not the point size or Windows font name. The number is limited to the range 0..255; The availability of a specific font depends on the game files. In the example, 3 is the normal font number.

<a name="uo-clientprintex-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-clientprintex-behavior"></a>
### Behavior

- The object must exist in the loaded world and not be deleted; empty text or missing target are not drawn. The command does not download the object from the server. The server and other players do not receive this message. Without the game window, the inscription cannot be seen in the world; it is not a replacement for the manager's syslog.
- UO.CharPrint(color, msg) selects his character. UO.CharPrint(id, color, msg) selects the specified object. Both forms use the font 3. UO.ClientPrintEx requires all four arguments in the order SenderID, Color, Font, Text.
- The font number is UO, not the point size or Windows font name. The number is limited to the range 0..255; The availability of a specific font depends on the game files. In the example, 3 is the normal font number.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](EN-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](EN-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-clientprintex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientprintex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex---1---direct-script"></a>
#### 1. UO.ClientPrintEx - 1 - direct script

**Parameters and execution flow:**

- The first form CharPrint places Ready above its character. ClientPrintEx receives its serial via UO.Hex2Int(UO.GetSerial("self")) and explicitly passes the font to 3. The inscription does not include any game mode.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--script-function"></a>
#### 2. UO.ClientPrintEx — 2 — script function

**Parameters and execution flow:**

- target — serial of the last target. Zero means that there is no one to tag in this example. Selected target - local signature only: the target is not attacked and the active server target is not filled.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex---3---scenario-class"></a>
#### 3. UO.ClientPrintEx - 3 - scenario class

**Parameters and execution flow:**

- ShowWeightWarning is declared in full below. She compares the weight to a positive known limit and writes over her character only when overloaded; doesn't throw anything away. Convert.ToString turns the weight into text.
- GetSerial returns a hex string. Hex2Int turns it into an int before comparing it with the number 0; the string "0x00000000" cannot be checked as the number 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Parameters:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](EN-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Closes the local client window of the specified type for a specific object. For example, you can remove the character's paper doll, his status, or the backpack window. The command does not close the game client and does not respond to server gump buttons.

<a name="uo-closeclientuiwindow-parameters"></a>
### Parameters

- `uiWindowType` — Mandatory numeric window code: 0 — paperdoll (equipment), 1 — character status, 2 — profile, 3 — container. This is a separate list of four codes, not the graphic/type of the body and not the ID server gump. Other numbers do not find the window.
- `id` — Serial of the object to which the window belongs: self/serial of the character for types 0..2, backpack/serial of the container for type 3. Accepts a number, a hex string, or a resolvable object alias. This is not the window number in the list InfoGumps. An unknown object alias is converted to 0.

<a name="uo-closeclientuiwindow-return-value"></a>
### Return value

void - no value. The call is written on a separate line, without var result = and without if UO.CloseClientUIWindow(...). If there is no suitable open window, nothing happens; the command does not return true/false.

<a name="uo-closeclientuiwindow-behavior"></a>
### Behavior

- Both parameters are required. Both the window class and LocalSerial are compared. Calling with (3, self) does not mean backpack: the backpack requires backpack.
- The bypass affects open, not yet destroyed windows of this type/serial; all matching windows are closed on the game thread. The remaining windows remain open.
- The interface closes, items are not removed from the container, and the character does not disappear from the world. It's safe to repeat: if the window is already closed, there is no match.
- For server-side dialogs, study [UO.CloseSimpleGump](EN-UO-Topic-client-ui#uo-closesimplegump) and [UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton); the codes 0..3 of this command do not apply there.

<a name="uo-closeclientuiwindow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closeclientuiwindow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-remove-your-paper-doll---direct-script"></a>
#### 1. Remove your paper doll - direct script

**Parameters and execution flow:**

- Only the window for your character’s equipment closes; his status, profile and backpack remain separate windows.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-close-the-backpack-window-after-working-with-things---script-function"></a>
#### 2. Close the backpack window after working with things - script function

**Parameters and execution flow:**

- If the backpack was not opened, the action will not change anything. This command does not move items and does not return a result.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-remove-the-status-and-profile-of-the-selected-character---scenario-class"></a>
#### 3. Remove the status and profile of the selected character - scenario class

**Parameters and execution flow:**

- 1 - status, 2 - profile. id — serial of the selected mobile. ASC(text,0) here parses the string serial into a number with a spare 0. The user procedure does not promise anything about the presence of a window; both calls have Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientuiwindow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Parameters:** `uiWindowType` (Any), `id` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](EN-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

<a name="uo-closehandle-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseHandle();
```

Requests the current client application to exit via Client.Game.Exit.

<a name="uo-closehandle-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-closehandle-return-value"></a>
### Return value

void - no return value.

<a name="uo-closehandle-behavior"></a>
### Behavior

- CloseUO is sent to the same bridge.CloseHandle. Exit is executed on the game thread; if Client.Game is missing, there is no action. The command is not a shutdown of a separate gump.

<a name="uo-closehandle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closehandle-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-terminate-client---direct-script"></a>
#### 1. Terminate Client - Direct Script

**Parameters and execution flow:**

- The call requests termination of the client application.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-explicit-termination-condition---script-function"></a>
#### 2. Explicit termination condition - script function

**Parameters and execution flow:**

- The example shows a controlled condition; the value 0 keeps the client open.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-completion-procedure---script-class"></a>
#### 3. Completion Procedure - Script Class

**Parameters and execution flow:**

- A fully declared helper allows for explicit exit enablement.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](EN-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](EN-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Locally closes a server gump that is allowed to be closed by a strict index.

<a name="uo-closesimplegump-parameters"></a>
### Parameters

- `gumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-closesimplegump-return-value"></a>
### Return value

void - returns nothing. The result cannot be interpreted as server confirmation or bool.

<a name="uo-closesimplegump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Invalid index and NoClose do not change anything. The command does not send the button response to the server. For this answer, use SendGumpSelect.
- Closing modifies the list and indexes. To mass close, traverse the list from the last index to the first.

<a name="uo-closesimplegump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closesimplegump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-close-the-first-window---direct-script"></a>
#### 1. Close the first window - direct script

**Parameters and execution flow:**

- 0 is an index, not ID. If the window prohibits closing, it remains open.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-close-all-enabled-windows---script-function"></a>
#### 2. Close all enabled windows - script function

**Parameters and execution flow:**

- Reverse traversal reduces the impact of post-closing index shifts. When opening new windows in parallel, check the list again.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-save-information-before-closing---script-class"></a>
#### 3. Save information before closing - script class

**Parameters and execution flow:**

- info[1] - saved GumpID. The action does not return anything, so the result is not assigned to the variable.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Parameters:** `gumpIndex` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](EN-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-c-signatures"></a>
### C# signatures

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-colorprint-parameters"></a>
### Parameters

- `color` is UO hue, not RGB. Number or hex string; the bridge uses the least significant 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue. Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.

<a name="uo-colorprint-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-colorprint-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-colorprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-colorprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Parameters:** `color` (Any), `msg` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](EN-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-c-signatures"></a>
### C# signatures

```csharp
void UO.ConColor(object? color);
```

Sets UO hue for subsequent system messages of this script runtime.

<a name="uo-concolor-parameters"></a>
### Parameters

- `color` is UO hue, not RGB. Number or hex string; the bridge uses the low 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue.

<a name="uo-concolor-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-concolor-behavior"></a>
### Behavior

- Affects subsequent UO.ClientPrint, UO.AddToJournal and UO.AddToSystemJournal. Does not recolor previous lines, does not change the SpeechHue profile, and does not change the color of UO.Print without a color argument. The old color getter is not here: store the selected normal hue in its own variable.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-concolor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor---1---direct-script"></a>
#### 1. UO.ConColor - 1 - direct script

**Parameters and execution flow:**

- 0x0044 becomes the color of the next system line. ConColor itself does not print anything.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--script-function"></a>
#### 2. UO.ConColor — 2 — script function

**Parameters and execution flow:**

- Normal Print retains its color 0x03B2, and AddToJournal uses the specified 0x0044. Both messages are local.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor---3---scenario-class"></a>
#### 3. UO.ConColor - 3 - scenario class

**Parameters and execution flow:**

- usualHue=0x0440 is clearly the selected normal color, not the old value read. The try uses the temporary 0x0035; `finally` returns usualHue, then the next line is printed in normal color again.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Parameters:** `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](EN-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-c-signatures"></a>
### C# signatures

```csharp
void UO.ConsolePrint(object? msg);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-consoleprint-parameters"></a>
### Parameters

<a name="uo-consoleprint-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-consoleprint-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.
- Despite the Console in the name, this is the same local game output, not a separate Windows terminal.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-consoleprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-consoleprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Parameters:** `msg` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](EN-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-c-signatures"></a>
### C# signatures

```csharp
void UO.FillInfoWindow(object? s);
```

Adds one line to a text window and displays it.

<a name="uo-fillinfowindow-parameters"></a>
### Parameters

- `s` — Line text; the value is converted to string.

<a name="uo-fillinfowindow-return-value"></a>
### Return value

void - no return value.

<a name="uo-fillinfowindow-behavior"></a>
### Behavior

- Previously accumulated rows are retained up to the MaxTextWindowLines limit.
- TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not a server gump and not UO.GetInfo.

<a name="uo-fillinfowindow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-fillinfowindow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-show-line---direct-script"></a>
#### 1. Show line - direct script

**Parameters and execution flow:**

- The text is sent to the client text window.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-text-from-variable---script-function"></a>
#### 2. Text from variable - script function

**Parameters and execution flow:**

- The string is formed from the local current HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-two-consecutive-lines---script-class"></a>
#### 3. Two consecutive lines - script class

**Parameters and execution flow:**

- The second command adds second after first.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Parameters:** `s` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](EN-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](EN-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-c-signatures"></a>
### C# signatures

```csharp
void UO.FillNewWindow(object? s);
```

Clears the text window, adds one line and shows it.

<a name="uo-fillnewwindow-parameters"></a>
### Parameters

- `s` — Line text; the value is converted to string.

<a name="uo-fillnewwindow-return-value"></a>
### Return value

void - no return value.

<a name="uo-fillnewwindow-behavior"></a>
### Behavior

- Before TextPrint, TextClear is executed; previously accumulated rows are deleted.
- TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not a server gump and not UO.GetInfo.

<a name="uo-fillnewwindow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-fillnewwindow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-show-line---direct-script"></a>
#### 1. Show line - direct script

**Parameters and execution flow:**

- The text is sent to the client text window.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-text-from-variable---script-function"></a>
#### 2. Text from variable - script function

**Parameters and execution flow:**

- The string is formed from the local current HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-two-consecutive-lines---script-class"></a>
#### 3. Two consecutive lines - script class

**Parameters and execution flow:**

- The second command replaces the contents: what remains is second.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Parameters:** `s` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](EN-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](EN-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](EN-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-c-signatures"></a>
### C# signatures

```csharp
void UO.FontColor(object? color);
```

Sets the hue of subsequent local UO.UOAMessage of this script. Does not change the character's speech color, normal UO.Print, InfoFindList, or IDE theme.

<a name="uo-fontcolor-parameters"></a>
### Parameters

- `color` — Mandatory numeric index hue 0..65535, for example 0x0044. This is not RGB. An int is stored inside and is converted to ushort when output; -1 does NOT mean reset and becomes 65535. The initial value of the new runtime is 0x03B2. There is no form without an argument.

<a name="uo-fontcolor-return-value"></a>
### Return value

void: no result, old color or success sign. To revert your customization later, store the selected hue in a script variable.

<a name="uo-fontcolor-behavior"></a>
### Behavior

- Only changes state.FontColor, does not print a message or send a network packet.
- Valid until the next FontColor in the same runtime. Another independent script has its own state. UO.Print(text,color) sets the color directly and does not read FontColor.

<a name="uo-fontcolor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-fontcolor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-highlight-inventory-alert---direct-script"></a>
#### 1. Highlight Inventory Alert - Direct Script

**Parameters and execution flow:**

- 0x0021 — hue index; The final shade depends on the client's hues files. The message is visible locally; it is not spoken by the character.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-fontcolor-2-general-color-notification-procedure---script-function"></a>
#### 2. General Color Notification Procedure - Script Function

**Parameters and execution flow:**

- Full Notice accepts text and hue. The last set hue remains for the next UOAMessage of this runtime. There is no built-in FontColor() for reading here.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-fontcolor-3-revert-to-known-base-color---script-class"></a>
#### 3. Revert to Known Base Color - Script Class

**Parameters and execution flow:**

- 0x03B2 — initial value FontColor of the new runtime. Finally returns exactly the selected base on normal completion/error handling; it does not restore the unknown previous value.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Parameters:** `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

<a name="uo-helprequest-c-signatures"></a>
### C# signatures

```csharp
void UO.HelpRequest();
```

Requests the server help menu.

<a name="uo-helprequest-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-helprequest-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-helprequest-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility calls HelpRequest, which sends GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-helprequest-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-helprequest-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the server help menu.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility calls HelpRequest, which sends GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](EN-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-c-signatures"></a>
### C# signatures

```csharp
void UO.Hide();
void UO.Hide(object? serial);
```

Removes a loaded item or other character from the ClassicUO screen. Helps remove interfering objects; works with items inside containers and trade, equipped items on the paperdoll and in its small equipment slots.

<a name="uo-hide-parameters"></a>
### Parameters

- `serial` — Numeric serial or its hex/decimal string. This is not type. For a named object, first obtain the numeric string via GetSerial(name). Without an argument, a local target appears.

<a name="uo-hide-return-value"></a>
### Return value

void - no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

<a name="uo-hide-behavior"></a>
### Behavior

- Hide() opens a local crosshair and immediately returns control to the script. Click on an item on the paperdoll, an item in an open container, or an object in the world. Escape cancels the selection.
- Hide(serial) acts immediately on a known loaded object. Pass serial of a specific stack/item, not graphic/type. The selected stack is hidden entirely, regardless of Amount.
- The item remains in the container: quantity, owner, contents and server state do not change. FindType/GetContent can still find it. Hiding is not a search filter, carryover, deletion, Hiding skill, or server-side invisibility.
- The normal container, trade window and loot grid do not draw the hidden item and do not accept clicks/drags on it. The flag persists when the window is rebuilt and reopened while the same loaded object is in use.
- The equipped item disappears from the paperdoll, from the small slot and from the character image. It remains equipped: the layer, armor and state on the server do not change. The hidden robe no longer overlaps the underwear. The character image in the manager is updated using the same flag; the list of actual equipment remains available.
- Hide does not hide his own character, land and static. A non-existent serial gives a message. Hiding the bag itself does not close the contents window that is already open, nor does it automatically hide each item that is included.
- There is no separate Unhide command in the current API. Hiding belongs to the loaded object instance: removing it from the client world and loading it again (for example, when reconnecting) resets the flag. Simply closing/opening a chest is not a guaranteed way to return an item.

<a name="uo-hide-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-hide-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1-hide-an-item-in-an-open-chest---direct-script"></a>
#### 1. Hide an item in an open chest - direct script

**Parameters and execution flow:**

- There are no parameters. After clicking, only the selected item disappears; The contents of the chest on the server do not change.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2-hide-found-stack-in-backpack---script-function"></a>
#### 2. Hide found stack in backpack - script function

**Parameters and execution flow:**

- Hide gets ID of the search result, not 0x0EED. If there is no result, the call is not executed. Unit from Hide cannot be compared with true/false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3-hide-a-specific-item-from-a-saved-object---script-class"></a>
#### 3. Hide a specific item from a saved object - script class

**Parameters and execution flow:**

- The named object is first resolved via GetSerial. The Exists check means presence in memory, not successful hiding or availability for migration.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4-remove-the-robe-from-the-image-leaving-it-on---direct-script"></a>
#### 4. Remove the robe from the image, leaving it on - direct script

**Parameters and execution flow:**

- 22 is the layer number, not serial or type. First ObjAtLayer gets serial, then Hide hides the image of that particular thing. Removal and transfer of the item are not performed; reopening paperdoll does not unhide it.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hide-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-hide-uohide--uohide"></a>
#### `UO.Hide()` — `UO.Hide()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](EN-Runtime-Helpers-1#helper-1f4b2be49b03433e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](EN-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a name="uo-hide-uohideserial--uohideany"></a>
#### `UO.Hide(serial)` — `UO.Hide(Any)`

**Parameters:** `serial` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](EN-Runtime-Helpers-1#helper-1e0b78a06ab57ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](EN-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-c-signatures"></a>
### C# signatures

```csharp
void UO.Morph(object? @type);
```

Locally changes the current character's graphic.

<a name="uo-morph-parameters"></a>
### Parameters

- `type` - int body graphic or type string resolved by ResolveType. 0 restores the graphic saved during the first Morph; a non-zero number is cast to ushort.

<a name="uo-morph-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-morph-behavior"></a>
### Behavior

- Bridge.Morph without Player changes nothing. The first time it is called, it saves _originalGraphic, then assigns it to Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.
- This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are reduced to 16 bits.

<a name="uo-morph-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-morph-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Locally changes the current character's graphic.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.Morph without Player changes nothing. The first time it is called, it saves _originalGraphic, then assigns it to Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are reduced to 16 bits.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Parameters:** `type` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](EN-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](EN-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Parameters:** `type` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](EN-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](EN-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-c-signatures"></a>
### C# signatures

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-parameters"></a>
### Parameters

- `filePath` — Optional path. Blank/whitespace—open the editor without selecting a file; relative is resolved from _manager.AutoloadPath, absolute is preserved.

<a name="uo-openide-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-openide-behavior"></a>
### Behavior

- Bridge.OpenIDE prepares the requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.
- The editor is a graphical window, not an external Launch application. Reading/displaying the file depends on the existence of the path and editor logic.

<a name="uo-openide-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-openide-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Opens the graphic editor C# IDE.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.OpenIDE prepares the requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The editor is a graphical window, not an external Launch application. Reading/displaying the file depends on the existence of the path and editor logic.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](EN-Runtime-Helpers-B#helper-b5e0620052939f11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](EN-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Parameters:** `filePath` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](EN-Runtime-Helpers-5#helper-5cf2a477abae6eea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](EN-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-c-signatures"></a>
### C# signatures

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-print-parameters"></a>
### Parameters

- `color` is UO hue, not RGB. Number or hex string; the bridge uses the least significant 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue. Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.

<a name="uo-print-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-print-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-print-example-csx"></a>
### Example .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-print-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Parameters:** `msg` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](EN-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Parameters:** `msg` (Any), `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](EN-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Deletes a local map figure by its ID.

<a name="uo-removefigure-parameters"></a>
### Parameters

- `figureID` — int ID, returned by AddFigure. This is not a serial item and not a ID gump.

<a name="uo-removefigure-return-value"></a>
### Return value

int — the result of bridge.RemoveMapFigure: 1/0 by the presence of a removed figure. The runtime entry is deleted regardless of the result of the bridge.

<a name="uo-removefigure-behavior"></a>
### Behavior

- First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns the bridge result. Unknown ID does not create a shape or trigger a server action.
- The local figure of the map is not an object of the world. Other shapes and server geometry do not change.
- WorldMapGump stores pictures in the process's static dictionary. Regular scripts/chat/macros of one world/profile use a common GetPersistentState and a counter ID; Individual Manager processes do not share drawings. World.Clear/YokoScripts.Clear and loading profile state do not clear or restore this dictionary (loader only restores UserStatics). Therefore, drawings can survive a world/profile change in the same process, taking into account worldNum; the new state can re-emphasize an already existing ID drawing. ClearFigures explicitly clears drawings and current state records. Success - writing/deleting data, not proof of display.

<a name="uo-removefigure-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-removefigure-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Deletes a local map figure by its ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns the bridge result. Unknown ID does not create a shape or trigger a server action.

```csharp
return  RunScenario();
 object? RunScenario()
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
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The local figure of the map is not an object of the world. Other shapes and server geometry do not change.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Parameters:** `figureID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](EN-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-c-signatures"></a>
### C# signatures

```csharp
void UO.ServerPrint(object? message);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-serverprint-parameters"></a>
### Parameters

<a name="uo-serverprint-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-serverprint-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.
- Despite the Server in the name or the similarity to a network message, the command only prints local text. To speak to the world, use UO.Say.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-serverprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-serverprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**Parameters:** `message` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](EN-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](EN-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-c-signatures"></a>
### C# signatures

```csharp
void UO.SetShowZ(object? stateValue);
```

Changes the local flag showZ runtime.

<a name="uo-setshowz-parameters"></a>
### Parameters

- `stateValue` - 0 turns off; any non-zero integer includes.

<a name="uo-setshowz-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setshowz-behavior"></a>
### Behavior

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

<a name="uo-setshowz-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setshowz-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes the local flag showZ runtime.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**Parameters:** `stateValue` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](EN-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-c-signatures"></a>
### C# signatures

```csharp
void UO.SetSilentMode(object? value);
```

Changes the local flag SilentMode runtime.

<a name="uo-setsilentmode-parameters"></a>
### Parameters

- `value` - 0 turns off; any non-zero integer includes.

<a name="uo-setsilentmode-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setsilentmode-behavior"></a>
### Behavior

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

<a name="uo-setsilentmode-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setsilentmode-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**Parameters:** `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

<a name="uo-showjournal-c-signatures"></a>
### C# signatures

```csharp
void UO.ShowJournal();
```

Opens a local client log window.

<a name="uo-showjournal-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-showjournal-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-showjournal-behavior"></a>
### Behavior

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-showjournal-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-showjournal-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Opens a local client log window.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](EN-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-c-signatures"></a>
### C# signatures

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

Saves a snapshot of the client's graphics window.

<a name="uo-snap-parameters"></a>
### Parameters

- `name` — Optional file name. .jpg/.jpeg selects JPEG, other/none selects PNG. Directories from the name are removed; Only the base name is used.
- `file` — Optional file name. .jpg/.jpeg selects JPEG, other/none selects PNG. Directories from the name are removed; Only the base name is used.
- `quality` — Optional int, defaults to 100, limited to 1..100. Affects JPEG; PNG does not use lossy quality.
- `includeUI` - Optional bool, default true. false draws the world/lighting without UI.

<a name="uo-snap-return-value"></a>
### Return value

Numeric flag int: 1 - image file saved, 0 - capture/write error. Without a graphics window, RequireGameView throws an error before TakeScreenshot.

<a name="uo-snap-behavior"></a>
### Behavior

- TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects name by date if empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.
- With UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with restoration; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

<a name="uo-snap-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-snap-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves a snapshot of the client's graphics window.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- TakeScreenshot writes to ExecutablePath/Data/Client/Screenshots, clears invalid name characters, automatically selects name by date if empty, adds _2/_3 if there is an existing file. An arbitrary absolute path is not used.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- With UI reads backbuffer; without UI creates RenderTarget2D and renders the world. JPEG temporarily sets FNA_GRAPHICS_JPEG_SAVE_QUALITY with restoration; PNG SaveAsPng. Errors inside TakeScreenshot are logged and given as 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](EN-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Parameters:** `name` (String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](EN-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Parameters:** `name` (String), `quality` (Integer)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](EN-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Parameters:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](EN-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](EN-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

<a name="uo-textclear-c-signatures"></a>
### C# signatures

```csharp
void UO.TextClear();
```

Clears the local text window's buffer.

<a name="uo-textclear-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-textclear-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-textclear-behavior"></a>
### Behavior

- Clears _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.
- The action is local interface/buffer; There is no network message or server confirmation.

<a name="uo-textclear-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-textclear-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Clears the local text window's buffer.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Clears _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The action is local interface/buffer; There is no network message or server confirmation.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](EN-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](EN-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

<a name="uo-textclose-c-signatures"></a>
### C# signatures

```csharp
void UO.TextClose();
```

Closes the local text window, saving the buffer.

<a name="uo-textclose-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-textclose-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-textclose-behavior"></a>
### Behavior

- Sets _textWindowOpen=false and Dispose of the existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.
- The action is local interface/buffer; There is no network message or server confirmation.

<a name="uo-textclose-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-textclose-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Closes the local text window, saving the buffer.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Sets _textWindowOpen=false and Dispose of the existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The action is local interface/buffer; There is no network message or server confirmation.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](EN-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](EN-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

<a name="uo-textopen-c-signatures"></a>
### C# signatures

```csharp
void UO.TextOpen();
```

Opens a local text window.

<a name="uo-textopen-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-textopen-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-textopen-behavior"></a>
### Behavior

- Stores _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.
- The action is local interface/buffer; There is no network message or server confirmation.

<a name="uo-textopen-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-textopen-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Opens a local text window.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Stores _textWindowOpen=true and calls YokoTextWindowGump.Show with the current _textWindow. The buffer is not cleared; reopening shows the accumulated rows.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The action is local interface/buffer; There is no network message or server confirmation.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](EN-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](EN-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-c-signatures"></a>
### C# signatures

```csharp
void UO.TextPrint(object? text);
```

Adds a line to a local text window and opens it.

<a name="uo-textprint-parameters"></a>
### Parameters

- `text` — Text through ToString; saved as transmitted.

<a name="uo-textprint-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-textprint-behavior"></a>
### Behavior

- At the limit, MaxTextWindowLines=2000 removes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in the log and not a speech to the server.
- The action is local interface/buffer; There is no network message or server confirmation.

<a name="uo-textprint-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-textprint-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Adds a line to a local text window and opens it.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- At the limit, MaxTextWindowLines=2000 removes old lines, then adds text or an empty line, sets _textWindowOpen=true and shows the window. This is not UO.Print in the log and not a speech to the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The action is local interface/buffer; There is no network message or server confirmation.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Parameters:** `text` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](EN-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](EN-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Replaces the description of an existing local map figure.

<a name="uo-updatefigure-parameters"></a>
### Parameters

- `figureID` - int ID in state. MapFigures received by AddFigure. Unknown ID gives 0.
- `figure` — Array or string with |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Minimum first 9 numeric fields; worldNum is the current map by default, text is empty by default.
- `figure[0] (kind)` - kind should be 0..4, coord - 0..1, FigureID - positive. WorldMapGump.SetYokoMapFigure returns 0 when these boundaries are violated.
- `figure[1] (coord)` - kind should be 0..4, coord - 0..1, FigureID - positive. WorldMapGump.SetYokoMapFigure returns 0 when these boundaries are violated.

<a name="uo-updatefigure-return-value"></a>
### Return value

Numeric flag int: 1 - parsing was successful and bridge. SetMapFigure returned a non-zero result, after which the record was updated; 0 - no ID, structure/numeric text field error or bridge failed.

<a name="uo-updatefigure-behavior"></a>
### Behavior

- TryMapFigureArg accepts Array or |string. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may break the script.
- If the bridge fails, the existing runtime entry is not replaced. On success, saves SerializeMapFigure with 10 numeric fields and text. The figure is local only, not a server item.
- kind: 0 line, 1 ellipse (32 contour segment), 2 rectangle contour, 3 arrow, 4 text. coord=0 — world coordinates with conversion to the map, coord=1 — pixels relative to the map drawing area. x1/y1 and x2/y2 - ends/boundaries; for the world arrow x2=y2=0 sets the beginning of the Player and the goal of x1/y1. color — 0x00BBGGRR (low byte red), outline color. brushColor/brushStyle are saved, but the render does not read them: there is no fill. worldNum<0 shows on any map, otherwise only the specified one. The text is drawn at the first point (+3 pixels for non-text shapes) in the map font, not the outline color.
- WorldMapGump stores pictures in the process's static dictionary. Regular scripts/chat/macros of one world/profile use a common GetPersistentState and a counter ID; Individual Manager processes do not share drawings. World.Clear/YokoScripts.Clear and loading profile state do not clear or restore this dictionary (loader only restores UserStatics). Therefore, drawings can survive a world/profile change in the same process, taking into account worldNum; the new state can re-emphasize an already existing ID drawing. ClearFigures explicitly clears drawings and current state records. Success - writing/deleting data, not proof of display.

<a name="uo-updatefigure-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-updatefigure-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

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

<a name="uo-updatefigure-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- TryMapFigureArg accepts Array or |string. The first 9 fields are converted; numeric text is checked by TryStr2Int. Unsupported view/short notation - 0, other view conversion errors may break the script.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-updatefigure-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If the bridge fails, the existing runtime entry is not replaced. On success, saves SerializeMapFigure with 10 numeric fields and text. The figure is local only, not a server item.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Parameters:** `figureID` (Any), `figure` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](EN-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](EN-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](EN-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
