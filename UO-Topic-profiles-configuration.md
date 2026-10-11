[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Профілі та конфігурація

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Профілі, збереження налаштувань, глобальні значення та гарячі клавіші. Глобальне значення runtime та локальна змінна процедури мають різний час життя.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| GetProfile | [UO.GetProfile](API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GListGet](API-UO-GListGet) · [UO.GListSet](API-UO-GListSet) · [UO.GListSize](API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Профілі

[UO.GetProfile](API-UO-GetProfile) · [UO.ProfileName](API-UO-ProfileName) · [UO.ProfileShardName](API-UO-ProfileShardName) · [UO.ChangeProfile](API-UO-ChangeProfile) · [UO.ExtChangeProfile](API-UO-ExtChangeProfile) · [UO.ResetProfile](API-UO-ResetProfile) · [UO.SaveConfig](API-UO-SaveConfig) · [UO.ReqProfile](API-UO-ReqProfile) · [UO.ClientProfilePath](API-UO-ClientProfilePath) · [UO.ClientPath](API-UO-ClientPath) · [UO.SetMulPath](API-UO-SetMulPath)

### Глобальні змінні

[UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) · [UO.GListClear](API-UO-GListClear) · [UO.GListGet](API-UO-GListGet) · [UO.GListPosName](API-UO-GListPosName) · [UO.GListPosValue](API-UO-GListPosValue) · [UO.GListSet](API-UO-GListSet) · [UO.GListSize](API-UO-GListSize)

### Гарячі клавіші / Налаштування

[UO.LoadHotkeys](API-UO-LoadHotkeys) · [UO.SaveHotkeys](API-UO-SaveHotkeys) · [UO.Set](API-UO-Set) · [UO.SetDefault](API-UO-SetDefault)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetGlobal

[Параметри, результат та всі сценарії](API-UO-GetGlobal)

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

[Параметри, результат та всі сценарії](API-UO-SetGlobal)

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
