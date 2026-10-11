[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# 프로필 및 구성

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

프로필, 설정 저장, 전역 값 및 단축키. 전역 런타임 값과 로컬 프로시저 변수의 수명은 다릅니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetProfile | [UO.GetProfile](KO-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](KO-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](KO-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](KO-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](KO-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](KO-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](KO-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](KO-API-UO-GetGlobal) · [UO.SetGlobal](KO-API-UO-SetGlobal) · [UO.GListGet](KO-API-UO-GListGet) · [UO.GListSet](KO-API-UO-GListSet) · [UO.GListSize](KO-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](KO-API-UO-GetEasyUO) · [UO.SetEasyUO](KO-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](KO-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 프로필

[UO.GetProfile](KO-API-UO-GetProfile) · [UO.ProfileName](KO-API-UO-ProfileName) · [UO.ProfileShardName](KO-API-UO-ProfileShardName) · [UO.ChangeProfile](KO-API-UO-ChangeProfile) · [UO.ExtChangeProfile](KO-API-UO-ExtChangeProfile) · [UO.ResetProfile](KO-API-UO-ResetProfile) · [UO.SaveConfig](KO-API-UO-SaveConfig) · [UO.ReqProfile](KO-API-UO-ReqProfile) · [UO.ClientProfilePath](KO-API-UO-ClientProfilePath) · [UO.ClientPath](KO-API-UO-ClientPath) · [UO.SetMulPath](KO-API-UO-SetMulPath)

### 전역 변수

[UO.GetGlobal](KO-API-UO-GetGlobal) · [UO.SetGlobal](KO-API-UO-SetGlobal) · [UO.GetEasyUO](KO-API-UO-GetEasyUO) · [UO.SetEasyUO](KO-API-UO-SetEasyUO) · [UO.GListClear](KO-API-UO-GListClear) · [UO.GListGet](KO-API-UO-GListGet) · [UO.GListPosName](KO-API-UO-GListPosName) · [UO.GListPosValue](KO-API-UO-GListPosValue) · [UO.GListSet](KO-API-UO-GListSet) · [UO.GListSize](KO-API-UO-GListSize)

### 단축키/설정

[UO.LoadHotkeys](KO-API-UO-LoadHotkeys) · [UO.SaveHotkeys](KO-API-UO-SaveHotkeys) · [UO.Set](KO-API-UO-Set) · [UO.SetDefault](KO-API-UO-SetDefault)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetGlobal

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetGlobal)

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

[매개변수, 결과 및 모든 시나리오](KO-API-UO-SetGlobal)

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
