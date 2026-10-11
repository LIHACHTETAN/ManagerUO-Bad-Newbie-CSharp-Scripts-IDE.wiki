[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profiles & Configuration

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Profiles, saving settings, global values ​​and hotkeys. The global runtime value and the local procedure variable have different lifetimes.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| GetProfile | [UO.GetProfile](EN-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](EN-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](EN-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](EN-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](EN-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](EN-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](EN-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](EN-API-UO-GetGlobal) · [UO.SetGlobal](EN-API-UO-SetGlobal) · [UO.GListGet](EN-API-UO-GListGet) · [UO.GListSet](EN-API-UO-GListSet) · [UO.GListSize](EN-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](EN-API-UO-GetEasyUO) · [UO.SetEasyUO](EN-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](EN-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## All theme commands

### Profiles

[UO.GetProfile](EN-API-UO-GetProfile) · [UO.ProfileName](EN-API-UO-ProfileName) · [UO.ProfileShardName](EN-API-UO-ProfileShardName) · [UO.ChangeProfile](EN-API-UO-ChangeProfile) · [UO.ExtChangeProfile](EN-API-UO-ExtChangeProfile) · [UO.ResetProfile](EN-API-UO-ResetProfile) · [UO.SaveConfig](EN-API-UO-SaveConfig) · [UO.ReqProfile](EN-API-UO-ReqProfile) · [UO.ClientProfilePath](EN-API-UO-ClientProfilePath) · [UO.ClientPath](EN-API-UO-ClientPath) · [UO.SetMulPath](EN-API-UO-SetMulPath)

### Global Variables

[UO.GetGlobal](EN-API-UO-GetGlobal) · [UO.SetGlobal](EN-API-UO-SetGlobal) · [UO.GetEasyUO](EN-API-UO-GetEasyUO) · [UO.SetEasyUO](EN-API-UO-SetEasyUO) · [UO.GListClear](EN-API-UO-GListClear) · [UO.GListGet](EN-API-UO-GListGet) · [UO.GListPosName](EN-API-UO-GListPosName) · [UO.GListPosValue](EN-API-UO-GListPosValue) · [UO.GListSet](EN-API-UO-GListSet) · [UO.GListSize](EN-API-UO-GListSize)

### Hotkeys / Settings

[UO.LoadHotkeys](EN-API-UO-LoadHotkeys) · [UO.SaveHotkeys](EN-API-UO-SaveHotkeys) · [UO.Set](EN-API-UO-Set) · [UO.SetDefault](EN-API-UO-SetDefault)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetGlobal

[Parameters, result and all scenarios](EN-API-UO-GetGlobal)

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

[Parameters, result and all scenarios](EN-API-UO-SetGlobal)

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
