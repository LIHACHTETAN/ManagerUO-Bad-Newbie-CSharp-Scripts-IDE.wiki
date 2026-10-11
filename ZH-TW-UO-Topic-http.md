[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

HTTP-查詢並讀取回應。狀態代碼、標頭和回應正文是單獨的資料。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](ZH-TW-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](ZH-TW-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](ZH-TW-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](ZH-TW-API-UO-HTTP_Body) |
|外部訊息 | [UO.Messenger](ZH-TW-API-UO-Messenger) - Telegram、Discord 和 Viber |

<a id="все-команды-темы"></a>
## 所有主題命令

### HTTP 請求

[UO.HTTP_Get](ZH-TW-API-UO-HTTP_Get) · [UO.HTTP_Post](ZH-TW-API-UO-HTTP_Post) · [UO.HTTP_Header](ZH-TW-API-UO-HTTP_Header) · [UO.HTTP_Body](ZH-TW-API-UO-HTTP_Body)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.HTTP_Get

[參數、結果及所有場景](ZH-TW-API-UO-HTTP_Get)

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

[參數、結果及所有場景](ZH-TW-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
