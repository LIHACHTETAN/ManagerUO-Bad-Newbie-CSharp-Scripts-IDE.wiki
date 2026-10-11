[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump windows

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Reading server windows and sending responses: buttons, checkboxes, radio buttons and fields. ID window, serial owner and open window index are not interchangeable.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| GetGump | [UO.GetGump](EN-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](EN-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](EN-API-UO-GetGumpID) · [UO.GetGumpSerial](EN-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](EN-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](EN-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](EN-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](EN-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](EN-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](EN-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](EN-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](EN-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](EN-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](EN-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](EN-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](EN-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](EN-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](EN-API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](EN-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](EN-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](EN-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](EN-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](EN-API-UO-CloseClientGump) · [UO.CancelGump](EN-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## All theme commands

### Gump Information

[UO.GetGump](EN-API-UO-GetGump) · [UO.GetGumpID](EN-API-UO-GetGumpID) · [UO.GetGumpSerial](EN-API-UO-GetGumpSerial) · [UO.GetGumpCount](EN-API-UO-GetGumpCount) · [UO.GetGumpsCount](EN-API-UO-GetGumpsCount) · [UO.GetGumpInfo](EN-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](EN-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](EN-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](EN-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](EN-API-UO-GetGumpTextLines) · [UO.GumpObject](EN-API-UO-GumpObject) · [UO.LastGump](EN-API-UO-LastGump) · [UO.IsGump](EN-API-UO-IsGump) · [UO.GumpExists](EN-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](EN-API-UO-IsGumpCanBeClosed)

### Responses

[UO.NumGumpButton](EN-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](EN-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](EN-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](EN-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](EN-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](EN-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](EN-API-UO-GumpAutoTextEntry) · [UO.WaitGump](EN-API-UO-WaitGump) · [UO.WaitGumpCheck](EN-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](EN-API-UO-WaitGumpEntry) · [UO.SelectGump](EN-API-UO-SelectGump) · [UO.SendGumpSelect](EN-API-UO-SendGumpSelect) · [UO.SetGump](EN-API-UO-SetGump)

### Ignore / Close

[UO.AddGumpIgnoreByID](EN-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](EN-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](EN-API-UO-ClearGumpsIgnore) · [UO.CancelGump](EN-API-UO-CancelGump) · [UO.CloseClientGump](EN-API-UO-CloseClientGump)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetGumpInfo

[Parameters, result and all scenarios](EN-API-UO-GetGumpInfo)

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

[Parameters, result and all scenarios](EN-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
