[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# 멀티 & 하우스

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

세계의 복합 개체: 집과 기타 여러 가지, 지도에서의 해당 부분 및 위치.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetMultis | [UO.GetMultis](KO-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](KO-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](KO-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](KO-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 멀티/하우스

[UO.GetMultis](KO-API-UO-GetMultis) · [UO.GetMultiAllParts](KO-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](KO-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](KO-API-UO-IsHouse)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetMultis

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetMultiAllParts)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
