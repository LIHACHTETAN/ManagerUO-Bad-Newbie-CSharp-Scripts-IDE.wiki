[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# 클라이언트 UI

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

메시지, 서비스 창, 개체 표시 및 열기 IDE를 표시합니다. 이 단계는 서버에 음성을 보내는 것을 대체하지 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Print | [UO.Print](KO-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](KO-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](KO-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](KO-API-UO-ClearInfoWindow) · [UO.FillNewWindow](KO-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](KO-API-UO-TextOpen) · [UO.TextPrint](KO-API-UO-TextPrint) · [UO.TextClear](KO-API-UO-TextClear) · [UO.TextClose](KO-API-UO-TextClose) |
| 단순검프 | [UO.CloseSimpleGump](KO-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](KO-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](KO-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](KO-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](KO-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 메시지

[UO.Print](KO-API-UO-Print) · [UO.ClientPrint](KO-API-UO-ClientPrint) · [UO.ClientPrintEx](KO-API-UO-ClientPrintEx) · [UO.CharPrint](KO-API-UO-CharPrint) · [UO.ColorPrint](KO-API-UO-ColorPrint) · [UO.ConsolePrint](KO-API-UO-ConsolePrint) · [UO.ServerPrint](KO-API-UO-ServerPrint) · [UO.SetSilentMode](KO-API-UO-SetSilentMode) · [UO.ConColor](KO-API-UO-ConColor) · [UO.FontColor](KO-API-UO-FontColor)

### 윈도우

[UO.ClearInfoWindow](KO-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](KO-API-UO-FillInfoWindow) · [UO.FillNewWindow](KO-API-UO-FillNewWindow) · [UO.TextOpen](KO-API-UO-TextOpen) · [UO.TextClear](KO-API-UO-TextClear) · [UO.TextClose](KO-API-UO-TextClose) · [UO.TextPrint](KO-API-UO-TextPrint) · [UO.CloseSimpleGump](KO-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](KO-API-UO-CloseClientUIWindow) · [UO.ShowJournal](KO-API-UO-ShowJournal) · [UO.OpenIDE](KO-API-UO-OpenIDE) · [UO.HelpRequest](KO-API-UO-HelpRequest) · [UO.ActivateHandle](KO-API-UO-ActivateHandle) · [UO.CloseHandle](KO-API-UO-CloseHandle) · [UO.Snap](KO-API-UO-Snap)

### 객체 표시

[UO.Hide](KO-API-UO-Hide) · [UO.ClientHide](KO-API-UO-ClientHide) · [UO.ClientMarkChar](KO-API-UO-ClientMarkChar) · [UO.CircleTrans](KO-API-UO-CircleTrans) · [UO.SetShowZ](KO-API-UO-SetShowZ) · [UO.Morph](KO-API-UO-Morph)

### 피규어

[UO.AddFigure](KO-API-UO-AddFigure) · [UO.UpdateFigure](KO-API-UO-UpdateFigure) · [UO.RemoveFigure](KO-API-UO-RemoveFigure) · [UO.ClearFigures](KO-API-UO-ClearFigures)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Print

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[매개변수, 결과 및 모든 시나리오](KO-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
