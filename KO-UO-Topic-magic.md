[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# 마법

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

마법을 이용한 주문, 능력 및 움직임. 타겟 액션을 위해서는 타겟을 미리 설정하고 적용 조건을 확인하세요.

## 주문: 모든 이름과 숫자

[전체 카탈로그 및 예시 열기](KO-Spell-Catalog)

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Cast | [UO.Cast](KO-API-UO-Cast) |
| CastToObject | [UO.CastToObject](KO-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](KO-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](KO-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](KO-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 주조

[UO.Cast](KO-API-UO-Cast) · [UO.CastToObject](KO-API-UO-CastToObject) · [UO.CastAbility](KO-API-UO-CastAbility) · [UO.IsActiveSpellAbility](KO-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](KO-API-UO-TicksSpell)

### 여행하다

[UO.AddRecall](KO-API-UO-AddRecall) · [UO.AddGate](KO-API-UO-AddGate)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Cast

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[매개변수, 결과 및 모든 시나리오](KO-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
