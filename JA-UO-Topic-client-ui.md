[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# クライアント UI

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

メッセージ、サービスウィンドウ、表示オブジェクトを表示し、IDEを開きます。これらの手順は、サーバーへの音声の送信に代わるものではありません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Print | [UO.Print](JA-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](JA-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](JA-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](JA-API-UO-ClearInfoWindow) · [UO.FillNewWindow](JA-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](JA-API-UO-TextOpen) · [UO.TextPrint](JA-API-UO-TextPrint) · [UO.TextClear](JA-API-UO-TextClear) · [UO.TextClose](JA-API-UO-TextClose) |
|シンプルなガンプ | [UO.CloseSimpleGump](JA-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](JA-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](JA-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](JA-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](JA-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### メッセージ

[UO.Print](JA-API-UO-Print) · [UO.ClientPrint](JA-API-UO-ClientPrint) · [UO.ClientPrintEx](JA-API-UO-ClientPrintEx) · [UO.CharPrint](JA-API-UO-CharPrint) · [UO.ColorPrint](JA-API-UO-ColorPrint) · [UO.ConsolePrint](JA-API-UO-ConsolePrint) · [UO.ServerPrint](JA-API-UO-ServerPrint) · [UO.SetSilentMode](JA-API-UO-SetSilentMode) · [UO.ConColor](JA-API-UO-ConColor) · [UO.FontColor](JA-API-UO-FontColor)

### 窓

[UO.ClearInfoWindow](JA-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](JA-API-UO-FillInfoWindow) · [UO.FillNewWindow](JA-API-UO-FillNewWindow) · [UO.TextOpen](JA-API-UO-TextOpen) · [UO.TextClear](JA-API-UO-TextClear) · [UO.TextClose](JA-API-UO-TextClose) · [UO.TextPrint](JA-API-UO-TextPrint) · [UO.CloseSimpleGump](JA-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](JA-API-UO-CloseClientUIWindow) · [UO.ShowJournal](JA-API-UO-ShowJournal) · [UO.OpenIDE](JA-API-UO-OpenIDE) · [UO.HelpRequest](JA-API-UO-HelpRequest) · [UO.ActivateHandle](JA-API-UO-ActivateHandle) · [UO.CloseHandle](JA-API-UO-CloseHandle) · [UO.Snap](JA-API-UO-Snap)

### オブジェクトの表示

[UO.Hide](JA-API-UO-Hide) · [UO.ClientHide](JA-API-UO-ClientHide) · [UO.ClientMarkChar](JA-API-UO-ClientMarkChar) · [UO.CircleTrans](JA-API-UO-CircleTrans) · [UO.SetShowZ](JA-API-UO-SetShowZ) · [UO.Morph](JA-API-UO-Morph)

### 数字

[UO.AddFigure](JA-API-UO-AddFigure) · [UO.UpdateFigure](JA-API-UO-UpdateFigure) · [UO.RemoveFigure](JA-API-UO-RemoveFigure) · [UO.ClearFigures](JA-API-UO-ClearFigures)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Print

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
