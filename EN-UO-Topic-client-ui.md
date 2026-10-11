[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Client UI

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Display messages, service windows, display objects and open IDE. These steps do not replace sending speech to the server.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Print | [UO.Print](EN-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](EN-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](EN-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](EN-API-UO-ClearInfoWindow) · [UO.FillNewWindow](EN-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](EN-API-UO-TextOpen) · [UO.TextPrint](EN-API-UO-TextPrint) · [UO.TextClear](EN-API-UO-TextClear) · [UO.TextClose](EN-API-UO-TextClose) |
| Simple Gumps | [UO.CloseSimpleGump](EN-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](EN-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](EN-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](EN-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](EN-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## All theme commands

### Messages

[UO.Print](EN-API-UO-Print) · [UO.ClientPrint](EN-API-UO-ClientPrint) · [UO.ClientPrintEx](EN-API-UO-ClientPrintEx) · [UO.CharPrint](EN-API-UO-CharPrint) · [UO.ColorPrint](EN-API-UO-ColorPrint) · [UO.ConsolePrint](EN-API-UO-ConsolePrint) · [UO.ServerPrint](EN-API-UO-ServerPrint) · [UO.SetSilentMode](EN-API-UO-SetSilentMode) · [UO.ConColor](EN-API-UO-ConColor) · [UO.FontColor](EN-API-UO-FontColor)

### Windows

[UO.ClearInfoWindow](EN-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](EN-API-UO-FillInfoWindow) · [UO.FillNewWindow](EN-API-UO-FillNewWindow) · [UO.TextOpen](EN-API-UO-TextOpen) · [UO.TextClear](EN-API-UO-TextClear) · [UO.TextClose](EN-API-UO-TextClose) · [UO.TextPrint](EN-API-UO-TextPrint) · [UO.CloseSimpleGump](EN-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](EN-API-UO-CloseClientUIWindow) · [UO.ShowJournal](EN-API-UO-ShowJournal) · [UO.OpenIDE](EN-API-UO-OpenIDE) · [UO.HelpRequest](EN-API-UO-HelpRequest) · [UO.ActivateHandle](EN-API-UO-ActivateHandle) · [UO.CloseHandle](EN-API-UO-CloseHandle) · [UO.Snap](EN-API-UO-Snap)

### Object Display

[UO.Hide](EN-API-UO-Hide) · [UO.ClientHide](EN-API-UO-ClientHide) · [UO.ClientMarkChar](EN-API-UO-ClientMarkChar) · [UO.CircleTrans](EN-API-UO-CircleTrans) · [UO.SetShowZ](EN-API-UO-SetShowZ) · [UO.Morph](EN-API-UO-Morph)

### Figures

[UO.AddFigure](EN-API-UO-AddFigure) · [UO.UpdateFigure](EN-API-UO-UpdateFigure) · [UO.RemoveFigure](EN-API-UO-RemoveFigure) · [UO.ClearFigures](EN-API-UO-ClearFigures)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Print

[Parameters, result and all scenarios](EN-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parameters, result and all scenarios](EN-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
