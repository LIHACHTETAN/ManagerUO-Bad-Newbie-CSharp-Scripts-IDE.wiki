[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Окна Gump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Чтение серверных окон и отправка ответов: кнопки, флажки, переключатели и поля. ID окна, serial владельца и индекс открытого окна не взаимозаменяемы.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| GetGump | [UO.GetGump](RU-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](RU-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](RU-API-UO-GetGumpID) · [UO.GetGumpSerial](RU-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](RU-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](RU-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](RU-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](RU-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](RU-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](RU-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](RU-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](RU-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](RU-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](RU-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](RU-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](RU-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](RU-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](RU-API-UO-SendGumpSelect) |
| Ignore Гампс | [UO.AddGumpIgnoreByID](RU-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](RU-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](RU-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](RU-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](RU-API-UO-CloseClientGump) · [UO.CancelGump](RU-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Все команды темы

### Информация о Гампе

[UO.GetGump](RU-API-UO-GetGump) · [UO.GetGumpID](RU-API-UO-GetGumpID) · [UO.GetGumpSerial](RU-API-UO-GetGumpSerial) · [UO.GetGumpCount](RU-API-UO-GetGumpCount) · [UO.GetGumpsCount](RU-API-UO-GetGumpsCount) · [UO.GetGumpInfo](RU-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](RU-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](RU-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](RU-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](RU-API-UO-GetGumpTextLines) · [UO.GumpObject](RU-API-UO-GumpObject) · [UO.LastGump](RU-API-UO-LastGump) · [UO.IsGump](RU-API-UO-IsGump) · [UO.GumpExists](RU-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](RU-API-UO-IsGumpCanBeClosed)

### Ответы

[UO.NumGumpButton](RU-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](RU-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](RU-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](RU-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](RU-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](RU-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](RU-API-UO-GumpAutoTextEntry) · [UO.WaitGump](RU-API-UO-WaitGump) · [UO.WaitGumpCheck](RU-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](RU-API-UO-WaitGumpEntry) · [UO.SelectGump](RU-API-UO-SelectGump) · [UO.SendGumpSelect](RU-API-UO-SendGumpSelect) · [UO.SetGump](RU-API-UO-SetGump)

### Ignore / Закрыть

[UO.AddGumpIgnoreByID](RU-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](RU-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](RU-API-UO-ClearGumpsIgnore) · [UO.CancelGump](RU-API-UO-CancelGump) · [UO.CloseClientGump](RU-API-UO-CloseClientGump)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetGumpInfo

[Параметры, результат и все сценарии](RU-API-UO-GetGumpInfo)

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

[Параметры, результат и все сценарии](RU-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
