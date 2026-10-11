[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Kunde UI

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Meldungen anzeigen, Fenster warten, Objekte anzeigen und IDE öffnen. Diese Schritte ersetzen nicht das Senden von Sprache an den Server.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Print | [UO.Print](DE-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](DE-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](DE-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](DE-API-UO-ClearInfoWindow) · [UO.FillNewWindow](DE-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](DE-API-UO-TextOpen) · [UO.TextPrint](DE-API-UO-TextPrint) · [UO.TextClear](DE-API-UO-TextClear) · [UO.TextClose](DE-API-UO-TextClose) |
| Einfache Gumps | [UO.CloseSimpleGump](DE-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](DE-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](DE-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](DE-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](DE-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Nachrichten

[UO.Print](DE-API-UO-Print) · [UO.ClientPrint](DE-API-UO-ClientPrint) · [UO.ClientPrintEx](DE-API-UO-ClientPrintEx) · [UO.CharPrint](DE-API-UO-CharPrint) · [UO.ColorPrint](DE-API-UO-ColorPrint) · [UO.ConsolePrint](DE-API-UO-ConsolePrint) · [UO.ServerPrint](DE-API-UO-ServerPrint) · [UO.SetSilentMode](DE-API-UO-SetSilentMode) · [UO.ConColor](DE-API-UO-ConColor) · [UO.FontColor](DE-API-UO-FontColor)

### Windows

[UO.ClearInfoWindow](DE-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](DE-API-UO-FillInfoWindow) · [UO.FillNewWindow](DE-API-UO-FillNewWindow) · [UO.TextOpen](DE-API-UO-TextOpen) · [UO.TextClear](DE-API-UO-TextClear) · [UO.TextClose](DE-API-UO-TextClose) · [UO.TextPrint](DE-API-UO-TextPrint) · [UO.CloseSimpleGump](DE-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](DE-API-UO-CloseClientUIWindow) · [UO.ShowJournal](DE-API-UO-ShowJournal) · [UO.OpenIDE](DE-API-UO-OpenIDE) · [UO.HelpRequest](DE-API-UO-HelpRequest) · [UO.ActivateHandle](DE-API-UO-ActivateHandle) · [UO.CloseHandle](DE-API-UO-CloseHandle) · [UO.Snap](DE-API-UO-Snap)

### Objektanzeige

[UO.Hide](DE-API-UO-Hide) · [UO.ClientHide](DE-API-UO-ClientHide) · [UO.ClientMarkChar](DE-API-UO-ClientMarkChar) · [UO.CircleTrans](DE-API-UO-CircleTrans) · [UO.SetShowZ](DE-API-UO-SetShowZ) · [UO.Morph](DE-API-UO-Morph)

### Zahlen

[UO.AddFigure](DE-API-UO-AddFigure) · [UO.UpdateFigure](DE-API-UO-UpdateFigure) · [UO.RemoveFigure](DE-API-UO-RemoveFigure) · [UO.ClearFigures](DE-API-UO-ClearFigures)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Print

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
