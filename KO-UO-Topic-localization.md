[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# 현지화

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

지역화된 cliloc 텍스트 및 인코딩 정보를 검색합니다. 언어를 변경할 때 명령 이름 API은 번역되지 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Cliloc | [UO.GetCliloc](KO-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](KO-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](KO-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 현지화

[UO.GetCliloc](KO-API-UO-GetCliloc) · [UO.GetClilocByID](KO-API-UO-GetClilocByID) · [UO.GetUserCodepage](KO-API-UO-GetUserCodepage)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetCliloc

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
