[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# 客戶端UI

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

顯示訊息、服務視窗、顯示物件並開啟IDE。這些步驟不會取代向伺服器發送語音。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Print | [UO.Print](ZH-TW-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](ZH-TW-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](ZH-TW-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](ZH-TW-API-UO-ClearInfoWindow) · [UO.FillNewWindow](ZH-TW-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](ZH-TW-API-UO-TextOpen) · [UO.TextPrint](ZH-TW-API-UO-TextPrint) · [UO.TextClear](ZH-TW-API-UO-TextClear) · [UO.TextClose](ZH-TW-API-UO-TextClose) |
|簡單的阿甘| [UO.CloseSimpleGump](ZH-TW-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](ZH-TW-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](ZH-TW-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](ZH-TW-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](ZH-TW-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 留言

[UO.Print](ZH-TW-API-UO-Print) · [UO.ClientPrint](ZH-TW-API-UO-ClientPrint) · [UO.ClientPrintEx](ZH-TW-API-UO-ClientPrintEx) · [UO.CharPrint](ZH-TW-API-UO-CharPrint) · [UO.ColorPrint](ZH-TW-API-UO-ColorPrint) · [UO.ConsolePrint](ZH-TW-API-UO-ConsolePrint) · [UO.ServerPrint](ZH-TW-API-UO-ServerPrint) · [UO.SetSilentMode](ZH-TW-API-UO-SetSilentMode) · [UO.ConColor](ZH-TW-API-UO-ConColor) · [UO.FontColor](ZH-TW-API-UO-FontColor)

### 視窗

[UO.ClearInfoWindow](ZH-TW-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](ZH-TW-API-UO-FillInfoWindow) · [UO.FillNewWindow](ZH-TW-API-UO-FillNewWindow) · [UO.TextOpen](ZH-TW-API-UO-TextOpen) · [UO.TextClear](ZH-TW-API-UO-TextClear) · [UO.TextClose](ZH-TW-API-UO-TextClose) · [UO.TextPrint](ZH-TW-API-UO-TextPrint) · [UO.CloseSimpleGump](ZH-TW-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](ZH-TW-API-UO-CloseClientUIWindow) · [UO.ShowJournal](ZH-TW-API-UO-ShowJournal) · [UO.OpenIDE](ZH-TW-API-UO-OpenIDE) · [UO.HelpRequest](ZH-TW-API-UO-HelpRequest) · [UO.ActivateHandle](ZH-TW-API-UO-ActivateHandle) · [UO.CloseHandle](ZH-TW-API-UO-CloseHandle) · [UO.Snap](ZH-TW-API-UO-Snap)

### 物件顯示

[UO.Hide](ZH-TW-API-UO-Hide) · [UO.ClientHide](ZH-TW-API-UO-ClientHide) · [UO.ClientMarkChar](ZH-TW-API-UO-ClientMarkChar) · [UO.CircleTrans](ZH-TW-API-UO-CircleTrans) · [UO.SetShowZ](ZH-TW-API-UO-SetShowZ) · [UO.Morph](ZH-TW-API-UO-Morph)

### 人物

[UO.AddFigure](ZH-TW-API-UO-AddFigure) · [UO.UpdateFigure](ZH-TW-API-UO-UpdateFigure) · [UO.RemoveFigure](ZH-TW-API-UO-RemoveFigure) · [UO.ClearFigures](ZH-TW-API-UO-ClearFigures)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Print

[參數、結果及所有場景](ZH-TW-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[參數、結果及所有場景](ZH-TW-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
