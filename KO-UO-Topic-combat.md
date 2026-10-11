[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# 전투

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

공격, 전투 모드, 무기 능력 및 붕대 치유. 클라이언트의 요청과 서버가 취하는 조치는 다릅니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Attack | [UO.Attack](KO-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](KO-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](KO-API-UO-LastAttack) |
| WarMode | [UO.WarMode](KO-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](KO-API-UO-WarTargetID) |
| 무기 능력 | [UO.GetWeaponAbilities](KO-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](KO-API-UO-GetAbilityID) · [UO.GetAbilityName](KO-API-UO-GetAbilityName) · [UO.GetActiveAbility](KO-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](KO-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](KO-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](KO-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](KO-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### Attack

[UO.Attack](KO-API-UO-Attack) · [UO.AttackNearest](KO-API-UO-AttackNearest) · [UO.LastAttack](KO-API-UO-LastAttack) · [UO.WarMode](KO-API-UO-WarMode) · [UO.IsWarMode](KO-API-UO-IsWarMode) · [UO.SetWarMode](KO-API-UO-SetWarMode) · [UO.WarTargetID](KO-API-UO-WarTargetID)

### 무기 능력

[UO.GetWeaponAbilities](KO-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](KO-API-UO-GetAbilityID) · [UO.GetAbilityName](KO-API-UO-GetAbilityName) · [UO.GetActiveAbility](KO-API-UO-GetActiveAbility) · [UO.UseAbility](KO-API-UO-UseAbility) · [UO.UsePrimaryAbility](KO-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](KO-API-UO-UseSecondaryAbility) · [UO.Specmove](KO-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](KO-API-UO-BandageSelf)

## 맞춤형 장비 등급

[UO.SetClassMask](KO-API-UO-SetClassMask) · [UO.ClearClassMask](KO-API-UO-ClearClassMask) · [UO.AttackNearest](KO-API-UO-AttackNearest)

그룹의 이름과 착용하는 아이템의 유형은 스크립트에 의해 지정됩니다. `|`까지의 이름 순서에 따라 우선순위가 지정됩니다.

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Attack

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Attack)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
