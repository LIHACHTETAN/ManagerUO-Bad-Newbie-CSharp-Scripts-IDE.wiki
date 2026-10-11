[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Perfiles y configuración

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Perfiles, configuración de guardado, valores globales y teclas de acceso rápido. El valor de tiempo de ejecución global y la variable de procedimiento local tienen duraciones diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| GetProfile | [UO.GetProfile](ES-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](ES-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](ES-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](ES-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](ES-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](ES-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](ES-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](ES-API-UO-GetGlobal) · [UO.SetGlobal](ES-API-UO-SetGlobal) · [UO.GListGet](ES-API-UO-GListGet) · [UO.GListSet](ES-API-UO-GListSet) · [UO.GListSize](ES-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](ES-API-UO-GetEasyUO) · [UO.SetEasyUO](ES-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](ES-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Perfiles

[UO.GetProfile](ES-API-UO-GetProfile) · [UO.ProfileName](ES-API-UO-ProfileName) · [UO.ProfileShardName](ES-API-UO-ProfileShardName) · [UO.ChangeProfile](ES-API-UO-ChangeProfile) · [UO.ExtChangeProfile](ES-API-UO-ExtChangeProfile) · [UO.ResetProfile](ES-API-UO-ResetProfile) · [UO.SaveConfig](ES-API-UO-SaveConfig) · [UO.ReqProfile](ES-API-UO-ReqProfile) · [UO.ClientProfilePath](ES-API-UO-ClientProfilePath) · [UO.ClientPath](ES-API-UO-ClientPath) · [UO.SetMulPath](ES-API-UO-SetMulPath)

### Variables globales

[UO.GetGlobal](ES-API-UO-GetGlobal) · [UO.SetGlobal](ES-API-UO-SetGlobal) · [UO.GetEasyUO](ES-API-UO-GetEasyUO) · [UO.SetEasyUO](ES-API-UO-SetEasyUO) · [UO.GListClear](ES-API-UO-GListClear) · [UO.GListGet](ES-API-UO-GListGet) · [UO.GListPosName](ES-API-UO-GListPosName) · [UO.GListPosValue](ES-API-UO-GListPosValue) · [UO.GListSet](ES-API-UO-GListSet) · [UO.GListSize](ES-API-UO-GListSize)

### Teclas de acceso rápido / Configuración

[UO.LoadHotkeys](ES-API-UO-LoadHotkeys) · [UO.SaveHotkeys](ES-API-UO-SaveHotkeys) · [UO.Set](ES-API-UO-Set) · [UO.SetDefault](ES-API-UO-SetDefault)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetGlobal

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetGlobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Parámetros, resultado y todos los escenarios](ES-API-UO-SetGlobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```
