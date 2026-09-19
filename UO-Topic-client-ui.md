# Client UI

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Вывод сообщений, служебные окна, отображение объектов и открытие IDE. Эти действия не заменяют отправку речи серверу.

## Разделы


| Тема | Команды и пояснения |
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
## Все команды темы


### Messages


[UO.Print](API-UO-Print) · [UO.ClientPrint](API-UO-ClientPrint) · [UO.ClientPrintEx](API-UO-ClientPrintEx) · [UO.CharPrint](API-UO-CharPrint) · [UO.ColorPrint](API-UO-ColorPrint) · [UO.ConsolePrint](API-UO-ConsolePrint) · [UO.ServerPrint](API-UO-ServerPrint) · [UO.SetSilentMode](API-UO-SetSilentMode) · [UO.ConColor](API-UO-ConColor) · [UO.FontColor](API-UO-FontColor)


### Windows


[UO.ClearInfoWindow](API-UO-ClearInfoWindow) · [UO.FillInfoWindow](API-UO-FillInfoWindow) · [UO.FillNewWindow](API-UO-FillNewWindow) · [UO.TextOpen](API-UO-TextOpen) · [UO.TextClear](API-UO-TextClear) · [UO.TextClose](API-UO-TextClose) · [UO.TextPrint](API-UO-TextPrint) · [UO.CloseSimpleGump](API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow) · [UO.ShowJournal](API-UO-ShowJournal) · [UO.OpenIDE](API-UO-OpenIDE) · [UO.HelpRequest](API-UO-HelpRequest) · [UO.ActivateHandle](API-UO-ActivateHandle) · [UO.CloseHandle](API-UO-CloseHandle) · [UO.Snap](API-UO-Snap)


### Object Display


[UO.Hide](API-UO-Hide) · [UO.ClientHide](API-UO-ClientHide) · [UO.ClientMarkChar](API-UO-ClientMarkChar) · [UO.CircleTrans](API-UO-CircleTrans) · [UO.SetShowZ](API-UO-SetShowZ) · [UO.Morph](API-UO-Morph)


### Figures


[UO.AddFigure](API-UO-AddFigure) · [UO.UpdateFigure](API-UO-UpdateFigure) · [UO.RemoveFigure](API-UO-RemoveFigure) · [UO.ClearFigures](API-UO-ClearFigures)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Print

[Полная карточка: параметры, возврат и разбор](API-UO-Print)

```vb
SUB Main()
    UO.Print(0)
END SUB
```

### UO.FillInfoWindow

[Полная карточка: параметры, возврат и разбор](API-UO-FillInfoWindow)

```vb
SUB Main()
    UO.FillInfoWindow('Runebook inspection started')
END SUB
```
