[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profile und Konfiguration

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Profile, Speichereinstellungen, globale Werte und Hotkeys. Der globale Laufzeitwert und die lokale Prozedurvariable haben unterschiedliche Lebensdauern.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetProfile | [UO.GetProfile](DE-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](DE-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](DE-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](DE-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](DE-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](DE-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](DE-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](DE-API-UO-GetGlobal) · [UO.SetGlobal](DE-API-UO-SetGlobal) · [UO.GListGet](DE-API-UO-GListGet) · [UO.GListSet](DE-API-UO-GListSet) · [UO.GListSize](DE-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](DE-API-UO-GetEasyUO) · [UO.SetEasyUO](DE-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](DE-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Profile

[UO.GetProfile](DE-API-UO-GetProfile) · [UO.ProfileName](DE-API-UO-ProfileName) · [UO.ProfileShardName](DE-API-UO-ProfileShardName) · [UO.ChangeProfile](DE-API-UO-ChangeProfile) · [UO.ExtChangeProfile](DE-API-UO-ExtChangeProfile) · [UO.ResetProfile](DE-API-UO-ResetProfile) · [UO.SaveConfig](DE-API-UO-SaveConfig) · [UO.ReqProfile](DE-API-UO-ReqProfile) · [UO.ClientProfilePath](DE-API-UO-ClientProfilePath) · [UO.ClientPath](DE-API-UO-ClientPath) · [UO.SetMulPath](DE-API-UO-SetMulPath)

### Globale Variablen

[UO.GetGlobal](DE-API-UO-GetGlobal) · [UO.SetGlobal](DE-API-UO-SetGlobal) · [UO.GetEasyUO](DE-API-UO-GetEasyUO) · [UO.SetEasyUO](DE-API-UO-SetEasyUO) · [UO.GListClear](DE-API-UO-GListClear) · [UO.GListGet](DE-API-UO-GListGet) · [UO.GListPosName](DE-API-UO-GListPosName) · [UO.GListPosValue](DE-API-UO-GListPosValue) · [UO.GListSet](DE-API-UO-GListSet) · [UO.GListSize](DE-API-UO-GListSize)

### Hotkeys / Einstellungen

[UO.LoadHotkeys](DE-API-UO-LoadHotkeys) · [UO.SaveHotkeys](DE-API-UO-SaveHotkeys) · [UO.Set](DE-API-UO-Set) · [UO.SetDefault](DE-API-UO-SetDefault)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetGlobal

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetGlobal)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-SetGlobal)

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
