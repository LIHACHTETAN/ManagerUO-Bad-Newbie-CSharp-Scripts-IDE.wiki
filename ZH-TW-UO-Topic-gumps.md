[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump 視窗

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

讀取伺服器視窗並傳送回應：按鈕、複選框、單選按鈕和欄位。 ID 視窗、serial 擁有者和開啟的視窗索引不可互換。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| GetGump | [UO.GetGump](ZH-TW-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](ZH-TW-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](ZH-TW-API-UO-GetGumpID) · [UO.GetGumpSerial](ZH-TW-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](ZH-TW-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](ZH-TW-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](ZH-TW-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](ZH-TW-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](ZH-TW-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](ZH-TW-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](ZH-TW-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](ZH-TW-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](ZH-TW-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](ZH-TW-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](ZH-TW-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](ZH-TW-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](ZH-TW-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](ZH-TW-API-UO-SendGumpSelect) |
| Ignore 阿甘 | [UO.AddGumpIgnoreByID](ZH-TW-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](ZH-TW-API-UO-AddGumpIgnoreBySerial) ​​· [UO.ClearGumpsIgnore](ZH-TW-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](ZH-TW-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](ZH-TW-API-UO-CloseClientGump) · [UO.CancelGump](ZH-TW-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 阿甘訊息

[UO.GetGump](ZH-TW-API-UO-GetGump) · [UO.GetGumpID](ZH-TW-API-UO-GetGumpID) · [UO.GetGumpSerial](ZH-TW-API-UO-GetGumpSerial) · [UO.GetGumpCount](ZH-TW-API-UO-GetGumpCount) · [UO.GetGumpsCount](ZH-TW-API-UO-GetGumpsCount) · [UO.GetGumpInfo](ZH-TW-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](ZH-TW-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](ZH-TW-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](ZH-TW-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](ZH-TW-API-UO-GetGumpTextLines) · [UO.GumpObject](ZH-TW-API-UO-GumpObject) · [UO.LastGump](ZH-TW-API-UO-LastGump) · [UO.IsGump](ZH-TW-API-UO-IsGump) · [UO.GumpExists](ZH-TW-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](ZH-TW-API-UO-IsGumpCanBeClosed)

### 回應

[UO.NumGumpButton](ZH-TW-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](ZH-TW-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](ZH-TW-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](ZH-TW-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](ZH-TW-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](ZH-TW-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](ZH-TW-API-UO-GumpAutoTextEntry) · [UO.WaitGump](ZH-TW-API-UO-WaitGump) · [UO.WaitGumpCheck](ZH-TW-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](ZH-TW-API-UO-WaitGumpEntry) · [UO.SelectGump](ZH-TW-API-UO-SelectGump) · [UO.SendGumpSelect](ZH-TW-API-UO-SendGumpSelect) · [UO.SetGump](ZH-TW-API-UO-SetGump)

### Ignore / 關閉

[UO.AddGumpIgnoreByID](ZH-TW-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](ZH-TW-API-UO-ClearGumpsIgnore) · [UO.CancelGump](ZH-TW-API-UO-CancelGump) · [UO.CloseClientGump](ZH-TW-API-UO-CloseClientGump)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetGumpInfo

[參數、結果及所有場景](ZH-TW-API-UO-GetGumpInfo)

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

[參數、結果及所有場景](ZH-TW-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
