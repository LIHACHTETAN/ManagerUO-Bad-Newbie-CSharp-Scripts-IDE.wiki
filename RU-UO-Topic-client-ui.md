[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Клиент UI

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Вывод сообщений, служебные окна, отображение объектов и открытие IDE. Эти действия не заменяют отправку речи серверу.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Print | [UO.Print](RU-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](RU-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](RU-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](RU-API-UO-ClearInfoWindow) · [UO.FillNewWindow](RU-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](RU-API-UO-TextOpen) · [UO.TextPrint](RU-API-UO-TextPrint) · [UO.TextClear](RU-API-UO-TextClear) · [UO.TextClose](RU-API-UO-TextClose) |
| Простые Гампы | [UO.CloseSimpleGump](RU-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](RU-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](RU-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](RU-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](RU-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Все команды темы

### Сообщения

[UO.Print](RU-API-UO-Print) · [UO.ClientPrint](RU-API-UO-ClientPrint) · [UO.ClientPrintEx](RU-API-UO-ClientPrintEx) · [UO.CharPrint](RU-API-UO-CharPrint) · [UO.ColorPrint](RU-API-UO-ColorPrint) · [UO.ConsolePrint](RU-API-UO-ConsolePrint) · [UO.ServerPrint](RU-API-UO-ServerPrint) · [UO.SetSilentMode](RU-API-UO-SetSilentMode) · [UO.ConColor](RU-API-UO-ConColor) · [UO.FontColor](RU-API-UO-FontColor)

### Окна

[UO.ClearInfoWindow](RU-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](RU-API-UO-FillInfoWindow) · [UO.FillNewWindow](RU-API-UO-FillNewWindow) · [UO.TextOpen](RU-API-UO-TextOpen) · [UO.TextClear](RU-API-UO-TextClear) · [UO.TextClose](RU-API-UO-TextClose) · [UO.TextPrint](RU-API-UO-TextPrint) · [UO.CloseSimpleGump](RU-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](RU-API-UO-CloseClientUIWindow) · [UO.ShowJournal](RU-API-UO-ShowJournal) · [UO.OpenIDE](RU-API-UO-OpenIDE) · [UO.HelpRequest](RU-API-UO-HelpRequest) · [UO.ActivateHandle](RU-API-UO-ActivateHandle) · [UO.CloseHandle](RU-API-UO-CloseHandle) · [UO.Snap](RU-API-UO-Snap)

### Отображение объекта

[UO.Hide](RU-API-UO-Hide) · [UO.ClientHide](RU-API-UO-ClientHide) · [UO.ClientMarkChar](RU-API-UO-ClientMarkChar) · [UO.CircleTrans](RU-API-UO-CircleTrans) · [UO.SetShowZ](RU-API-UO-SetShowZ) · [UO.Morph](RU-API-UO-Morph)

### Цифры

[UO.AddFigure](RU-API-UO-AddFigure) · [UO.UpdateFigure](RU-API-UO-UpdateFigure) · [UO.RemoveFigure](RU-API-UO-RemoveFigure) · [UO.ClearFigures](RU-API-UO-ClearFigures)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Print

[Параметры, результат и все сценарии](RU-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Параметры, результат и все сценарии](RU-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
