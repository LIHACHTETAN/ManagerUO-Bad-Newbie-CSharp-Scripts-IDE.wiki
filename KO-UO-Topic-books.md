[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# 서적

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

게임북 읽기 및 편집: 제목, 페이지 및 텍스트. 유효한 페이지 번호와 녹음 효과는 카드를 참조하세요.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Read Page | [UO.BookGetPageText](KO-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](KO-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](KO-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](KO-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](KO-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 도서 페이지

[UO.BookGetPageText](KO-API-UO-BookGetPageText) · [UO.BookSetPageText](KO-API-UO-BookSetPageText) · [UO.BookSetHeader](KO-API-UO-BookSetHeader) · [UO.BookSetText](KO-API-UO-BookSetText) · [UO.BookClearText](KO-API-UO-BookClearText)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.BookGetPageText

[매개변수, 결과 및 모든 시나리오](KO-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[매개변수, 결과 및 모든 시나리오](KO-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
