[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Cliente UI

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Muestra mensajes, ventanas de servicio, muestra objetos y abre IDE. Estos pasos no reemplazan el envío de voz al servidor.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Print | [UO.Print](ES-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](ES-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](ES-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](ES-API-UO-ClearInfoWindow) · [UO.FillNewWindow](ES-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](ES-API-UO-TextOpen) · [UO.TextPrint](ES-API-UO-TextPrint) · [UO.TextClear](ES-API-UO-TextClear) · [UO.TextClose](ES-API-UO-TextClose) |
| Gomas simples | [UO.CloseSimpleGump](ES-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](ES-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](ES-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](ES-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](ES-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Mensajes

[UO.Print](ES-API-UO-Print) · [UO.ClientPrint](ES-API-UO-ClientPrint) · [UO.ClientPrintEx](ES-API-UO-ClientPrintEx) · [UO.CharPrint](ES-API-UO-CharPrint) · [UO.ColorPrint](ES-API-UO-ColorPrint) · [UO.ConsolePrint](ES-API-UO-ConsolePrint) · [UO.ServerPrint](ES-API-UO-ServerPrint) · [UO.SetSilentMode](ES-API-UO-SetSilentMode) · [UO.ConColor](ES-API-UO-ConColor) · [UO.FontColor](ES-API-UO-FontColor)

### ventanas

[UO.ClearInfoWindow](ES-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](ES-API-UO-FillInfoWindow) · [UO.FillNewWindow](ES-API-UO-FillNewWindow) · [UO.TextOpen](ES-API-UO-TextOpen) · [UO.TextClear](ES-API-UO-TextClear) · [UO.TextClose](ES-API-UO-TextClose) · [UO.TextPrint](ES-API-UO-TextPrint) · [UO.CloseSimpleGump](ES-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](ES-API-UO-CloseClientUIWindow) · [UO.ShowJournal](ES-API-UO-ShowJournal) · [UO.OpenIDE](ES-API-UO-OpenIDE) · [UO.HelpRequest](ES-API-UO-HelpRequest) · [UO.ActivateHandle](ES-API-UO-ActivateHandle) · [UO.CloseHandle](ES-API-UO-CloseHandle) · [UO.Snap](ES-API-UO-Snap)

### Visualización de objetos

[UO.Hide](ES-API-UO-Hide) · [UO.ClientHide](ES-API-UO-ClientHide) · [UO.ClientMarkChar](ES-API-UO-ClientMarkChar) · [UO.CircleTrans](ES-API-UO-CircleTrans) · [UO.SetShowZ](ES-API-UO-SetShowZ) · [UO.Morph](ES-API-UO-Morph)

### Figuras

[UO.AddFigure](ES-API-UO-AddFigure) · [UO.UpdateFigure](ES-API-UO-UpdateFigure) · [UO.RemoveFigure](ES-API-UO-RemoveFigure) · [UO.ClearFigures](ES-API-UO-ClearFigures)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Print

[Parámetros, resultado y todos los escenarios](ES-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parámetros, resultado y todos los escenarios](ES-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
