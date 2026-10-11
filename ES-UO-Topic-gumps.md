[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Ventanas Gump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Leer ventanas del servidor y enviar respuestas: botones, casillas de verificación, botones de opción y campos. La ventana ID, el propietario serial y el índice de ventana abierta no son intercambiables.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| GetGump | [UO.GetGump](ES-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](ES-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](ES-API-UO-GetGumpID) · [UO.GetGumpSerial](ES-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](ES-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](ES-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](ES-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](ES-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](ES-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](ES-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](ES-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](ES-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](ES-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](ES-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](ES-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](ES-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](ES-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](ES-API-UO-SendGumpSelect) |
| Ignore Encías | [UO.AddGumpIgnoreByID](ES-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](ES-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](ES-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](ES-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](ES-API-UO-CloseClientGump) · [UO.CancelGump](ES-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Información de goma

[UO.GetGump](ES-API-UO-GetGump) · [UO.GetGumpID](ES-API-UO-GetGumpID) · [UO.GetGumpSerial](ES-API-UO-GetGumpSerial) · [UO.GetGumpCount](ES-API-UO-GetGumpCount) · [UO.GetGumpsCount](ES-API-UO-GetGumpsCount) · [UO.GetGumpInfo](ES-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](ES-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](ES-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](ES-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](ES-API-UO-GetGumpTextLines) · [UO.GumpObject](ES-API-UO-GumpObject) · [UO.LastGump](ES-API-UO-LastGump) · [UO.IsGump](ES-API-UO-IsGump) · [UO.GumpExists](ES-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](ES-API-UO-IsGumpCanBeClosed)

### Respuestas

[UO.NumGumpButton](ES-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](ES-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](ES-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](ES-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](ES-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](ES-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](ES-API-UO-GumpAutoTextEntry) · [UO.WaitGump](ES-API-UO-WaitGump) · [UO.WaitGumpCheck](ES-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](ES-API-UO-WaitGumpEntry) · [UO.SelectGump](ES-API-UO-SelectGump) · [UO.SendGumpSelect](ES-API-UO-SendGumpSelect) · [UO.SetGump](ES-API-UO-SetGump)

### Ignore / Cerrar

[UO.AddGumpIgnoreByID](ES-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](ES-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](ES-API-UO-ClearGumpsIgnore) · [UO.CancelGump](ES-API-UO-CancelGump) · [UO.CloseClientGump](ES-API-UO-CloseClientGump)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetGumpInfo

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetGumpInfo)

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

[Parámetros, resultado y todos los escenarios](ES-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
