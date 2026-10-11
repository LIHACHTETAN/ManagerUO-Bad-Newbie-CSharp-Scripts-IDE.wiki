[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump ウィンドウ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

サーバー ウィンドウの読み取りと応答の送信: ボタン、チェックボックス、ラジオ ボタン、フィールド。 ID ウィンドウ、serial オーナー、および開いているウィンドウ インデックスは交換できません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| GetGump | [UO.GetGump](JA-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](JA-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](JA-API-UO-GetGumpID) · [UO.GetGumpSerial](JA-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](JA-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](JA-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](JA-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](JA-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](JA-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](JA-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](JA-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](JA-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](JA-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](JA-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](JA-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](JA-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](JA-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](JA-API-UO-SendGumpSelect) |
| Ignore ガンプス | [UO.AddGumpIgnoreByID](JA-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](JA-API-UO-AddGumpIgnoreBySerial) ​​· [UO.ClearGumpsIgnore](JA-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](JA-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](JA-API-UO-CloseClientGump) · [UO.CancelGump](JA-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### ガンプ情報

[UO.GetGump](JA-API-UO-GetGump) · [UO.GetGumpID](JA-API-UO-GetGumpID) · [UO.GetGumpSerial](JA-API-UO-GetGumpSerial) · [UO.GetGumpCount](JA-API-UO-GetGumpCount) · [UO.GetGumpsCount](JA-API-UO-GetGumpsCount) · [UO.GetGumpInfo](JA-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](JA-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](JA-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](JA-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](JA-API-UO-GetGumpTextLines) · [UO.GumpObject](JA-API-UO-GumpObject) · [UO.LastGump](JA-API-UO-LastGump) · [UO.IsGump](JA-API-UO-IsGump) · [UO.GumpExists](JA-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](JA-API-UO-IsGumpCanBeClosed)

### 応答

[UO.NumGumpButton](JA-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](JA-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](JA-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](JA-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](JA-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](JA-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](JA-API-UO-GumpAutoTextEntry) · [UO.WaitGump](JA-API-UO-WaitGump) · [UO.WaitGumpCheck](JA-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](JA-API-UO-WaitGumpEntry) · [UO.SelectGump](JA-API-UO-SelectGump) · [UO.SendGumpSelect](JA-API-UO-SendGumpSelect) · [UO.SetGump](JA-API-UO-SetGump)

### Ignore / 閉じる

[UO.AddGumpIgnoreByID](JA-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](JA-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](JA-API-UO-ClearGumpsIgnore) · [UO.CancelGump](JA-API-UO-CancelGump) · [UO.CloseClientGump](JA-API-UO-CloseClientGump)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetGumpInfo

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetGumpInfo)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
