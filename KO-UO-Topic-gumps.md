[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump 창

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

서버 창 읽기 및 응답 보내기: 버튼, 확인란, 라디오 버튼 및 필드. ID 창, serial 소유자와 열린 창 인덱스는 서로 바뀔 수 없습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetGump | [UO.GetGump](KO-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](KO-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](KO-API-UO-GetGumpID) · [UO.GetGumpSerial](KO-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](KO-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](KO-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](KO-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](KO-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](KO-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](KO-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](KO-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](KO-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](KO-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](KO-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](KO-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](KO-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](KO-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](KO-API-UO-SendGumpSelect) |
| Ignore 검스 | [UO.AddGumpIgnoreByID](KO-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](KO-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](KO-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](KO-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](KO-API-UO-CloseClientGump) · [UO.CancelGump](KO-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 검프 정보

[UO.GetGump](KO-API-UO-GetGump) · [UO.GetGumpID](KO-API-UO-GetGumpID) · [UO.GetGumpSerial](KO-API-UO-GetGumpSerial) · [UO.GetGumpCount](KO-API-UO-GetGumpCount) · [UO.GetGumpsCount](KO-API-UO-GetGumpsCount) · [UO.GetGumpInfo](KO-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](KO-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](KO-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](KO-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](KO-API-UO-GetGumpTextLines) · [UO.GumpObject](KO-API-UO-GumpObject) · [UO.LastGump](KO-API-UO-LastGump) · [UO.IsGump](KO-API-UO-IsGump) · [UO.GumpExists](KO-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](KO-API-UO-IsGumpCanBeClosed)

### 응답

[UO.NumGumpButton](KO-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](KO-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](KO-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](KO-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](KO-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](KO-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](KO-API-UO-GumpAutoTextEntry) · [UO.WaitGump](KO-API-UO-WaitGump) · [UO.WaitGumpCheck](KO-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](KO-API-UO-WaitGumpEntry) · [UO.SelectGump](KO-API-UO-SelectGump) · [UO.SendGumpSelect](KO-API-UO-SendGumpSelect) · [UO.SetGump](KO-API-UO-SetGump)

### Ignore / 닫기

[UO.AddGumpIgnoreByID](KO-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](KO-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](KO-API-UO-ClearGumpsIgnore) · [UO.CancelGump](KO-API-UO-CancelGump) · [UO.CloseClientGump](KO-API-UO-CloseClientGump)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetGumpInfo

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetGumpInfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[매개변수, 결과 및 모든 시나리오](KO-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
