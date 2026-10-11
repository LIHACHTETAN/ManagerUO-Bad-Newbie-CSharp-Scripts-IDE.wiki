[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Вікна Gump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Читання серверних вікон та надсилання відповідей: кнопки, прапорці, перемикачі та поля. ID вікна, serial власника та індекс відкритого вікна не взаємозамінні.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| GetGump | [UO.GetGump](API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](API-UO-GetGumpID) · [UO.GetGumpSerial](API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](API-UO-CloseClientGump) · [UO.CancelGump](API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Інформація про Гампа

[UO.GetGump](API-UO-GetGump) · [UO.GetGumpID](API-UO-GetGumpID) · [UO.GetGumpSerial](API-UO-GetGumpSerial) · [UO.GetGumpCount](API-UO-GetGumpCount) · [UO.GetGumpsCount](API-UO-GetGumpsCount) · [UO.GetGumpInfo](API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](API-UO-GetGumpTextLines) · [UO.GumpObject](API-UO-GumpObject) · [UO.LastGump](API-UO-LastGump) · [UO.IsGump](API-UO-IsGump) · [UO.GumpExists](API-UO-GumpExists) · [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed)

### Відповіді

[UO.NumGumpButton](API-UO-NumGumpButton) · [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry) · [UO.WaitGump](API-UO-WaitGump) · [UO.WaitGumpCheck](API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](API-UO-WaitGumpEntry) · [UO.SelectGump](API-UO-SelectGump) · [UO.SendGumpSelect](API-UO-SendGumpSelect) · [UO.SetGump](API-UO-SetGump)

### Ignore / Закрити

[UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) · [UO.CancelGump](API-UO-CancelGump) · [UO.CloseClientGump](API-UO-CloseClientGump)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetGumpInfo

[Параметри, результат та всі сценарії](API-UO-GetGumpInfo)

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

[Параметри, результат та всі сценарії](API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
