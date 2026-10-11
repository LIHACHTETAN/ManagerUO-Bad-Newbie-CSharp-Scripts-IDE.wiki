[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Cliente UI

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Visualizza messaggi, finestre di servizio, visualizza oggetti e apre IDE. Questi passaggi non sostituiscono l'invio della voce al server.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Print | [UO.Print](IT-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](IT-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](IT-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](IT-API-UO-ClearInfoWindow) · [UO.FillNewWindow](IT-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](IT-API-UO-TextOpen) · [UO.TextPrint](IT-API-UO-TextPrint) · [UO.TextClear](IT-API-UO-TextClear) · [UO.TextClose](IT-API-UO-TextClose) |
| Gump semplici | [UO.CloseSimpleGump](IT-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](IT-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](IT-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](IT-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](IT-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Messaggi

[UO.Print](IT-API-UO-Print) · [UO.ClientPrint](IT-API-UO-ClientPrint) · [UO.ClientPrintEx](IT-API-UO-ClientPrintEx) · [UO.CharPrint](IT-API-UO-CharPrint) · [UO.ColorPrint](IT-API-UO-ColorPrint) · [UO.ConsolePrint](IT-API-UO-ConsolePrint) · [UO.ServerPrint](IT-API-UO-ServerPrint) · [UO.SetSilentMode](IT-API-UO-SetSilentMode) · [UO.ConColor](IT-API-UO-ConColor) · [UO.FontColor](IT-API-UO-FontColor)

### Finestre

[UO.ClearInfoWindow](IT-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](IT-API-UO-FillInfoWindow) · [UO.FillNewWindow](IT-API-UO-FillNewWindow) · [UO.TextOpen](IT-API-UO-TextOpen) · [UO.TextClear](IT-API-UO-TextClear) · [UO.TextClose](IT-API-UO-TextClose) · [UO.TextPrint](IT-API-UO-TextPrint) · [UO.CloseSimpleGump](IT-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](IT-API-UO-CloseClientUIWindow) · [UO.ShowJournal](IT-API-UO-ShowJournal) · [UO.OpenIDE](IT-API-UO-OpenIDE) · [UO.HelpRequest](IT-API-UO-HelpRequest) · [UO.ActivateHandle](IT-API-UO-ActivateHandle) · [UO.CloseHandle](IT-API-UO-CloseHandle) · [UO.Snap](IT-API-UO-Snap)

### Visualizzazione degli oggetti

[UO.Hide](IT-API-UO-Hide) · [UO.ClientHide](IT-API-UO-ClientHide) · [UO.ClientMarkChar](IT-API-UO-ClientMarkChar) · [UO.CircleTrans](IT-API-UO-CircleTrans) · [UO.SetShowZ](IT-API-UO-SetShowZ) · [UO.Morph](IT-API-UO-Morph)

### Figure

[UO.AddFigure](IT-API-UO-AddFigure) · [UO.UpdateFigure](IT-API-UO-UpdateFigure) · [UO.RemoveFigure](IT-API-UO-RemoveFigure) · [UO.ClearFigures](IT-API-UO-ClearFigures)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Print

[Parametri, risultato e tutti gli scenari](IT-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parametri, risultato e tutti gli scenari](IT-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
