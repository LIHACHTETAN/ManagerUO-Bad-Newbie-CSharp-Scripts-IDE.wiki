[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# プロファイルと構成

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

プロファイル、設定の保存、グローバル値、ホットキー。グローバル ランタイム値とローカル プロシージャ変数の有効期間は異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| GetProfile | [UO.GetProfile](JA-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](JA-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](JA-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](JA-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](JA-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](JA-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](JA-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](JA-API-UO-GetGlobal) · [UO.SetGlobal](JA-API-UO-SetGlobal) · [UO.GListGet](JA-API-UO-GListGet) · [UO.GListSet](JA-API-UO-GListSet) · [UO.GListSize](JA-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](JA-API-UO-GetEasyUO) · [UO.SetEasyUO](JA-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](JA-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### プロフィール

[UO.GetProfile](JA-API-UO-GetProfile) · [UO.ProfileName](JA-API-UO-ProfileName) · [UO.ProfileShardName](JA-API-UO-ProfileShardName) · [UO.ChangeProfile](JA-API-UO-ChangeProfile) · [UO.ExtChangeProfile](JA-API-UO-ExtChangeProfile) · [UO.ResetProfile](JA-API-UO-ResetProfile) · [UO.SaveConfig](JA-API-UO-SaveConfig) · [UO.ReqProfile](JA-API-UO-ReqProfile) · [UO.ClientProfilePath](JA-API-UO-ClientProfilePath) · [UO.ClientPath](JA-API-UO-ClientPath) · [UO.SetMulPath](JA-API-UO-SetMulPath)

### グローバル変数

[UO.GetGlobal](JA-API-UO-GetGlobal) · [UO.SetGlobal](JA-API-UO-SetGlobal) · [UO.GetEasyUO](JA-API-UO-GetEasyUO) · [UO.SetEasyUO](JA-API-UO-SetEasyUO) · [UO.GListClear](JA-API-UO-GListClear) · [UO.GListGet](JA-API-UO-GListGet) · [UO.GListPosName](JA-API-UO-GListPosName) · [UO.GListPosValue](JA-API-UO-GListPosValue) · [UO.GListSet](JA-API-UO-GListSet) · [UO.GListSize](JA-API-UO-GListSize)

### ホットキー/設定

[UO.LoadHotkeys](JA-API-UO-LoadHotkeys) · [UO.SaveHotkeys](JA-API-UO-SaveHotkeys) · [UO.Set](JA-API-UO-Set) · [UO.SetDefault](JA-API-UO-SetDefault)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetGlobal

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetGlobal)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-SetGlobal)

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
