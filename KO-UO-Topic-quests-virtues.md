[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# 퀘스트와 미덕

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

퀘스트와 미덕에 대한 일반 고객 요청입니다. Age of Power 서버 임무는 Wiki의 별도 섹션에 설명되어 있습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| QuestRequest | [UO.QuestRequest](KO-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](KO-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](KO-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](KO-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 퀘스트/미덕

[UO.QuestRequest](KO-API-UO-QuestRequest) · [UO.GetQuestArrow](KO-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](KO-API-UO-ReqVirtuesGump) · [UO.UseVirtue](KO-API-UO-UseVirtue)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetQuestArrow

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[매개변수, 결과 및 모든 시나리오](KO-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
