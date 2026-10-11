[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

HTTP-질의 및 응답 읽기. 상태 코드, 헤더, 응답 본문은 별도의 데이터입니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](KO-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](KO-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](KO-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](KO-API-UO-HTTP_Body) |
| 외부 메시지 | [UO.Messenger](KO-API-UO-Messenger) - 텔레그램, 디스코드, 바이버 |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### HTTP 요청

[UO.HTTP_Get](KO-API-UO-HTTP_Get) · [UO.HTTP_Post](KO-API-UO-HTTP_Post) · [UO.HTTP_Header](KO-API-UO-HTTP_Header) · [UO.HTTP_Body](KO-API-UO-HTTP_Body)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.HTTP_Get

[매개변수, 결과 및 모든 시나리오](KO-API-UO-HTTP_Get)

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### UO.HTTP_Body

[매개변수, 결과 및 모든 시나리오](KO-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
