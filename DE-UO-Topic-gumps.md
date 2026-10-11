[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump-Fenster

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Serverfenster lesen und Antworten senden: Schaltflächen, Kontrollkästchen, Optionsfelder und Felder. ID-Fenster, serial-Eigentümer und geöffneter Fensterindex sind nicht austauschbar.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetGump | [UO.GetGump](DE-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](DE-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](DE-API-UO-GetGumpID) · [UO.GetGumpSerial](DE-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](DE-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](DE-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](DE-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](DE-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](DE-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](DE-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](DE-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](DE-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](DE-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](DE-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](DE-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](DE-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](DE-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](DE-API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](DE-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](DE-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](DE-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](DE-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](DE-API-UO-CloseClientGump) · [UO.CancelGump](DE-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Gump-Informationen

[UO.GetGump](DE-API-UO-GetGump) · [UO.GetGumpID](DE-API-UO-GetGumpID) · [UO.GetGumpSerial](DE-API-UO-GetGumpSerial) · [UO.GetGumpCount](DE-API-UO-GetGumpCount) · [UO.GetGumpsCount](DE-API-UO-GetGumpsCount) · [UO.GetGumpInfo](DE-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](DE-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](DE-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](DE-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](DE-API-UO-GetGumpTextLines) · [UO.GumpObject](DE-API-UO-GumpObject) · [UO.LastGump](DE-API-UO-LastGump) · [UO.IsGump](DE-API-UO-IsGump) · [UO.GumpExists](DE-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](DE-API-UO-IsGumpCanBeClosed)

### Antworten

[UO.NumGumpButton](DE-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](DE-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](DE-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](DE-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](DE-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](DE-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](DE-API-UO-GumpAutoTextEntry) · [UO.WaitGump](DE-API-UO-WaitGump) · [UO.WaitGumpCheck](DE-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](DE-API-UO-WaitGumpEntry) · [UO.SelectGump](DE-API-UO-SelectGump) · [UO.SendGumpSelect](DE-API-UO-SendGumpSelect) · [UO.SetGump](DE-API-UO-SetGump)

### Ignore / Schließen

[UO.AddGumpIgnoreByID](DE-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](DE-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](DE-API-UO-ClearGumpsIgnore) · [UO.CancelGump](DE-API-UO-CancelGump) · [UO.CloseClientGump](DE-API-UO-CloseClientGump)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetGumpInfo

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetGumpInfo)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
