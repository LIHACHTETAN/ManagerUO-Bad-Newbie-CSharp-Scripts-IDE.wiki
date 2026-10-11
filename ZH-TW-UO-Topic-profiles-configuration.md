[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# 設定檔和設定

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

設定檔、儲存設定、全域值和熱鍵。全域運行時值和局部製程變數具有不同的生存期。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| GetProfile | [UO.GetProfile](ZH-TW-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](ZH-TW-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](ZH-TW-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](ZH-TW-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](ZH-TW-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](ZH-TW-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](ZH-TW-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](ZH-TW-API-UO-GetGlobal) · [UO.SetGlobal](ZH-TW-API-UO-SetGlobal) · [UO.GListGet](ZH-TW-API-UO-GListGet) · [UO.GListSet](ZH-TW-API-UO-GListSet) · [UO.GListSize](ZH-TW-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](ZH-TW-API-UO-GetEasyUO) · [UO.SetEasyUO](ZH-TW-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](ZH-TW-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 型材

[UO.GetProfile](ZH-TW-API-UO-GetProfile) · [UO.ProfileName](ZH-TW-API-UO-ProfileName) · [UO.ProfileShardName](ZH-TW-API-UO-ProfileShardName) · [UO.ChangeProfile](ZH-TW-API-UO-ChangeProfile) · [UO.ExtChangeProfile](ZH-TW-API-UO-ExtChangeProfile) · [UO.ResetProfile](ZH-TW-API-UO-ResetProfile) · [UO.SaveConfig](ZH-TW-API-UO-SaveConfig) · [UO.ReqProfile](ZH-TW-API-UO-ReqProfile) · [UO.ClientProfilePath](ZH-TW-API-UO-ClientProfilePath) · [UO.ClientPath](ZH-TW-API-UO-ClientPath) · [UO.SetMulPath](ZH-TW-API-UO-SetMulPath)

### 全域變數

[UO.GetGlobal](ZH-TW-API-UO-GetGlobal) · [UO.SetGlobal](ZH-TW-API-UO-SetGlobal) · [UO.GetEasyUO](ZH-TW-API-UO-GetEasyUO) · [UO.SetEasyUO](ZH-TW-API-UO-SetEasyUO) · [UO.GListClear](ZH-TW-API-UO-GListClear) · [UO.GListGet](ZH-TW-API-UO-GListGet) · [UO.GListPosName](ZH-TW-API-UO-GListPosName) · [UO.GListPosValue](ZH-TW-API-UO-GListPosValue) · [UO.GListSet](ZH-TW-API-UO-GListSet) · [UO.GListSize](ZH-TW-API-UO-GListSize)

### 熱鍵/設定

[UO.LoadHotkeys](ZH-TW-API-UO-LoadHotkeys) · [UO.SaveHotkeys](ZH-TW-API-UO-SaveHotkeys) · [UO.Set](ZH-TW-API-UO-Set) · [UO.SetDefault](ZH-TW-API-UO-SetDefault)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetGlobal

[參數、結果及所有場景](ZH-TW-API-UO-GetGlobal)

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

[參數、結果及所有場景](ZH-TW-API-UO-SetGlobal)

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
