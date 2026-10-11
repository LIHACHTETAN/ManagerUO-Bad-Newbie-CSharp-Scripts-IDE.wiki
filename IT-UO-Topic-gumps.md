[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Finestre Gump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Lettura delle finestre del server e invio di risposte: pulsanti, caselle di controllo, pulsanti di opzione e campi. La finestra ID, il proprietario serial e l'indice della finestra aperta non sono intercambiabili.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| GetGump | [UO.GetGump](IT-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](IT-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](IT-API-UO-GetGumpID) · [UO.GetGumpSerial](IT-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](IT-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](IT-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](IT-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](IT-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](IT-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](IT-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](IT-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](IT-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](IT-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](IT-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](IT-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](IT-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](IT-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](IT-API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](IT-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](IT-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](IT-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](IT-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](IT-API-UO-CloseClientGump) · [UO.CancelGump](IT-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Informazioni Gump

[UO.GetGump](IT-API-UO-GetGump) · [UO.GetGumpID](IT-API-UO-GetGumpID) · [UO.GetGumpSerial](IT-API-UO-GetGumpSerial) · [UO.GetGumpCount](IT-API-UO-GetGumpCount) · [UO.GetGumpsCount](IT-API-UO-GetGumpsCount) · [UO.GetGumpInfo](IT-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](IT-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](IT-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](IT-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](IT-API-UO-GetGumpTextLines) · [UO.GumpObject](IT-API-UO-GumpObject) · [UO.LastGump](IT-API-UO-LastGump) · [UO.IsGump](IT-API-UO-IsGump) · [UO.GumpExists](IT-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](IT-API-UO-IsGumpCanBeClosed)

### Risposte

[UO.NumGumpButton](IT-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](IT-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](IT-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](IT-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](IT-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](IT-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](IT-API-UO-GumpAutoTextEntry) · [UO.WaitGump](IT-API-UO-WaitGump) · [UO.WaitGumpCheck](IT-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](IT-API-UO-WaitGumpEntry) · [UO.SelectGump](IT-API-UO-SelectGump) · [UO.SendGumpSelect](IT-API-UO-SendGumpSelect) · [UO.SetGump](IT-API-UO-SetGump)

### Ignore / Chiudi

[UO.AddGumpIgnoreByID](IT-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](IT-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](IT-API-UO-ClearGumpsIgnore) · [UO.CancelGump](IT-API-UO-CancelGump) · [UO.CloseClientGump](IT-API-UO-CloseClientGump)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetGumpInfo

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetGumpInfo)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
