[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Клієнт UI

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Виведення повідомлень, службові вікна, відображення об'єктів та відкриття IDE. Ці дії не замінюють надсилання мови серверу.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Print | [UO.Print](API-UO-Print) |
| ClientPrint | [UO.ClientPrint](API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](API-UO-FillInfoWindow) · [UO.ClearInfoWindow](API-UO-ClearInfoWindow) · [UO.FillNewWindow](API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](API-UO-TextOpen) · [UO.TextPrint](API-UO-TextPrint) · [UO.TextClear](API-UO-TextClear) · [UO.TextClose](API-UO-TextClose) |
| Simple Gumps | [UO.CloseSimpleGump](API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Повідомлення

[UO.Print](API-UO-Print) · [UO.ClientPrint](API-UO-ClientPrint) · [UO.ClientPrintEx](API-UO-ClientPrintEx) · [UO.CharPrint](API-UO-CharPrint) · [UO.ColorPrint](API-UO-ColorPrint) · [UO.ConsolePrint](API-UO-ConsolePrint) · [UO.ServerPrint](API-UO-ServerPrint) · [UO.SetSilentMode](API-UO-SetSilentMode) · [UO.ConColor](API-UO-ConColor) · [UO.FontColor](API-UO-FontColor)

### вікна

[UO.ClearInfoWindow](API-UO-ClearInfoWindow) · [UO.FillInfoWindow](API-UO-FillInfoWindow) · [UO.FillNewWindow](API-UO-FillNewWindow) · [UO.TextOpen](API-UO-TextOpen) · [UO.TextClear](API-UO-TextClear) · [UO.TextClose](API-UO-TextClose) · [UO.TextPrint](API-UO-TextPrint) · [UO.CloseSimpleGump](API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow) · [UO.ShowJournal](API-UO-ShowJournal) · [UO.OpenIDE](API-UO-OpenIDE) · [UO.HelpRequest](API-UO-HelpRequest) · [UO.ActivateHandle](API-UO-ActivateHandle) · [UO.CloseHandle](API-UO-CloseHandle) · [UO.Snap](API-UO-Snap)

### Відображення об'єкта

[UO.Hide](API-UO-Hide) · [UO.ClientHide](API-UO-ClientHide) · [UO.ClientMarkChar](API-UO-ClientMarkChar) · [UO.CircleTrans](API-UO-CircleTrans) · [UO.SetShowZ](API-UO-SetShowZ) · [UO.Morph](API-UO-Morph)

### Цифри

[UO.AddFigure](API-UO-AddFigure) · [UO.UpdateFigure](API-UO-UpdateFigure) · [UO.RemoveFigure](API-UO-RemoveFigure) · [UO.ClearFigures](API-UO-ClearFigures)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Print

[Параметри, результат та всі сценарії](API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Параметри, результат та всі сценарії](API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
