[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# 파일 / JSON / 데이터

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

파일, JSON, 배열 및 컬렉션 C#, 호환 도우미 UO. 내장 기능 C#은 UO 없이 작성됩니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| 파일 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| JSON 구문 분석 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| JSON 로드 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual))) |
| JSON 저장 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| JSON 문자열화 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| 목록 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| 사전 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| 배열 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) · [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |
| MemoryStream | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 호환성 컬렉션

UO.GetArrayLength · [UO.GetWord](KO-API-UO-GetWord) · [UO.GetWordCount](KO-API-UO-GetWordCount)

### Random 값

[UO.Random](KO-API-UO-Random)

[C# 및 표준 라이브러리](KO-CSharp-Language-Manual) · [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) · [C# 및 표준 라이브러리](KO-CSharp-Language-Manual)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetArrayLength

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetArrayLength)

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### UO.GetWord

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetWord)

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
