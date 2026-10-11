[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Профили и конфигурация

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Профили, сохранение настроек, глобальные значения и горячие клавиши. Глобальное значение runtime и локальная переменная процедуры имеют разное время жизни.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| GetProfile | [UO.GetProfile](RU-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](RU-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](RU-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](RU-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](RU-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](RU-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](RU-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](RU-API-UO-GetGlobal) · [UO.SetGlobal](RU-API-UO-SetGlobal) · [UO.GListGet](RU-API-UO-GListGet) · [UO.GListSet](RU-API-UO-GListSet) · [UO.GListSize](RU-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](RU-API-UO-GetEasyUO) · [UO.SetEasyUO](RU-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](RU-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Все команды темы

### Профили

[UO.GetProfile](RU-API-UO-GetProfile) · [UO.ProfileName](RU-API-UO-ProfileName) · [UO.ProfileShardName](RU-API-UO-ProfileShardName) · [UO.ChangeProfile](RU-API-UO-ChangeProfile) · [UO.ExtChangeProfile](RU-API-UO-ExtChangeProfile) · [UO.ResetProfile](RU-API-UO-ResetProfile) · [UO.SaveConfig](RU-API-UO-SaveConfig) · [UO.ReqProfile](RU-API-UO-ReqProfile) · [UO.ClientProfilePath](RU-API-UO-ClientProfilePath) · [UO.ClientPath](RU-API-UO-ClientPath) · [UO.SetMulPath](RU-API-UO-SetMulPath)

### Глобальные переменные

[UO.GetGlobal](RU-API-UO-GetGlobal) · [UO.SetGlobal](RU-API-UO-SetGlobal) · [UO.GetEasyUO](RU-API-UO-GetEasyUO) · [UO.SetEasyUO](RU-API-UO-SetEasyUO) · [UO.GListClear](RU-API-UO-GListClear) · [UO.GListGet](RU-API-UO-GListGet) · [UO.GListPosName](RU-API-UO-GListPosName) · [UO.GListPosValue](RU-API-UO-GListPosValue) · [UO.GListSet](RU-API-UO-GListSet) · [UO.GListSize](RU-API-UO-GListSize)

### Горячие клавиши/Настройки

[UO.LoadHotkeys](RU-API-UO-LoadHotkeys) · [UO.SaveHotkeys](RU-API-UO-SaveHotkeys) · [UO.Set](RU-API-UO-Set) · [UO.SetDefault](RU-API-UO-SetDefault)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetGlobal

[Параметры, результат и все сценарии](RU-API-UO-GetGlobal)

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

[Параметры, результат и все сценарии](RU-API-UO-SetGlobal)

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
