[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# 버프 및 효과

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

효과 및 상태 확인 패널. 부정적인 상태 확인이 가능한 모든 효과가 없다는 것을 의미하지는 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](KO-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](KO-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](KO-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](KO-API-UO-Frozen) |
| Flying | [UO.Flying](KO-API-UO-Flying) |
| 저항 | [UO.GetResist](KO-API-UO-GetResist) · [UO.GetPhysicalResist](KO-API-UO-GetPhysicalResist) · [UO.GetFireResist](KO-API-UO-GetFireResist) · [UO.GetColdResist](KO-API-UO-GetColdResist) · [UO.GetPoisonResist](KO-API-UO-GetPoisonResist) · [UO.GetEnergyResist](KO-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 버프 바

[UO.GetBuffBarInfo](KO-API-UO-GetBuffBarInfo)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetBuffBarInfo

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
